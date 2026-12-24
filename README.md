# Receptes1000

**Estat:** vigent · **Data:** 24-12-2026 · Projecte Intermodular, 2n de DAW, curs 2026–2027, grup G04 (Marc Segura, Diego Guillén i Kevin Fernando)

Receptes1000 és una **aplicació web per guardar, cercar, compartir i valorar receptes de cuina**. Està pensada primer per a **famílies i aficionats**, que guarden les receptes en paper i notes, les perden i triguen uns 4 minuts a trobar-ne una. Més endavant, quan hi hagi espais d'equip, també servirà per a cuiners i restaurants.

> **Estat actual: especificat, no implementat.** Aquest repositori conté el disseny i el pla per començar a programar (UT03). **Encara no hi ha codi.** Tot el que es descriu és **funcionament previst**. La implementació comença el 18-01-2027 amb la tasca T01.

| | Previst | Implementat |
|---|---|---|
| Registre, login i esborrar el compte | Sí | No |
| F1 · Gestionar receptes | Sí | No |
| F2 · Cercar i consultar | Sí | No |
| F3 · Valorar | Sí | No |
| Base de dades (script SQL) | Sí | Script provat a MariaDB 10.11 (24-12-2026), sense aplicació |
| Demo a l'EC2 d'AWS | Sí, condicionada | No |

## Què farà (MVP)

| ID | Funcionalitat | Què fa |
|---|---|---|
| **F1** | Gestionar receptes | L'usuari crea, edita, consulta i elimina les seves receptes: nom, ingredients (nom i, opcionalment, quantitat), passos i visibilitat pública o privada. **Per defecte, són privades** |
| **F2** | Cercar i consultar | L'usuari cerca per nom o per ingredient entre les seves receptes i les públiques dels altres, i n'obre el detall |
| **F3** | Valorar | L'usuari puntua d'1 a 5 estrelles les receptes públiques dels altres i en veu la mitjana |

El registre i el login són una condició tècnica, no una quarta funcionalitat.

**Recorregut d'ús previst:**
1. L'usuari es registra (amb consentiment RGPD) i inicia sessió.
2. A «Les meves receptes» crea una recepta, que és privada.
3. Si vol, la fa pública.
4. Cerca receptes per nom o per ingredient i n'obre el detall.
5. Valora les receptes públiques dels altres.
6. Tanca la sessió o esborra el compte, que ho esborra tot.

Vegeu el [diagrama de navegació](docs/pantalles.md#diagrama-de-navegació).

## Límits de l'MVP

- **Fora d'abast:** inventari, llista de la compra, escandall de costos, càlcul nutricional, integració amb ERP o TPV, pagaments, app mòbil nativa, xarxa social amb xat i comentaris.
- **Roadmap (més endavant):** espais d'equip per a restauració, preferides, col·leccions, imatges, PWA, exportar a PDF i ajust de racions.
- **Si falta temps:** primer es retalla F3, després la cerca per ingredient. **Mai** la privacitat ni la protecció de les contrasenyes.

## Documentació vigent

| Document | Què hi ha | Funció |
|---|---|---|
| [`AGENTS.md`](AGENTS.md) | Regles comunes per a agents (Codex, Claude) | Entrada per a l'agent |
| [`context/decisions.md`](context/decisions.md) | **Totes les decisions vigents**, amb data i motiu. Si hi ha contradiccions, val aquest | Entrada i base de validació |
| [`context/pendents.md`](context/pendents.md) | Preguntes obertes: qui les resol i què bloquegen | Entrada |
| [`docs/requisits.md`](docs/requisits.md) | A1 · Regles, diagrama i casos d'ús CU01–CU11, criteris d'acceptació | Sortida del disseny · entrada · **base de validació** |
| [`docs/dades.md`](docs/dades.md) | A2 · E/R, model relacional, regles i script SQL de MariaDB | Sortida del disseny · entrada |
| [`docs/pantalles.md`](docs/pantalles.md) | A3 · Esbossos, estats i errors, i navegació | Sortida del disseny · entrada · base de validació de la interfície |
| [`docs/arquitectura.md`](docs/arquitectura.md) | B1–B3 · Tecnologies, components, classes, contractes de l'API i traçabilitat | Sortida del disseny · entrada · base de validació dels contractes |
| [`docs/execucio.md`](docs/execucio.md) | B4–B6 · Tasques T01–T23, dependències, responsables, hores, recursos, accessos, riscos i cost | Sortida del disseny · entrada per organitzar la feina |
| [`workflows/implementar-tasca.md`](workflows/implementar-tasca.md) | B7 · Flux reutilitzable per implementar una tasca | Entrada per a l'agent |
| [`templates/encarrec.md`](templates/encarrec.md) | B7 · Plantilla d'encàrrec | Entrada per a l'agent |
| [`templates/sortida.md`](templates/sortida.md) | Format per lliurar el resultat d'una tasca | Base de validació |
| [`tasks/T12-api-cerca.md`](tasks/T12-api-cerca.md) | Exemple d'encàrrec omplert | Entrada per a l'agent |
| [`context/`](context/) | Context de la UT01–UT02: necessitats, usuaris, abast, característiques, disseny i fonts | Antecedents |

**Tecnologia:** JDK 21, Spring Boot 4.x, Maven, Spring Data JPA, Spring Security amb sessions i BCrypt, MariaDB 10.11, HTML + CSS + JavaScript amb `fetch`, i Docker Compose. Proves i demo en una EC2 amb el compte educatiu d'AWS Academy o, si no és possible, en local. Si el producte es posés en marxa de veritat, es faria servir un compte d'AWS propi i de pagament.

## Per on començar a construir

```mermaid
flowchart LR
  subgraph DOCS["Documents (fets)"]
    REQ["requisits.md"] --> DAD["dades.md"]
    REQ --> PAN["pantalles.md"]
    DAD --> R1{{"Revisió 1<br/>model ✔"}}
    R1 --> ARQ["arquitectura.md"]
    PAN --> ARQ
    ARQ --> R2{{"Revisió 2<br/>API ✔"}}
    R2 --> EXE["execucio.md"]
  end
  EXE --> T01["T01–T05<br/>Entorn"]
  T01 --> T06["T06–T09<br/>Accés i usuaris"]
  T06 --> F1["T10–T11<br/>F1 Gestionar"]
  F1 --> F2["T12–T13<br/>F2 Cercar"]
  F1 --> F3["T14–T15<br/>F3 Valorar"]
  F2 --> P["T16–T20<br/>Integració i proves"]
  F3 --> P
  P --> D["T21–T23<br/>Demo"]
```

1. **Primer, l'entorn (T01–T05):** el projecte Spring Boot, Docker Compose amb MariaDB, l'script SQL de [`dades.md`](docs/dades.md#script-de-creació--mariadb-1011), les dades de prova (usuaris A, B i C) i la prova a l'EC2.
2. **Després, l'accés (T06–T09):** sessions, BCrypt, CSRF i les pantalles de registre i login.
3. **Després, F1 (T10–T11).** Quan F1 està feta, **F2 (T12–T13) i F3 (T14–T15) poden avançar en paral·lel.**
4. **Revisions conjuntes:**
   - les revisions del model (1) i de l'API (2) ja estan fetes;
   - després de T05 es decideix entre l'EC2 i la demo local;
   - a T16 es revisa el recorregut complet.
5. Per a cada tasca, se segueix [`workflows/implementar-tasca.md`](workflows/implementar-tasca.md) amb un encàrrec fet a partir de [`templates/encarrec.md`](templates/encarrec.md).

## Pendents

| Pregunta | Qui la resol | Què bloqueja |
|---|---|---|
| La `t4g.small` (ARM) està disponible al compte educatiu d'AWS Academy? Es comprova a T05 | Kevin | Només la demo a l'EC2. Alternativa: demo local |
| Qui farà la prova d'usabilitat (amb consentiment i respostes anònimes)? | Tot l'equip, abans de la setmana 9 | Només T19 (F2-03) |
| El llindar de 15 s per trobar una recepta és adequat? | Es confirma amb la prova d'usabilitat | Res: és provisional |
| Quines són les hores reals de les fases 1 i 2? | Cada membre | Res. Pot canviar el cost de personal |

El detall és a [`context/pendents.md`](context/pendents.md). **No hi ha cap pregunta oberta que bloquegi la construcció de F1, F2 o F3.**

## Equip

Marc Segura, Diego Guillén i Kevin Fernando. Tots tres som responsables de tota la documentació. El repartiment de la feina de la UT03 i les revisions creuades consten al dossier PDF.
