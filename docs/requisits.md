# Requisits i casos d'ús (A1)

**Estat:** vigent · **Data:** 24-12-2026

**Funció del document:** sortida del disseny, entrada per a la implementació (encàrrecs a l'agent) i base de validació del resultat (criteris d'acceptació).

Fonts: [`context/decisions.md`](../context/decisions.md) i el model de [`docs/dades.md`](dades.md). Les rutes i els codis HTTP són els de [`docs/arquitectura.md`](arquitectura.md#b3--contractes-de-lapi).

## Abast i regles

- **F1 · Gestionar les receptes pròpies.**
  - Crear, consultar, editar i eliminar receptes. Cada recepta té:
    - nom i passos, obligatoris;
    - ingredients, cadascun amb nom i quantitat en text lliure;
    - visibilitat.
  - Les receptes noves són privades per defecte.
  - Només el propietari pot editar-les, eliminar-les o canviar-ne la visibilitat.
- **F2 · Cercar per nom o per ingredient i consultar el detall.**
  - L'usuari amb sessió veu les seves receptes (públiques i privades) i les públiques dels altres.
  - Una recepta privada d'un altre usuari no surt als resultats. Si se n'obre l'enllaç directe, la resposta és 404.
- **F3 · Valorar receptes públiques d'altres usuaris amb una puntuació de l'1 al 5.**
  - Cada usuari té una sola valoració per recepta. Una nova puntuació substitueix l'anterior.
  - La mitjana es calcula a partir de les valoracions desades i només es mostra mentre la recepta és pública.
- **Accés i compte.** El registre i el login són una condició tècnica, no una quarta funcionalitat.
  - El registre demana un correu únic, una contrasenya i el consentiment.
  - El servidor desa un hash BCrypt, mai la contrasenya.
  - La identificació es manté amb una sessió de Spring Security (cookie).
  - El titular pot esborrar el seu compte i totes les dades associades (dret de supressió de l'RGPD).
- **Sense sessió no es pot fer res excepte registrar-se i iniciar sessió.** La cerca i el detall també demanen sessió: sense sessió, la resposta és 401.
- **Públic inicial:** famílies i aficionats. Els espais privats d'equip per a restauració són al roadmap.
- **Fora d'abast:** inventari, llista de la compra, escandall de costos, càlcul nutricional, ERP o TPV, pagaments, app mòbil nativa, xarxa social amb xat i comentaris.

## Diagrama de casos d'ús

```mermaid
flowchart LR
  V["Visitant"] --> R(["CU01 Registrar-se"])
  V --> L(["CU02 Iniciar sessió"])
  U["Usuari registrat"] --> L
  U --> F1["F1 Gestionar"]
  F1 --> C(["CU03 Crear"])
  F1 --> E(["CU04 Editar"])
  F1 --> D(["CU05 Eliminar"])
  F1 --> P(["CU06 Canviar visibilitat"])
  U --> F2["F2 Cercar i consultar"]
  F2 --> S(["CU07 Cercar"])
  F2 --> T(["CU08 Veure el detall"])
  U --> Q(["CU09 Valorar"])
  U --> B(["CU10 Esborrar el compte"])
  U --> O(["CU11 Tancar la sessió"])
```

## Casos d'ús

### CU01 · Registrar-se
- **Actor i precondició:** visitant a la pantalla de registre.
- **Passos:**
  1. Introdueix el correu i la contrasenya, consulta els enllaços legals, marca el consentiment i envia el formulari (`POST /api/auth/registre`).
  2. El servidor valida les dades (contrasenya de 8 caràcters a 72 bytes), comprova que el correu no existeixi i desa l'usuari amb el hash BCrypt i el consentiment.
- **Alternatives:**
  - Dades invàlides o sense consentiment: 400.
  - Correu ja registrat: 409.
- **Resultat:** 201 i compte creat. **No s'inicia sessió**: la interfície porta l'usuari a la pantalla d'inici de sessió.

### CU02 · Iniciar sessió
- **Actor i precondició:** usuari registrat sense sessió activa.
- **Passos:** introdueix el correu i la contrasenya (`POST /api/auth/login`). El servidor valida les credencials i crea la sessió amb una cookie.
- **Alternativa:** credencials incorrectes, 401. El formulari mostra un error general, sense dir si el correu existeix.
- **Resultat:** 204. L'usuari pot fer les operacions que demanen sessió i arriba a «Les meves receptes».

### CU03 · Crear una recepta
- **Actor i precondició:** usuari amb sessió activa.
- **Passos:**
  1. Obre el formulari, escriu el nom i els passos, hi afegeix els ingredients i revisa la visibilitat, que comença en privada.
  2. En desar (`POST /api/receptes`), el servidor valida les dades i associa la recepta a l'usuari de la sessió.
- **Alternatives:**
  - Nom o passos buits (o només amb espais): 400 i no es desa cap recepta.
  - Sense sessió: 401.
- **Resultat:** 201. La recepta apareix a «Les meves receptes» i continua existint després de reiniciar l'aplicació.

### CU04 · Editar una recepta
- **Actor i precondició:** usuari amb sessió activa i propietari de la recepta.
- **Passos:**
  1. Obre el formulari amb les dades actuals, modifica els camps i desa (`PUT /api/receptes/{id}`).
  2. El servidor comprova la propietat i valida les dades. La llista d'ingredients que s'envia substitueix l'anterior.
- **Alternatives:**
  - Dades invàlides: 400.
  - Recepta pública d'un altre: 403.
  - Recepta inexistent o privada d'un altre: 404.
- **Resultat:** 200. El detall mostra les dades actualitzades.

### CU05 · Eliminar una recepta
- **Actor i precondició:** usuari amb sessió activa i propietari de la recepta.
- **Passos:** tria «Elimina» i confirma. El servidor comprova la propietat i elimina la recepta (`DELETE /api/receptes/{id}`).
- **Alternatives:**
  - Si cancel·la, la recepta es manté.
  - Recepta pública d'un altre: 403.
  - Recepta inexistent o privada d'un altre: 404.
- **Resultat:** 204. S'eliminen la recepta, els seus ingredients i les valoracions que tenia.

### CU06 · Canviar la visibilitat
- **Actor i precondició:** usuari amb sessió activa i propietari de la recepta.
- **Passos:** canvia la visibilitat al formulari d'edició i desa. Es fa servir la mateixa ruta i les mateixes comprovacions que a CU04.
- **Alternatives:**
  - Recepta pública d'un altre: 403.
  - Recepta inexistent o privada d'un altre: 404.
- **Resultat:**
  - Si passa a privada, només el propietari la veu i les valoracions s'oculten, però es conserven.
  - Si torna a ser pública, les valoracions conservades tornen a comptar i la mitjana reapareix.

### CU07 · Cercar per nom o per ingredient
- **Actor i precondició:** usuari amb sessió activa.
- **Passos:**
  1. Escriu un nom, un ingredient o tots dos, i executa la cerca (`GET /api/receptes/cerca?text=&ingredient=`).
  2. El servidor aplica el filtre de visibilitat a la consulta.
  3. L'usuari pot obrir qualsevol resultat.
- **Alternatives:**
  - Si no hi ha coincidències visibles, es mostra «No s'han trobat receptes».
  - Sense sessió: 401 i la interfície torna a l'inici de sessió.
- **Resultat:**
  - Es retornen les coincidències pròpies (públiques i privades) i les públiques dels altres.
  - Si s'omplen els dos camps, s'han de complir tots dos.
  - Una cerca buida retorna totes les receptes visibles, ordenades per nom.

### CU08 · Veure el detall
- **Actor i precondició:** usuari amb sessió activa.
- **Passos:** obre un resultat, una recepta pròpia o un enllaç directe (`GET /api/receptes/{id}`). El servidor comprova la visibilitat i retorna els camps de la recepta. Si és pública, inclou la mitjana i el nombre de valoracions.
- **Alternatives:**
  - Recepta inexistent o privada d'un altre: 404, amb el mateix missatge en els dos casos i sense cap dada de la recepta.
  - Sense sessió: 401.
- **Resultat:** es mostra el detall amb les accions que l'usuari pot fer: editar i eliminar si és seva; valorar si és pública i d'un altre.

### CU09 · Valorar una recepta
- **Actor i precondició:** usuari amb sessió activa davant d'una recepta pública d'un altre usuari.
- **Passos:**
  1. Tria d'1 a 5 estrelles i envia la puntuació (`PUT /api/receptes/{id}/valoracio`).
  2. El servidor comprova la visibilitat, l'autoria i el rang, desa la valoració o substitueix l'anterior, i retorna la nova mitjana.
- **Alternatives:**
  - Puntuació fora de rang: 400.
  - Recepta inexistent o privada d'un altre: 404.
  - Recepta pròpia, pública o privada: 403. A la interfície el botó de valorar no apareix.
- **Resultat:** 200. Hi ha una sola valoració per usuari i recepta, i la mitjana està actualitzada.

### CU10 · Esborrar el compte
- **Actor i precondició:** usuari amb sessió activa que vol esborrar el seu compte.
- **Passos:** tria «Esborra el compte» i confirma. El servidor agafa l'usuari de la sessió i l'esborra (`DELETE /api/usuaris/jo`).
- **Alternatives:**
  - Si cancel·la, el compte es manté.
  - Sense sessió: 401.
- **Resultat:**
  - 204, la sessió queda invalidada i la interfície torna a l'inici de sessió.
  - S'esborren el titular, les seves receptes amb els ingredients, les valoracions que tenien aquestes receptes i les valoracions que el titular havia fet a receptes d'altres.
  - Si el compte tenia una altra sessió oberta, la petició següent d'aquella sessió rep 401.

### CU11 · Tancar la sessió
- **Actor i precondició:** usuari amb sessió activa.
- **Passos:** tria «Tanca la sessió». La interfície envia `POST /api/auth/logout` i, quan rep la resposta, torna a l'inici de sessió.
- **Alternativa:** si la sessió ja havia caducat, la resposta també és 204 i es torna a l'inici de sessió. No es mostra el missatge de sessió caducada, perquè amb un 204 la interfície no pot saber que havia caducat.
- **Resultat:** les operacions protegides tornen a demanar autenticació.

## Criteris d'acceptació

Cada criteri és observable. A, B i C són els usuaris de prova de T04 (vegeu [`docs/execucio.md`](execucio.md)).

### F1 · Gestionar
- **F1-01:** amb sessió, A crea una recepta amb nom i passos sense marcar-la com a pública. Apareix a la seva llista com a privada i hi continua després de reiniciar l'aplicació.
- **F1-02:** si el nom o els passos són buits, crear o editar retorna 400. La creació no desa cap recepta i l'edició conserva les dades anteriors.
- **F1-03:** si B intenta editar o eliminar una recepta pública d'A, rep 403. Si la recepta és privada, rep 404. En tots dos casos la recepta queda igual.
- **F1-04:** si A elimina una recepta seva amb ingredients i valoracions, desapareixen la recepta i tots els registres vinculats.

### F2 · Cercar i consultar
- **F2-01:** una recepta privada d'A no apareix a la cerca de B, ni pel nom ni per un ingredient. Si B n'obre l'enllaç directe, rep 404 i la resposta no conté cap dada de la recepta.
- **F2-02:** B troba una recepta pública d'A tant si cerca pel nom com per un dels seus ingredients. A també troba les seves receptes privades.
- **F2-03:** es cronometra la cerca en una prova d'usabilitat. El llindar és provisional: menys de 15 segons, pendent de validar.

### F3 · Valorar
- **F3-01:** si B valora una recepta pública d'A amb 2 estrelles i després amb 4, només queda una valoració de B, amb un 4. Si C hi afegeix un 2, la mitjana és 3.
- **F3-02:** una puntuació de 0 o de 6 retorna 400 i les valoracions anteriors no canvien. Si A intenta valorar una recepta seva, rep 403, i el botó de valorar no apareix a les seves receptes.
- **F3-03:** si A fa privada una recepta valorada, B ja no la pot obrir i A no en veu la mitjana. Si A la torna a fer pública, la mitjana de les valoracions conservades torna a aparèixer.

### Accés i compte
- **ACC-01:** un registre vàlid crea un usuari amb el consentiment desat i un hash BCrypt a la base de dades. Un correu repetit retorna 409. Sense consentiment, retorna 400.
- **ACC-02:**
  - Amb les credencials correctes, l'usuari pot consultar «Les meves receptes».
  - Amb unes credencials incorrectes, la resposta és 401.
  - Després de tancar la sessió, per tornar a veure la llista cal iniciar sessió de nou.
- **ACC-03:** si l'usuari esborra el compte amb sessió, rep 204 i s'han esborrat totes les dades de CU10. Les receptes dels altres usuaris, i les valoracions que no són ni seves ni de les seves receptes, continuen existint.
- **ACC-04:** sense sessió, la cerca, el detall i qualsevol altra ruta protegida retornen 401.

## Dubtes oberts

No en queda cap que bloquegi la construcció de F1, F2 o F3. Els pendents del projecte són a [`context/pendents.md`](../context/pendents.md).
