# Hálózat robosztusságának és perkolációs küszöbének vizsgálatának leírása

(Inspirálta a [TIGER](https://github.com/safreita1/TIGER) python csomag.)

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

(Ha $I = 0$, akkor a connectivity loss-t $0$-nak definiáljuk)

## Perkolációs küszöb (keresése és) vizsgálata (_Node Defending_)

A perkolációs küszöböt úgy keressük meg, hogy csúcsokat adunk hozzá hálózathoz. 

A csúcsok hozzáadásánál a következő paramétereket állíthatjuk:
- `num_of_connections`: Egy újonnan hozzáadott csúcsot hány darab már létező csúccsal akarjuk összekötni
- `nodes_to_add`: Hány csúcsot adjunk hozzá a hálózathoz összesen
- `metric`: Milyen metrika alapján elemezzük minden iterációnál a hálózatot (APL és LCC van implementálva)

Első lépésként még az iteráció előtt meg kell határoznunk a hálózatban lévő élek súlyainak minimumát és maximumát ($m$ és $M$).

Ezt követően minden egyes csúcs hozzáadásánál véletlenszerűen kiválasztunk $k$ db, már a hálózatban lévő csúcsot, amikkel összekötjük az új csúcsot. Az újonnan hozzáadott csúcsokból kiinduló élek súlyát egyenletes eloszlásbeli mintavétel alapján határozzuk meg. (Az egyenletes eloszlás két paramétere $m$ és $M$)

Továbbá minden egyes csúcs hozzáadásánál kiszámoljuk az konfigurációs paraméterbeli (`config`) hálózati metrikát. Jelenleg két ilyen metrika van implementálva: APL (Average Path Length) és LCC (Largest Connected Component)


# Implementációs diagram

![node_manipulation_implementation_diagram drawio(2)](https://github.com/user-attachments/assets/1571bffd-1173-45c3-b4ab-f7df13c1fcb7)


Az `A` osztályból `B` osztályba pontosan akkor mutat szaggatott nyíl, ha az `A` osztály példányosításra kerül a `B` osztályban.

# Magyarázat

## Struktúra

- network:
    - network_analyzing:
        - network_analyzer.py
        - node_manipulation:
            - metric_calculator.py
            - node_adder.py
            - node_attacker.py
            - node_defender.py
            - node_manipulator.py
            - node_remover.py

## Példa a `NodeManipulator` osztály `config` argumentumára

```python
config_attacking = {
        'manipulation_type': 'attacking',  # Csúcs eltávolítás
        'attack_type': 'cascading_degree'  # Stratégia
    }

config_defending = {
        'manipulation_type': 'defending',  # Csúcs hozzáadás
        'nodes_to_add': 50,  # Hányszor adjunk hozzá csúcsot
        'num_of_connections': 2,  # Egy-egy iterációnál a hozzáadott csúcsot hány másik csúcshoz kössük hozzá
        'metric': 'APL'  # Metrika
    }
```

## Osztályok metódusai

---

`NodeManipulator` osztály metódusa(i):

- `run`: A konfigurációs paraméterek (`config`) szerint példányosítja vagy a `NodeAttacker`, vagy a `NodeDefender` osztályt, majd futtatja `run` nevű metódusát. Visszatérési értéke a példányosított osztály `results` tagváltozójának értéke.

---

`NodeAttacker` osztály metódusa(i):

- `run`: Végrehajtja a [Robusztusság vizsgálata](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/H%C3%A1l%C3%B3zat-robusztuss%C3%A1g%C3%A1nak-vizsg%C3%A1lata/_edit#robusztuss%C3%A1g-vizsg%C3%A1lata-node-attacking) című bekezdésnél tárgyalt algoritmust a `NodeRemover` osztály példányosításával

---

`NodeRemover` osztály metódusai:

- `get_removal_order`: Meghatározza a csúcsok eltávolításának sorrendjét (amennyiben szükséges). Ehhez a `MetricCalculator` osztályt példányosítja
- `select_nodes_to_remove`: Az `attack_type` konfigurációs paraméter alapján eltávolít egy csúcsot a hálózatból
- `run`: Futtatja a `get_removal_order` metódust. Majd amíg van csúcs a hálózatban, futtatja a `select_nodes_to_remove` metódust és a connectivity loss kiszámításához példányosítja a `MetricCalculator` osztályt addig, amíg van csúcs a hálózatban.

---

`NodeDefender` osztály metódusa(i):

- `run`: Futtatja a [Perkolációs küszöb vizsgálata](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/H%C3%A1l%C3%B3zat-robusztuss%C3%A1g%C3%A1nak-vizsg%C3%A1lata/_edit#perkol%C3%A1ci%C3%B3s-k%C3%BCsz%C3%B6b-keres%C3%A9se-%C3%A9s-vizsg%C3%A1lata-node-defending) című bekezdésnél tárgyalt algoritmust a `NodeAdder` osztály példányosításával

---

`NodeAdder` osztály metódusa(i):

- `determine_weight_range`: Meghatározza a legkisebb és a legnagyobb súlyú éleket és lementi a súlyukat
- `add_new_node`: Új csúcs hozzáadása
- `connect_to_existing_nodes`: Az újonnan hozzáadott csúcsot összeköti `num_of_connections` db csúccsal
- `run`: Futtatja először a `determine_weight_range`, majd egy `for` ciklusban futtatja `nodes_to_add` db alkalommal az `add_new_node` és a `connect_to_existing_nodes` metódusokat és példányosítja a `MetricCalculator` osztályt a metrikák meghatározásához

---

`MetricCalculator` osztály metódusa(i):

(ez legyen statikus osztály?)

- `calc_lcc`: kiszámolja a Largest Connected Component méretét
- `calc_connectivity_loss`: Kiszámolja a connectivity loss-t
- `calc_node_defending_metric`: Kiszámolja a csúcsok hozzáadásánál használt metrikák egyikét (`config` szerint, pl. APL)
- `calc_centrality`: Meghatározza a hálózat minden csúcsának betweenness / degree centrality értékét

---

A `NetworkAnalyzer`-ről a [Hálózat készítés és elemzés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/H%C3%A1l%C3%B3zat-k%C3%A9sz%C3%ADt%C3%A9s-%C3%A9s-elemz%C3%A9s) Wiki oldalon lehet olvasni

---




