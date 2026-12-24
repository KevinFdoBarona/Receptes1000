# Arquitectura, classes i contractes de l'API (B1–B3)

**Estat:** vigent · **Data:** 24-12-2026

**Funció del document:** sortida del disseny, entrada per a la implementació (encàrrecs a l'agent) i base de validació dels contractes.

Totes les decisions d'aquest document són vigents. Les rutes i els codis principals es van decidir l'01-12-2026; la resta (JSON, errors, CSRF, comportament de la sessió) es va aprovar a la revisió conjunta 2 (24-12-2026). Vegeu [`context/decisions.md`](../context/decisions.md).

## B1 · Arquitectura

### Tecnologies

| Element | Elecció |
|---|---|
| Servidor | Java (JDK 21), **Spring Boot 4.x**, Maven, Spring Data JPA, Spring Security |
| Base de dades | MariaDB 10.11 |
| Front-end | HTML, CSS i JavaScript estàtics que criden l'API amb `fetch`, sense frameworks |
| Sessió | Cookie de sessió de Spring Security, sense JWT |
| Contrasenyes | Hash BCrypt |
| Desplegament | Docker Compose amb dos contenidors: aplicació i MariaDB |
| Origen del front-end | Els fitxers estàtics els serveix el mateix Spring Boot. Tot té el mateix origen i no cal CORS |

Spring Boot 4.x substitueix la 3.x, perquè el suport gratuït de la 3.5 (l'última 3.x) va acabar el 30-06-2026 (font: https://endoflife.date/spring-boot, consultada el 22-12-2026). A T01 es fixa la versió 4.0.x estable més recent i s'apunta al `pom.xml` i a [`context/decisions.md`](../context/decisions.md).

### Diagrama de components

```mermaid
flowchart LR
  N["Navegador<br/>HTML + CSS + JS"] -->|"fetch · JSON<br/>cookie de sessió + X-XSRF-TOKEN"| S["Spring Security<br/>sessió i CSRF"]
  subgraph APP["Contenidor app · Spring Boot"]
    E["Fitxers estàtics<br/>pàgines i textos legals"]
    S --> C["Controladors REST<br/>validació de l'entrada"]
    C --> V["Serveis<br/>permisos i regles"]
    V --> R["Repositoris<br/>Spring Data JPA"]
  end
  E -->|"HTML, CSS, JS"| N
  R -->|"JDBC"| B[("Contenidor MariaDB<br/>volum persistent")]
```

### Responsabilitat de cada capa

| Capa | Què fa | Com es comunica | Què no fa |
|---|---|---|---|
| Front-end | Mostra dades i errors i amaga les accions no permeses | HTTP/JSON amb `fetch`; cookie de sessió i capçalera CSRF | No decideix permisos: amagar un botó no protegeix res |
| Spring Security | Comprova la sessió i el token CSRF | Filtre abans dels controladors | No aplica regles de negoci |
| Controladors | Reben el JSON, en validen el format i retornen el codi HTTP | Criden els serveis amb DTO | No contenen regles de negoci |
| Serveis | Apliquen la propietat, la visibilitat i les regles de valoració | Criden els repositoris dins d'una transacció | No construeixen respostes HTTP |
| Repositoris | Consulten la BD. El filtre de privacitat va dins de la consulta de cerca | JDBC (JPA/Hibernate) | No reben mai l'usuari des del navegador |
| MariaDB | Garanteix el correu únic, una valoració per usuari i recepta, el rang 1–5 i l'esborrat en cascada | — | No comprova qui és el propietari |

### Seguretat

- **L'usuari actual surt sempre de la sessió.** Cap petició no accepta un identificador d'autor ni d'usuari.
- **Compte esborrat.** A cada petició autenticada es comprova que l'usuari encara existeix. Si no, s'invalida la sessió i la resposta és 401. Esborrar la fila de la BD no tanca per si sol les sessions obertes en altres dispositius.
- **CSRF.** Com que la sessió va amb cookie, les peticions POST, PUT i DELETE porten la capçalera `X-XSRF-TOKEN`, amb el valor de la cookie `XSRF-TOKEN`. Si falta o no és vàlida, la resposta és 403.
- **Text dels usuaris.** El front-end l'insereix amb `textContent`, mai amb `innerHTML`. Així una recepta pública no pot executar codi.
- **Correu.** No es mostra mai a altres usuaris. Com que el model no té nom d'usuari, les receptes públiques es mostren sense autor.
- **Contrasenya.** Ha de tenir com a mínim 8 caràcters i com a màxim 72 bytes, que és el límit de BCrypt.
- **Secrets.** Les claus van a `.env`, que no es puja a Git. Al repositori només hi ha `.env.example`.
- **HTTPS.** Una demo per HTTP només pot fer servir comptes i contrasenyes inventats. Abans de tenir usuaris reals cal HTTPS.

### Integracions

| Integració | Estat | Alternativa |
|---|---|---|
| Aplicació i MariaDB | **Confirmada en part.** L'SQL es va provar el 06-11-2026 i de nou el 24-12-2026 (vegeu [`dades.md`](dades.md#script-de-creació--mariadb-1011)). Falta provar-ho amb Spring Boot (T03) | Cap: és imprescindible |
| EC2 d'AWS (compte educatiu d'AWS Academy) | **Condicionada.** Cal comprovar a T05 que la `t4g.small` hi està disponible. En un ús real, compte propi de pagament | Demo local amb Docker Compose |
| Serveis de tercers | No n'hi ha cap a l'MVP | — |

## B2 · Classes

### Diagrama de classes: entitats

Coincideixen exactament amb les taules de [`dades.md`](dades.md). No afegeixen cap columna.

```mermaid
classDiagram
  direction LR
  class Usuari {
    -Long id
    -String correu
    -String contrasenyaHash
    -boolean consentimentRgpd
    -LocalDateTime dataAlta
  }
  class Recepta {
    -Long id
    -Usuari autor
    -String nom
    -String passos
    -boolean esPublica
    -LocalDateTime dataCreacio
    -List~Ingredient~ ingredients
    +esDe(usuariId) boolean
    +esVisiblePer(usuariId) boolean
  }
  class Ingredient {
    -Long id
    -Recepta recepta
    -String nom
    -String quantitat
  }
  class Valoracio {
    -ValoracioId id
    -byte puntuacio
  }
  class ValoracioId {
    -Long usuariId
    -Long receptaId
  }
  Usuari "1" <-- "0..*" Recepta : autor
  Recepta "1" *-- "0..*" Ingredient
  Valoracio *-- ValoracioId
  Usuari "1" <-- "0..*" Valoracio : usuariId
  Recepta "1" <-- "0..*" Valoracio : receptaId
```

### Diagrama de classes: controladors i serveis

```mermaid
classDiagram
  direction TB
  class AuthController {
    +csrf() 204
    +registre(RegistreEntrada) 201
    +login(LoginEntrada) 204
    +logout() 204
  }
  class UsuariController {
    +esborrarCompte() 204
  }
  class ReceptaController {
    +meves() List~ReceptaResum~
    +cercar(text, ingredient) List~ReceptaResum~
    +detall(id) ReceptaDetall
    +crear(ReceptaEntrada) ReceptaDetall
    +editar(id, ReceptaEntrada) ReceptaDetall
    +eliminar(id) 204
  }
  class ValoracioController {
    +valorar(id, puntuacio) ValoracioResum
  }
  class UsuariService {
    +registrar(dades) Usuari
    +esborrarCompte(usuariId)
  }
  class ReceptaService {
    +crear(dades, usuariId) Recepta
    +editar(id, dades, usuariId) Recepta
    +eliminar(id, usuariId)
    +detall(id, usuariId) Recepta
    +meves(usuariId) List~Recepta~
    +cercar(text, ingredient, usuariId) List~Recepta~
  }
  class ValoracioService {
    +valorar(receptaId, punts, usuariId) ValoracioResum
    +resum(receptaId, usuariId) ValoracioResum
  }
  AuthController ..> UsuariService
  UsuariController ..> UsuariService
  ReceptaController ..> ReceptaService
  ReceptaController ..> ValoracioService
  ValoracioController ..> ValoracioService
  UsuariService ..> UsuariRepository
  ReceptaService ..> ReceptaRepository
  ValoracioService ..> ReceptaRepository
  ValoracioService ..> ValoracioRepository
```

**Responsabilitats principals:**
- `ReceptaService` comprova la visibilitat (404) i la propietat (403).
- `ValoracioService` comprova que la recepta existeix i és visible (404) i que no és de l'usuari (403), i calcula la mitjana.
- `UsuariService` desa el hash BCrypt i esborra el compte.
- `AuthController.login` rep el JSON `LoginEntrada`, autentica amb l'`AuthenticationManager` de Spring Security i desa l'usuari autenticat a la sessió (cookie). `logout` invalida la sessió. No es fa servir el formulari de login per defecte de Spring.

### Paquets

| Paquet | Contingut |
|---|---|
| `controller` | `AuthController`, `UsuariController`, `ReceptaController`, `ValoracioController` i el gestor comú d'errors |
| `service` | `UsuariService`, `ReceptaService`, `ValoracioService` |
| `repository` | Un repositori per a `Usuari`, `Recepta` i `Valoracio`. Els ingredients es desen amb la recepta |
| `model` | Les entitats del diagrama |
| `dto` | Les entrades i sortides de B3. Les entitats no s'envien mai directament |
| `config` | Configuració de Spring Security |

### Correspondència amb el model de dades (A2)

- L'estructura de taules és la vigent. Les classes no hi afegeixen cap columna.
- `dataAlta` i `dataCreacio` les omple la BD. A JPA es marquen amb `insertable = false, updatable = false`.
- L'esquema el crea l'script SQL. Hibernate només comprova que coincideixi (`ddl-auto=validate`).
- En editar una recepta, la llista d'ingredients que arriba substitueix l'anterior dins de la mateixa transacció.
- L'esborrat del compte es fa amb `ON DELETE CASCADE`.

### Regles crítiques

**Cerca.** El filtre de privacitat va dins de la consulta i els parèntesis són imprescindibles:

```sql
SELECT r.id, r.nom, r.es_publica, r.autor_id
FROM recepta r
WHERE (r.es_publica = TRUE OR r.autor_id = :usuariActual)
  AND (:text = '' OR r.nom LIKE CONCAT('%', :text, '%'))
  AND (:ingredient = '' OR EXISTS (
        SELECT 1 FROM ingredient i
        WHERE i.recepta_id = r.id
          AND i.nom LIKE CONCAT('%', :ingredient, '%')))
ORDER BY r.nom, r.id;
```

- `:text` és el paràmetre `text` de la ruta i es busca al nom de la recepta.
- Abans de fer la consulta, s'escapen els caràcters `%` i `_` que hagi escrit l'usuari.
- Amb `EXISTS`, una recepta amb dos ingredients que coincideixen només surt una vegada.

**Valorar.** Una sola instrucció desa la puntuació o substitueix l'anterior, fins i tot si arriben dues peticions alhora:

```sql
INSERT INTO valoracio (usuari_id, recepta_id, puntuacio)
VALUES (:usuariActual, :recepta, :puntuacio)
ON DUPLICATE KEY UPDATE puntuacio = VALUES(puntuacio);
```

Totes dues consultes es van provar a MariaDB 10.11 el 24-12-2026.

## B3 · Contractes de l'API

### Normes comunes

- Entrades i sortides en JSON amb UTF-8. Les dates no es retornen, perquè cap pantalla no les fa servir.
- **Totes les rutes `/api` demanen sessió**, excepte `csrf`, `registre`, `login` i `logout`. La cerca i el detall també en demanen.
- Els fitxers estàtics (pàgines, política de privacitat i condicions d'ús) es poden obrir sense sessió.
- Sense sessió, o amb la sessió caducada, la resposta és **401** i el front-end torna a l'inici de sessió.
- **Ordre de comprovació:** CSRF (403) → sessió (401) → format de les dades (400) → existència i visibilitat (404) → propietat (403). Per tant, un POST, PUT o DELETE sense token vàlid rep 403 encara que tampoc no tingui sessió.
- Una recepta inexistent i una de privada d'un altre retornen el mateix **404**, amb el mateix cos.

### Rutes

| Mètode i ruta | Entrada | Èxit | Errors |
|---|---|---|---|
| `GET /api/auth/csrf` | — | 204 i cookie `XSRF-TOKEN` | — |
| `POST /api/auth/registre` | `RegistreEntrada` | 201, sense iniciar sessió | 400, 403, 409 |
| `POST /api/auth/login` | `LoginEntrada` | 204 i cookie de sessió | 400, 401, 403 |
| `POST /api/auth/logout` | — | 204, també si la sessió ja havia caducat | 403 |
| `DELETE /api/usuaris/jo` | — | 204 i sessió invalidada | 401, 403 |
| `GET /api/receptes` | — | 200, llista de `ReceptaResum` amb les **meves** receptes | 401 |
| `POST /api/receptes` | `ReceptaEntrada` | 201, `ReceptaDetall` | 400, 401, 403 |
| `GET /api/receptes/cerca?text=&ingredient=` | Paràmetres opcionals | 200, llista de `ReceptaResum`: les públiques i les meves, mai les privades d'altres | 401 |
| `GET /api/receptes/{id}` | — | 200, `ReceptaDetall` | 401, 404 |
| `PUT /api/receptes/{id}` | `ReceptaEntrada` | 200, `ReceptaDetall` | 400, 401, 403, 404 |
| `DELETE /api/receptes/{id}` | — | 204 | 401, 403, 404 |
| `PUT /api/receptes/{id}/valoracio` | `{"puntuacio": 4}` | 200, `ValoracioResum` (nova mitjana) | 400, 401, 403, 404 |

- El token CSRF es demana en carregar l'aplicació i torna a demanar-se després d'iniciar o tancar la sessió.
- `GET /api/receptes/cerca` és una ruta literal. Spring la resol abans que `/{id}`.

### Entrades

| Objecte | Camps i validació |
|---|---|
| `RegistreEntrada` | `correu`: obligatori, amb format vàlid, de 255 caràcters com a màxim, i es desa en minúscules. `contrasenya`: d'entre 8 caràcters i 72 bytes. `consentiment`: ha de ser `true` |
| `LoginEntrada` | `correu` i `contrasenya`, tots dos obligatoris |
| `ReceptaEntrada` | `nom`: obligatori, 255 com a màxim. `passos`: obligatori, 10.000 com a màxim. `esPublica`: opcional en crear (per defecte `false`) i obligatori en editar. `ingredients`: llista, que pot ser buida. Cada element té `nom` (obligatori, 255 com a màxim) i `quantitat` (opcional, 120 com a màxim) |
| Valoració | `puntuacio`: un enter de l'1 al 5 |

Un text que només té espais compta com a buit. El límit de 10.000 caràcters de `passos` garanteix que el text hi càpiga dins del tipus `TEXT`.

### Sortides

```json
{
  "id": 12,
  "nom": "Coca de trempó",
  "passos": "1. Prepara la massa...",
  "esPublica": true,
  "esPropia": false,
  "ingredients": [{ "nom": "Farina", "quantitat": "300 g" }],
  "valoracio": { "mitjana": 3.5, "nombre": 2, "laMeva": 4 }
}
```

- **`ReceptaDetall`** és l'exemple anterior. Si la recepta és privada, `valoracio` és `null`.
- **`ValoracioResum`** és l'objecte `valoracio`. El calcula `ValoracioService`, també per al detall.
  - Sense valoracions, `mitjana` és `null` i `nombre` és 0.
  - Si l'usuari no ha valorat la recepta, `laMeva` és `null`.
- **`ReceptaResum`** conté `id`, `nom`, `esPublica` i `esPropia`.
- `esPropia` permet decidir quins botons es mostren sense revelar qui n'és l'autor.
- La mitjana s'envia sense arrodonir. La interfície la mostra amb un decimal.

### Errors

```json
{ "codi": "DADES_INVALIDES", "missatge": "Revisa els camps marcats.",
  "camps": { "nom": "El nom és obligatori." } }
```

| HTTP | Codi | Quan passa |
|---|---|---|
| 400 | `DADES_INVALIDES` | Format o camps incorrectes, o falta el consentiment. `camps` només surt en aquest cas |
| 401 | `SENSE_SESSIO` | No hi ha sessió o ha caducat |
| 401 | `CREDENCIALS_INCORRECTES` | El login falla. No diu si el correu existeix |
| 403 | `SENSE_PERMIS` | Editar o eliminar una recepta pública d'un altre, o valorar-ne una de pròpia |
| 403 | `CSRF_INVALID` | Falta el token o no és vàlid |
| 404 | `RECEPTA_NO_TROBADA` | La recepta no existeix o és privada d'un altre usuari |
| 409 | `CORREU_REGISTRAT` | El correu ja té un compte |
| 500 | `ERROR_INTERN` | Error inesperat. El detall només es desa al registre del servidor |

### Comportaments acordats a la revisió 2

| Situació | Resposta |
|---|---|
| Cercar o veure receptes sense sessió | No es pot: 401 |
| Després del registre | No s'inicia sessió. Es passa a la pantalla d'inici de sessió |
| Després d'esborrar el compte | La sessió s'invalida i es torna a l'inici de sessió. Si el compte tenia una altra sessió oberta, la petició següent rep 401 |
| Tancar la sessió quan ja havia caducat | 204 i es torna a l'inici de sessió, sense el missatge de sessió caducada |
| Valorar una recepta inexistent | 404 |
| Valorar una recepta pròpia, pública o privada | 403 |
| Cerca amb els dos camps | S'han de complir tots dos |
| Cerca buida | Retorna totes les receptes visibles, ordenades per nom |

La cerca de l'MVP no té paginació. Si les proves amb el volum de dades previst van lentes, s'haurà d'afegir com a canvi de decisió.

### Traçabilitat

| Cas d'ús | Ruta | Tasques ([`execucio.md`](execucio.md)) | Criteris ([`requisits.md`](requisits.md#criteris-dacceptació)) |
|---|---|---|---|
| CU01 Registrar-se | `POST /api/auth/registre` | T07, T09 | ACC-01 |
| CU02 Iniciar sessió | `POST /api/auth/login` | T06, T07, T09, T10 | ACC-02 |
| CU03 Crear | `POST /api/receptes` i `GET /api/receptes` | T10, T11 | F1-01, F1-02 |
| CU04 Editar i CU06 Visibilitat | `PUT /api/receptes/{id}` | T10, T11, T14 | F1-02, F1-03, F3-03 |
| CU05 Eliminar | `DELETE /api/receptes/{id}` | T10, T11 | F1-03, F1-04 |
| CU07 Cercar | `GET /api/receptes/cerca` | T12, T13, T19 | F2-01, F2-02, F2-03, ACC-04 |
| CU08 Veure el detall | `GET /api/receptes/{id}` | T10, T11, T14, T15 | F2-01, F3-03, ACC-04 |
| CU09 Valorar | `PUT /api/receptes/{id}/valoracio` | T14, T15 | F3-01, F3-02, F3-03 |
| CU10 Esborrar el compte | `DELETE /api/usuaris/jo` | T07, T09 | ACC-03 |
| CU11 Tancar la sessió | `POST /api/auth/logout` | T07, T09, T10 | ACC-02 |
| Totes les rutes protegides | — | T06 | ACC-04 |

## Punts oberts

| Pregunta | Qui la resol | Què bloqueja |
|---|---|---|
| La `t4g.small` està disponible al compte educatiu d'AWS Academy? | Kevin, a T05 | Només la demo a l'EC2 (T05, T21). Alternativa: demo local |
| Quina versió 4.0.x exacta de Spring Boot es fa servir? | Kevin, a T01 | Res: es fixa en crear el projecte |
