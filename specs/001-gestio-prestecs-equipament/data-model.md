# Model de dades: Gestió de Préstecs d'Equipament d'Aula

Persistència 100% a `localStorage` (constitució, principi II). Dues claus amb
arrays JSON; l'estat d'un equip i d'un préstec és **derivat** dels camps
desats, mai no es desa per separat (vegeu `research.md`).

## Claus de `localStorage`

| Clau | Contingut | Tipus JSON | Descripció |
|---|---|---|---|
| `gpa_equips` | Inventari d'equips | `Equip[]` (array) | Tots els equips registrats; absent buida = `[]` |
| `gpa_prestecs` | Préstecs (actius i retornats) | `Prestec[]` (array) | Tots els préstecs fets mai; els retornats formen l'historial |

Totes les lectures passen per un helper de càrrega segura: clau absent,
buida, JSON invàlid o valor no-array ⇒ `[]` (i `console.warn`), mai error
visible. Totes les escriptures serialitzen amb `JSON.stringify` l'array
complet modificat.

## Entitat: Equip

Un article de l'inventari. Representació JSON exacta:

```json
[
  { "codi": "PORT-01", "nom": "Portàtil aula 3", "categoria": "Portàtil" },
  { "codi": "HDMI-04", "nom": "Cable HDMI 2 m", "categoria": "Cable HDMI" },
  { "codi": "ARD-12", "nom": "Placa Arduino UNO", "categoria": "Placa Arduino" }
]
```

| Camp | Tipus | Obligatori | Validació i normalització |
|---|---|---|---|
| `codi` | string | Sí | No buit després de `trim()`; màx. 30 caràcters; es desa normalitzat amb `trim().toUpperCase()`; **únic** entre tots els equips (FR-002) |
| `nom` | string | Sí | No buit després de `trim()`; màx. 120 caràcters; es desa amb `trim()` |
| `categoria` | string | Sí | No buida després de `trim()`; màx. 40 caràcters; valor d'una de `CATEGORIES` o text lliure si es tria «Altre» (es desa amb `trim()`) |

**Estat derivat (no desat)**: `"Prestat"` si existeix un préstec amb
`equipCodi === codi` i `devolucio === null`; en cas contrari, `"Disponible"`
(FR-003, FR-006, FR-009).

**Relacions**: un equip té com a màxim un préstec actiu (garantit per les
regles de `registrarPrestec`) i qualsevol nombre de préstecs retornats.

## Entitat: Préstec

La cessió d'un equip a un alumne. Representació JSON exacta:

```json
[
  {
    "id": "p_m3x9k2_8f3ka1",
    "equipCodi": "PORT-01",
    "equipNom": "Portàtil aula 3",
    "alumneNom": "Maria Ferrer",
    "alumneGrup": "3r ESO B",
    "sortida": "2026-12-11T08:05:00.000Z",
    "devolucio": null
  },
  {
    "id": "p_m3xa40_9hq2zz",
    "equipCodi": "ARD-12",
    "equipNom": "Placa Arduino UNO",
    "alumneNom": "Jordi Puig",
    "alumneGrup": "1r Batxillerat A",
    "sortida": "2026-12-11T09:12:00.000Z",
    "devolucio": "2026-12-11T10:40:00.000Z"
  }
]
```

| Camp | Tipus | Obligatori | Validació i notes |
|---|---|---|---|
| `id` | string | Sí (generat) | Format `p_<base36(Date.now())>_<base36(aleatori)>`; únic entre préstecs; el crea `registrarPrestec` |
| `equipCodi` | string | Sí | Codi normalitzat d'un equip existent en el moment del préstec; referència lògica a l'equip (pot quedar sense equip després d'una baixa: és l'historial, FR-015) |
| `equipNom` | string | Sí (snapshot) | Nom de l'equip en el moment del préstec; permet mostrar l'historial intacte encara que l'equip s'elimini (FR-015) |
| `alumneNom` | string | Sí | No buit després de `trim()`; màx. 80 caràcters; text lliure |
| `alumneGrup` | string | Sí | No buit després de `trim()`; màx. 40 caràcters; text lliure (grup/curs) |
| `sortida` | string ISO 8601 | Sí | Data/hora ISO UTC (`toISOString()`); vàlida (`Date.parse` no `NaN`) |
| `devolucio` | string ISO 8601 \| `null` | No | `null` mentre el préstec és actiu; en retornar, ISO vàlida **≥ sortida** (FR-008) |

**Estat derivat (no desat)**: préstec *actiu* si `devolucio === null`;
*retornat* (historial) en cas contrari (FR-013).

**Relacions**: cada préstec pertany a exactament un equip (via `equipCodi`);
declarativament, un equip mai no pot tenir dos préstecs amb
`devolucio === null` (FR-020).

## Dades derivades per a la UI

Calculades en llegir, mai desades:

- **Estat de l'equip**: segons la regla anterior; la UI el mostra com a
  distintiu «Disponible»/«Prestat».
- **Préstec actiu d'un equip**: el préstec amb `equipCodi` coincident i
  `devolucio === null` (com a màxim un): qui el té, grup i sortida (FR-011).
- **Temps prestat**: `ara − sortida` formatat per a la targeta de préstec
  actiu (FR-011); només visualització.

## Transicions d'estat

```text
Equip:   [no registrat] ──afegirEquip──▶ "Disponible"
         "Disponible"   ──registrarPrestec──▶ "Prestat"
         "Prestat"      ──retornarPrestec──▶ "Disponible"
         "Disponible"   ──eliminarEquip──▶ [eliminat de l'inventari]

Préstec: [inexistent]   ──registrarPrestec──▶ actiu (devolucio = null)
         actiu          ──retornarPrestec──▶ retornat (devolucio = ISO, terminal)
```

Les transicions d'estat de l'equip no escriuen cap camp: són conseqüència de
crear el préstec (`registrarPrestec`), de tancar-lo (`retornarPrestec`) o
de retirar l'equip (`eliminarEquip`, només sense préstec actiu — FR-014).

## Regles d'integritat (mapeig a l'spec)

| Regla | Requisit | On s'aplica |
|---|---|---|
| Codi d'equip únic (normalitzat) | FR-001, FR-002 | `afegirEquip` |
| Equip nou comença «Disponible» | FR-003 | derivat (sense préstecs) |
| No prestar un equip prestat | FR-005, FR-020 | `registrarPrestec` |
| En prestar, l'equip passa a «Prestat» | FR-006 | derivat |
| Devolució amb data/hora; equip lliure | FR-007, FR-009 | `retornarPrestec` |
| Devolució no anterior a la sortida | FR-008 | `retornarPrestec` |
| Baixa bloquejada amb préstec actiu | FR-014 | `eliminarEquip` |
| Historial conservat en baixar un equip | FR-015 | `equipCodi`/`equipNom` snapshot |
| Validació abans de desar res | FR-016 | totes les mutacions |
| Persistència entre sessions | FR-018, SC-006 | `localStorage` |

## Capacitat

La quota típica de `localStorage` (~5 MB per origen) allotja desenes de
milers d'equips i préstecs: molt per sobre de l'abast d'aula (SC d'escala a
`plan.md`). Qualsevol necessitat que la superés requeriria esmena
constitucional prèvia (constitució, Restriccions Addicionals).
