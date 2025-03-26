A következő implementációs diagramnak (és a hozzátartozó leírásnak) könnyebb értelmezése érdekében ajánlott elolvasni a [SparCC](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC) Wiki oldalt.

# Implementációs diagram

![halozatelemzes_implmentacio drawio(4)](https://github.com/user-attachments/assets/268c093e-ca27-48d0-8561-b262416a3d3a)


Az `A` osztályból `B` osztályba pontosan akkor mutat szaggatott nyíl, ha az `A` osztály példányosításra kerül a `B` osztályban.

## Struktúra

- network:
    - network_analyzing:
        - network_analyzer.py
        - node_manipulator.py
    - network_creation:
        - network_creator.py
    - network_preparation:
        - co_occurence_network_preprocessor.py
        - general_network_preprocessor.py
    - sparcc:
        - basis_variance_calculator.py
        - correlation_calculator.py
        - correlation_updater.py
        - log_ratio_variance_calculator.py
        - sparcc_runner.py
        - strongly_correlated_pair_handler.py
    - utils:
        - network_helper.py

## Hálózatelemzés fontosabb paraméterei

### SparCC algoritmus paraméterei:

- `data: pd.DataFrame`: eredeti adatmátrix, amin futtatni szeretnénk az algoritmust
- `n_iter: int`: hány alkalommal történjen meg a korrelációk számolása
- `x_iter: int`: Az algoritmus [5. lépése](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#5-l%C3%A9p%C3%A9s) hány alkalommal fusson le
- `treshold: float`: Mennyitől számít egy korreláció erősnek


### Példa a `NetworkAnalyzer` osztály `config` argumentumára:

Ha például a háózatnak csak a modularitására, illetve a hálózatban lévő háromszügekre vagyunk kíváncsiak, akkor a következő dictionary-t kell megadni:

```python
config = {
    'calc_network_diameter': False,
    'calc_modularity': True,
    'calc_weighted_degree': False,
    'calc_number_of_communities': False,
    'calc_number_of_triangles': True,
    'calc_largest_connected_component': False,
    'calc_average_path_length': False,
    'calc_degree_centrality': False,
    'calc_betweenness_centrality': False,
    'calc_closeness_centrality': False,
    'calc_eigenvector_centrality': False
}
```

### Példák a `NodeManipulator` osztály `config` argumentumára:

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


# Osztályok metódusai

`NodeManipulator` osztály metódusai:

Ennnek az osztálynak részletesebb működéséről [ebben](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/H%C3%A1l%C3%B3zat-k%C3%A9sz%C3%ADt%C3%A9s-%C3%A9s-elemz%C3%A9s#a-cs%C3%BAcsmanipul%C3%A1ci%C3%B3r%C3%B3l-kicsit-b%C5%91vebben) a fejezetben lehet olvasni.

- `run_simulation`: Konfigurációs paraméterek szimuláció futtatása (`run_defending`, vagy `run_attacking`)
- `run_defending`: Minden egyes iterációnál hozzáad egy csúcsot a gráfhoz és kiszámolja a konfigurációs paraméter szerinti értéket (pl. APL, vagy LCC)
- `run_attacking`: A konfigurációs paraméterek szerinti stratégia alapján távolítja el a csúcsokat és számolja ki a 'connectivity loss'-t
- `_determine_weight_range`: Meghatározza a hálózatban lévő legkisebb és legnagyobb értékű súlyt
- `_add_new_node`: Hozzáad egy csúcsot a hálózathoz
- `_connect_to_existing_nodes`: Az újonnan hozzáadott csúcsot összeköto a konfigurációs paraméterek között megadott számú csúccsal
- `_compute_metric`: A konfigurációs paraméterek szerinti metrikát számolja ki a hálózaton
- `_compute_lcc`: Kiszámolja a legnagyobb összefüggő komponens méretét
- `_get_removal_order`: Amennyiben a konfigurációs paraméterek szerinti stratégia megköveteli, meghatározza azt a sorrendet, ami alapján eltávolítja a csúcsokat a hálózatból
- `_select_node_to_remove`: KIválasztja az eltávolítandó csúcs indexét.

---

`NetworkAnalyzer` osztály metódusai:

- `calc_network_diameter`: Kiszámolja a hálózat átmérőjét
- `calc_modularity`: Meghatározza a hálózat modularitását
- `calc_number_of_communities`: Megállapítja, hány különálló közösség (vagy csoport) alkotja a hálózatot
- `calc_number_of_triangles`: Kiszámolja a hálózatban található háromszögek számát
- `calc_largest_connected_component`: Azonosítja a hálózat legnagyobb összefüggő komponensét
- `calc_size_of_largest_connected_component`: Meghatározza a legnagyobb összefüggő komponens méretét
- `calc_average_path_length`: Kiszámolja a csomópontok között mért átlagos legrövidebb út hosszát
- `calc_degree_centrality`: Megméri a csomópontok fokszám-centrális értékét
- `calc_betweenness_centrality`: Kiszámolja a közöttiség centralitást, amely azt mutatja, hogy mely szereplők voltak leginkább közvetítő szerepben, és hány legrövidebb út haladt át rajtuk ([Forrás:](https://www.ksh.hu/statszemle_archive/terstat/2021/2021_05/ts610504.pdf) - 11. oldal)
- `calc_closeness_centrality`: Kiszámolja a közelségi központi értéket, amely azt méri, hogy egy csomópont milyen közel helyezkedik el a hálózat többi csomópontjához
- `calc_eigenvector_centrality`: Meghatározza a sajátvektor centralitást, amely a csomópont fontosságát értékeli a hálózatban
- `calc_average_weighted_degree`: Kiszámolja a súlyozott élek átlagát
- `calc_average_degree`: Amennyiben a hálózat nem összefüggő, meghatározza az élek súlyozott átlagát

- `run`: Futtatja a `config` argumentumban megadott dictionary szerint a megfelelő függvényeket, és eredményeiket egy dictionary-ben gyűjti össze.

---

`NetworkCreator` osztály metódusai:
- `prepare_data_for_network_creation`: Előkészíti az adatokat a megadott hálózattípus alapján. Az adatok szűrése érdekében példányosítja a `GeneralNetworkPreprocessor` osztályt, majd:
    - SparCC (alapú hálózat) esetén példányosításra kerül a `SparCCRunner` osztály, aminek `data` argumentumába a `GeneralNetworkPreprocessor` osztály `preprocessed_df` attribútuma kerül
    - Páronkénti előfordulásokat tartalmazó hálózat esetén a `CoOccurenceNetworkPreprocessor` osztály kerül példányosításra, aminek `data` argumentumába a `GeneralNetworkPreprocessor` osztály `preprocessed_df` attribútuma kerül
- `create_network`: A feldolgozott adatok alapján létrehozza a hálózatot (egy `networkx`-beli `Graph` objektumként)
- `run`: futtatja a `prepare_data_for_network_creation` metódust, majd a `create_network` metódust. (A hálózat az osztály `network` attribútumában kerül tárolásra)

---

`GeneralNetworkPreprocessor` osztály metódusai:

- `select_type_of_data`: A `NetworkHelper` osztály `select_type` metódusának segítségével megszűri az adatot. 
- `prepare_dataframe_by_time`: A megadott év és hónap alapján szűri meg az adatot
- `run`: futtatja a `select_type_of_data`, majd a `prepare_dataframe_by_time`

---
`CoOccurenceNetworkPreprocessor` osztály metódusai:

- `create_crosstable_based_on_type_of_data`: A megadott adattípus alapján megszűri az adatot, illetve ahhoz létrehoz egy kereszttáblát, amiben a egy-egy baktérium páronkénti előfordulása szerepel
- `apply_percentage`: A kereszttábla értékeit százalékos alakra hozása (amennyiben nem két ivar különbségét tekintjük)
- `run`: Először futtatja a `filter_and_transform_dataframe`, majd a `create_crosstable_based_on_type_of_data` nevű metódusokat, majd az `apply_percentage` metódust.

---
`NetworkHelper` osztály metódusai:

- `create_crosstable`: Kereszttábla készítése
    - A kereszttábla $i$-edik sorában és $j$-edik oszlopában lévő érték azt jelenti, hogy hány alkalommal fordult elő közösen az $i$-edik és a $j$-edik baktérium (OTU) ugyanazon a kullancson
- `select_type`: Kiválasztja azokat az oszlopokat, amiben a megadott ivar neve van

---
`SparCCRunner` osztály metódusai:

- `estimate_component_fractions`: Az eredeti adat mintavételezése Dirichlet-eloszlás szerint ([1. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#1-l%C3%A9p%C3%A9s))
- `save_resampled_data`: Lementi a MAP becsléssel kapott adatmátrixot
- `save_correlation_matrix`: Lementi a korrelációs mátrixot. (Csak egy-egy iteráció végén történik mentés)
- `run`: Kiszámolja a korrelációkat `n_iter` alkalommal, majd az eredmények mediánjával tér vissza. A korrelációkat a következő osztályok példányosításával teszi meg (ebben a sorrendben): `LogRatioVarianceCalculator`, `CorrelationUpdater`, `StronglyCorrelatedPairHandler`

---

`StronglyCorrelatedPairHandler` osztály metódusai:

- `run`: futtatja `x_iter` alkalommal a SparCC algoritmus [5. lépését](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#5-l%C3%A9p%C3%A9s)
- `process_exclusion`: Az erősen korreláló párok indexeinél $0$-val helyettesíti a $T$ mátrixot. Illetve módosítja az $M$ mátrix értékeit (lásd [5. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#5-l%C3%A9p%C3%A9s)).
- `update_correlation_matrix`: Frissíti a korrelációs mátrixot
- `find_new_excluded_pair`: Megkeresi a legerősebben korreláló párt.
- `exclude_component`: Kizárja az elemzésből azokat a komponenseket, ahol csak erősen korreláló párok vannak

---
`CorrelationCalculator` osztály metódusa(i):
- `substitute_into_formula`: Behelyettesíti a $\Omega$ és a $T$ mátrix elemeit a korrelációs képletbe. ([4. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#4-l%C3%A9p%C3%A9s))
- `run`: Futtatja a `substitute_into_formula` metódust

---
`BasisVarianceCalculator` osztály metódusa(i):
- `calculate_basis_variance`: Kiszámolja az $\Omega$ mátrixot, lásd ([3. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#3-l%C3%A9p%C3%A9s))
- `run`: Futtatja a `calculate_basis_variance` metódust

---

`CorrelationUpdater` osztály metódusa(i):
- `calculate_correlation`: Kiszámolja a korrelációkat a `BasisVarianceCalculator` és a `CorrelationCalculator` osztály segítségével

---
`LogRatioVarianceCalculator` osztály metódusai:
- `calc_log_ratio_var`: Kiszámolja a log-ratio-k szórását. ([2. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#2-l%C3%A9p%C3%A9s))
- `run`: Futtatja a `calc_log_ratio_var` metódust.

---

# Kiegészítés

- [SparCC algoritmust debütáló cikk](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002687#s2)

## A csúcsmanipulációról kicsit bővebben

Inspirálta a [TIGER](https://github.com/safreita1/TIGER) python csomag.

A csúcsmanipulációnak két verziója lett implementálva:
- 'attacking' - csúcseltávolítás
- 'defending' - csúcshozzáadás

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