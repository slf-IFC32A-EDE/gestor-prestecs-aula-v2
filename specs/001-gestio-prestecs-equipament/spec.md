# Especificació funcional: Gestió de Préstecs d'Equipament d'Aula

**Feature Branch**: `001-gestio-prestecs-equipament`

**Created**: 2026-12-11

**Status**: Draft

**Input**: Descripció de l'usuari: "Crea l'especificació funcional per a una
aplicació de Gestió de Préstecs d'Equipament d'Aula (portàtils, cables HDMI,
plaques Arduino, adaptadors), amb gestió d'inventari, registre de préstecs,
devolució d'equips i consulta/filtratge, incloent les regles de negoci de codi
únic, no prestar un equip ja prestat i no eliminar un equip amb préstec actiu."

## Escenaris d'usuari i proves *(obligatori)*

### Història d'usuari 1 - Alta d'equips a l'inventari (Priority: P1)

Com a persona encarregada del material de l'aula, puc donar d'alta nous
equips a l'inventari indicant un codi identificador únic (per exemple,
"PORT-01"), un nom o descripció i una categoria. Cada equip nou comença en
estat "Disponible". Si el codi ja existeix, el sistema rebutja l'alta amb un
missatge clar i no desa res.

**Per què aquesta prioritat**: Sense inventari no hi ha res a prestar. És el
fonament de tot el flux i habilita la resta d'històries.

**Prova independent**: Es pot provar completament donant d'alta diversos
equips (un de cada categoria/exemple) i comprovant que apareixen com a
"Disponible"; i intentant registrar un codi duplicat i comprovant que es
rebutja sense crear cap equip nou.

**Escenaris d'acceptació**:

1. **Donat** que l'inventari no conté cap equip amb el codi "PORT-01",
   **Quan** registro un equip amb codi "PORT-01", nom "Portàtil aula 3" i
   categoria "Portàtil", **Aleshores** l'equip es desa i consta amb estat
   "Disponible".
2. **Donat** que ja existeix un equip amb el codi "PORT-01", **Quan** intento
   registrar un altre equip amb el mateix codi, **Aleshores** el sistema
   mostra un missatge clar que indica que el codi ja està en ús i no desa
   cap dada.
3. **Donat** el formulari d'alta, **Quan** envio l'alta amb algun camp
   obligatori buit (codi, nom/descripció o categoria), **Aleshores** el
   sistema assenyala els camps amb errors comprensibles i no desa l'equip.

---

### Història d'usuari 2 - Registre de préstec d'un equip (Priority: P1)

Com a persona encarregada del material, puc prestar un equip disponible a un
alumne indicant el seu nom, el grup/curs i la data i hora de sortida. En
registrar el préstec, l'equip passa automàticament a l'estat "Prestat". El
sistema impedeix prestar un equip que ja es troba prestat.

**Per què aquesta prioritat**: És l'acció central de l'aplicació: sense
préstec no hi ha valor. Depèn de la història 1 (cal tenir equips registrats).

**Prova independent**: Es pot provar donant d'alta un equip i prestant-lo a un
alumne de prova: l'equip ha de passar a "Prestat" i el préstec ha de constar
amb alumne, grup i hora de sortida. Tot seguit, intentar prestar el mateix
equip a un altre alumne ha de ser bloquejat.

**Escenaris d'acceptació**:

1. **Donat** un equip en estat "Disponible", **Quan** registro un préstec amb
   el nom de l'alumne, el grup/curs i la data i hora de sortida, **Aleshores**
   es crea el préstec actiu i l'equip passa a l'estat "Prestat".
2. **Donat** un equip en estat "Prestat", **Quan** intento registrar un nou
   préstec per a aquest equip, **Aleshores** el sistema ho bloqueja amb un
   missatge clar que indica que l'equip ja està prestat i no crea cap
   préstec.
3. **Donat** el formulari de préstec, **Quan** envio el préstec sense el nom
   de l'alumne o sense el grup/curs, **Aleshores** el sistema assenyala els
   errors i no desa el préstec; l'equip continua "Disponible".

---

### Història d'usuari 3 - Devolució d'un equip prestat (Priority: P1)

Com a persona encarregada del material, puc marcar un préstec actiu com a
retornat registrant la data i hora de devolució. En fer-ho, l'equip queda
alliberat i torna a l'estat "Disponible", i el préstec passa a formar part de
l'historial de préstecs retornats.

**Per què aquesta prioritat**: Completa el cicle de vida del préstec. Sense
devolució, els equips quedarien bloquejats com a prestats permanentment.

**Prova independent**: Es pot provar prestant un equip i després registrant
la seva devolució: l'equip torna a "Disponible", pot tornar-se a prestar, i
el préstec complet (sortida i devolució) apareix a l'historial.

**Escenaris d'acceptació**:

1. **Donat** un préstec actiu sobre un equip, **Quan** registro la devolució
   amb la seva data i hora, **Aleshores** el préstec consta com a retornat i
   l'equip torna a l'estat "Disponible".
2. **Donat** un equip retornat (estat "Disponible"), **Quan** registro un nou
   préstec per a un altre alumne, **Aleshores** el préstec es crea
   correctament i l'equip torna a "Prestat", sense alterar l'historial del
   préstec anterior.
3. **Donat** un préstec actiu, **Quan** intento registrar una devolució amb
   una data/hora anterior a la de sortida, **Aleshores** el sistema ho
   valida amb un missatge clar i no desa la devolució.

---

### Història d'usuari 4 - Consulta d'estat, filtratge i historial (Priority: P2)

Com a persona encarregada del material, puc veure d'un cop d'ull quins
equips estan disponibles i quins estan prestats (i qui els té), filtrar per
estat o categoria, cercar per codi o nom, i consultar l'historial complet de
préstecs retornats.

**Per què aquesta prioritat**: És essencial en el dia a dia ("què hi ha
lliure ara?", "qui té les plaques Arduino?"), però el cicle bàsic alta →
préstec → devolució (P1) ja entrega valor per si sol.

**Prova independent**: Amb un inventari amb equips disponibles i prestats,
es pot provar que les vistes mostren correctament cada estat, que els
prestats indiquen alumne, grup i hora de sortida, que els filtres i la
cerca redueixen la llista com s'espera, i que l'historial inclou tots els
préstecs retornats.

**Escenaris d'acceptació**:

1. **Donat** un inventari amb equips disponibles i prestats, **Quan**
   consulto la llista d'equips, **Aleshores** puc distingir immediatament
   quins estan "Disponible" i quins estan "Prestat".
2. **Donat** un equip prestat, **Quan** consulto la llista, **Aleshores**
   veig qui el té (nom de l'alumne i grup/curs) i des de quina data i hora
   el té.
3. **Donat** l'inventari, **Quan** filtro per una categoria o cerca per codi
   o nom, **Aleshores** la llista mostra només els equips que compleixen el
   filtre.
4. **Donat** préstecs ja retornats, **Quan** consulto l'historial,
   **Aleshores** veig cada préstec retornat amb l'equip, l'alumne, el
   grup/curs i les dates/hores de sortida i devolució.

---

### Història d'usuari 5 - Baixa d'un equip de l'inventari (Priority: P3)

Com a persona encarregada del material, puc eliminar de l'inventari un equip
que ja no es necessita, sempre que no tingui un préstec actiu sense retornar.
Els préstecs ja retornats d'aquell equip es conserven a l'historial.

**Per què aquesta prioritat**: És necessària per a la higiene de l'inventari
(equips trencats o retirats), però no bloqueja cap flux principal; per això
és P3.

**Prova independent**: Es pot provar intentant eliminar un equip amb préstec
actiu (ha de ser bloquejat) i eliminant un equip disponible amb préstecs
retornats (ha de desaparèixer de l'inventari, però els seus préstecs han de
continuar visibles a l'historial).

**Escenaris d'acceptació**:

1. **Donat** un equip amb un préstec actiu, **Quan** intento eliminar-lo de
   l'inventari, **Aleshores** el sistema ho bloqueja amb un missatge clar que
   indica que primer cal retornar l'equip.
2. **Donat** un equip sense préstec actiu (disponible, amb o sense préstecs
   retornats previs), **Quan** confirmo la seva eliminació, **Aleshores**
   l'equip desapareix de l'inventari i els seus préstecs retornats
   continuen a l'historial.

---

### Casos límit

- **Codi duplicat amb variants**: registrar "port-01" o " PORT-01 " quan ja
  existeix "PORT-01" es tracta com a duplicat (unicitat insensible a
  majúscules/minúscules i a espais extrems) i es rebutja.
- **Accions repetides**: fer doble clic o reenviar un préstec/devolució ja
  registrat no crea duplicats ni estats inconsistents; l'equip no pot tenir
  mai dos préstecs actius alhora.
- **Inventari buit / sense resultats**: sense equips registrats, o quan un
  filtre o cerca no troba res, el sistema mostra un missatge amable que ho
  indica (i com sortir-ne, per exemple netejant el filtre), en lloc d'una
  pantalla buida confusa.
- **Historial buit**: sense cap préstec retornat encara, la vista d'historial
  ho indica clarament.
- **Devolució anterior a la sortida**: una data/hora de devolució anterior a
  la de sortida es valida abans de desar i es rebutja amb un missatge clar.
- **Textos molt llargs**: noms d'alumnes, descripcions o grups/cursos llargs
  es mostren complets sense trencar la disposició de les llistes.
- **Dades conservades entre sessions**: en tancar i tornar a obrir
  l'aplicació en el mateix dispositiu/navegador, inventari, préstecs actius
  i historial hi són intactes, sense haver d'iniciar sessió.
- **Dades locals danyades**: si les dades desades al dispositiu resulten
  il·legibles, l'aplicació s'obre amb un estat buit vàlid en lloc de fallar.

## Requisits *(obligatori)*

### Requisits funcionals

- **FR-001**: El sistema MUST permetre registrar equips nous amb un codi
  identificador, un nom/descripció i una categoria.
- **FR-002**: El sistema MUST rebutjar qualsevol registre d'equip el codi del
  qual dupliqui un codi existent (comparació insensible a
  majúscules/minúscules i ignorant espais extrems), mostrar un missatge clar
  i no desar res.
- **FR-003**: Cada equip nou MUST començar en estat "Disponible".
- **FR-004**: El sistema MUST permetre prestar un equip "Disponible"
  registrant el nom de l'alumne, el grup/curs i la data i hora de sortida.
- **FR-005**: El sistema MUST impedir prestar un equip ja en estat "Prestat",
  mostrar un missatge clar i no crear cap préstec.
- **FR-006**: En registrar un préstec, l'estat de l'equip MUST passar
  automàticament a "Prestat".
- **FR-007**: El sistema MUST permetre marcar un préstec actiu com a retornat
  registrant la data i hora de devolució.
- **FR-008**: El sistema MUST rebutjar una devolució amb data/hora anterior a
  la sortida del préstec, mostrar un missatge clar i no desar res.
- **FR-009**: En retornar un préstec, l'equip MUST tornar automàticament a
  l'estat "Disponible" i el préstec MUST passar a formar part de l'historial
  de préstecs retornats.
- **FR-010**: El sistema MUST mostrar d'un cop d'ull quins equips estan
  disponibles.
- **FR-011**: El sistema MUST mostrar quins equips estan prestats, incloent
  qui els té (nom de l'alumne i grup/curs), des de quan (data i hora de
  sortida) i quant de temps fa que estan prestats.
- **FR-012**: El sistema MUST permetre filtrar la llista d'equips per estat i
  per categoria, i cercar per codi o per nom/descripció.
- **FR-013**: El sistema MUST presentar l'historial de préstecs retornats,
  incloent per a cadascun l'equip, l'alumne (nom i grup/curs) i les
  dates/hores de sortida i devolució.
- **FR-014**: El sistema MUST permetre eliminar equips de l'inventari només
  quan no tenen cap préstec actiu; si existeix un préstec actiu, l'eliminació
  MUST ser bloquejada amb un missatge clar.
- **FR-015**: En eliminar un equip, els seus préstecs ja retornats MUST
  continuar disponibles a l'historial (conservant el codi i la descripció de
  l'equip tal com eren en el moment de cada préstec).
- **FR-016**: El sistema MUST validar tots els camps obligatoris abans de
  desar cap dada (codi, nom/descripció i categoria de l'equip; nom de
  l'alumne i grup/curs del préstec; i els camps de data/hora quan
  corresponguin), mostrar missatges d'error clars i específics per camp, i
  no desar res si la validació falla.
- **FR-017**: Les dates/hores de sortida i de devolució MUST omplir-se per
  defecte amb la data i l'hora actuals, sense deixar de ser editables per
  l'operador.
- **FR-018**: Totes les dades d'inventari, préstecs actius i historial MUST
  continuar disponibles en sessions posteriors en el mateix
  dispositiu/navegador, sense necessitat de compte ni d'inici de sessió.
- **FR-019**: Quan no hi hagi equips, cap resultat coincident amb un filtre/
  cerca o cap préstec retornat, el sistema MUST mostrar un missatge d'estat
  buit amable que expliqui la situació.
- **FR-020**: Un equip MUST no tenir mai més d'un préstec actiu alhora, ni
  tan sols davant d'enviaments repetits o dobles de les accions de préstec i
  devolució.

### Entitats clau

- **Equip**: Un article de l'inventari (portàtil, cable HDMI, placa Arduino,
  adaptador, etc.). Atributs clau: codi identificador únic, nom/descripció,
  categoria i estat ("Disponible" o "Prestat", derivat de si té un préstec
  actiu). Un equip té com a màxim un préstec actiu i pot tenir molts
  préstecs retornats al llarg del temps.
- **Préstec**: El registre d'una cessió d'un equip a un alumne. Atributs
  clau: equip (amb el seu codi i descripció en el moment del préstec), nom
  de l'alumne, grup/curs, data i hora de sortida i data i hora de devolució
  (buida mentre el préstec és actiu). Queda en estat "actiu" fins que es
  registra la devolució, i després forma part de l'historial.

## Criteris d'èxit *(obligatori)*

### Resultats mesurables

- **SC-001**: Una persona encarregada del material pot donar d'alta un equip
  complet en menys d'1 minut.
- **SC-002**: El registre d'un préstec (triar l'equip, indicar alumne i grup)
  es completa en menys d'1 minut.
- **SC-003**: El 100% dels intents invàlids (codi duplicat, préstec d'un equip
  prestat, baixa d'un equip amb préstec actiu, devolució anterior a la
  sortida) són bloquejats amb un missatge clar; mai no s'assoleix un estat
  inconsistent (per exemple, un equip amb dos préstecs actius).
- **SC-004**: Identificar quins equips estan disponibles, quins estan
  prestats i qui té cadascun requereix menys de 10 segons de consulta, sense
  recórrer a registres externs (paper, fulls de càlcul).
- **SC-005**: L'historial mostra el 100% dels préstecs retornats amb
  l'equip, l'alumne i les dates/hores de sortida i devolució.
- **SC-006**: En tancar i reobrir l'aplicació al mateix dispositiu, el 100%
  de les dades (inventari, préstecs actius i historial) hi són intactes,
  sense pèrdues.

## Supòsits

- **Operador únic**: l'aplicació l'utilitza una sola persona a la vegada
  (docent o encarregat/ada del material) en un ordinador/dispositiu de
  l'aula. No hi ha comptes d'usuari ni perfils diferenciats.
- **Dades locals al dispositiu**: inventari, préstecs i historial viuen
  únicament al dispositiu/navegador de l'operador (d'acord amb la
  constitució del projecte). No cal connexió a internet ni sincronització
  entre dispositius; en conseqüència, les dades són pròpies de cada
  dispositiu.
- **Categories predefinides amb extensió**: el sistema ofereix les
  categories dels exemples (Portàtil, Cable HDMI, Placa Arduino, Adaptador)
  i una opció "Altre" de text lliure per a equips de categories no previstes.
- **Alumne com a text lliure**: cada préstec registra el nom de l'alumne i
  el seu grup/curs com a text; no existeix un registre separat d'alumnes.
- **Dates i hores**: la sortida i la devolució s'omplen per defecte amb el
  moment actual i l'operador les pot ajustar.
- **Codis d'equip**: text no buit; la unicitat s'avalua ignorant
  majúscules/minúscules i espais extrems (exemple: "PORT-01" i "port-01"
  són el mateix codi).
- **Conservació de l'historial en baixar un equip**: els préstecs retornats
  d'un equip eliminat es mantenen a l'historial amb el codi i la descripció
  que tenien en el moment de cada préstec.
- **Fora d'abast d'aquesta versió**: editar les dades d'un equip ja
  registrat, terminis màxims de préstec i avisos de retard, reserves
  anticipades, registre d'alumnes, comptes d'usuari i sincronització entre
  dispositius/persones.
- **Idioma**: la interfície és en català.
- **Restriccions tecnològiques**: les restriccions de stack i persistència
  del projecte es regeixen per la constitució i s'apliquen a la fase de
  planificació; aquesta especificació descriu únicament el comportament
  observable per a l'usuari.
