# Contracte d'interfície: `index.html` + `css/styles.css` + `js/app.js`

Disseny de la interfície d'usuari (una sola pàgina, HTML5 semàntic, sense
marcs externs). La presentació detallada (colors, espais) viu a
`css/styles.css`; aquest contracte fixa l'estructura, els ganxos
(`id`/`class`), el flux d'interacció i els requisits d'accessibilitat i
responsivitat. La lògica de dades és exclusivament a `contracts/storage.md`.

## Estructura i seccions

```text
header.cabecera
└── h1 «Gestió de préstecs d'equipament d'aula» + subtítol de context

main
├── section#seccio-alta            «Alta d'equip»
│   └── form#formulari-equip
│       ├── label/input #camp-codiEquip        (text, requerit)
│       ├── label/input #camp-nomEquip         (text, requerit)
│       ├── label/select #camp-categoriaEquip  (categories + «Altre»)
│       ├── label/input #camp-categoriaAltra   (text; visible només amb «Altre»)
│       ├── p.error-camp#error-codiEquip / #error-nomEquip / #error-categoriaEquip
│       └── button[type=submit] «Afegeix l'equip»
│
├── section#seccio-inventari       «Inventari»
│   ├── div.filtres
│   │   ├── label/select #filtre-estat         (Tots / Disponible / Prestat)
│   │   ├── label/select #filtre-categoria     (Totes + categories presents)
│   │   └── label/input[type=search] #camp-cerca
│   ├── p#inventari-buit (estat buit FR-019, ocult si hi ha resultats)
│   └── div#llista-equips.graella-targetes
│       └── article.targeta-equip × N
│           ├── h3 (codi) + p.nom + p.categoria
│           ├── span.insignia-estat (.d-insignia-disponible | .d-insignia-prestat)
│           ├── p.prestat-a (només si prestat: alumne, grup, des de quan)
│           └── div.accions
│               ├── button.accio-prestar   (només si disponible)
│               └── button.accio-eliminar  (sempre; bloqueig amb missatge si actiu)
│
├── section#seccio-prestec         «Préstec d'equip» (panell, ocult fins a triar)
│   └── form#formulari-prestec
│       ├── p#resum-equip-prestec  (codi + nom de l'equip triat, només lectura)
│       ├── label/input #camp-alumneNom       (text, requerit)
│       ├── label/input #camp-alumneGrup      (text, requerit)
│       ├── label/input #camp-sortida         (datetime-local, per defecte = ara)
│       ├── p.error-camp#… (per camp)
│       ├── button «Confirma el préstec» + button «Cancel·la»
│
├── section#seccio-prestats        «Préstecs actius»
│   ├── p#prestats-buit (estat buit FR-019)
│   └── div#llista-prestats.graella-targetes
│       └── article.targeta-prestec × N
│           ├── h3 (codi — nom)
│           ├── p (alumne · grup)
│           ├── p (sortida localitzada · «fa X» temps transcorregut)
│           └── button.accio-retornar
│
├── section#seccio-devolucio       «Devolució d'equip» (panell, ocult fins a triar)
│   └── form#formulari-devolucio
│       ├── p#resum-prestec-devolucio (equip, alumne, sortida)
│       ├── label/input #camp-devolucio (datetime-local, per defecte = ara)
│       ├── p.error-camp#…
│       ├── button «Confirma la devolució» + button «Cancel·la»
│
└── section#seccio-historial       «Historial de préstecs retornats»
    ├── p#historial-buit (estat buit FR-019)
    └── div.taula-contenidor > table#taula-historial
        └── thead (Equip · Alumne · Grup · Sortida · Devolució) + tbody files

p#avisos[aria-live=polite]  (regió d'anuncis: èxits i resums d'error)
```

Els panells de préstec i devolució són seccions plegables gestionades per
`app.js` (sense `<dialog>` modals: el flux és lineal a la mateixa pàgina i
més accessible amb navegació per teclat). En obrir un panell, el focus
adquireix el primer camp editable i el títol de la secció rep
`tabindex="-1"` per rebre el focus si cal.

## Elements i comportament

### Alta d'equip (`#formulari-equip`)

- En enviar, `app.js` recull els valors i crida `afegirEquip` de
  `storage.js` — la validació i la persistència són només de la capa de
  dades (`contracts/storage.md`).
- Si el resultat és `{ ok: false, errors }`, cada error es pinta al
  `p.error-camp` corresponent (associat amb `aria-describedby`), els camps
  afectats reben la classe d'error i el focus va al primer camp amb error.
  No es desa res (FR-016).
- Si és `{ ok: true }`, es neteja el formulari, s'anuncia «Equip X afegit»
  a `#avisos` i es re-renderitzen l'inventari i els filtres de categoria.

### Inventari i filtres

- `#llista-equips` es renderitza des d'`obtenirEquipsAmbEstat(filtre)`:
  estat, categoria i cerca s'apliquen en cada canvi d'input (filtre en viu).
  Cada canvi de filtre re-renderitza només la graella.
- La targeta distingeix l'estat amb text («Disponible»/«Prestat») a més del
  color (mai color sol, accessibilitat), i si està prestada mostra qui la té
  (FR-011).
- «Prestar» (només en disponibles) obre el panell de préstec amb el resum
  de l'equip i omple `#camp-sortida` amb l'ara local.
- «Eliminar» consulta `eliminarEquip`: si retorna error (préstec actiu), el
  missatge es mostra a `#avisos` i sota la targeta; si l'equip és eliminable,
  es demana confirmació (`confirm()` natiu, accessible) abans d'eliminar.

### Préstec i devolució

- En confirmar el préstec, `app.js` crida `registrarPrestec` amb
  `equipCodi`, `alumneNom`, `alumneGrup` i `sortida` convertida a ISO.
  Errors → mateix tractament que l'alta. Èxit → s'amaga el panell,
  s'anuncia, i es re-renderitzen inventari i préstecs actius.
- «Retornar» obre el panell de devolució amb el resum del préstec i
  `#camp-devolucio` a l'ara local; en confirmar, `retornarPrestec(id, ISO)`.
  Una devolució anterior a la sortida es rebutja amb l'error del camp (FR-008).
- Tots dos formularis deshabiliten el botó d'enviament mentre es processa
  (defensa contra doble enviament; FR-020).

### Historial

- Taula semàntica (`table`/`thead`/`tbody`/`th scope="col"`) alimentada per
  `obtenirHistorial()`; les dates es mostren localitzades (`ca-ES`). En
  pantalles estretes el contenidor permet desplaçament horitzontal
  (`.taula-contenidor { overflow-x: auto }`) sense trencar el layout.

## Accessibilitat (constitució, principi IV)

- HTML5 semàntic: `header`, `main`, `section` amb `h2`, jerarquia de
  títols sense salts; llistes amb `article` o `ul/li` segons el cas.
- Tots els inputs amb `<label for>`; els errors de camp amb
  `aria-describedby` + `aria-invalid="true"` mentre duren; missatges
  d'èxit/error general a `#avisos[aria-live="polite"]`.
- Focus visible en tots els elements interactius (`:focus-visible` amb
  contorn suficient), ordre de tabulació = ordre visual, panells amb focus
  gestionat (vegeu l'apartat anterior).
- Contrast mínim 4.5:1 per a text normal (incloent les insignes d'estat,
  que a més porten text, no només color); àrees tàctils ≥ 44 px d'alçària.
- `prefers-reduced-motion`: sense animacions ni transicions.

## Responsive

- Base (mòbil): una columna; formularis a amplada completa; graella
  d'1 columna.
- ≥ 40rem (~640px): graella de 2 columnes; filtres en fila.
- ≥ 64rem (~1024px): graella de 3 columnes; contingut centrat amb amplada
  màxima (`max-width: 72rem`).
- Els botons d'acció de cada targeta ocupen sempre una fila d'accés còmode
  amb dit o ratolí.

## Flux d'estats de la capa UI (`js/app.js`)

- `filtres = { estat, categoria, cerca }`: estat dels filtres de l'inventari.
- `equipPerPrestar = { codi, nom } | null`: equip del panell de préstec obert.
- `prestecPerRetornar = { id, … } | null`: préstec del panell de devolució.
- Funcions de render: `renderitzarInventari()`, `renderitzarPrestats()`,
  `renderitzarHistorial()`, `renderitzarFiltreCategories()`; després de cada
  mutació reeixida es criden les que pertoquin i s'anuncia a `#avisos`.
- Una sola funció d'escapament HTML per a tot text d'usuari interpolat
  (vegeu `research.md`).
