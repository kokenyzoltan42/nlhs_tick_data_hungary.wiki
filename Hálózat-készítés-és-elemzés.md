# Implementációs diagram

![halozatelemzes_implmentacio drawio (1)](https://github.com/user-attachments/assets/77ee9ece-20dc-436e-b3fa-4a5e875fc5dd)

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

# Magyarázat

Az `A` osztályból `B`-be pontosan akkor mutat szaggatott nyíl, ha az `A` osztály példányosításra kerül a `B` osztályban.

`NetworkAnalyzer` osztály metódusai:

- `calc_network_diameter`:
- `calc_modularity`:
- `calc_weighted_degree`:
- `calc_number_of_communities`:
- `calc_number_of_triangles`:
- `calc_largest_connected_component`:
- `calc_average_path_length`:
- `calc_degree_centrality`:
- `calc_betweenness_centrality`:
- `calc_closeness_centrality`:
- `calc_eigenvector_centrality`:

- `?calc_hub_taxa?`:

---

`NetworkCreator` osztály metódusai:
- `prepare_data_for_network_creation`: Előkészíti az adatok az alapján, hogy milyen típusú hálózatot szeretnénk létrehozni.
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
`SparCCRunner` osztály metódusai:


---

`StronglyCorrelatedPairExcluder` osztály metódusai:


---
`CorrelationCalculator` osztály metódusai:


---
`BasisVarianceCalculator` osztály metódusai:


---
`LogRatioVarianceCalculator` osztály metódusai:


---

# Kiegészítés

- [SparCC algoritmust debütáló cikk](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002687#s2)