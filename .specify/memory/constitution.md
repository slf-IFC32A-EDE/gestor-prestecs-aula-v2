<!--
Sync Impact Report
==================
Version change: (esborrany sense ratificar) → 1.0.0
Bump rationale: Ratificació inicial. La constitució anterior era només
la plantilla sense omplir; aquesta és la primera versió ratificada.

Modified principles: Cap (ratificació inicial, sense principis anteriors)
Added sections:
  - Core Principles: I. Stack Tecnològic Estricte
  - Core Principles: II. Persistència al Navegador
  - Core Principles: III. Qualitat i Claredat del Codi
  - Core Principles: IV. Experiència d'Usuari
  - Core Principles: V. Restricció d'Abast
  - Restriccions Addicionals
  - Flux de Treball de Desenvolupament
Removed sections: Cap
Templates requiring updates: Cap (els templates dependents llegeixen la
constitució en temps d'execució)
Follow-up TODOs: Cap
-->

# Gestor de Préstecs d'Aula Constitution

## Core Principles

### I. Stack Tecnològic Estricte

El projecte MUST utilitzar únicament tecnologies web estàndard sense
dependències externes:

- HTML5 semàntic per a l'estructura.
- CSS3 modern per als estils (sense frameworks externs com Bootstrap
  o Tailwind).
- JavaScript Vanilla ES6+ per a la lògica (sense llibreries com
  jQuery, React o Vue).

Rationale: Aquesta restricció garanteix que el projecte sigui portàtil,
lleuger i sense necessitat d'eines de compilació. Qualsevol persona pot
obrir els fitxers directament al navegador sense instal·lar res.

### II. Persistència al Navegador

Totes les dades MUST persistir exclusivament al navegador mitjançant
`localStorage`. Està prohibit l'ús de backend, servidors, bases de
dades externes o serveis al núvol.

Rationale: La persistència local simplifica el desplegament (fitxers
estàtics), elimina costos d'infraestructura i garanteix la privadesa
de les dades, que romanen dins del navegador de cada usuari.

### III. Qualitat i Claredat del Codi

El codi MUST ser modular, llegible i mantenible:

- Separació estricta de responsabilitats: estructura (HTML),
  presentació (CSS) i lògica/dades (JS) en fitxers separats.
- Noms de variables i funcions descriptius que reflecteixin la seva
  finalitat.
- Funcions petites, amb una única responsabilitat i reutilitzables.

Rationale: La claredat del codi redueix els errors, facilita la
col·laboració i permet que altres persones entenguin i modifiquin el
projecte sense documentació addicional.

### IV. Experiència d'Usuari

La interfície MUST ser neta, accessible i responsiva:

- Disseny responsiu que s'adapti a escriptori, tauleta i mòbil.
- Accessibilitat: contrast suficient, navegació per teclat, etiquetes
  semàntiques i compatibilitat amb lectors de pantalla.
- Validació clara d'errors abans de desar cap dada: cada missatge ha
  d'indicar què ha fallat i com corregir-ho.

Rationale: Una bona experiència d'usuari redueix els errors d'entrada
de dades, especialment en entorns educatius on els usuaris tenen
nivells tècnics diversos.

### V. Restricció d'Abast

Està PROHIBIDA la instal·lació o inclusió de llibreries, frameworks o
dependències de tercers (incloent, però no limitant-se a, React, Vue,
Angular, Bootstrap, Tailwind CSS, jQuery o Lodash). El projecte MUST
funcionar obrint `index.html` directament al navegador, sense passos
de build ni gestors de paquets.

Rationale: Aquesta restricció manté el projecte senzill, sense
dependències que puguin quedar obsoletes o vulnerables, i alineat amb
l'objectiu educatiu d'aprendre les tecnologies web fonamentals.

## Restriccions Addicionals

- Les claus de `localStorage` MUST seguir una convenció de noms
  consistent (per exemple, el prefix `gpa_` seguit del nom de
  l'entitat) per evitar col·lisions amb altres aplicacions del mateix
  origen.
- Les dades desades a `localStorage` MUST ser validades en carregar-
  les: si el contingut és invàlid o corrupte, l'aplicació MUST
  recuperar-se amb un estat buit vàlid en lloc de fallar.
- Qualsevol funcionalitat que superi les capacitats de
  `localStorage` (~5 MB) o que requereixi sincronització entre
  usuaris o dispositius MUST ser proposada com a esmena
  constitucional abans d'implementar-se.

## Flux de Treball de Desenvolupament

- Cada canvi MUST mantenir els fitxers HTML, CSS i JS separats; mai
  s'han de barrejar estils en línia dins de l'HTML ni lògica en
  atributs `onclick`.
- Abans de desar qualsevol dada nova, s'ha de validar l'entrada de
  l'usuari i mostrar missatges d'error clars i accionables.
- Les revisions de codi MUST verificar el compliment dels cinc
  principis nuclears; qualsevol desviació requereix justificació
  documentada o una esmena constitucional aprovada.

## Governance

Aquesta constitució és la norma suprema del projecte i preval sobre
qualsevol altra pràctica o documentació. Totes les especificacions,
propostes i implementacions MUST complir aquests principis.

**Procediment d'esmena:**

1. Qualsevol canvi als principis nuclears requereix una proposta
   documentada que expliqui la motivació i l'impacte.
2. Les esmenes s'apliquen actualitzant aquest fitxer i incrementant
   el número de versió segons la política de versionament semàntic:
   - **MAJOR** (X.0.0): eliminació o redefinició incompatible d'un
     principi.
   - **MINOR** (x.Y.0): nou principi o secció afegida, o ampliació
     material de l'abast d'un principi existent.
   - **PATCH** (x.y.Z): aclariments, correccions de redacció o
     refinaments no semàntics.
3. La data de ratificació roman immutable; la data de l'última
   esmena s'actualitza amb cada canvi aprovat.

**Revisió de compliment:** Cada pull request o revisió de codi MUST
verificar el compliment amb aquesta constitució. La complexitat que
no estigui justificada per aquests principis MUST ser rebutjada.

**Version**: 1.0.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11
