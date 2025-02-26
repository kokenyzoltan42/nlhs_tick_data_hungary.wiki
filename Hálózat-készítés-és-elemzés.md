A következő implementációs diagramnak (és a hozzátartozó leírásnak) könnyebb értelmezése érdekében ajánlott elolvasni a [SparCC](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/SparCC) Wiki oldalt.

# Implementációs diagram

![halozatelemzes_implmentacio drawio (2)](https://github.com/user-attachments/assets/0cf5ccf5-79e8-4ec3-a4db-7b5b3fc33b14)

Az `A` osztályból `B` osztályba pontosan akkor mutat szaggatott nyíl, ha az `A` osztály példányosításra kerül a `B` osztályban.

## Struktúra

- network:
    - network_analyzing:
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

### Hálózat létrehozásához példakód

### SparCC algoritmus paraméterei:

- `data: pd.DataFrame`: eredeti adatmátrix, amin futtatni szeretnénk az algoritmust
- `n_iter: int`: hány alkalommal történjen meg a korrelációk számolása
- `x_iter: int`: Az algoritmus 5. lépése hány alkalommal fusson le
- `tol: float`: Mennyitől számít egy korreláció erősnek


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
- `calc_weighted_degree`: (`average_degree_connectivity` jobb név) Kiszámolja a csomópontok átlagos fokszám-összekapcsolódását, figyelembe véve a kapcsolatok súlyát, hogy megállapítsa, a hasonló fokszámú csomópontok mennyire kapcsolódnak egymáshoz.
- `calc_number_of_communities`: Megállapítja, hány különálló közösség (vagy csoport) alkotja a hálózatot
- `calc_number_of_triangles`: Kiszámolja a hálózatban található háromszögek számát
- `calc_largest_connected_component`: Azonosítja a hálózat legnagyobb összefüggő komponensét
- `calc_average_path_length`: Kiszámolja a csomópontok között mért átlagos legrövidebb út hosszát
- `calc_degree_centrality`: Megméri a csomópontok fokszám-centrális értékét
- `calc_betweenness_centrality`: Kiszámolja a köztes központi értéket, amely azt mutatja, hogy egy csomópont milyen gyakran fordul elő a hálózat legrövidebb útjain (?)
- `calc_closeness_centrality`: Kiszámolja a közelségi központi értéket, amely azt méri, hogy egy csomópont milyen közel helyezkedik el a hálózat többi csomópontjához
- `calc_eigenvector_centrality`: Meghatározza a sajátvektor centralitást, amely a csomópont fontosságát értékeli a hálózatban
- `calc_hub_taxa`: Azonosítja a hálózat kulcsszereplőit

- `run`: Futtatja a `config` argumentumban megadott dictionary szerint a megfelelő függvényeket, és eredményeiket egy dictionary-ben gyűjti össze.

---

`NetworkCreator` osztály metódusai:
- `prepare_data_for_network_creation`: Előkészíti az adatokat a megadott hálózattípus alapján
    - SparCC (alapú hálózat) esetén példányosításra kerül a `GeneralNetworkPreprocessor` osztály, majd a `SparCCRunner` osztály
    - Páronkénti előfordulásokat tartalmazó hálózat esetén a `CoOccurenceNetworkPreprocessor` kerül példányosításra
- `create_network`: A feldolgozott adatok alapján létrehozza a hálózatot (egy `networkx`-beli `Graph` objektumként)
- `run`: futtatja a `prepare_data_for_network_creation` metódust, majd a `create_network` metódust. (A hálózat az osztály `network` attribútumában kerül tárolásra)

---

`GeneralNetworkPreprocessor` osztály metódusai:

- `select_type_of_data`: A `NetworkHelper` osztály `select_type` metódusának segítségével megszűri az adatot. 
- `prepare_dataframe_by_time`: A megadott év és hónap alapján szűri meg az adatot

(A metódusok ebben a sorrendben kerülnek futtatásra a konstruktorban)

---
`CoOccurenceNetworkPreprocessor` osztály metódusai:

- `filter_and_transform_dataframe`: Az adat szűréséhez példányosítja a `GeneralNetworkPreprocessor` osztályt, majd amennyiben csak a Nőstények, Hímek, vagy az összes kullancs adatait vonjuk be az elemzésbe, akkor futtatja a `NetworkHelper` osztály `create_crosstable` metódusát (?? ez így nem lesz tökéletes)
- `create_crosstable_based_on_type_of_data`: A megadott adattípus alapján megszűri az adatot, illetve létrehoz egy kereszttáblát, amiben a egy-egy baktérium páronkénti előfordulása szerepel
- `apply_percentage`: A kereszttábla értékeit százalékos alakra hozása (amennyiben nem két ivar különbségét tekintjük)
- `run`: Először futtatja a `filter_and_transform_dataframe`, majd a `create_crosstable_based_on_type_of_data` nevű metódusokat, majd az `apply_percentage` metódust.

---
`NetworkHelper` osztály metódusai:

- `create_crosstable`: Kereszttábla készítése
    - A kereszttábla i-edik sorában és j-edik oszlopában lévő érték azt jelenti, hogy hány alkalommal fordult elő közösen az i-edik és a j-edik baktérium (OTU) ugyanazon a kullancson
- `select_type`: Kiválasztja azokat az oszlopokat, amiben a megadott ivar neve van

---
`SparCCRunner` osztály metódusa(i):

- `run_sparcc`: Példányosítja a `StronglyCorrelatedPairExcluder` osztályt és futtatja a `run` metódusát
- `run_iteration` Futtatja a `run_sparcc` metódust `n_iter`-szer és az tárolja az eredményeket (ezekkel tér vissza)
- `run`: Futtatja a `run_iteration` metódust, majd a visszatérési értékeinek mediánjaival tér vissza

---

`StronglyCorrelatedPairExcluder` osztály metódusai:

- `find_new_excluded_pair`: Megkeresi az erősen korreláló (korábban nem kivett) párokat és az indexükkel tér vissza
- `exclude_unnecessary_components`: Azonosítja azokat a komponenseket, amelyek csak kizárt párokat alkotnak és eltávolítja őket az elemzésből
- `run`: Futtatja a `find_new_excluded_pair` metódust, majd a `exclude_unnecessary_components` metódust és visszatérési értékük alapján hagy ki baktérium párokat, illetve komponenseket az elemzésből

---
`CorrelationCalculator` osztály metódusai:
- `run`: Példányosítja a `BasisVarianceCalculator` osztályt, aminek segítségével kapott szórások alapján meghatározza a korrelációkat. ($\Omega$ és $T$ mátrixokat) (behelyettesítés a cikk 10-es egyenletébe)

---
`BasisVarianceCalculator` osztály metódusai:
- `run`: Példányosítja a `LogRatioVarianceCalculator` osztályt, majd futtatja a `run` metódusát, aminek visszatérési értékéből meghatározza a szórásokat ($\Omega$ mátrix)

---
`LogRatioVarianceCalculator` osztály metódusai:
- `convert_to_fractions`: Amennyiben nem hányadosként szerepelnének az értékek, akkor átkonvertálja őket
- `regenerate_data_with_dirichlet`: Újra generálja a `convert_to_fractions` metódussal kapott eredményt Dirichlet-eloszlás szerint
- `run`: Futtatja a `convert_to_fractions`, majd a `regenerate_data_with_dirichlet` metódusokat.

---

# Kiegészítés

- [SparCC algoritmust debütáló cikk](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002687#s2)