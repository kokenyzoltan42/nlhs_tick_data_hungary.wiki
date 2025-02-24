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


---

`NetworkCreator` osztály metódusai:


---

`GeneralNetworkPreprocessor` osztály metódusai:


---
`CoOccurenceNetworkPreprocessor` osztály metódusai:


---
`NetworkHelper` osztály metódusai:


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