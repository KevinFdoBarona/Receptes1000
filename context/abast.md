# Abast

**Estat:** vigent (antecedent de la UT01–UT02, actualitzat a la UT03) · **Data:** 24-12-2026

## Públic inicial

Famílies i aficionats. L'MVP no inclou espais privats d'equip, així que no promet resoldre la necessitat professional N3. Mentrestant, un restaurant només podria compartir receptes de manera pública. Es va revisar a la UT01 revisada i es manté.

## Proposta de valor

Un sol lloc, accessible des de qualsevol dispositiu, on guardar les receptes sense perdre-les, trobar-les ràpid, decidir si són públiques o privades i veure'n les valoracions. El que ens diferencia és que és senzilla d'usar i que serveix igual per a una família que per a un restaurant.

## MVP

| # | Funcionalitat | Què aporta |
|---|---|---|
| 1 | Gestionar receptes pròpies: crear, modificar i eliminar, amb ingredients, passos i visibilitat pública o privada. | Digitalitza i conserva el receptari. |
| 2 | Cercar i consultar receptes, per nom o ingredient, entre les pròpies i les públiques. | Estalvia temps i deixa descobrir receptes. |
| 3 | Valorar receptes públiques: puntuar i veure'n la valoració global. | Crea comunitat i ajuda a veure la qualitat. |

El registre i l'accés d'usuaris és una condició tècnica d'aquestes tres funcionalitats, no una funcionalitat més.

La necessitat de compartir entre locals només queda coberta en part a l'MVP, amb les receptes públiques.

## Roadmap (més endavant)

- Receptes preferides i col·leccions.
- Espais privats d'equip (seria la primera ampliació; passaria a ser el primer pas si el contrast amb restauració diu que compartir en públic no serveix per ensenyar procediments interns).
- Imatges.
- Exportar o imprimir en PDF.
- Ajust de racions.
- Adaptar-la a PWA.

## Fora d'abast (ara no ho farem)

- Inventari, compres i comandes.
- Escandall de costos i càlcul nutricional.
- Pagaments.
- Aplicació mòbil nativa.
- Xarxa social completa.
- Substituir sistemes de gestió de restaurants (TPV o ERP).

## Ordre de retallada

Si falta temps, es retalla primer valorar receptes; després la cerca per ingredient (es manté la cerca per nom). Mai es retallen la privacitat ni la protecció de contrasenyes.

## Precisions de la UT2

- Només es poden valorar receptes públiques; ho ha de fer complir l'aplicació.
- Calen receptes d'exemple pròpies, no copiades d'altres webs, per poder provar la cerca.
- Decisions que estaven obertes i que es van tancar l'01-12-2026 (vegeu `decisions.md`): no es pot valorar la recepta pròpia (403); els ingredients són text lliure (nom i quantitat); si una recepta passa a privada, les valoracions es conserven però no es mostren.
