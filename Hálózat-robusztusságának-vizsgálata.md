# Hálózat robosztusságának és perkolációs küszöbének vizsgálatának leírása

Inspirálta a [TIGER](https://github.com/safreita1/TIGER) python csomag.

- **Robusztusság**: Egy hálózat mennyire képes ellenállni a célzott támadásoknak (vagy véletlenszerű hibáknak), és mennyire őrzi meg a összefüggőségét ilyen események után is.
- **Perkolációs küszöb**: Az a határ, amelynél először kialakul egy összefüggő klaszter, amely átér az egész rendszeren. ([Wikipédia](https://en.wikipedia.org/wiki/Percolation_threshold))


((Lehet nem elég pontosak még a definícióim))


## Robusztusság vizsgálata (_Node Attacking_)

A hálózat robusztusságát célzott támadásokkal figyeljük meg. A következő stratégiák lettek implementálva:

- `random`: Véletlenszerűen kiválasztunk egy csúcsot és azt eltávolítjuk.
- `initial_betweenness` és `initial_degree`: Az iteráció elején kiszámoljuk a csúcsokhoz tartozó betweenness / degree centrality értékeket és csökkenő sorrendbe redezzük őket. Ezen sorrend szerint távolítjuk el a csúcsokat.
- `cascading_betweenness` és `cascading_degree`: Itt annyi a különbség, hogy nem csak az elején, hanem minden egyes iterációnál újra kiszámoljuk mindegyik csúcshoz a betweenness/degree centrality értékeket és eltávolítjuk a legnagyobb ilyen értékkel rendelkező csúcsot.

A csúcsok eltávolítása kapcsán kíváncsiak vagyunk arra, hogy milyen mértékben sérül a hálózat stabilitása. Ennek meghatározásához minden egyes iterációnál kiszámoljuk a 'Connectivity loss' értéket.

Az irodalomban nem igazán van expliciten definiálva ez a fogalom. Ebben az implementációban a következőképpen definiáltuk: az iteráció előtt kiszámoltuk a legnagyobb összefüggő komponens (LCC) méretét ($I$, mint _initial_), majd minden egyes csúcseltávolítás után újra meghatároztuk ezt az értéket ($C$, mint _current_) és lementettük a következő értéket:

$$\mathrm{Connectivity}\space \mathrm{loss} = \dfrac{I - C}{I}$$

Ez az érték egy $0$ és $1$ közötti szám lesz. Az iteráció kezdetében $0$, a végén $1$. (Ha $I = 0$, akkor a connectivity loss-t $0$-nak definiáljuk)

## Perkolációs küszöb (keresése és) vizsgálata (_Node Defending_)

A perkolációs küszöböt úgy keressük meg, hogy csúcsokat adunk hozzá hálózathoz. 

A csúcsok hozzáadásánál a következő paramétereket állíthatjuk:
- `num_of_connections`: Egy újonnan hozzáadott csúcsot hány már létező csúccsal akarjuk összekötni
- `nodes_to_add`: Hány csúcsot adjunk hozzá a hálózathoz összesen
- `metric`: Milyen metrika alapján elemezzük minden iterációnál a hálózatot (APL és LCC van implementálva)

Első lépésként még az iteráció előtt meg kell határoznunk a hálózatban lévő élek súlyainak minimumát és maximumát ($m$ és $M$).

Ezt követően minden egyes csúcs hozzáadásánál véletlenszerűen kiválasztunk $k$ db már hálózatban lévő csúcsot, amikkel összekötjük az új $k$ db csúcsot. Az újonnan hozzáadott csúcsokból kiinduló élek súlyát egyenletes eloszlásbeli mintavétel alapján határozzuk meg. (Az egyenletes eloszlás két paramétere $m$ és $M$)

Továbbá minden egyes csúcs hozzáadásánál kiszámoljuk az konfigurációs paraméterbeli hálózati metrikát. Jelenleg két ilyen metrika van implementálva: APL (Average Path Length) és LCC (Largest Connected Component)


# Implementációs diagram

![node_manipulation_implementation_diagram drawio(1)](https://github.com/user-attachments/assets/53b20604-dec2-4b96-a9de-daadb2c90746)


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




