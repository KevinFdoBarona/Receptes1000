# Característiques inicials

**Estat:** vigent (antecedent de la UT01–UT02, actualitzat a la UT03) · **Data:** 24-12-2026

| Funcionalitat | Què fa | Condicionants tècnics | Com ha de funcionar |
|---|---|---|---|
| Gestionar receptes | Crear, editar i eliminar receptes amb ingredients, passos i visibilitat. | Usuari autenticat i dades que es guarden. | Formularis validats, només el propietari pot modificar i no es perden dades. |
| Cercar receptes | Cerca per nom o ingredient en receptes pròpies i públiques. | Consultes amb paràmetres. | Resposta ràpida i mai mostra receptes privades d'altres usuaris. |
| Valorar receptes | Puntuar una recepta pública i veure'n la mitjana. | Valoracions lligades a usuari i recepta. | Una valoració per usuari i recepta, i la mitjana ha de quadrar. |

## Com ho comprovarem

| Criteri | Prova | Capacitat |
|---|---|---|
| Només el propietari edita o elimina | Un usuari B intenta modificar i eliminar una recepta de l'usuari A i el sistema ho rebutja. | Gestionar |
| No es perden dades | Es crea una recepta, es reinicia l'aplicació i la recepta continua sent-hi. | Gestionar |
| Formularis validats | Es desa una recepta amb el nom o els passos buits i el sistema no la desa. | Gestionar |
| Mai es mostra una recepta privada d'un altre compte | L'usuari B cerca per nom i per ingredient una recepta privada de A i no apareix, ni es pot obrir per enllaç directe. | Cercar |
| La cerca troba el que ha de trobar | Una recepta pública amb un ingredient concret surt en cercar aquest ingredient i en cercar-ne el nom. | Cercar |
| Una valoració per usuari i recepta | Un usuari puntua dues vegades la mateixa recepta i en queda una de sola (l'última). | Valorar |
| Mitjana coherent | Amb tres valoracions conegudes, la mitjana mostrada coincideix amb el càlcul manual. | Valorar |
| Contrasenya protegida | A la base de dades la contrasenya no es pot llegir en text pla (es guarda amb un hash BCrypt). | Registre i accés |

## Condicionants tècnics

- Front-end amb HTML, CSS i JavaScript estàtics que criden una API REST JSON amb `fetch`.
- Servidor amb Java (JDK 21) i Spring Boot 4.x, Spring Data JPA i Spring Security amb sessions i BCrypt.
- Base de dades MariaDB 10.11 (substitueix MySQL, 01-12-2026).
- Git i GitHub.
- Disseny que s'adapti a mòbil i ordinador.

Decisions vigents des de l'01-12-2026 i el 21-12-2026 (vegeu `decisions.md`). El detall és a [`docs/arquitectura.md`](../docs/arquitectura.md). Els criteris d'acceptació complets, amb codis HTTP, són a [`docs/requisits.md`](../docs/requisits.md#criteris-dacceptació).

## Protecció de dades

Guardem dades personals (correu i contrasenya), per tant ens afecten l'RGPD (UE 2016/679), la LOPDGDD (LO 3/2018) i la LSSI (Llei 34/2002). Això vol dir que l'aplicació ha de tenir política de privacitat, demanar el consentiment en registrar-se i tenir unes condicions d'ús. A més, la contrasenya no es pot guardar en text pla.
