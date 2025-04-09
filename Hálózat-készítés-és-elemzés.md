A következő implementációs diagramnak (és a hozzátartozó leírásnak) könnyebb értelmezése érdekében ajánlott elolvasni a [SparCC](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC) Wiki oldalt.

# Implementációs diagram

![halozatelemzes_implmentacio drawio(5)](https://github.com/user-attachments/assets/c4b5f2f7-6895-4385-bcc6-6907705cdaa2)


Az `A` osztályból `B` osztályba pontosan akkor mutat szaggatott nyíl, ha az `A` osztály példányosításra kerül a `B` osztályban.

## Struktúra

- network:
    - network_analyzing:
        - network_analyzer.py
    - network_creation:
        - network_creator.py
    - network_preparation:
        - co_occurence_network_preprocessor.py
        - general_network_preprocessor.py
    - sparcc:
        - basis_variance_calculator.py
        - clr_calculator.py
        - correlation_calculator.py
        - correlation_updater.py
        - log_ratio_variance_calculator.py
        - sparcc_result.py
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


# Osztályok metódusai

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
`SparCCResult` metódusai:

- `save_iteration_data`: Lementi a korrelációs mátrixokat minden iterációnál egy dictionary-be. (Ha CLR-el jött ki az eredmény, akkor a dictionary `clr_run` kulcsa `True` értéket tartalmaz, különben `False`)
- `save_resampled_data`: Lementi a MAP becsléssel kapott adatmátrixot

---
`SparCCRunner` osztály metódusai:

- `estimate_component_fractions`: Az eredeti adat mintavételezése Dirichlet-eloszlás szerint ([1. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#1-l%C3%A9p%C3%A9s))
- `run`: Példányosítja a `SparCCResult` osztályt. Kiszámolja a korrelációkat `n_iter` alkalommal, majd az eredményeket a `SparCCResult` attribútumaiba menti, és végül a `SparCCResult példányával tér vissza`. A korrelációkat a következő osztályok példányosításával teszi meg (ebben a sorrendben): `LogRatioVarianceCalculator`, `CorrelationUpdater`, `StronglyCorrelatedPairHandler`

---

`StronglyCorrelatedPairHandler` osztály metódusai:

- `run`: futtatja `x_iter` alkalommal a SparCC algoritmus [5. lépését](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#5-l%C3%A9p%C3%A9s)
- `process_exclusion`: Az erősen korreláló párok indexeinél $0$-val helyettesíti a $T$ mátrixot. Illetve módosítja az $M$ mátrix értékeit (lásd [5. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#5-l%C3%A9p%C3%A9s)).
- `update_correlation_matrix`: Frissíti a korrelációs mátrixot
- `find_new_excluded_pair`: Megkeresi a legerősebben korreláló párt.
- `exclude_component`: Kizárja az elemzésből azokat a komponenseket, ahol csak erősen korreláló párok vannak
    - Túl sok komponens kizárása esetén megállítja az algoritmust és visszatér a CLR értékével (ez a lépés a [ebben](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/pull/13) a PR-ban lett implementálva)

---

`CLRCalculator` metódusai:

- `calc_clr`: elvégzi a centralizált logaritmus hányados (CLR) transzformációt az adaton
- `run_clr`: futtatja a `calc_clr` metódust és az eredményen kiszámolja a (Pearson-féle) korrelációsegyütthatókat
- `run`: Futtatja a `run_clr` metódust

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
- `calculate_correlation`: Kiszámolja a korrelációkat a `BasisVarianceCalculator` és a `CorrelationCalculator` osztály segítségével.
    - [Ebben](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/pull/11) a PR-ban történt módosítások alapján a korrelációk kiszámolásához a "kizáró iteráció" [5. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#5-l%C3%A9p%C3%A9s) előtti $T$ mátrixot használjuk

---
`LogRatioVarianceCalculator` osztály metódusai:
- `calc_log_ratio_var`: Kiszámolja a log-ratio-k szórását. ([2. lépés](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC#2-l%C3%A9p%C3%A9s))
- `run`: Futtatja a `calc_log_ratio_var` metódust.

---

# Kiegészítés

- [SparCC algoritmust debütáló cikk](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002687#s2)
