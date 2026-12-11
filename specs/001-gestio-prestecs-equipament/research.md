# Research: Gestió de Préstecs d'Equipament d'Aula

Decisions tècniques de la Fase 0. La constitució v1.0.0 dicta completament el
stack (HTML5/CSS3/JS Vanilla ES6+, `localStorage`, zero dependències), de
manera que no hi ha opcions de tecnologia obertes; aquest document resol les
decisions de disseny que se'n deriven.

## Decision: Esquema de `localStorage` — una clau per entitat

- **Decision**: Dues claus amb arrays JSON: `gpa_equips` (equips) i
  `gpa_prestecs` (préstecs). Cada operació carrega l'array corresponent,
  el modifica en memòria i el torna a desar serialitzat amb `JSON.stringify`.
- **Rationale**: Reflecteix les dues entitats de l'spec i la convenció de
  noms de la constitució (`gpa_` + entitat). Depurar o inspeccionar les dades
  a DevTools és immediat. Com que l'estat és derivat (vegeu la decisió
  següent), cap operació crítica necessita escriptures coherents a les dues
  claus alhora.
- **Alternatives considered**:
  - Una sola clau `gpa_dades` amb `{ equips, prestecs }`: també viable i
    atòmica, però menys alineada amb la convenció per entitat i més feixuga
    d'inspeccionar; rebutjada.
  - Una clau per equip (`gpa_equip_PORT-01`): rebutjada — enumerar claus és
    costós i fràgil, i multiplica el risc de col·lisions.

## Decision: Estat derivat, mai desat

- **Decision**: Ni l'equip desa el seu estat, ni el préstec desa "actiu/
  retornat" com a camp propi. Un equip està "Prestat" si i només si existeix
  un préstec amb el seu `equipCodi` i `devolucio === null`; en cas contrari
  està "Disponible". Un préstec és actiu si `devolucio === null`.
- **Rationale**: Font única de veritat (la llista de préstecs). Fa impossible
  l'estat inconsistent "equip prestat però sense préstec actiu" (FR-020,
  SC-003) i elimina una classe sencera d'errors de sincronització entre
  claus. Habilita a més que en eliminar un equip calgui escriure només
  `gpa_equips`, mentre l'historial a `gpa_prestecs` queda intacte (FR-015).
- **Alternatives considered**:
  - Desar el camp `estat` a cada equip i actualitzar-lo en prestar/retornar:
    rebutjada — doble font de veritat, deriva fàcilment, i una fallada a
    mig camí deixaria l'inventari inconsistent.

## Decision: Identificadors de préstec generats al client

- **Decision**: Cada préstec desa un `id` de text amb forma
  `p_<base36(Date.now())>_<base36(aleatori)>`, per exemple
  `"p_m3x9k2_8f3ka1"`. El codi d'equip (numant) fa d'identificador natural
  de l'equip; no cal cap altre identificador.
- **Rationale**: Unicitat suficient en un sol dispositiu sense servidor; no
  depèn d'APIs de context segur. `crypto.randomUUID()` s'ha descartat perquè
  no està garantit en obrir l'aplicació des de `file://`.
- **Alternatives considered**:
  - Només `Date.now().toString()`: rebutjada — dos préstecs registrats en el
    mateix mil·lissegon (doble enviament ràpid) col·lidirien.
  - Comptador incremental desat: rebutjada — estat addicional a mantenir i
    sincronitzar sense cap avantatge pràctic en aquest abast.

## Decision: Dates en ISO 8601, presentació localizada

- **Decision**: `sortida` i `devolucio` es desen sempre com a cadenes ISO 8601
  UTC (`new Date(...).toISOString()`). La UI les mostra amb
  `toLocaleString('ca-ES', {...})` i omple els inputs `datetime-local` amb
  l'hora local actual; en desar, el valor de l'input es conversió a ISO.
- **Rationale**: Format inequívoc, ordenable lexicogràficament i independent
  de la configuració regional; els temps transcorregut (FR-011) es calculen
  a partir de `Date.parse` sense ambigüitats.
- **Alternatives considered**:
  - Desar el text literal de l'input (`2026-12-11T09:05`): rebutjada —
    sense zona horària, ambigua en mostrar-la en un altre context, i obliga
    a conversions ad hoc en cada càlcul.

## Decision: Normalització de codis d'equip

- **Decision**: El codi es desa normalitzat amb `trim().toUpperCase()` i la
  unicitat es comprova comparant codis ja normalitzats (FR-002). L'exemple
  de l'spec, `PORT-01`, és la forma canònica.
- **Rationale**: Unicitat determinista i missatges d'error simples
  ("el codi PORT-01 ja existeix"); variants tipus `"port-01"` o `" PORT-01 "`
  es resolen en un sol punt.
- **Alternatives considered**:
  - Conservar el cas original i comparar ignorant-lo: rebutjada — permet
    codis visualment duplicats (`PORT-01` i `port-01`) que confonen en
    inventari i en les claus de cerca.

## Decision: Capa de dades pura amb resultats `{ ok, errors }`

- **Decision**: `js/storage.js` no toca mai el DOM. Les funcions de mutació
  retornen `{ ok: true, ... }` o `{ ok: false, errors: { camp: missatge } }`
  amb missatges en català ja preparats per mostrar. `js/app.js` crida aquestes
  funcions i pinta el resultat (errors associats als camps, renders, focus).
- **Rationale**: Separació estricta HTML/CSS/JS demanada pel principi III;
  validació completa en un sol lloc abans de desar (FR-016); la capa sencera
  és provable manualment des de la consola del navegador sense UI
  (`contracts/storage.md`), un avantatge clau atès que no hi ha framework
  de proves (principi V).
- **Alternatives considered**:
  - Llançar excepcions per a errors de validació: rebutjada — amb els errors
    d'usuari normals (codi duplicat, camps buits) el flux amb resultats és
    més directe, llegible i fàcil d'evidenciar a la UI.
  - Validació repartida entre UI i dades: rebutjada — duplicaria regles i
    arriscaria desaments sense validar si la UI canvia.

## Decision: Renderitzat amb plantilles escapades i delegació d'esdeveniments

- **Decision**: `js/app.js` genera el HTML de les llistes amb literals de
  plantilles, escapant sistemàticament tot text d'usuari
  (`& < > " '` → entitats) abans d'interpolar-lo, i utilitza delegació
  d'esdeveniments (`click`/`submit`/`input`) sobre contenidors estables.
  Després de cada mutació reeixida es torna a renderitzar la zona afectada.
- **Rationale**: Per a l'escala d'aula (centenars d'ítems) el re-render
  complet és instantani i molt més llegible/maintenible que la manipulació
  nodal fina; l'escapament manté les dades estrictament com a text encara
  que un nom o descripció continguin caràcters HTML.
- **Alternatives considered**:
  - Construcció node a node amb `createElement`: rebutjada — molt més
    verbosa per a targetes/taules, sense guanys a aquesta escala.
  - Llibreries/frameworks de renderitzat: prohibits per la constitució
    (principi V).

## Decision: Categories predefinides amb extensió "Altre"

- **Decision**: `js/storage.js` exporta la constant
  `CATEGORIES = ['Portàtil', 'Cable HDMI', 'Placa Arduino', 'Adaptador']`.
  La UI ofereix aquestes quatre més "Altre"; en triar "Altre" l'operador
  escriu la categoria, que es desa com a text (amb `trim()`). Els filtres
  ofereixen "Totes" més les categories presents als equips desats.
- **Rationale**: Implementa el supòsit documentat de l'spec (categories dels
  exemples + extensió), manté consistència per filtrar (FR-012) sense
  bloquejar equips nous.
- **Alternatives considered**:
  - Llista tancada sense "Altre": rebutjada — rígida davant equipament no
    previst (pissarra digital, accessoris, etc.).
  - Text lliure sempre: rebutjada — deriva en inconsistències
    ("portatil" vs "Portàtil") que trenquen el filtratge per categoria.

## Decision: Recuperació segura davant dades corruptes

- **Decision**: Tota lectura passa per un helper intern que fa
  `JSON.parse` en `try/catch`, exigeix un array i retorna `[]` si la
  clau no existeix, és buida o el contingut no és vàlid (amb `console.warn`).
  Les lectures presumen parelles ben formades perquè totes les escriptures
  passen per les funcions de `storage.js`.
- **Rationale**: Exigència explícita de la constitució (Restriccions
  Addicionals) i cas límit de l'spec: l'aplicació s'ha d'obrir amb un estat
  buit vàlid en lloc de fallar.
- **Alternatives considered**:
  - Propagar el `SyntaxError`: rebutjàda — deixaria l'aplicació inusable
    amb dades locals danyades, exactament el que la constitució prohibeix.

## Decision: Estratègia de proves manuals guiades

- **Decision**: Sense framework de tests automatitzats. La validació es fa
  amb `quickstart.md`: escenaris manuals pas a pas que mapegen històries,
  FR i SC, més fumades ràpides a la consola sobre els contractes de
  `storage.js` i comprovacions de persistència, corrupció de dades,
  responsive i navegació per teclat.
- **Rationale**: La constitució (principi V) prohibeix dependències i build,
  i l'enunciat del pla demana explícitament estratègia de proves manuals.
  A aquesta escala, escenaris manuals ben especificats cobreixen totes les
  regles de negoci (unicitat, prestat/duplicat, bloquejos) amb evidència
  reproducible.
- **Alternatives considered**:
  - Instal·lar un runner de tests (Vitest/Jest): rebutjàda — viola el
    principi V i afegeix tooling que l'aplicació no pot necessitar.
