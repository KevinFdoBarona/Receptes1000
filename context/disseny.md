# Disseny de la primera versió (UT2)

**Estat:** vigent (antecedent de la UT01–UT02, actualitzat a la UT03) · **Data:** 24-12-2026

Objectius, fases, recursos i cadena de decisions de la UT02. El detall vigent per construir és a `docs/` (UT03): dades a [`docs/dades.md`](../docs/dades.md), pla i recursos a [`docs/execucio.md`](../docs/execucio.md).

## Objectius

| Objectiu | Necessitat | Com sabrem que s'ha assolit |
|---|---|---|
| Ob1. Tenir un receptari digital que no perdi dades. | N1 | Una recepta creada continua existint després de reiniciar l'aplicació (F1-01). |
| Ob2. Trobar una recepta més ràpid que en paper (~4 min). | N2 | Una persona la troba en menys de 15 s. Llindar provisional, pendent de la prova d'usabilitat (F2-03). |
| Ob3. Valoració fiable: estrelles de l'1 al 5 i una mitjana coherent. | N4 | Una sola valoració per usuari i recepta; la mitjana coincideix amb el càlcul manual (F3-01). |
| Ob4. Privacitat: cap recepta privada no apareix a un altre usuari. | N5 | En un joc de proves, cap recepta privada apareix a un altre compte ni s'obre per enllaç (F2-01). |

La numeració Ob1–Ob4 és la del dossier UT02 i substitueix l'antiga Ob1–Ob5. La recuperació del context per una conversa nova d'IA (l'antic Ob5) es manté com a control de qualitat, no com a objectiu.

## Abast

Vegeu `abast.md`. Hi ha tres precisions noves: només es valoren receptes públiques; calen receptes d'exemple pròpies (no copiades d'altres webs) per provar la cerca; i hi ha un ordre de retallada si falta temps.

## Fases

| Fase | Contingut | Resultat revisable | Setmanes |
|---|---|---|---|
| 1. Anàlisi i contrast | Entrevistes i enquestes; mesurar quant es triga avui a trobar una recepta; confirmar o descartar N1 a N5. | Taula de contrast completa i context actualitzat. | 1–2 |
| 2. Disseny | Bocets de cinc pantalles; definir dades i interaccions; provar els bocets amb 2–3 persones. | Bocets revisats i descripció de dades i interaccions. | 3–4 |
| 3. Preparació | Repositori, projecte Spring Boot connectat a MariaDB, taules, usuari de proves, guia d'execució. | L'aplicació arrenca, desa i llegeix una recepta. | 5 |
| 4. Desenvolupament | Tres increments (gestió i accés, cerca, valoracions) i una setmana d'integració. | Demostració de cada increment. | 6–10 |
| 5. Proves | Executar els casos de qualitat i corregir errors. | Informe de proves. | 11 |
| 6. Lliurament | Documentació final i demostració. | Dossier i repositori finals i coherents. | 12 |

## Recursos

| Recurs | Fases | Per a què | Estat |
|---|---|---|---|
| Equip de 3 persones | Totes | Tot el treball. | Disponible: 60 h per persona, confirmades l'01-12-2026. |
| Ordinadors personals | Totes | Desenvolupar, provar i documentar. | Disponibles: Windows x86 (Kevin, Diego) i Mac M1 ARM de 8 GB (Marc). |
| Java (JDK 21), Maven i Spring Boot 4.x | 3–5 | Part de servidor. | Programari lliure. Versió decidida el 21-12-2026. |
| MariaDB 10.11 | 3–6 | Guardar les dades. | Decidit l'01-12-2026 (substitueix MySQL). Provat el 06-11 i el 24-12-2026. |
| Git i GitHub | Totes | Repositori i context. | Disponible. |
| Paper o eina de diagrames gratuïta | 2 | Bocets i esquemes. | Disponible. |
| Persones per al contrast i la prova dels bocets | 1, 2, 5 | Contrastar necessitats i provar la cerca. | **Pendent**: ningú confirmat. Cal consentiment informat i respostes anònimes. |
| Servidor per a la demostració | 6 | Mostrar l'aplicació. | EC2 (`t4g.small`) amb el compte educatiu d'AWS Academy. Alternativa: demostració en local. En un ús real, compte d'AWS propi i de pagament. |
| Docent | 2, 6 | Validar disseny i lliurament. | Revisió prevista 16-11; lliurament 23-11 per confirmar. |
| Eina d'IA conversacional | 1, 2, 6 | Prova del context i detecció de buits; l'equip valida. | Disponible; eina per decidir. |

## Cadena de decisions

| Decisió | Font o hipòtesi | Objectiu | Fase | Resultat | Recursos |
|---|---|---|---|---|---|
| Públic inicial: famílies | N1, N2 | Ob1, Ob2 | 1 i 2 | Taula de contrast; bocets | Persones per al contrast |
| MVP de tres capacitats | DAFO i observació | Ob1 a Ob4 | 4 | Tres increments | Spring Boot, MariaDB, Git |
| Recepta pública o privada | N5 (hipòtesi) | Ob4 | 2 i 4 | Bocet; increment 1 | Spring Boot, MariaDB |
| Només es valoren les públiques | N4 (hipòtesi) | Ob3 | 4 | Demostració de valoracions | Spring Boot, MariaDB |
| Receptes d'exemple pròpies | Cal provar la cerca | Ob2 | 3 | Receptes de prova al repositori | Equip |
| Contrasenyes xifrades i política de privacitat | RGPD, LOPDGDD, LSSI | Condició de les tres capacitats | 3 i 4 | Registre i accés operatius | Spring Boot; textos legals mínims |
