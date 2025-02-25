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

`data: pd.DataFrame`
`x_iter: int`:
`n_iter: int`: (nem ez lesz a neve (valszeg egyiknek sem))
`tol: float`:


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

- `calc_network_diameter`:
- `calc_modularity`:
- `calc_weighted_degree`: (? - valszeg nem ez a neve, hanem average_degree_connectivity)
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
`SparCCRunner` osztály metódusa(i):

- `run`: Egy `for` cikluson belül példányosítja a `StronglyCorrelatedPairExcluder` osztályt, aminek eredményeit minden iterációnál lementi, végül az eredmények mediánjával tér vissza. 
    - Egy 50 baktériumot tartalmazó táblázat esetén egy $50 \times 50$-es mátrixszal tér vissza.

(inkább legyen az, hogy egy metódus futtat le egy iterációt, egy másik metódus futtatja n_iter(?)-szer és elmenti az adatokat, egy harmadik metódus legyen pl. a run ami futtatja a második metódust és az eredmények mediánjával tér vissza)

---

`StronglyCorrelatedPairExcluder` osztály metódusai:

- `find_new_excluded_pair`:
- `exclude_unnecessary_components`:
- `exclude_strongly_correlated_pairs`:

(első kettő segédfgv.)

---
`CorrelationCalculator` osztály metódusai:
- `run`: Példányosítja a `BasisVarianceCalculator` osztályt, aminek segítségével kapott szórások alapján meghatározza a korrelációkat. ($\Omega$ és $T$ mátrixokat) (behelyettesítés a cikk 10-es egyenletébe)

---
`BasisVarianceCalculator` osztály metódusai:


---
`LogRatioVarianceCalculator` osztály metódusai:
- `convert_to_fractions`: Amennyiben nem hányadosként szerepelnének az értékek, akkor átkonvertálja azzá
- `regenerate_data_with_dirichlet`: Újra generálja a `convert_to_fractions` metódussal kapott adatot Dirichlet-eloszlás szerint
- `run`: Futtatja a `convert_to_fractions`, majd a `regenerate_data_with_dirichlet` metódusokat.

---

# Kiegészítés

- [SparCC algoritmust debütáló cikk](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1002687#s2)