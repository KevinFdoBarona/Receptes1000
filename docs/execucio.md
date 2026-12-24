# Pla d'execució, recursos, riscos i cost (B4–B6)

**Estat:** vigent · **Data:** 24-12-2026

**Funció del document:** sortida del disseny i entrada per organitzar la feina i preparar els encàrrecs a un agent. Les condicions de «feta» de cada tasca són la base de validació.

El repartiment d'hores i de tasques es va aprovar el 24-12-2026. Són estimacions, no hores registrades.

## B4 · Pla de tasques

### Hores per fase

| Fase | Setmanes | Dates | Kevin | Diego | Marc | Total |
|---|---|---|---|---|---|---|
| Fase 1 · Anàlisi | 1–2 | Feta (UT01–UT02) | 6 | 6 | 6 | 18 |
| Fase 2 · Disseny | 3–4 | Feta (UT02–UT03) | 10 | 10 | 10 | 30 |
| Fase 3 · Preparació de l'entorn | 5 | 18-01-2027 | 9 | 6 | 3 | 18 |
| Fase 4 · Desenvolupament | 6–10 | 25-01 → 26-02-2027 | 23 | 27 | 28 | 78 |
| Fase 5 · Proves | 11 | 1-03-2027 | 4 | 9 | 8 | 21 |
| Fase 6 · Desplegament i lliurament | 12 | 8-03-2027 | 8 | 2 | 5 | 15 |
| **Total** | **12** | | **60** | **60** | **60** | **180** |

- Les hores de les fases 1 i 2 són una **estimació**. Quan l'equip tingui les hores reals, s'han de substituir.
- La Fase 3 comença el **dilluns 18-01-2027**, la setmana després del lliurament de la UT03.
- La setmana N comença el dilluns 18-01-2027 + (N − 5) setmanes.

### Tasques

| ID | Tasca | Depèn de | Responsable | Hores | Setm. | Es considera feta quan |
|---|---|---|---|---|---|---|
| **T01** | Projecte Spring Boot 4.x (JDK 21, Maven), paquets i guia d'arrencada al README | — | Kevin | 4 | 5 | Una altra persona, amb un altre sistema operatiu (Windows o Mac), l'arrenca només amb el README |
| **T02** | Docker Compose, `.env.example` i volum de MariaDB | T01 | Kevin | 3 | 5 | Les dades continuen després de reiniciar els contenidors, a Windows i a Mac |
| **T03** | Script SQL de [`dades.md`](dades.md), entitats i repositoris | T02 | Diego | 6 | 5 | L'app arrenca amb `validate` i desa i llegeix una recepta |
| **T04** | Dades de prova: usuaris A, B i C i receptes pròpies | T03 | Marc | 3 | 5 | L'script es pot tornar a executar sobre una BD buida |
| **T05** | Prova petita a l'EC2 d'AWS Academy (condicionada) | T02 | Kevin | 2 | 5 | La imatge `linux/arm64` respon des de fora en una `t4g.small`, o s'activa la demo local |
| **T06** | Sessions, BCrypt, CSRF i format d'errors | T03 | Kevin | 8 | 6 | Una ruta protegida de prova dona 401 sense sessió i 403 sense CSRF (ACC-04 es prova a T17, quan existeixen la cerca i el detall) |
| **T07** | API de registre, login, logout i esborrar el compte | T06 | Kevin | 6 | 6 | Passen ACC-01 i ACC-03. El login correcte dona 204, l'incorrecte 401, i el logout tanca la sessió |
| **T08** | Base del front-end: estils, navegació i crides `fetch` amb CSRF | T01 | Marc | 7 | 6 | Funciona a 360 px sense desplaçament horitzontal |
| **T09** | Pantalles de registre, login i compte, i textos legals | T07, T08 | Marc | 8 | 7 | Es completen CU01, CU02, CU10 i CU11 al navegador |
| **T10** | API per crear, veure, editar i eliminar receptes, i «les meves» | T06 | Diego | 10 | 7 | Passen F1-01 a F1-04 i ACC-02 complet, i el detall privat d'un altre dona 404 |
| **T11** | Pantalles «Les meves receptes», formulari i detall | T08, T10 | Marc | 9 | 8 | Es completen CU03–CU06 i CU08 al navegador, encara sense la mitjana (T15) |
| **T12** | API de cerca amb filtre de privacitat | T04, T10 | Diego | 6 | 8 | Passen F2-01 i F2-02 a l'API |
| **T13** | Pantalla de cerca | T08, T12 | Diego | 5 | 9 | Es completa CU07, inclòs l'estat sense resultats |
| **T14** | API de valoració i mitjana | T10 | Kevin | 5 | 8 | Passen F3-01, F3-02 i F3-03 a l'API |
| **T15** | Estrelles i mitjana al detall | T11, T14 | Diego | 4 | 9 | Es completa CU09. El botó no surt a les receptes pròpies |
| **T16** | Integració i correccions | T09, T13, T15 | Tots (K4, D2, M4) | 10 | 10 | El recorregut complet funciona a la branca principal |
| **T17** | Proves d'acceptació dels criteris de [`requisits.md`](requisits.md#criteris-dacceptació), excepte F2-03 | T16 | Diego | 7 | 11 | Cada criteri té un resultat i una evidència |
| **T18** | Proves de privacitat, permisos i contrasenyes | T16 | Marc | 5 | 11 | Cap dada privada d'A no arriba a B |
| **T19** | Prova d'usabilitat de la cerca, F2-03 (condicionada) | T16 | Marc | 3 | 11 | Hi ha temps mesurats amb consentiment, o consta «no validat» si no hi ha participants |
| **T20** | Correcció d'errors | T17, T18 | Kevin 4, Diego 2 | 6 | 11 | No queda cap error que bloquegi un criteri |
| **T21** | Desplegament de la demo (imatge `linux/arm64` amb `docker buildx`, o construïda a l'EC2) | T05, T20 | Kevin | 6 | 12 | El recorregut complet funciona a l'entorn triat |
| **T22** | Dossier i README finals | T20 | Marc 5, Diego 2 | 7 | 12 | El PDF, el README i el codi diuen el mateix |
| **T23** | Assaig de la demo i de l'alternativa local | T21 | Kevin | 2 | 12 | La demo local també s'ha executat sencera |

Les tasques T01–T23 sumen **132 h**, que són les hores de les fases 3–6 (18 + 78 + 21 + 15).

### Fites

| Fita | Tasques | Data prevista | Què es pot ensenyar |
|---|---|---|---|
| **M1** Entorn a punt | T01–T05 | 22-01-2027 | L'app arrenca i desa una recepta |
| **M2** Accés | T06–T09 | 5-02-2027 | Registre, login, logout i esborrat del compte |
| **M3** F1 Gestionar | T10–T11 | 12-02-2027 | Un usuari gestiona les seves receptes |
| **M4** F2 Cercar | T12–T13 | 19-02-2027 | Una cerca que respecta la privacitat |
| **M5** F3 Valorar | T14–T15 | 19-02-2027 | La valoració i la mitjana |
| **M6** Versió provada | T16–T20 | 5-03-2027 | L'informe de proves |
| **M7** Lliurament | T21–T23 | 12-03-2027 | La demo i el dossier final |

### Diagrama de dependències

```mermaid
flowchart TB
  T01 --> T02 --> T03 --> T06
  T03 --> T04
  T02 --> T05
  T01 --> T08
  T06 --> T07 --> T09
  T08 --> T09
  T06 --> T10 --> T11
  T08 --> T11
  T10 --> T12 --> T13
  T04 --> T12
  T08 --> T13
  T10 --> T14 --> T15
  T11 --> T15
  T09 --> T16
  T13 --> T16
  T15 --> T16
  T16 --> T17 --> T20
  T16 --> T18 --> T20
  T16 --> T19
  T20 --> T21 --> T23
  T05 --> T21
  T20 --> T22
```

### Què pot avançar en paral·lel

- **T08** pot començar després de T01, mentre es preparen la BD i la seguretat.
- **T07 i T10** poden avançar alhora després de T06.
- **T12 (F2) i T14 (F3)** poden avançar alhora després de T10.
- **T17, T18 i T19** es poden repartir després de T16.
- Una pantalla es pot maquetar amb les respostes d'exemple de B3 abans que l'API estigui acabada, però no es dona per feta fins que funciona amb l'API real.

### Revisions conjuntes

| Moment | Què es revisa | Per què |
|---|---|---|
| Revisió 1 (feta el 24-12-2026) | Model de dades i SQL | Un canvi posterior afecta tothom |
| Revisió 2 (feta el 24-12-2026) | Contractes de B3 amb les pantalles i les dades | L'API i les pantalles han d'encaixar |
| Després de T05 | EC2 o demo local | Per no descobrir el problema a la setmana 12 |
| T16 | Recorregut complet | Uneix les tres funcionalitats |

### Si falta temps

1. Es retalla **F3**: T14 i T15 (9 h). Llavors T16 depèn de T11 en lloc de T15, i a T17 els criteris F3-01 a F3-03 consten com a retirats.
2. Després es retalla la **cerca per ingredient**, dins de T12 i T13. La cerca per nom es manté, i F2-01 i F2-02 es proven només pel nom.
3. **Mai** no es retallen la privacitat, la protecció de les contrasenyes ni les seves proves (T06, T18).

## B5 · Recursos, logística, accessos i riscos

### Recursos i accessos

| Recurs | Per a què | Qui dona l'accés | Quan cal | Com sabem que el tenim | Estat |
|---|---|---|---|---|---|
| Equip, 60 h per persona | Totes les tasques | L'equip | Tot el projecte | Hores confirmades l'01-12-2026 | Confirmat |
| Ordinadors propis: Windows x86 (Kevin, Diego) i Mac M1 ARM de 8 GB (Marc) | Desenvolupar i provar | Cada membre | Abans de T01 | T01 i T02 arrenquen als dos sistemes | Per comprovar a T01 |
| Repositori de GitHub (públic) | Codi i documents | Kevin, com a propietari | Abans de T01 | Cada membre puja una branca de prova | Confirmat: Marc i Diego hi tenen permís d'escriptura (comprovat el 24-12-2026) |
| JDK 21, Maven i IDE | Servidor | Descàrrega gratuïta, no cal permís | Abans de T01 | `java -version` i el projecte compila | Per comprovar |
| Docker Desktop i MariaDB 10.11 | BD i desplegament | Descàrrega gratuïta, no cal permís | Abans de T02 | Els contenidors arrenquen | Funciona al Mac de Marc (24-12-2026). Windows, per comprovar |
| BD local de desenvolupament | Desenvolupar i provar | **No cal cap permís**: és un contenidor al mateix ordinador, amb dades inventades i sense dades personals reals | T02 | El contenidor arrenca | — |
| Compte educatiu d'AWS Academy i EC2 | Proves i demo final | La docent (compte de classe) | Abans de T05 | L'app mínima respon des de fora | Compte disponible. Falta comprovar la `t4g.small` a T05 |
| Receptes d'exemple pròpies | Provar la cerca | Les prepara Marc | T04 | L'script les carrega | Pendent (T04) |
| Participants per a la prova d'usabilitat | Mesurar la cerca | L'equip els busca | Abans de T19 | Consentiment signat i data acordada | **Pendent** |
| Eina d'IA: Codex (Kevin, Diego) i Claude (Marc) | Encàrrecs de codi | Cada membre | Des de T01 | Llegeix `AGENTS.md` i respon bé a una prova de context | Per comprovar |

### Entorns

- **Desenvolupament:** l'aplicació s'executa des de l'IDE i MariaDB en Docker, per estalviar memòria als equips de 8 GB.
- **Proves:** el mateix esquema en una BD separada, amb les dades de T04. Mai amb dades de persones reals.
- **Demo:** l'aplicació i MariaDB en Docker Compose, a l'EC2 o en local.

### Condicions i alternatives

- **EC2.** Es fa servir una `t4g.small` d'**AWS Academy**: 2 GB de RAM i arquitectura ARM.
  - Com que Kevin i Diego treballen amb Windows x86, la imatge s'ha de construir per a `linux/arm64` (`docker buildx build --platform linux/arm64`) o directament a l'EC2.
  - Si al final de la setmana 5 no hi ha compte, la instància no hi està permesa o la prova T05 falla, la demo es fa en local. Aquesta decisió no bloqueja cap altra tasca.
- **Accés a l'EC2.** Només s'obren els ports necessaris i l'SSH queda limitat a la IP de qui desplega. La clau no es puja mai al repositori.
- **Usabilitat.** Si no hi ha participants, el llindar de 15 s continua sent provisional i es declara no validat.

### Riscos

| ID | Risc | Prob. | Impacte | Prevenció | Si passa | Responsable | Mitjans |
|---|---|---|---|---|---|---|---|
| R1 | Una recepta privada arriba a un altre usuari | Mitjana | Molt alt | Filtre dins de la consulta i proves amb els usuaris A i B a cada canvi | S'atura la integració fins que es corregeix | Diego | T10, T12, T18 |
| R2 | Spring Security (i el pas a Spring Boot 4.x) costa més del previst | Alta | Alt | Començar-hi la primera setmana de desenvolupament i fer servir la documentació oficial de la versió 4.x | Ajuda d'un segon membre i retallada de F3 | Kevin | T06, documentació oficial |
| R3 | La `t4g.small` no està disponible a AWS Academy o la instància va justa | Alta | Mitjà | Prova petita la setmana 5 | Demo local | Kevin | T05, T23 |
| R4 | Despesa inesperada a AWS | Baixa | Mitjà | Fer servir el compte de classe. Aturar la instància després de cada ús | S'eliminen la instància, el disc i la IP | Kevin | Consola d'AWS |
| R5 | L'API i les pantalles no encaixen | Mitjana | Alt | Contractes de B3 revisats abans de programar | Es corregeix primer el contracte i després el codi | Kevin | Revisió conjunta, T16 |
| R6 | Un agent d'IA (Codex o Claude) inventa regles o amplia l'abast | Alta | Alt | `AGENTS.md`, plantilla d'encàrrec i revisió per part d'una altra persona | Es descarta el canvi i s'aclareix l'encàrrec | Qui fa l'encàrrec | [`AGENTS.md`](../AGENTS.md), [`templates/encarrec.md`](../templates/encarrec.md) |
| R7 | Es puja una clau o contrasenya a GitHub | Mitjana | Alt | `.env` a `.gitignore` i revisió de cada canvi | Es revoca la clau de seguida; esborrar-la del fitxer no n'hi ha prou | Kevin | `.env.example` |
| R8 | Falta temps per exàmens o absències | Mitjana | Alt | Revisió setmanal de les hores i les tasques | S'aplica l'ordre de retallada | Marc | Actes setmanals |
| R9 | No hi ha participants per a la prova d'usabilitat | Mitjana | Baix | Buscar-los abans de la setmana 9 | El llindar es declara no validat | Marc | T19 |
| R10 | Les contrasenyes es guarden malament: en text pla, amb un hash dèbil o escrites als registres | Baixa | Molt alt | BCrypt des de T06. Les contrasenyes no s'escriuen mai als registres. Prova a la BD | Es corregeix abans de fusionar i es regeneren els hashos de prova | Kevin | T06, T18 (criteri ACC-01) |
| R11 | Diferències d'entorn: Windows x86 vs Mac ARM amb 8 GB, salts de línia i imatges Docker | Alta | Mitjà | `.gitattributes` amb `eol=lf`, imatges multiarquitectura, MariaDB en Docker i l'app des de l'IDE. T01 i T02 es proven als dos sistemes | Qui té l'entorn que funciona ajuda l'altre; la imatge es construeix a l'EC2 | Kevin | T01, T02, T21 |
| R12 | Conflictes de Git entre tres persones | Mitjana | Mitjà | Una branca per tasca (`t12-api-cerca`), canvis petits, revisió abans de fusionar i no treballar dos a la vegada al mateix fitxer | Es resol el conflicte en parella i es tornen a passar les proves | Marc | GitHub, [`workflows/implementar-tasca.md`](../workflows/implementar-tasca.md) |
| R13 | Problemes d'ergonomia per moltes hores davant la pantalla (PRL, RD 488/1997) | Mitjana | Mitjà | Pauses de 5–10 minuts cada hora, pantalla a l'altura dels ulls, cadira regulable i bona il·luminació | Es redueix la sessió i es reparteix la feina | Cada membre (en fa el seguiment Marc) | Equip propi, RD 488/1997 |

## B6 · Valoració econòmica

### Cost del projecte

| Partida | Càlcul | UT02 | UT03 |
|---|---|---|---|
| Personal | 180 h × 20 €/h → 180 h × 13,7 €/h | 3.600 € | 2.466 € |
| Equips | 3 ordinadors × 3 mesos × 50 €/mes | 450 € | 450 € |
| Programari | Eines gratuïtes (JDK, Maven, MariaDB, Docker, Git) | 0 € | 0 € |
| EC2 | Compte educatiu d'AWS Academy | — | 0 € per a l'equip |
| **Total** | | **4.050 €** | **2.916 €** |

- La diferència és de **−1.134 € (−28 %)**.
- Tot el canvi ve de la tarifa: les hores i els equips són els mateixos que a la UT02.
- La tarifa de 13,7 €/h és el salari mitjà d'un desenvolupador junior (Indeed Espanya, 09-09-2026). No inclou la Seguretat Social a càrrec de l'empresa, i per tant una empresa real tindria un cost més alt.

### Cost de personal per fase

| Fase | Hores | Cost |
|---|---|---|
| Fase 1 · Anàlisi | 18 | 246,60 € |
| Fase 2 · Disseny | 30 | 411,00 € |
| Fase 3 · Preparació | 18 | 246,60 € |
| Fase 4 · Desenvolupament | 78 | 1.068,60 € |
| Fase 5 · Proves | 21 | 287,70 € |
| Fase 6 · Lliurament | 15 | 205,50 € |
| **Total** | **180** | **2.466,00 €** |

### Referència: l'EC2 en un compte propi (ús real)

Amb el compte educatiu d'AWS Academy, la despesa per a l'equip és 0 €. Si el producte es posés en marxa de veritat, es faria servir un compte d'AWS propi i es pagaria el que calgués. El cost orientatiu seria aquest:

| Concepte | Preu de referència | Demo (40 h) | Mes sencer (730 h) |
|---|---|---|---|
| Instància `t4g.small` | 0,0168 $/h | 0,67 $ | 12,26 $ |
| Adreça IPv4 pública | 0,005 $/h | 0,20 $ | 3,65 $ |
| Disc de 20 GB, un mes | 0,08 $/GB al mes | 1,60 $ | 1,60 $ |
| **Total sense impostos** | | **2,47 $** | **17,51 $** |

- El preu de la instància és el més baix entre regions, i el del disc surt d'un exemple d'AWS. La regió triada pot ser més cara.
- El cas de 40 h suposa que la IPv4 s'allibera quan la instància s'atura.
- Fonts, consultades el 22-12-2026: https://instances.vantage.sh/aws/ec2/t4g.small · https://aws.amazon.com/vpc/pricing/ · https://aws.amazon.com/ebs/pricing/

La **despesa real** és de 0 €. Els 2.916 € són el valor del treball i dels equips, no diners que s'hagin de pagar. No cal finançament.

## Punts oberts

| Pregunta | Qui la resol | Què bloqueja |
|---|---|---|
| La `t4g.small` està disponible al compte educatiu d'AWS Academy? | Kevin, a T05 | Només T05 i T21. Alternativa: demo local |
| Quines són les hores reals de les fases 1 i 2? | Cada membre | Res. Pot canviar el cost de personal |
| Qui farà la prova d'usabilitat? | Tot l'equip, abans de la setmana 9 | Només T19 (F2-03) |
