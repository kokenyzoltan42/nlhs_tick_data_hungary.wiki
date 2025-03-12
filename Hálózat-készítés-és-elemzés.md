A következő implementációs diagramnak (és a hozzátartozó leírásnak) könnyebb értelmezése érdekében ajánlott elolvasni a [SparCC](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC) Wiki oldalt.

# Implementációs diagram

![halozatelemzes_implmentacio drawio(1)](https://github.com/user-attachments/assets/53a77594-865d-45ca-a1c7-dc4a09de5773)


Az `A` osztályból `B` osztályba pontosan akkor mutat szaggatott nyíl, ha az `A` osztály példányosításra kerül a `B` osztályban.

## Struktúra

- network:
    - network_analyzing:
        - node_manipulator.py
        - network_analyzer.py
    - network_creation:
        - network_creator.py
    - network_preparation:
        - sparcc:
            - basis_variance_calculator.py
            - correlation_calculator.py
            - log_ratio_variance_calculator.py
            - sparcc_runner.py
            - strongly_correlated_pair_excluder.py
        - co_occurence_network_preprocessor.py
        - general_network_preprocessor.py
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
        'mode': 'attacking',  # Csúcsmanipuláció típusa - Csúcs eltávolítás
        'attack_type': 'cascading_degree'  # Stratégia
    }

config_defending = {
        'mode': 'defending',  # Csúcsmanipuláció típusa - Csúcs hozzáadás
        'iterations': 50,  # Hányszor adjunk hozzá csúcsot
        'k': 2,  # Egy-egy iterációnál a hozzáadott csúcsot hány másik csúcshoz kössük hozzá
        'metric': 'APL'  # Metrika
    }
```


# Osztályok metódusai

`NodeManipulator` osztály metódusai:
- `run_defending`: Egy iteráción belül hozzáad csúcsokat a hálózathoz és kiszámolja az LCC-t, vagy az APL-t
- `run_attacking`: Különböző stratégiákkal távolít el csúcsokat a hálózatból és számolja ki a connectivity loss-t.
- `run_simulation`: A `config`-beli paraméterek alapján futtatja vagy a `run_defending`-et, vagy a `run_attacking`-et

A folyamat során a különböző hálózati metrikák a `NetworkAnalyzer` metódusai segítségével kerülnek kiszámolásra.

---

`NetworkAnalyzer` osztály metódusai:

- `calc_network_diameter`: Kiszámolja a hálózat átmérőjét
- `calc_modularity`: Meghatározza a hálózat modularitását
- `calc_average_degree_connectivity`: Kiszámolja a csomópontok átlagos fokszám-összekapcsolódását, figyelembe véve a kapcsolatok súlyát, hogy megállapítsa, a hasonló fokszámú csomópontok mennyire kapcsolódnak egymáshoz.
- `calc_number_of_communities`: Megállapítja, hány különálló közösség (vagy csoport) alkotja a hálózatot
- `calc_number_of_triangles`: Kiszámolja a hálózatban található háromszögek számát
- `calc_largest_connected_component`: Azonosítja a hálózat legnagyobb összefüggő komponensét
- `calc_average_path_length`: Kiszámolja a csomópontok között mért átlagos legrövidebb út hosszát
- `calc_degree_centrality`: Megméri a csomópontok fokszám-centrális értékét
- `calc_betweenness_centrality`: Kiszámolja a közöttiség centralitást, amely azt mutatja, hogy mely szereplők voltak leginkább közvetítő szerepben, és hány legrövidebb út haladt át rajtuk ([Forrás]:(https://www.ksh.hu/statszemle_archive/terstat/2021/2021_05/ts610504.pdf) - 11. oldal)
- `calc_closeness_centrality`: Kiszámolja a közelségi központi értéket, amely azt méri, hogy egy csomópont milyen közel helyezkedik el a hálózat többi csomópontjához
- `calc_eigenvector_centrality`: Meghatározza a sajátvektor centralitást, amely a csomópont fontosságát értékeli a hálózatban
- `calc_hub_taxa`: Azonosítja a hálózat kulcsszereplőit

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

- `run_sparcc`: Példányosítja a `StronglyCorrelatedPairExcluder` osztályt és futtatja a `run` metódusát
- `run_iteration` Futtatja a `run_sparcc` metódust `n_iter`-szer és az tárolja az eredményeket (ezekkel tér vissza)
- `run`: Futtatja a `run_iteration` metódust, majd a visszatérési értékeinek mediánjaival tér vissza

---

`StronglyCorrelatedPairExcluder` osztály metódusai:

- `find_new_excluded_pair`: Megkeresi az legerősebben korreláló (korábban nem kivett) párt és az indexükkel tér vissza
- `exclude_components`: Azonosítja azokat a komponenseket, amelyek csak kizárt párokat alkotnak és eltávolítja őket az elemzésből
- `run`: A `find_new_excluded_pair` és az `exclude_components` metódusokat `x_iter` alkalommal futtatja ([5. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#5-l%C3%A9p%C3%A9s))

Megjegyzés: Ebben az osztályban kerül definiálásra a SparCC algoritmus leírásánál említett $M$ mátrix.

---
`CorrelationCalculator` osztály metódusa(i):
- `substitute_into_formula`: Példányosítja a `BasisVarianceCalculator` osztályt, aminek segítségével kapott szórások alapján meghatározza a korrelációkat. ([4. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#4-l%C3%A9p%C3%A9s))
- `run`: Futtatja a `substitute_into_formula` metódust

Megjegyzés: Ennek az osztálynak bemenete a `StronglyCorrelatedPairExcluder` osztályban definiált $M$ mátrix (azért, hogy tovább adhassa a `BasisVarianceCalculator` osztálynak)

---
`BasisVarianceCalculator` osztály metódusa(i):
- `calculate_basis_variance`: Példányosítja a `LogRatioVarianceCalculator` osztályt, majd futtatja a `run` metódusát, aminek visszatérési értékéből meghatározza a szórásokat ($\Omega$ mátrix) ([3. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#3-l%C3%A9p%C3%A9s))
- `run`: Futtatja a `calculate_basis_variance` metódust

---
`LogRatioVarianceCalculator` osztály metódusai:
- `regenerate_data_with_dirichlet`: Újra generálja az eredeti adatmátrixot Dirichlet-eloszlás szerint ([1. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#1-l%C3%A9p%C3%A9s))
- `calc_log_ratio_var`: Kiszámolja a log-ratio-k szórását. ([2. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#2-l%C3%A9p%C3%A9s))
- `run`: Futtatja a `convert_to_fractions`, majd a `regenerate_data_with_dirichlet` metódusokat.

---

# Kiegészítés

- [SparCC algoritmust debütáló cikk](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002687#s2)