# Plantilla d'encàrrec per a un agent (B7)

**Estat:** vigent · **Data:** 24-12-2026

**Funció del document:** formulari reutilitzable per encarregar una tasca a un agent (Codex o Claude) o a una persona.

**Com es fa servir:**
1. Copia el bloc a `tasks/Txx-nom-curt.md`.
2. Omple tots els camps. Si no hi ha res a dir en algun camp, escriu «Cap».
3. Dona a l'agent l'enllaç d'aquest fitxer.

El flux que se segueix és [`workflows/implementar-tasca.md`](../workflows/implementar-tasca.md). L'exemple omplert és [`tasks/T12-api-cerca.md`](../tasks/T12-api-cerca.md).

```text
TASCA: [ID i nom de docs/execucio.md, per exemple «T12 · API de cerca»]
FUNCIONALITAT: [F1 Gestionar | F2 Cercar | F3 Valorar | Accés i compte | Entorn]

OBJECTIU
[Què podrà fer l'usuari o el sistema quan s'acabi la tasca]

COMPORTAMENT ESPERAT
- [Entrada → sortida, i els errors amb el codi HTTP]
- [Casos límit]

LLEGEIX ABANS
- AGENTS.md, README.md i context/decisions.md
- docs/requisits.md: [casos d'ús i criteris]
- docs/dades.md: [taules]
- docs/pantalles.md: [pantalla, si n'hi ha]
- docs/arquitectura.md: [rutes i regles]

DEPENDÈNCIES
- Tasques que ja han d'estar fetes: [...]
- Què fa servir d'aquelles tasques: [...]
- Tasques que esperen aquesta: [...]

LÍMITS
- Inclou: [...]
- No inclou: [...]
- Fitxers o paquets que pots tocar: [...]
- Regles que no pots canviar:
  - L'usuari actual surt de la sessió, mai de la petició.
  - Una recepta privada d'un altre dona 404, igual que una d'inexistent.
  - No canviïs el model de dades ni els contractes de l'API.
  - No afegeixis dependències ni funcionalitats que no s'hagin demanat.
  - No escriguis claus ni dades personals al codi.
  - [Regles pròpies de la tasca]

CRITERIS D'ACCEPTACIÓ (FET QUAN)
- [ID del criteri: què s'ha de veure]
- Les proves noves i les anteriors passen.

DUBTES OBERTS
- [Pregunta · qui la resol · què bloqueja] o «Cap»
- Si en trobes un de nou: atura't i pregunta. Digues què falta, quines
  opcions hi ha, quina recomanes i què bloqueja. No l'inventis.

RETORNA
Omple templates/sortida.md: fitxers canviats, proves i resultat real,
què no has pogut comprovar i documents que cal actualitzar.
```
