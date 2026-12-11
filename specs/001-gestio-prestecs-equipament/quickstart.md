# Quickstart: validació manual de l'aplicació

Guia de proves manuals de la Gestió de Préstecs d'Equipament d'Aula. Cada
escenari comprova un comportament de l'`spec.md` (històries US1–US5,
FR-001…FR-020, SC-001…SC-006); el detall de dades i funcions és a
`data-model.md` i `contracts/`.

## Prerequisits i posada en marxa

- Un navegador modern (escriptori, tauleta o mòbil).
- Obrir `index.html` de l'arrel del projecte (doble clic al fitxer o
  «Obre amb»). **No cal servidor, instal·lacions ni connexió** (constitució,
  principis I, II i V).
- Les dades viuen a `localStorage` del navegador (`gpa_equips`,
  `gpa_prestecs`). Per començar de zero entre proves: DevTools →
  *Application → Local Storage* → eliminar les claus `gpa_*`, o bé a la
  consola: `localStorage.clear()` i recarregar.

Temps objectiu global: cada escenari d'alta/préstec/devolució s'ha de poder
completar en < 1 minut (SC-001, SC-002); la consulta d'estat, en < 10 s (SC-004).

## Escenaris de validació

### 1. Alta d'equip i estat inicial (US1 · FR-001, FR-003 · SC-001)

1. Omple el formulari d'«Alta d'equip» (p. ex. codi `PORT-01`, nom
   «Portàtil aula 3», categoria «Portàtil») i desa.
2. **Esperat**: l'equip apareix a l'Inventari amb distintiu «Disponible»;
   el formulari es neteja i s'anuncia l'èxit.

### 2. Codi duplicat rebutjat, incloses variants (US1 · FR-002 · SC-003)

1. Torna a donar d'alta un equip amb codi `PORT-01`.
2. **Esperat**: error clar al camp de codi («ja està en ús»); no es crea cap
   equip nou.
3. Repeteix amb `port-01` i amb ` PORT-01 ` (espais).
4. **Esperat**: ambdós són rebutjats com a duplicats (normalització).

### 3. Camps obligatoris buits: res es desa (FR-016)

1. Envia l'alta amb el nom buit (i, a part, amb el codi buit).
2. **Esperat**: missatges específics sota cada camp afectat; l'inventari no
   canvia. Repeteix el mateix exercici amb el formulari de préstec sense
   alumne/grup: el préstec no es crea i l'equip continua «Disponible».

### 4. Préstec d'un equip disponible (US2 · FR-004, FR-006 · SC-002)

1. A la targeta d'un equip «Disponible», clica «Prestar».
2. Indica alumne (p. ex. «Maria Ferrer»), grup («3r ESO B») i confirma
   (la sortida hi ve per defecte a l'hora actual).
3. **Esperat**: l'equip passa a «Prestat» a l'inventari, indica qui el té i
   des de quan, i apareix a «Préstecs actius» amb el temps transcorregut.

### 5. No es pot prestar un equip ja prestat (US2 · FR-005, FR-020 · SC-003)

1. Intenta prestar el mateix equip a un altre alumne (p. ex. doble clic
   ràpid al botó de confirmació).
2. **Esperat**: bloqueig amb missatge clar que indica qui el té; no es crea
   cap segon préstec actiu per a l'equip.

### 6. Devolució: equip lliure i historial (US3 · FR-007, FR-009 · SC-005)

1. A «Préstecs actius», clica «Retornar» i confirma la devolució (hora
   actual per defecte).
2. **Esperat**: l'equip torna a «Disponible» a l'inventari; el préstec
   complet (equip, alumne, grup, sortida, devolució) és a l'«Historial»;
   l'equip es pot tornar a prestar (escenari 4 de nou).

### 7. Devolució anterior a la sortida (US3 · FR-008 · SC-003)

1. Presta un equip i, en retornar, posa una hora anterior a la de sortida.
2. **Esperat**: error clar al camp de devolució; el préstec continua actiu
   i l'equip, «Prestat».

### 8. Consulta: qui té què (US4 · FR-010, FR-011 · SC-004)

1. Amb equips disponibles i prestats barrejats, consulta l'inventari i la
   secció «Préstecs actius».
2. **Esperat**: en < 10 s s'identifica què hi ha lliure i, de cada prestat,
   l'alumne, el grup, la sortida i el temps transcorregut.

### 9. Filtres i cerca (US4 · FR-012)

1. Filtra per estat «Prestat», després per categoria (p. ex. «Placa Arduino»).
2. Cerca per fragment de codi (`PORT`) i de nom (`cable`).
3. **Esperat**: la graella mostra només coincidències; amb un filtre sense
   resultats, es mostra l'estat buit amable (FR-019) i en netejar el filtre
   tot torna.

### 10. Baixa d'equip (US5 · FR-014, FR-015 · SC-003)

1. Intenta eliminar un equip amb préstec actiu.
2. **Esperat**: bloqueig amb missatge («està prestat a …»); l'equip roman.
3. Retorna'l i elimina'l ara.
4. **Esperat**: l'equip desapareix de l'inventari, però els seus préstecs
   retornats continuen visibles a l'«Historial» amb codi i descripció.

### 11. Persistència entre sessions (FR-018 · SC-006)

1. Amb equips, un préstec actiu i historial creats, tanca la pestanya/
   navegador i torna a obrir `index.html`.
2. **Esperat**: inventari, préstec actiu i historial són intactes, sense
   iniciar sessió.

### 12. Recuperació davant dades corruptes (cas límit; constitució)

1. A la consola del navegador: `localStorage.setItem('gpa_equips', '{corrupt')`
   i recarrega.
2. **Esperat**: l'aplicació s'obre amb un inventari buit vàlid (amb estat
   buit amable), sense errors visibles; les altres funcionalitats operen.

### 13. Responsive i teclat (constitució, principi IV)

1. Amb les DevTools en mode dispositiu (mòbil ~390 px), recorre tot el flux
   (alta → préstec → devolució): graella a 1 columna, sense desbordaments.
2. Sense ratolí, completa el mateix flux només amb `Tab`/`Enter`/`Espai`:
   focus sempre visible, panells amb focus gestionat, botons operables.

## Comprovacions ràpides a la consola (capa de dades)

Amb l'aplicació oberta, `js/storage.js` és inspeccionable des de la consola
(no forma part de la UI habitual; útil per evidenciar els contractes de
`contracts/storage.md`):

```js
afegirEquip({ codi: 'port-99', nom: 'Portàtil prova', categoria: 'Portàtil' });
// → { ok: true, equip: { codi: 'PORT-99', … } }

afegirEquip({ codi: 'PORT-99', nom: 'Duplicat', categoria: 'Portàtil' });
// → { ok: false, errors: { codi: 'El codi PORT-99 ja està en ús. …' } }

obtenirEquipsAmbEstat({ estat: 'Disponible' });
// → equips lliures amb estat derivat i prestecActiu: null

registrarPrestec({ equipCodi: 'PORT-99', alumneNom: 'Prova', alumneGrup: 'Test' });
// → { ok: true, prestec: { id: 'p_…', devolucio: null, … } }

retornarPrestec(prestec.id);
// → { ok: true, prestec: { …, devolucio: '<ISO>' } }
```

Opcionalment, per inspeccionar el JSON desat: 
`JSON.parse(localStorage.getItem('gpa_equips'))` i
`JSON.parse(localStorage.getItem('gpa_prestecs'))` — han de coincidir amb
les formes exactes de `data-model.md`.

## Resultat esperat global

Tots els escenaris 1–13 passen i els 6 criteris d'èxit de l'spec
(SC-001…SC-006) es compleixen: cicle d'alta/préstec/devolució en < 1 minut
per acció, 0 estats inconsistents assolibles, consulta d'estat en < 10 s,
historial complet i persistència total entre sessions al mateix dispositiu.
