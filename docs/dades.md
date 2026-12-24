# Model de dades (A2)

**Estat:** vigent · **Data:** 24-12-2026

**Funció del document:** sortida del disseny i entrada compartida per a l'script SQL, les classes ([`arquitectura.md`](arquitectura.md#b2--classes)) i els contractes de l'API.

Hi ha **un sol model de dades** per a les tres funcionalitats. L'estructura es va decidir l'01-12-2026 i els tipus, les longituds i la nul·labilitat es van aprovar a la revisió conjunta 1 (24-12-2026). **No es pot canviar sense una decisió de l'equip registrada a [`context/decisions.md`](../context/decisions.md).**

## Diagrama E/R

```mermaid
erDiagram
  USUARI ||--o{ RECEPTA : crea
  RECEPTA ||--o{ INGREDIENT : conte
  USUARI ||--o{ VALORACIO : emet
  RECEPTA ||--o{ VALORACIO : rep
  USUARI {
    bigint id PK
    varchar correu UK
    varchar contrasenya_hash
    boolean consentiment_rgpd
    datetime data_alta
  }
  RECEPTA {
    bigint id PK
    bigint autor_id FK
    varchar nom
    text passos
    boolean es_publica
    datetime data_creacio
  }
  INGREDIENT {
    bigint id PK
    bigint recepta_id FK
    varchar nom
    varchar quantitat
  }
  VALORACIO {
    bigint usuari_id PK, FK
    bigint recepta_id PK, FK
    tinyint puntuacio
  }
```

## Model relacional i restriccions

| Taula | Columna | Tipus | Restriccions |
|---|---|---|---|
| `usuari` | `id` | `BIGINT` | PK, `AUTO_INCREMENT` |
| | `correu` | `VARCHAR(255)` | `NOT NULL`, `UNIQUE`. Es desa en minúscules |
| | `contrasenya_hash` | `VARCHAR(255)` | `NOT NULL`. Hash BCrypt, mai text pla |
| | `consentiment_rgpd` | `BOOLEAN` | `NOT NULL` |
| | `data_alta` | `DATETIME` | `NOT NULL DEFAULT CURRENT_TIMESTAMP` |
| `recepta` | `id` | `BIGINT` | PK, `AUTO_INCREMENT` |
| | `autor_id` | `BIGINT` | `NOT NULL`, FK → `usuari.id` `ON DELETE CASCADE` |
| | `nom` | `VARCHAR(255)` | `NOT NULL` |
| | `passos` | `TEXT` | `NOT NULL` (màxim 10.000 caràcters, validat a l'API) |
| | `es_publica` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` |
| | `data_creacio` | `DATETIME` | `NOT NULL DEFAULT CURRENT_TIMESTAMP` |
| `ingredient` | `id` | `BIGINT` | PK, `AUTO_INCREMENT` |
| | `recepta_id` | `BIGINT` | `NOT NULL`, FK → `recepta.id` `ON DELETE CASCADE` |
| | `nom` | `VARCHAR(255)` | `NOT NULL` |
| | `quantitat` | `VARCHAR(120)` | Opcional. Text lliure («300 g», «un pessic») |
| `valoracio` | `usuari_id` | `BIGINT` | `NOT NULL`, PK composta, FK → `usuari.id` `ON DELETE CASCADE` |
| | `recepta_id` | `BIGINT` | `NOT NULL`, PK composta, FK → `recepta.id` `ON DELETE CASCADE` |
| | `puntuacio` | `TINYINT` | `NOT NULL`, `CHECK (puntuacio BETWEEN 1 AND 5)` |

## Regles que el diagrama no mostra

- **La mitjana no es desa:** es calcula cada vegada a partir de les files de `valoracio` de la recepta.
- **Regles que controla el servidor, no la BD:**
  - Només es valoren receptes **públiques** i que **no** són de l'usuari que valora.
  - Les valoracions d'una recepta privada es conserven, però no es mostren ni compten.
  - Només el propietari pot editar o eliminar una recepta.
- **Filtre de privacitat.** Totes les consultes de cerca porten `(es_publica = TRUE OR autor_id = :usuariActual)`, entre parèntesis. La consulta completa és a [`arquitectura.md`](arquitectura.md#regles-crítiques).
- **Una valoració per usuari i recepta.** Ho garanteix la PK composta, fins i tot si arriben dues peticions alhora. Si l'usuari torna a valorar, es substitueix la puntuació.
- **Esborrar el compte.** `ON DELETE CASCADE` esborra les receptes de l'usuari, amb els ingredients i les valoracions que tenien, i també les valoracions que l'usuari havia fet a receptes d'altres.
- **Dates.** Les omple la BD (`DEFAULT CURRENT_TIMESTAMP`). A JPA es marquen amb `insertable = false, updatable = false`.
- **Esquema.** El crea aquest script. Hibernate només comprova que coincideixi (`spring.jpa.hibernate.ddl-auto=validate`).
- **Ingredients.** Cada ingredient pertany a una sola recepta i s'esborra amb ella. No hi ha catàleg d'ingredients.

## Script de creació · MariaDB 10.11

S'executa sobre un esquema buit. A T03 es desa a `db/schema.sql` i es munta a `/docker-entrypoint-initdb.d/` del contenidor de MariaDB, que l'executa en crear el volum per primer cop.

```sql
CREATE TABLE usuari (
  id                BIGINT       NOT NULL AUTO_INCREMENT,
  correu            VARCHAR(255) NOT NULL,
  contrasenya_hash  VARCHAR(255) NOT NULL,
  consentiment_rgpd BOOLEAN      NOT NULL,
  data_alta         DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  CONSTRAINT uq_usuari_correu UNIQUE (correu)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE recepta (
  id           BIGINT       NOT NULL AUTO_INCREMENT,
  autor_id     BIGINT       NOT NULL,
  nom          VARCHAR(255) NOT NULL,
  passos       TEXT         NOT NULL,
  es_publica   BOOLEAN      NOT NULL DEFAULT FALSE,
  data_creacio DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (id),
  CONSTRAINT fk_recepta_autor FOREIGN KEY (autor_id)
    REFERENCES usuari (id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE ingredient (
  id         BIGINT       NOT NULL AUTO_INCREMENT,
  recepta_id BIGINT       NOT NULL,
  nom        VARCHAR(255) NOT NULL,
  quantitat  VARCHAR(120),
  PRIMARY KEY (id),
  CONSTRAINT fk_ingredient_recepta FOREIGN KEY (recepta_id)
    REFERENCES recepta (id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE valoracio (
  usuari_id  BIGINT  NOT NULL,
  recepta_id BIGINT  NOT NULL,
  puntuacio  TINYINT NOT NULL,
  PRIMARY KEY (usuari_id, recepta_id),
  CONSTRAINT ck_valoracio_puntuacio CHECK (puntuacio BETWEEN 1 AND 5),
  CONSTRAINT fk_valoracio_usuari FOREIGN KEY (usuari_id)
    REFERENCES usuari (id) ON DELETE CASCADE,
  CONSTRAINT fk_valoracio_recepta FOREIGN KEY (recepta_id)
    REFERENCES recepta (id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

**Comprovació (24-12-2026, MariaDB 10.11.20 en Docker, ARM64).** L'script s'executa sense errors. Proves fetes:

- Les dates s'omplen soles i una recepta nova és privada.
- El correu repetit, una puntuació de 6 i un nom `NULL` es rebutgen.
- Amb el filtre de privacitat, B no troba la recepta privada d'A per ingredient i A sí que la troba.
- Si B valora 2 i després 4 i C valora 2, queden dues valoracions amb una mitjana de 3,0.
- En esborrar A, desapareixen les seves receptes, els ingredients i les valoracions.

**No s'ha provat:** l'script amb Spring Boot. Es fa a T03.

## Dubtes oberts

Cap. Qualsevol canvi en aquest model s'ha de tractar com un canvi de decisió (vegeu [`workflows/implementar-tasca.md`](../workflows/implementar-tasca.md)).
