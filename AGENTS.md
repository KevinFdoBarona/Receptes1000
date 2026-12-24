# AGENTS.md · Regles comunes per a agents (Codex, Claude o qualsevol altre)

**Estat:** vigent · **Data:** 24-12-2026

Aquest fitxer el llegeix automàticament Codex. Si fas servir una altra eina, dona-li aquest fitxer primer. Per saber com està organitzat el repositori, vegeu [`README.md`](README.md).

## Estat del projecte

**No hi ha codi.** L'aplicació està especificada, però encara no s'ha implementat. Tot el que descriuen els documents és **funcionament previst**. La implementació comença amb T01, el 18-01-2027.

## Ordre de lectura

1. [`README.md`](README.md): què és, com està organitzat i per on es comença.
2. [`context/decisions.md`](context/decisions.md): decisions vigents. **Si dos documents es contradiuen, val aquest.**
3. L'encàrrec que t'han donat (`tasks/Txx-*.md`) i **només** les fonts que enllaça.
4. [`workflows/implementar-tasca.md`](workflows/implementar-tasca.md): els passos que has de seguir.

## Regles que no pots canviar

- **No inventis cap decisió.** Si falta una regla o dos documents es contradiuen, **atura't i pregunta** abans de programar. Digues què falta, quines opcions hi ha, quina recomanes i què bloqueja.
- **L'usuari actual surt sempre de la sessió**, mai d'un paràmetre de la petició.
- **Privacitat:**
  - una recepta privada d'un altre usuari, o una d'inexistent, dona **404**, amb el mateix cos;
  - editar o eliminar una recepta pública d'un altre dona **403**;
  - valorar una recepta pròpia, també **403**.
- **Les contrasenyes es guarden només amb BCrypt.** Mai en text pla ni als registres.
- **No canviïs** el model de dades ([`docs/dades.md`](docs/dades.md)) ni els contractes de l'API ([`docs/arquitectura.md`](docs/arquitectura.md#b3--contractes-de-lapi)) sense una decisió registrada.
- **No afegeixis** funcionalitats fora de l'MVP, dependències noves ni serveis externs sense preguntar.
- **No pugis** claus, contrasenyes, `.env` ni dades personals reals.
- **Tecnologia fixada:** JDK 21, Spring Boot 4.x, Maven, Spring Data JPA, Spring Security amb sessions (sense JWT), MariaDB 10.11, HTML + CSS + JavaScript amb `fetch` (sense frameworks) i Docker Compose.

## Entorn de l'equip

- Kevin i Diego treballen amb **Windows (x86) i Codex**. Marc treballa amb **Mac M1 (ARM, 8 GB) i Claude**.
- Fes servir ordres i rutes que funcionin als dos sistemes: el Maven Wrapper (`mvnw` / `mvnw.cmd`) i rutes relatives.
- Els salts de línia són LF (`.gitattributes`).
- Les imatges Docker s'han de poder executar a `linux/arm64`, perquè la demo és en una EC2 `t4g.small`.

## Proves

Encara no n'hi ha. Quan existeixi el projecte (T01), aquí s'hi posaran les ordres per executar les proves (per exemple, `./mvnw test`). Cap tasca no es dona per feta sense que passin les proves i els criteris d'acceptació del seu encàrrec.

## Com informar

En acabar, omple [`templates/sortida.md`](templates/sortida.md): els fitxers canviats, les proves fetes amb el resultat real, el que no has pogut comprovar, les decisions noves i els documents que cal actualitzar.

## Idioma

La documentació, els textos de la interfície i els missatges d'error van en **català**. El codi (classes, mètodes, variables) segueix els noms de [`docs/arquitectura.md`](docs/arquitectura.md).
