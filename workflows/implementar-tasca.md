# Flux de treball: implementar una tasca (B7)

**Estat:** vigent · **Data:** 24-12-2026

**Funció del document:** entrada per a l'agent (Codex o Claude) i per a qualsevol persona que implementi una tasca de [`docs/execucio.md`](../docs/execucio.md). És reutilitzable: serveix per a qualsevol tasca de F1, F2 o F3.

## Circuit

Aquest flux rep un **encàrrec** ([`templates/encarrec.md`](../templates/encarrec.md)), consulta les fonts que l'encàrrec enllaça i acaba amb un **resultat comprovable** ([`templates/sortida.md`](../templates/sortida.md)).

```mermaid
flowchart LR
  D["Disseny vigent<br/>docs/"] --> C["Contracte acordat<br/>docs/arquitectura.md"]
  C --> E["Encàrrec<br/>tasks/Txx-*.md"]
  E --> I["Implementació<br/>aquest flux"]
  I --> S["Canvi i evidències<br/>templates/sortida.md"]
  S --> R["Revisió per una<br/>altra persona"]
  R -->|"Decisió nova"| D
```

La sortida d'un pas és l'entrada del següent.

## Passos

| Pas | Què es fa | Qui | Resultat |
|---|---|---|---|
| 1. **Triar** | Agafar una tasca de B4 que tingui fetes les dependències | Responsable | Branca `tNN-nom-curt` (per exemple, `t12-api-cerca`) |
| 2. **Llegir** | Llegir `AGENTS.md`, el README i els documents vigents de la tasca: el cas d'ús, els criteris, les dades, la pantalla i el contracte | Responsable o agent | Llista de fonts a l'encàrrec |
| 3. **Detectar el que falta** | Comprovar si falta alguna decisió essencial o si dos documents es contradiuen. **Si en falta alguna, aturar-se i demanar aclariment abans de continuar** (vegeu més avall) | Responsable o agent | Tot clar, o una pregunta a l'equip |
| 4. **Encarregar** | Omplir la plantilla a `tasks/Txx-nom.md` | Responsable | Encàrrec complet |
| 5. **Ordenar els passos** | Abans de programar, escriure l'ordre: dades → servei → controlador → pantalla → proves | Agent o responsable | Pla curt dins de la sortida |
| 6. **Construir** | Fer el canvi més petit que compleixi els criteris, amb les seves proves | Agent o responsable | Codi i proves |
| 7. **Comprovar** | Executar les proves i repetir els criteris al navegador, també amb un segon usuari i sense sessió | Responsable | Resultats reals, no suposats |
| 8. **Deixar constància** | Omplir `templates/sortida.md` amb els canvis, les evidències i el que queda pendent. Les decisions noves s'apunten a `context/decisions.md` | Responsable | Registre de la tasca |
| 9. **Revisar** | Una altra persona llegeix el canvi i prova un cas d'error | Revisor | Aprovació o correccions |
| 10. **Integrar** | Fusionar a la branca principal i actualitzar els documents afectats | Responsable | Tasca feta |

Qui ha escrit el codi no el pot aprovar. Qui signa el canvi n'és responsable, encara que l'hagi escrit un agent.

## Quan cal aturar-se i preguntar

L'agent o la persona **s'atura abans de programar** si:

- falta una regla, o dos documents es contradiuen;
- el canvi afecta el model de dades, un contracte de l'API, la privacitat o les contrasenyes;
- cal afegir una dependència, un servei extern o una despesa;
- la tasca demana alguna cosa fora de l'MVP.

La pregunta ha de dir **què falta, quines opcions hi ha, quina es recomana i què bloqueja**. No es continua fins que algú de l'equip respon, i la resposta s'apunta a [`context/decisions.md`](../context/decisions.md).

## Llista de revisió

- [ ] El canvi fa el que demana la tasca i res més.
- [ ] Cada criteri d'acceptació té una prova, i passa.
- [ ] S'ha provat amb un segon usuari i sense sessió.
- [ ] Els errors retornen el codi i el format de B3.
- [ ] El text dels usuaris no s'insereix com a HTML.
- [ ] No hi ha claus, contrasenyes ni dades personals.
- [ ] Funciona a Windows i a Mac (salts de línia, rutes i Docker).
- [ ] Els documents afectats estan actualitzats.
