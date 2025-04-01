# Hálózat robosztusságának vizsgálatának leírása

Inspirálta a [TIGER](https://github.com/safreita1/TIGER) python csomag.

A robosztusság

A következő két fejezetben ennek a két típusnak a leírása olvasható.

### 'Attacking'

Ezt a típusú csúcsmanipulációt úgy kezdjük, hogy kiválasztjuk, hogy milyen stratégia alapján távolítjuk el a csúcsokat. A következők lettek implementálva:
- `random`: Véletlenszerűen kiválasztunk egy csúcsot és azt eltávolítjuk.
- `initial_betweenness` és `initial_degree`: Az iteráció előtt kiszámoljuk a csúcsokhoz tartozó betweenness/degree centrality értékeket és csökkenő sorrendbe redezzük őket. Ezen sorrend szerint távolítjuk el a csúcsokat.
- `cascading_betweenness` és `cascading_degree`: Itt annyi a különbség, hogy nem csak az elején, hanem minden egyes iterációnál újra kiszámoljuk mindegyik csúcshoz a betweenness/degree centrality értékeket és eltávolítjuk a legnagyobbat.

A csúcsok eltávolítása kapcsán kíváncsiak vagyunk arra, hogy milyen mértékben sérül a hálózat stabilitása. Ennek meghatározásához minden egyes iterációnál kiszámoljuk a 'connectivity loss' értéket.

Az irodalomban nem igazán van expliciten definiálva ez a fogalom. Ebben az implementációban úgy határoztuk meg a '_connectivity loss_'-t, hogy az iteráció előtt kiszámoltuk a legnagyobb összefüggő komponens (LCC) méretét ($I$), majd minden egyes csúcseltávolítás után újra meghatároztuk ezt az értéket ($C$) és lementettük a következő értéket:

$$\mathrm{connectivity}\space \mathrm{loss} = \dfrac{I - C}{I}$$

Ez az érték egy $0$ és $1$ közötti szám lesz. Az iteráció kezdetében $0$, a végén $1$. (Ha $I = 0$, akkor a connectivity loss-t $0$-nak definiáltuk)

### 'Defending'

A csúcsok hozzáadásánál már több paraméterünk van:
- `num_of_connections`: Egy újonnan hozzáadott csúcsot hány már létező csúccsal akarjuk összekötni
- `nodes_to_add`: Hány csúcsot adjunk hozzá a hálózathoz
- `metric`: Milyen metrikát alkalmazzunk (APL és LCC van implementálva)

A csúcsok hozzáadásánál csak egy stratégia lett implementálva: `random`.

Első lépésként még az iteráció előtt meg kell határoznunk a hálózatban lévő súlyok minimumát és maximumát.

Ezt követően minden egyes csúcs hozzáadásánál véletlenszerűen kiválasztunk $k$ db szomszédot, amikkel összekötjük az új csúcsot. Az élek súlyát egyenletes eloszlásbeli mintavétel alapján határozzuk meg. (Az egyenletes eloszlás két paramétere a legkisebb és a legnagyobb súly)

Továbbá minden egyes csúcs hozzáadásánál kiszámoljuk az konfigurációs paraméterek közötti hálózati metrikát. Jelenleg két ilyen metrika van leimplementálva: APL (Average Path Length) és LCC (Largest Connected Component)


# Implementációs diagram

Az `A` osztályból `B` osztályba pontosan akkor mutat szaggatott nyíl, ha az `A` osztály példányosításra kerül a `B` osztályban.

# Magyarázat

## Struktúra

- network:
    - network_analyzing:
        - network_analyzer.py
        - node_manipulation:
            - metric_calculator.py
            - node_attacker.py
            - node_defender.py
            - node_manipulator.py
            - node_remover.py

## Példa a `NodeManipulator` osztály `config` argumentumára

```python
config_attacking = {
        'manipulation_type': 'attacking',  # Csúcsmanipuláció típusa - Csúcs eltávolítás
        'attack_type': 'cascading_degree'  # Stratégia
    }

config_defending = {
        'manipulation_type': 'defending',  # Csúcsmanipuláció típusa - Csúcs hozzáadás
        'nodes_to_add': 50,  # Hányszor adjunk hozzá csúcsot
        'num_of_connections': 2,  # Egy-egy iterációnál a hozzáadott csúcsot hány másik csúcshoz kössük hozzá
        'metric': 'APL'  # Metrika
    }
```

## Osztályok metódusai

---

`NodeManipulator` osztály metódusa(i):

---

`NodeAttacker` osztály metódusa(i):

---

`NodeRemover` osztály metódusai:

---

`NodeDefender` osztály metódusa(i):

---

`MetricCalculator` osztály metódusa(i):

---




