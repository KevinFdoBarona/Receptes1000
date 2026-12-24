# Encàrrec T12 · API de cerca amb filtre de privacitat

**Estat:** vigent (exemple d'encàrrec, encara no executat) · **Data:** 24-12-2026

**Funció del document:** exemple complet de [`templates/encarrec.md`](../templates/encarrec.md). És l'entrada per a l'agent que implementi T12.

```text
TASCA: T12 · API de cerca amb filtre de privacitat
FUNCIONALITAT: F2 Cercar i consultar

OBJECTIU
Un usuari amb sessió troba receptes pel nom o per un ingredient, entre
les seves (públiques i privades) i les públiques dels altres.

COMPORTAMENT ESPERAT
- GET /api/receptes/cerca?text=&ingredient=  → 200, llista de ReceptaResum
  { id, nom, esPublica, esPropia }, ordenada per nom.
- text: es busca al nom de la recepta. ingredient: es busca al nom dels
  ingredients. Si s'omplen tots dos, s'han de complir tots dos.
- Una cerca buida (cap dels dos camps) retorna totes les receptes visibles.
- Mai no surt una recepta privada d'un altre usuari.
- Una recepta amb dos ingredients que coincideixen surt una sola vegada.
- Els caràcters % i _ de l'usuari es tracten com a text.
- Sense sessió → 401 SENSE_SESSIO.

LLEGEIX ABANS
- AGENTS.md, README.md i context/decisions.md
- docs/requisits.md: CU07, F2-01, F2-02, ACC-04
- docs/dades.md: taules recepta i ingredient
- docs/arquitectura.md: ruta GET /api/receptes/cerca, «Regles crítiques»
  (consulta de cerca) i el format d'errors

DEPENDÈNCIES
- Fetes abans: T04 (usuaris A, B, C i receptes d'exemple) i T10 (API de
  receptes, entitats, ReceptaService i gestor d'errors).
- Què fa servir: ReceptaRepository, la sessió de T06 i les dades de T04.
- L'esperen: T13 (pantalla de cerca) i T16 (integració).

LÍMITS
- Inclou: consulta, mètode ReceptaService.cercar, ruta a ReceptaController,
  DTO ReceptaResum (si encara no existeix) i proves automàtiques.
- No inclou: la pantalla (T13), paginació, filtres nous, valoracions.
- Paquets que pots tocar: controller, service, repository, dto i les
  seves proves.
- Regles que no pots canviar:
  - L'usuari actual surt de la sessió, mai de la petició.
  - El filtre (es_publica = TRUE OR autor_id = :usuariActual) va dins la
    consulta, entre parèntesis.
  - No canviïs el model de dades ni els contractes de l'API.
  - No afegeixis dependències ni funcionalitats que no s'hagin demanat.
  - No escriguis claus ni dades personals al codi.

CRITERIS D'ACCEPTACIÓ (FET QUAN)
- F2-01: B no troba la recepta privada d'A ni pel nom ni per un
  ingredient.
- F2-02: B troba una recepta pública d'A de totes dues maneres, i A troba
  les seves receptes privades.
- Una recepta amb dos ingredients que coincideixen surt un sol cop.
- Amb text i ingredient, només surten les que compleixen tots dos.
- ACC-04: sense sessió, la resposta és 401.
- Les proves noves i les anteriors passen.

DUBTES OBERTS
- Cap. Si en trobes un de nou: atura't i pregunta. Digues què falta,
  quines opcions hi ha, quina recomanes i què bloqueja. No l'inventis.

RETORNA
Omple templates/sortida.md al final d'aquest fitxer.
```

## Sortida

Encara no s'ha executat. La tasca es farà la setmana 8 (8-02-2027).
