# Pantalles i navegació (A3)

**Estat:** vigent · **Data:** 24-12-2026

**Funció del document:** sortida del disseny, entrada per a les tasques d'interfície (T08, T09, T11, T13, T15) i base de validació de la interfície.

- Els esbossos són de baixa fidelitat.
- **Mòbil:** els camps, les targetes i les accions es posen en una sola columna, sense desplaçament horitzontal. La interfície s'ha de veure bé a 360 px d'amplada.
- **Idioma:** tots els textos i errors van en **català**.
- **Text dels usuaris:** s'insereix sempre amb `textContent`, mai amb `innerHTML`.
- Cada pantalla crida les rutes de [`arquitectura.md`](arquitectura.md#b3--contractes-de-lapi).

## Esbossos

```text
REGISTRE · CU01 · POST /api/auth/registre
Correu        [________________]
Contrasenya   [________________]   (mínim 8 caràcters)
[ ] Dono el consentiment per al tractament de les meves dades
    Política de privacitat · Condicions d'ús      ← enllaços
[Crea el compte]   [Ja tinc compte: inicia la sessió]

INICI DE SESSIÓ · CU02 · POST /api/auth/login
(missatge opcional: «La sessió ha caducat. Torna a iniciar-la.»)
Correu        [________________]
Contrasenya   [________________]
[Inicia la sessió]   [Registra't]

LES MEVES RECEPTES · CU03–CU06 · GET /api/receptes
[Nova recepta]  [Cerca]  [Compte]  [Tanca la sessió]
Nom de la recepta · Privada / Pública   [Obre]
Nom de la recepta · Privada / Pública   [Obre]

NOVA RECEPTA / EDITA LA RECEPTA · CU03, CU04, CU06
Nom          [__________________]
Ingredients  Nom [__________]  Quantitat [______]  [Treu]
             [Afegeix un ingredient]
Passos       [______________________________]
Visibilitat  (•) Privada  ( ) Pública
[Desa]  [Cancel·la]

DETALL · CU05, CU06, CU08, CU09 · GET /api/receptes/{id}
Nom de la recepta · Visibilitat
Ingredients i quantitats
Passos de preparació
Valoració: ★ 3,5 (2 valoracions)          ← només si és pública
[1–5 estrelles] [Valora]                  ← només si és pública i d'un altre
[Edita] [Elimina]                         ← només si és meva

CERCA · CU07 · GET /api/receptes/cerca?text=&ingredient=
Nom [______________]  Ingredient [______________]  [Cerca]
Nom de la recepta · Pública / Privada (meva)   [Obre el detall]

COMPTE · CU10 · DELETE /api/usuaris/jo
[Esborra el compte]
«S'esborraran el teu compte, les teves receptes i les teves valoracions.
 No es pot desfer.»
[Cancel·la]  [Confirma l'esborrat]

POLÍTICA DE PRIVACITAT · pàgina estàtica, accessible sense sessió
Responsable del tractament · Dades que es recullen (correu)
Finalitat · Base legal (consentiment) · Conservació
Drets (accés, rectificació, supressió → «Esborra el compte»)
[Torna]

CONDICIONS D'ÚS · pàgina estàtica, accessible sense sessió
Objecte del servei · Responsabilitat sobre les receptes publicades
Receptes públiques i privades · Baixa del servei
[Torna]
```

Els textos legals definitius s'escriuen a T09. Cal fer-los a partir de l'RGPD, la LOPDGDD i la LSSI (vegeu [`context/caracteristiques.md`](../context/caracteristiques.md#protecció-de-dades)).

## Estats i errors de cada pantalla

| Pantalla | Situació | Què es mostra |
|---|---|---|
| Registre | 400, error de validació | Es marca el camp erroni i es conserven els valors escrits |
| Registre | 400, sense consentiment | «Cal acceptar la política de privacitat per crear el compte» |
| Registre | 409, correu ja registrat | «Aquest correu ja està registrat» |
| Registre | 201 | Es va a l'inici de sessió amb «Compte creat. Ja pots iniciar la sessió» |
| Inici de sessió | 401, credencials incorrectes | «Correu o contrasenya incorrectes» |
| Qualsevol pantalla protegida | 401, sessió caducada o inexistent | Es va a l'inici de sessió amb «La sessió ha caducat. Torna a iniciar-la» |
| Les meves receptes | Llista buida | «Encara no tens receptes» i el botó «Nova recepta» |
| Crear o editar | 400 | Es marca el camp invàlid i es conserven els valors |
| Crear o editar | 403 | «No tens permís per modificar aquesta recepta» |
| Crear o editar, detall | 404 | «Recepta no trobada», igual si no existeix com si és privada d'un altre |
| Detall | Pública sense valoracions | «Encara no hi ha valoracions» |
| Detall | Privada | No es mostra la secció de valoracions |
| Detall | Recepta pròpia | No es mostra el botó de valorar |
| Detall | Eliminar | Es demana confirmació abans d'eliminar-la |
| Cerca | Sense resultats | «No s'han trobat receptes» |
| Cerca | El resultat ja no és visible quan s'obre | El detall mostra el 404 |
| Compte | 204 després d'esborrar | Es va a l'inici de sessió amb «S'ha esborrat el compte» |
| Tancar la sessió | 204, també si ja havia caducat | Es va a l'inici de sessió sense cap missatge |
| Qualsevol | 403 `CSRF_INVALID` | Es torna a demanar el token i es mostra «Torna-ho a provar» |
| Qualsevol | 500 | «Hi ha hagut un error. Torna-ho a provar més tard» |

## Diagrama de navegació

```mermaid
flowchart LR
  R["Registre"] -->|"201"| L["Inici de sessió"]
  L --> R
  R -.-> PL["Política de privacitat<br/>Condicions d'ús"]
  L -->|"Sessió vàlida"| M["Les meves receptes"]
  M --> N["Nova recepta"]
  M --> S["Cerca"]
  M --> T["Detall"]
  N -->|"Desa"| T
  S -->|"Obre un resultat"| T
  T -->|"Si és meva"| E["Edició i visibilitat"]
  E -->|"Desa"| T
  T -->|"Si és pública i d'un altre"| V["Valora"]
  V --> T
  T -->|"Eliminació confirmada"| M
  M --> C["Compte"]
  C -->|"Esborrat confirmat · 204"| L
  M -->|"Tanca la sessió"| L
  X["Qualsevol pantalla protegida"] -->|"401"| L
```

## Dubtes oberts

Cap que bloquegi la interfície. Els textos legals definitius es redacten a T09.
