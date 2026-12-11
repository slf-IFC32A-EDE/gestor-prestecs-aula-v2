# Contracte: capa de dades i validació (`js/storage.js`)

Interfície pública de `js/storage.js`. La capa de dades **no toca el DOM**:
rep camps (strings crus de la UI), valida, persisteix a `localStorage` i
retorna resultats. Tota mutació valida completament **abans** de desar res
(FR-016); si la validació falla, `localStorage` no es modifica.

## Convencions

- **Llenguatge i noms**: JavaScript Vanilla ES6+, noms de funcions i camps
  en català descriptiu (constitució, principi III).
- **Resultats**: les funcions de mutació retornen sempre un objecte:
  - `{ ok: true, ...dades }` si l'operació s'ha aplicat i desat.
  - `{ ok: false, errors: { camp: missatge } }` si no s'ha desat res; cada
    `camp` és el nom del camp de la UI i `missatge` és text en català llest
    per mostrar (vegeu el catàleg d'errors).
- **Normalització**: els strings es desen amb `trim()`; el `codi` d'equip,
  a més, en majúscules. Les comparacions de codis es fan sobre valors ja
  normalitzats.
- **Dates**: les entrades de data/hora s'accepten com a string ISO 8601 o
  com a valor d'input `datetime-local`; es desen sempre en ISO UTC segons
  `data-model.md`.
- **Constants públiques**: `CATEGORIES` (llista de categories predefinides)
  i les claus `CLAUS` (`gpa_equips`, `gpa_prestecs`), com a propietats de
  l'espai de noms del mòdul.

## Funcions de mutació

### `afegirEquip(dadesEquip) → { ok, equip? | errors }`

Registra un equip nou a l'inventari (US1, FR-001…FR-003).

- **Paràmetre** `dadesEquip`: `{ codi: string, nom: string, categoria: string }`
  (strings crus, tal com venen de la UI).
- **Precondicions**: cap; tota la validació és interna.
- **Postcondició (ok)**: hi ha un equip nou amb `codi` normalitzat a
  `gpa_equips` i estat derivat «Disponible»; retorna `{ ok: true, equip }`
  amb l'equip tal com s'ha desat.
- **Errors possibles**:
  - `codi`: buit, massa llarg (> 30) o ja existent (`«El codi X ja està en ús.»`).
  - `nom`: buit o massa llarg (> 120).
  - `categoria`: buida o massa llarga (> 40).

### `registrarPrestec(dadesPrestec) → { ok, prestec? | errors }`

Presta un equip disponible a un alumne i el passa a «Prestat» (US2,
FR-004…FR-006, FR-020).

- **Paràmetre** `dadesPrestec`: `{ equipCodi: string, alumneNom: string,
  alumneGrup: string, sortida?: string }`. Si `sortida` s'omet o ve buida,
  s'usa l'instant actual (FR-017).
- **Precondicions verificades**: l'equip existeix a `gpa_equips` (amb el
  codi normalitzat) i no té cap préstec actiu.
- **Postcondició (ok)**: s'ha afegit a `gpa_prestecs` un préstec amb `id`
  generat, `equipCodi` i `equipNom` (snapshot de l'equip), `sortida` ISO i
  `devolucio: null`; l'equip deriva a «Prestat». Retorna
  `{ ok: true, prestec }`.
- **Errors possibles**:
  - `equipCodi`: equip inexistent, o ja prestat
    (`«Aquest equip ja està prestat a …»`, indicant qui el té).
  - `alumneNom`: buit o massa llarg (> 80).
  - `alumneGrup`: buit o massa llarg (> 40).
  - `sortida`: format de data/hora invàlid.

### `retornarPrestec(prestecId, devolucio?) → { ok, prestec? | errors }`

Marca un préstec actiu com a retornat i allibera l'equip (US3, FR-007…FR-009).

- **Paràmetres**: `prestecId: string`; `devolucio?: string` — si s'omet o ve
  buida, s'usa l'instant actual (FR-017).
- **Precondicions verificades**: existeix un préstec amb aquest `id` i està
  actiu (`devolucio === null`); `devolucio ≥ sortida` del préstec (FR-008).
- **Postcondició (ok)**: el préstec desa `devolucio` ISO i passa a l'historial;
  l'equip deriva a «Disponible». Retorna `{ ok: true, prestec }`.
- **Errors possibles**:
  - `prestecId`: préstec inexistent o ja retornat.
  - `devolucio`: format invàlid o anterior a la sortida
    (`«La devolució no pot ser anterior a la sortida (…)»`).

### `eliminarEquip(codi) → { ok | errors }`

Retira un equip de l'inventari si no té cap préstec actiu (US5, FR-014,
FR-015).

- **Paràmetre** `codi: string` (es normalitza abans de cercar).
- **Precondició verificada**: l'equip existeix i no té cap préstec amb
  `devolucio === null`.
- **Postcondició (ok)**: l'equip ja no és a `gpa_equips`; els seus préstecs
  retornats queden intactes a `gpa_prestecs` (amb `equipCodi`/`equipNom`
  snapshot) i continuen visibles a l'historial. Retorna `{ ok: true }`.
- **Errors possibles**:
  - `codi`: equip inexistent, o amb préstec actiu
    (`«No es pot eliminar: l'equip està prestat a … des de …»`).

## Funcions de consulta (sense efectes)

### `obtenirEquipsAmbEstat(filtre?) → EquipAmbEstat[]`

Retorna els equips amb el seu estat derivat, preparats per pintar
(FR-010…FR-012). Cada element:
`{ codi, nom, categoria, estat: 'Disponible' | 'Prestat', prestecActiu: Prestec | null }`,
on `prestecActiu` és el préstec en curs (o `null`), amb alumne, grup i
`sortida` (FR-011).

- **Paràmetre opcional** `filtre`: `{ estat?: 'Disponible' | 'Prestat',
  categoria?: string, cerca?: string }`. `cerca` compara, insensible a
  majúscules/minúscules i accents no exigits, contra `codi` i `nom`.
  Els valors buits/«Tots» no filtren.
- **Ordre**: per `codi` ascendent (estable: visualment previsible).

### `obtenirPrestecsActius() → Prestec[]`

Tots els préstecs amb `devolucio === null`, ordenats per `sortida`
ascendent (els més antics primer, per detectar retards d'un cop d'ull).

### `obtenirHistorial() → Prestec[]`

Tots els préstecs retornats (`devolucio !== null`), ordenats per
`devolucio` descendent (els més recents primer) (FR-013).

## Helpers interns (no formen part del contracte públic)

Privats per convenció (`_` prefix) i no invocables des de `app.js` en
l'ús normal (sí inspeccionables a la consola en proves manuals):

- `_carregar(clau)`: lectura segura — `[]` si absent/buida/corrupta/no-array.
- `_desar(clau, valor)`: `localStorage.setItem(clau, JSON.stringify(valor))`.
- `_normalitzarCodi(codi)`: `trim().toUpperCase()`.
- `_generarIdPrestec()`: identificador de préstec segons `data-model.md`.
- Validacions de longitud/camp compartides entre mutacions.

## Catàleg de missatges d'error (català)

| Camp | Missatge (exemple) |
|---|---|
| `codi` (buit) | «Indica el codi de l'equip (per exemple, PORT-01).» |
| `codi` (duplicat) | «El codi PORT-01 ja està en ús. Tria'n un altre.» |
| `equipCodi` (no existeix) | «No existeix cap equip amb aquest codi.» |
| `equipCodi` (prestat) | «Aquest equip ja està prestat a Maria Ferrer (3r ESO B) des del …» |
| `nom` / `alumneNom` / `alumneGrup` / `categoria` (buits) | «Indica …» específic per camp |
| qualsevol camp (massa llarg) | «El text és massa llarg (màxim N caràcters).» |
| `sortida` / `devolucio` (invàlides) | «Indica una data i hora vàlides.» |
| `devolucio` (a sortida) | «La devolució no pot ser anterior a la sortida (…).» |
| `codi` en eliminar (actiu) | «No es pot eliminar: l'equip està prestat a …» |

## Notes de concurrència i idempotència

JavaScript en un sol fil i operacions síncrones de lectura-modificació-
escriptura: no hi ha curses entre pestanyes en l'abast d'aquesta versió
(operador únic; l'spec exclou la sincronització). La UI deshabilita el botó
d'enviament mentre processa un formulari com a defensa addicional contra
dobles enviaments (cas límit FR-020); les funcions de `storage.js` són la
primera línia de defensa perquè revaliden l'estat actual en cada crida.
