# Activitat: Introducció a les interfícies amb `Atacable`

Activitat pràctica guiada per entendre la diferència entre **herència** i **interfícies** dins del projecte de personatges.

---

## Contextualització

Fins ara heu treballat el projecte utilitzant una jerarquia de classes basada en `Personatge` i les seves subclasses (`Guerrer`, `Mag`, `Arquer`). Aquest disseny és útil perquè permet compartir atributs i comportaments comuns entre tots els personatges.

Ara bé, dins del joc hi ha comportaments que **no són exclusius d’un tipus concret d’objecte**, sinó que poden aparèixer en elements molt diferents. Per exemple, no només un personatge pot rebre dany: també podria rebre dany una **diana d’entrenament**, un **mur** o qualsevol altre objecte del joc.

En aquesta activitat fareu una petita evolució del disseny per introduir el concepte d’**interfície**. La idea principal és entendre que:

- una **classe abstracta** serveix per representar allò que un objecte **és**
- una **interfície** serveix per representar allò que un objecte **sap fer** o **quina capacitat té**

Per tant, treballareu amb una interfície anomenada `Atacable`, que representarà qualsevol element capaç de **rebre dany**.

---

## Objectius d’aprenentatge

### Diferenciar herència i interfícies
Entendre quan té sentit utilitzar una superclasse i quan convé definir una interfície.

### Detectar comportaments transversals
Identificar funcionalitats que poden compartir classes molt diferents sense necessitat de formar part de la mateixa jerarquia.

### Reestructurar un disseny existent
Modificar un projecte ja començat per fer-lo més flexible sense perdre la simplicitat del model.

### Aplicar polimorfisme amb interfícies
Treballar amb variables, paràmetres i col·leccions definides a partir d’una interfície.

---

## FASE 1 — Anàlisi del disseny actual

Abans de fer canvis, reviseu el projecte actual i observeu quin paper juga la classe `Personatge`.

Actualment, `Personatge` concentra atributs com `nom`, `vida` i `nivell`, i també inclou comportaments relacionats amb el combat.

### Tasques d’anàlisi

1. Quines parts de `Personatge` descriuen clarament què és un personatge?
2. Quin comportament del combat podria tenir sentit també en altres elements del joc?
3. Té sentit dir que una diana d’entrenament és un `Personatge`? Per què?
4. Té sentit dir que una diana d’entrenament és `Atacable`? Per què?

> **Idea clau:** no tot el que pot rebre dany ha de ser un personatge.

---

## FASE 2 — Disseny de la interfície `Atacable`

En aquesta fase heu de definir la nova interfície del sistema.

La interfície `Atacable` ha de representar qualsevol element que pugui rebre un atac o un dany.

### Proposta de responsabilitats

La interfície podria incloure comportaments com aquests:

- `void rebreDany(int dany)`
- `boolean estaDestruit()` o bé `boolean estaViu()` segons el nom que decidiu utilitzar
- `String getNom()` si necessiteu mostrar missatges de combat de forma genèrica

### Reflexió de disseny

Abans d’implementar-la, decidiu:

1. Quins mètodes són realment propis del contracte `Atacable`?
2. Quins mètodes haurien de continuar dins de `Personatge`?
3. És millor mantenir el nom `estaViu()` o buscar-ne un de més general?

> **Consell:** si voleu que la interfície pugui servir tant per a personatges com per a objectes, pot ser més clar utilitzar un nom neutral com `estaOperatiu()`, `estaActiu()` o `estaDestruit()`.

---

## FASE 3 — Adaptació dels personatges

Ara heu de fer que els personatges passin a treballar també amb la nova interfície.

La classe `Personatge` hauria de continuar existint com a superclasse dels aventurers del joc, però ja no com a únic lloc on viu la idea de “rebre dany”.

### Objectiu d’aquesta fase

- Fer que `Personatge` implementi la interfície `Atacable`
- Revisar si el mètode `rebreDany(...)` ha de continuar definit a `Personatge`
- Decidir quina part del comportament depèn de la jerarquia i quina depèn de la interfície

### Preguntes de reflexió

1. Per què `Personatge` continua tenint sentit com a classe abstracta?
2. Quin avantatge té dir que un personatge és també `Atacable`?
3. En quin sentit la interfície no substitueix la superclasse, sinó que la complementa?

---

## FASE 4 — Afegir un element no personatge

Per entendre bé el valor d’una interfície, no n’hi ha prou que només la implementin `Guerrer`, `Mag` i `Arquer`.

Heu d’afegir almenys una classe que **no** sigui un personatge però que sí que sigui `Atacable`.

### Exemples possibles

- `DianaEntrenament`
- `MurEntrenament`
- `CristallMagic`
- `PortaFortificada`

### Requisits

Aquest nou element:

- no ha d’heretar de `Personatge`
- ha de tenir algun estat intern relacionat amb la seva resistència
- ha de poder rebre dany
- ha de poder indicar si encara continua operatiu o si ha quedat destruït

> **Objectiu didàctic:** veure clarament que compartir una interfície no implica compartir una mateixa superclasse.

---

## FASE 5 — Modificar la lògica d’atac

Un cop existeixi la interfície, reviseu els mètodes del combat.

Fins ara els atacs probablement treballaven amb paràmetres del tipus `Personatge`. Ara heu de valorar si hi ha mètodes que passarien a ser més flexibles si treballessin amb `Atacable`.

### Proposta

Reflexioneu sobre si un mètode com aquest:

```java
void atacar(Personatge objectiu)
```

podria passar a ser:

```java
void atacar(Atacable objectiu)
```

### Preguntes d’anàlisi

1. Què es guanya fent aquest canvi?
2. Què es perd o què s’ha de vigilar?
3. Podria ara un personatge atacar una diana d’entrenament?
4. Quina informació necessita realment el mètode `atacar(...)` del seu objectiu?

---

## FASE 6 — Programa de prova

Prepareu un petit programa principal per comprovar que el nou disseny té sentit.

### Situacions mínimes a provar

1. Crear diversos personatges i mostrar-ne la informació.
2. Fer que un personatge ataqui un altre personatge.
3. Fer que un personatge ataqui una `DianaEntrenament` o un altre objecte `Atacable`.
4. Mostrar per consola l’estat de l’objectiu després de rebre l’atac.

### Exemple de situació esperada

```text
Lira ataca la diana d'entrenament.
La diana rep 12 punts de dany.
Resistència restant: 18

Thorin ataca Merlina.
Merlina rep 15 punts de dany.
Vida restant: 65
```

---

## FASE 7 — Preguntes de reflexió

Quan el programa funcioni, respon aquestes preguntes per justificar les decisions de disseny que has pres.

1. Per què no és bona idea fer que tots els objectes del joc heretin directament d’una classe `Personatge`?
2. Quin problema resol exactament la interfície `Atacable`?
3. Quina diferència hi ha entre dir “un objecte és un `Personatge`” i dir “un objecte és `Atacable`”?
4. Quins avantatges té treballar amb un paràmetre de tipus interfície en lloc d’un tipus concret?
5. En aquest projecte, quin paper juga l’herència i quin paper juga la interfície?

---

## TEORIA — Herència vs interfície

Aquest bloc us ha de servir per fixar la idea central de l’activitat:

- **Classe abstracta:** “què és”
- **Interfície:** “què sap fer” o “quina capacitat té”

### Classe abstracta

Una classe abstracta serveix per definir una base comuna entre objectes del mateix tipus conceptual.

En aquest projecte, `Personatge` té sentit com a classe abstracta perquè:

- tots els personatges tenen `nom`, `vida` i `nivell`
- comparteixen una part important de comportament
- formen una mateixa família dins del domini

### Interfície

Una interfície serveix per descriure una capacitat compartida entre classes diferents.

En aquest projecte, `Atacable` té sentit perquè:

- un personatge pot ser atacable
- una diana també pot ser atacable
- un mur també pot ser atacable
- aquests elements no necessiten compartir la mateixa superclasse

### Idea clau

- **Herència:** relació de tipus → “és un”
- **Interfície:** relació de capacitat → “pot fer” o “pot rebre”

Exemples:

- `Guerrer` **és un** `Personatge`
- `DianaEntrenament` **no és un** `Personatge`
- `Guerrer` i `DianaEntrenament` **són** `Atacable`

---

## EXTRA — Reptes i ampliacions

Si voleu anar més enllà, aquí teniu algunes extensions interessants.

- **Nova interfície:** crea `Curable` per representar elements que poden recuperar punts.
- **Elements mixtos:** fes un objecte que sigui `Atacable` i `Curable`.
- **Objectius especials:** crea una classe que redueixi el dany rebut abans d’aplicar-lo.
- **Atacants genèrics:** estudia si també tindria sentit crear una interfície `Atacant`.
- **Llista d’objectius:** prova de guardar en una mateixa col·lecció diversos elements `Atacable`.
- **Combat d’entrenament:** crea una seqüència on els personatges practiquin contra objectes de l’acadèmia.

---

## UML — Proposta de disseny

```mermaid
classDiagram
  class Atacable {
    <<interface>>
    + rebreDany(int)
    + estaDestruit()
    + getNom()
  }

  class Personatge {
    - String nom
    - int vida
    - int nivell
    + mostrarInformacio()
    + calcularDany()
    + atacar(Atacable)
  }

  class Guerrer
  class Mag
  class Arquer
  class DianaEntrenament

  Personatge ..|> Atacable
  DianaEntrenament ..|> Atacable

  Personatge <|-- Guerrer
  Personatge <|-- Mag
  Personatge <|-- Arquer
```

---

## Conclusió

L’objectiu d’aquesta activitat no és fer el sistema més gran, sinó entendre millor el disseny orientat a objectes.

Amb aquesta petita evolució del projecte haureu de ser capaços de veure que:

- no tot s’ha de resoldre amb herència
- una interfície no substitueix una superclasse
- les interfícies permeten compartir comportament entre classes diferents sense forçar una jerarquia artificial
