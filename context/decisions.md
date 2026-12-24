# Decisions

**Estat:** vigent · **Data:** 24-12-2026

**Aquest és el registre de totes les decisions de l'equip. Si un document diu una altra cosa, val aquest fitxer.**
- Les decisions substituïdes es conserven ratllades, amb l'enllaç a la que les substitueix.
- Una decisió nova s'hi afegeix abans de continuar la feina (vegeu [`workflows/implementar-tasca.md`](../workflows/implementar-tasca.md)).

## UT01 i UT02

| Quan | Decisió | Per què |
|---|---|---|
| Sessió 1 | Fem l'aplicació per a l'àmbit domèstic i el professional. | Cobreix les necessitats N1 a N5. |
| Sessió 2 | MVP de tres funcionalitats: gestionar, cercar i valorar receptes. | És viable en tres mesos. |
| Sessió 2 | «Marcar com a preferida» (que era a UT0) passa al roadmap. | Així reduïm l'MVP. |
| Sessió 2 | ~~Fem servir Spring Boot, MySQL i web (HTML, CSS i JavaScript).~~ Substituïda: MySQL → MariaDB (01-12-2026) i Spring Boot 3.x → 4.x (21-12-2026). | Va amb el que fem al mòdul. |
| Sessió 2 | Tractem les dades personals segons l'RGPD. | Guardem correu i contrasenya. |
| Sessió 2 | Ens fixem en el model d'una startup de producte SaaS petita. | Fa un producte propi i el manté, no treballa per encàrrec. |
| UT1 revisada | El públic inicial de l'MVP són famílies i aficionats. | Cobreix N1 i N2 (importància alta). L'MVP no té espais d'equip per resoldre N3. |
| UT1 revisada | Les receptes públiques amb valoracions (O2) van abans que els espais d'equip (O3). | O2 reutilitza la visibilitat pública o privada. O3 necessita equips, rols i invitacions, massa per a tres mesos. |
| UT1 revisada | Les ajudes (ENISA i quota reduïda d'autònoms) només s'apliquen si hi ha una empresa o un autònom. | Ara som alumnes i no hi ha forma jurídica. |
| UT2 sessió 1 | Si falta temps, es retalla primer valorar i després la cerca per ingredient. Mai la privacitat ni les contrasenyes. | Valorar és la capacitat més separable de les tres. |
| UT2 sessió 1 | Només es poden valorar receptes públiques, i ho fa complir l'aplicació. | Evita valorar receptes que ningú més pot veure. |
| UT2 sessió 1 | Es fan receptes d'exemple pròpies per provar la cerca. | Sense volum no es pot provar la cerca pública, i no es poden copiar d'altres webs. |
| UT2 sessió 1 | Guió de sis fases amb resultat revisable (vegeu `disseny.md`). | Substitueix el guió de la UT1. |
| UT2 | Cada recepta és pública o privada, i **per defecte és privada**. Només el propietari l'edita o l'elimina. | Privacitat per defecte (N5, Ob4). |
| UT2 | Una sola valoració per usuari i recepta. Si es torna a valorar, se sobreescriu. | Ob3: mitjana fiable. |
| UT2 | Filtre de privacitat a la cerca: `es_publica = TRUE OR autor_id = :usuariActual`. | Treballat amb IA i provat amb SQL el 06-11-2026. |
| UT2 | Les contrasenyes es guarden amb hash BCrypt. El correu és únic. | Seguretat i RGPD. |

## Equip, 01-12-2026

| Decisió | Per què |
|---|---|
| No es pot valorar una recepta pròpia: **403**, i el botó no apareix. | Evita que algú s'inflí la mitjana. |
| Ingredients en text lliure: nom (obligatori) i quantitat (opcional). Cada ingredient pertany a una recepta i s'esborra amb ella. | És més senzill que un catàleg i suficient per a l'MVP. |
| Si una recepta pública passa a privada, les valoracions es conserven però no es mostren. Si torna a ser pública, reapareixen. | No es perden dades i no es revela res d'una recepta privada. |
| Obrir la recepta privada d'un altre usuari dona **404**, igual que una d'inexistent. Substitueix el «403 o redirigeix» del dossier UT02. | No revela que la recepta existeix. |
| Editar o eliminar una recepta **pública** d'un altre usuari dona **403**. | La recepta es veu, però no és seva. |
| Si un usuari esborra el compte, s'esborra tot: les receptes (amb els ingredients) i les valoracions (`ON DELETE CASCADE`). | Dret de supressió de l'RGPD. |
| Dedicació: **60 h per persona** (180 h en total), confirmada. | Hores disponibles de l'equip. |
| Tarifa per al cost del personal: **13,7 €/h** (Indeed Espanya, desenvolupador junior, 09-09-2026). Substitueix els 20 €/h de la UT02. | És una font actualitzada i verificable. |
| Base de dades: **MariaDB** (substitueix MySQL 8). | La prova de viabilitat ja es va fer amb MariaDB 10.11, que té imatge ARM. |
| Login amb **sessions de Spring Security** (cookie), no JWT. | És més senzill i segur per a una web del mateix origen. |
| Front-end: HTML, CSS i JavaScript estàtics que criden una API REST JSON amb `fetch`. | Sense frameworks complexos. |
| Interfície en català, adaptable a mòbil. | Públic i abast de l'MVP. |
| Demo final en una **EC2 d'AWS** amb Docker Compose. Alternativa: Docker Compose en local. Substitueix el PaaS (Render o Railway) de la UT02. | És el que s'ha vist a classe. |
| Model de dades de quatre taules (usuari, recepta, ingredient, valoracio) i rutes de l'API, amb una estructura fixa. | Un sol model per a les tres funcionalitats. |
| Repartiment per tipus de document: Part A (requisits, dades, pantalles), Part B (arquitectura, API, execució) i coordinació (dossier, README), amb revisions creuades. | Les tres funcionalitats comparteixen dades, API i pantalles. Si cadascú en documentés una, sortirien tres models incompatibles. |
| Lliurament de la UT03: 15-01-2027. | Calendari de l'enunciat. |

## Revisions conjuntes 1 i 2 (reunió núm. 3), 21-12-2026

| Decisió | Per què |
|---|---|
| **Revisió 1, model de dades aprovat:** els tipus i les longituds de [`docs/dades.md`](../docs/dades.md), `NOT NULL` a `autor_id`, `ingredient.recepta_id` i `puntuacio`, i `data_alta` i `data_creacio` com a `DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP`. | Les claus i la puntuació són obligatòries al model funcional. La BD omple les dates. Provat a MariaDB 10.11. |
| **Revisió 2, contractes de l'API aprovats** ([`docs/arquitectura.md`](../docs/arquitectura.md#b3--contractes-de-lapi)). Es mantenen les rutes de l'01-12: `GET /api/receptes` (les meves) i `GET /api/receptes/cerca?text=&ingredient=`. S'afegeix `GET /api/auth/csrf`. | El JSON, els errors i els codis encaixen amb les pantalles i les dades. |
| Cal tenir sessió per cercar i veure el detall. Sense sessió, o amb la sessió caducada, la resposta és **401** i es torna a l'inici de sessió. | L'MVP no té visitants. Simplifica la seguretat. |
| Després del registre (201) no s'inicia sessió: es passa a l'inici de sessió. | Flux més simple i explícit. |
| Logout: 204, també si la sessió ja havia caducat. Esborrar el compte: 204, la sessió s'invalida i es torna a l'inici de sessió. Les altres sessions del compte reben 401 a la petició següent. | Comportament previsible i segur. |
| Valorar una recepta inexistent dona 404. Valorar-ne una de pròpia, pública o privada, 403. | Coherent amb la resta de regles. |
| Cerca: si s'omplen els dos camps, s'han de complir tots dos. Una cerca buida retorna totes les receptes visibles, ordenades per nom. | Comportament definit per a tots els casos. |
| La contrasenya ha de tenir entre 8 caràcters i 72 bytes. | 72 bytes és el límit de BCrypt. |
| CSRF amb la capçalera `X-XSRF-TOKEN` a POST, PUT i DELETE. Si falla, 403. | La sessió va amb cookie. |
| Les receptes públiques es mostren sense autor. | El model només té el correu, i no es mostra mai. |
| **Spring Boot 4.x** (amb JDK 21). Substitueix la 3.x. | El suport gratuït de la 3.5 (l'última 3.x) va acabar el 30-06-2026. |
| EC2: **`t4g.small` (ARM) amb una imatge `linux/arm64`**, construïda amb `docker buildx` o a l'EC2. | És barata i ARM, però Kevin i Diego treballen amb Windows x86. |
| Per a les proves i la demo, l'EC2 es crea amb el **compte educatiu d'AWS Academy**. Si el producte es posés en marxa de veritat, es faria servir un **compte d'AWS propi i de pagament**, assumint el cost necessari. Alternativa: demo local. | Cost zero per a l'equip mentre és un projecte de curs. |
| La Fase 3 comença el **18-01-2027** (setmana 5). La setmana 12 comença el 8-03-2027. | La setmana després del lliurament de la UT03. |
| Les hores de les fases 1 i 2 es queden com a estimació (48 h) fins que hi hagi les reals. | No hi ha registre d'hores. |
| Repartiment de tasques i hores de B4 aprovat (60 h per persona). | Les hores quadren per persona i per fase. |
| Entorn mixt: Kevin i Diego amb Windows x86 i Codex, Marc amb Mac M1 (ARM, 8 GB) i Claude. Corregeix el «Macs M1» del context antic. | És l'equip real. |
| Estructura del repositori: s'afegeix `AGENTS.md` a l'arrel, i el flux i la plantilla passen de `docs/flux-i-plantilla.md` a `workflows/`, `templates/` i `tasks/`. | Segueix les infografies de classe (PRES008). Codex llegeix `AGENTS.md` automàticament. |
| Cada document porta només «Estat» i «Data». El repartiment i les revisions creuades consten al dossier. | Tot l'equip és responsable de tota la documentació. |
| Numeració dels objectius: **Ob1–Ob4**, la del dossier UT02. Substitueix l'Ob1–Ob5 antic de `disseny.md`. | Coherència entre el dossier i el repositori. |
