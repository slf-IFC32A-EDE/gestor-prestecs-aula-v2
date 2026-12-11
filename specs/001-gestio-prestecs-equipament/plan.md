# Pla d'implementació: Gestió de Préstecs d'Equipament d'Aula

**Branch**: `001-gestio-prestecs-equipament` | **Date**: 2026-12-11 | **Spec**: [spec.md](./spec.md)

**Note**: This template is filled in by the `/speckit.plan` command; its definition describes the execution workflow.

## Summary

Implementar l'aplicació completa de gestió de préstecs d'equipament d'aula
(especificació `spec.md`, històries US1–US5) com a aplicació web estàtica
monopàgina, d'acord amb la constitució v1.0.0: HTML5 semàntic, CSS3 modern i
JavaScript Vanilla ES6+, persistència 100% local amb `localStorage` i zero
dependències de tercers.

Enfocament tècnic:

- **Estructura de fitxers** (demanada explícitament): `index.html` (estructura
  semàntica i seccions), `css/styles.css` (presentació responsiva i accessible),
  `js/storage.js` (capa de dades i validació, sense DOM) i `js/app.js` (UI:
  renderitzat i esdeveniments).
- **Dades**: dues claus de `localStorage` amb JSON — `gpa_equips` i
  `gpa_prestecs` — detallades a `data-model.md`; l'estat d'un equip
  ("Disponible"/"Prestat") és **derivat** de l'existència d'un préstec actiu,
  mai desat (font única de veritat: els préstecs).
- **Contractes**: capa de dades amb funcions `afegirEquip`, `registrarPrestec`,
  `retornarPrestec`, `eliminarEquip` i consultes, amb resultats
  `{ ok, errors }` i validació prèvia a qualsevol desament — vegeu
  `contracts/storage.md`. Contracte d'interfície (seccions, formularis,
  targetes/taules, accessibilitat, responsive) a `contracts/ui.md`.
- **Proves**: estratègia manual guiada a `quickstart.md` (escenaris de
  validació per a cada història/criteri d'èxit + comprovacions a la consola
  de la capa de dades), sense frameworks de proves per prohibició
  constitucional (principi V).

## Technical Context

**Language/Version**: HTML5 semàntic, CSS3 modern, JavaScript Vanilla ES6+
(ECMAScript 2020); sense pas de build ni transpilació (constitució, principi I).

**Primary Dependencies**: Cap. Zero llibreries, frameworks o CDN de tercers
(constitució, principi V). L'aplicació ha de funcionar obrint `index.html`
directament al navegador.

**Storage**: `localStorage` del navegador únicament (sense backend ni bases
de dades externes; constitució, principi II). Dues claus amb prefix `gpa_`:
`gpa_equips` (array JSON d'equips) i `gpa_prestecs` (array JSON de préstecs);
detall a `data-model.md`.

**Testing**: Proves manuals guiades (`quickstart.md`) que mapegen cada
escenari d'acceptació i criteri d'èxit a passos verificables, més
comprovacions ràpides a la consola sobre `js/storage.js`. No s'usen
frameworks de proves automatitzats (prohibits per la constitució, principi V;
a més, el projecte es defineix explícitament amb estratègia de proves manuals).

**Target Platform**: Navegadors moderns d'escriptori, tauleta i mòbil;
interfície responsiva i accessible (constitució, principi IV).

**Project Type**: Aplicació web estàtica monopàgina (single-page app sense
servidor, sense build, sense xarxa).

**Performance Goals**: Renderitzat immediat en fluix local per a un inventari
d'aula (fins a ~500 equips): llistes completes en < 100 ms un cop oberta la
pàgina, sense esperes perceptibles en ordinadors d'aula habituals.

**Constraints**:

- Sense connexió a internet, comptes ni sincronització entre dispositius;
  les dades viuen només al navegador de l'operador (FR-018, SC-006).
- Quota de `localStorage` (~5 MB per origen): suficient de sobres per a
  inventaris d'aula; qualsevol necessitat superior requeriria esmena
  constitucional (constitució, Restriccions Addicionals).
- Validació completa de camps obligatoris (i de coherència de dates)
  **abans** de desar cap dada, amb missatges d'error clars (FR-008, FR-016;
  constitució, principi IV).
- Recuperació davant dades locals corruptes: obrir amb estat buit vàlid en
  lloc de fallar (constitució, Restriccions Addicionals; cas límit de l'spec).
- L'estructura HTML/CSS/JS ha de mantenir la separació estricta de fitxers
  (constitució, principi III): mai estils en línia ni lògica a atributs
  `onclick`.

**Scale/Scope**: Una aula o gabinet: un operador, un dispositiu/navegador,
desenes o centenars d'equips i préstecs; sense usuaris concurrents ni
volums massius.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Verificació prèvia (Fase 0) contra `.specify/memory/constitution.md` v1.0.0:

| Principi / restricció | Compliment previst | Resultat |
|---|---|---|
| I. Stack tecnològic estricte | HTML5 semàntic + CSS3 modern + JS Vanilla ES6+, sense frameworks ni build | **PASS** |
| II. Persistència al navegador | 100% `localStorage`, sense backend ni serveis externs; claus `gpa_equips` / `gpa_prestecs` | **PASS** |
| III. Qualitat i claredat | Fitxers separats (`index.html`, `css/styles.css`, `js/storage.js`, `js/app.js`); noms catalans descriptius; `storage.js` sense DOM, `app.js` només UI | **PASS** |
| IV. Experiència d'usuari | Responsive, accessible (semàntica, etiquetes, focus, contrast), validació prèvia a desar (FR-016) | **PASS** |
| V. Restricció d'abast | Zero dependències de tercers; cap gestor de paquets; obrir `index.html` és suficient | **PASS** |
| Restriccions addicionals | Prefix `gpa_` a les claus; recuperació amb estat buit vàlid si les dades són corruptes; sense funcionalitats que superin `localStorage` ni sincronització (fora d'abast de l'spec) | **PASS** |

**Gate Fase 0: PASS** — no hi ha violacions; es pot continuar amb la recerca.

Re-verificació després del disseny (Fase 1): els artefactes generats
(`research.md`, `data-model.md`, `contracts/storage.md`, `contracts/ui.md`,
`quickstart.md`) mantenen tots els punts anteriors: el model JSON exacte,
els contractes de funcions, el disseny d'interfície i l'estratègia de proves
manuals no introdueixen cap tecnologia, dependència ni persistència fora de
la constitució. **Gate Fase 1: PASS**.

## Project Structure

### Documentation (this feature)

```text
specs/001-gestio-prestecs-equipament/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/
│   ├── storage.md       # Contracte de la capa de dades i validació (js/storage.js)
│   └── ui.md            # Contracte d'interfície (index.html + js/app.js)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

```text
gestor-prestecs-aula-v2/            # Arrel del projecte
├── index.html                      # Estructura semàntica: capçalera, alta d'equip,
│                                   # inventari amb filtres, préstecs actius, historial
├── css/
│   └── styles.css                  # Presentació: layout responsiu, targetes, taules,
│                                   # estats, focus visible, contrast accessible
├── js/
│   ├── storage.js                  # Dades + validació (sense DOM): claus gpa_*,
│   │                               # afegirEquip, registrarPrestec, retornarPrestec,
│   │                               # eliminarEquip, consultes i recuperació segura
│   └── app.js                      # UI: renderitzat, esdeveniments, filtres,
│                                   # formularis de préstec/devolució, missatges
└── specs/
    └── 001-gestio-prestecs-equipament/   # Documentació (aquest pla i artefactes)
```

**Structure Decision**: S'adopta exactament l'estructura a 4 fitxers demanada,
d'acord amb el principi III (separació estricta): `index.html` només conté
estructura i contingut, `css/styles.css` només presentació, `js/storage.js`
concentra tota la lògica de dades i validació sense tocar el DOM (provable a
la consola), i `js/app.js` només pinta la interfície i tradueix accions
d'usuari a crides a `storage.js`. No existeixen cap carpeta `src/`, backend,
ni eines de build.

### Disseny d'interfície (resum)

Detall complet a `contracts/ui.md`. En resum, la pàgina única conté:

- **Capçalera**: títol de l'aplicació i context breu.
- **Secció «Alta d'equip»**: formulari amb codi, nom/descripció i categoria
  (selector amb les categories de l'spec + opció «Altre» de text lliure),
  amb errors per camp abans de desar.
- **Secció «Inventari»**: filtres per estat i categoria + cerca per codi/nom;
  equips en **targetes** amb codi, nom, categoria i distintiu d'estat
  («Disponible»/«Prestat»), i accions «Prestar» i «Eliminar» (l'eliminació
  amb préstec actiu es bloqueja amb missatge, FR-014).
- **Formulari de préstec** (panell contextual en triar un equip disponible):
  resum de l'equip, nom de l'alumne, grup/curs i data/hora de sortida
  (per defecte, l'actual).
- **Secció «Préstecs actius»**: targetes dels equips prestats amb qui els té,
  grup/curs, sortida, temps transcorregut i acció «Retornar», que obre el
  **formulari de devolució** amb la data/hora de retorn.
- **Secció «Historial»**: **taula** de préstecs retornats (equip, alumne,
  grup/curs, sortida, devolució), amb estat buit amable (FR-019).
- **Accessibilitat i responsive**: HTML semàntic (`header`/`main`/`section`),
  etiquetes associades, regió `aria-live` d'estat, errors associats als camps
  amb `aria-describedby`, focus visible, navegació completa per teclat,
  graella de targetes d'1 columna en mòbil a 2–3 columnes en escriptori.

### Estratègia de proves manuals (resum)

Detall pas a pas a `quickstart.md`. Cada història d'usuari i criteri d'èxit
de l'spec es valida manualment obrint `index.html`: escenaris d'alta/préstec/
devolució, bloquejos de les regles de negoci, filtres i historial, persistència
entre sessions, recuperació amb dades corruptes i comprovacions responsive/
de teclat. Comprovacions addicionals ràpides a la consola del navegador sobre
les funcions de `js/storage.js` segons `contracts/storage.md`. No hi ha tests
automatitzats perquè la constitució (principi V) prohibeix dependències i
build; l'estratègia manual és un requisit explícit per a aquest pla.

## Complexity Tracking

Sense violacions de la constitució detectades en cap de les dues portes
(Fase 0 i Fase 1): la taula de justificació no s'omple.
