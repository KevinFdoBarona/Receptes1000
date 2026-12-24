# Plantilla de sortida d'una tasca

**Estat:** vigent · **Data:** 24-12-2026

**Funció del document:** format comú per lliurar el resultat d'una tasca. És la base de validació que fa servir el revisor (pas 9 de [`workflows/implementar-tasca.md`](../workflows/implementar-tasca.md)).

L'agent o la persona l'afegeix al final del fitxer de la tasca (`tasks/Txx-*.md`) o a la descripció del pull request.

```text
TASCA: [ID]
BRANCA: [tNN-nom-curt]

1. PLA SEGUIT
   [Passos en ordre: dades → servei → controlador → pantalla → proves]

2. FITXERS CANVIATS
   - [ruta]: [motiu]

3. EVIDÈNCIES
   - [ID del criteri]: [prova executada] → [resultat real: passa / falla]
   - Ordre executada i sortida resumida: [...]

4. NO COMPROVAT
   - [Què no s'ha pogut provar i per què] o «Res»

5. PENDENTS I DECISIONS
   - Decisions noves (s'han d'apuntar a context/decisions.md): [...] o «Cap»
   - Dubtes que queden: [pregunta · qui la resol · què bloqueja] o «Cap»

6. DOCUMENTS QUE CAL ACTUALITZAR
   - [docs/...] o «Cap»
```
