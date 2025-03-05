# Linkek

A betöltendő adatok a következő linkeken keresztül tekinthetőek meg:

- Lyme-kóros megbetegedések
    - 2001-től, évi
        - [Eredeti](https://www.ksh.hu/stadat_files/ege/hu/ege0028.html)
        - [Google Drive-ra másolt](https://drive.google.com/file/d/1V4ShcC6lOfAatkru243visXWXSU3tgER/view?usp=sharing)
    - 2019-től, havi
        - [Eredeti](https://www.ksh.hu/stadat_files/ege/hu/ege0060.html)
        - [Google Drive-ra másolt](https://drive.google.com/file/d/12Z8fxqLuTHwhSKpNUidTQYPXb5BG_O_s/view?usp=sharing)
- [Pilisen gyűjtött kullancsok idősora](https://docs.google.com/spreadsheets/d/1SvKYfchSUacG4aFzIotbguylkJejNSpC_8DmpLQvGEs/edit?gid=0)
- [Télikullancsokon talált baktériumok idősora](https://docs.google.com/spreadsheets/d/1o4zZBbbDHhpNVvDjxH07AXpAVHkGCikxhKT9eJIPv14/edit?gid=904651711#gid=904651711)
- Csapadékmennyiségek idősora:
    - Pilisszentkereszt: 
        - [2020-23](https://drive.google.com/file/d/1Nn83N5IUKqdvsQumJlz9WXTrIlyvb8id/view?usp=sharing)
        - [2024](https://drive.google.com/file/d/1fi-6_TEXVRCoEtDbPCLxl9Gm3SZDvC43/view?usp=sharing)
    - Piliscsaba:
        - [2002-23](https://drive.google.com/file/d/1Mko3NWY3qbRnyP4Tg-SDuvhgmYQnuN_7/view?usp=sharing)
        - [2024](https://drive.google.com/file/d/1uyKcKk92V7NZgAD8ejPM1LzLCvc4xZJ6/view?usp=sharing)

# Implementációs diagram

![dataloader_implementation_diagram drawio(5)](https://github.com/user-attachments/assets/6655b982-5863-432f-be32-4eb17e5c4b1c)

## Struktúra

- data:
    - configs:
        - links.json
        - long_lists.json
    - data_loading:
        - aggregated_ts:
            - lyme_dataloader.py
            - pilis_tick_dataloader.py
            - rainfall_dataloader.py
            - timeseries_dataloader.py
            - core_dataloader.py
        - winter_tick:
            - winter_tick_dataloader.py
    - data_preprocessing:
        - pilis:
            - column_tranformer.py
            - index_transformer.py
            - pilis_tick_data_preprocessor.py
        - winter_tick:
            - winter_tick_data_preprocessor.py
    - utils:
        - google_data_downloader.py
        - google_sheet_dataloader.py


## Adatok lekérdezése

A projekt során két munkafüzet készült, mindegyikhez külön adatbetöltő osztály tartozik: `TimeseriesDataLoader` és `WinterTickDataloader`.

- [Pilisi adatok ábrázolásai](https://colab.research.google.com/drive/1bIs6f8bLJS1GVQZE0LNWGp50SkhtihJ_#scrollTo=aW8RuX7GE6j-)
- [Télikullancsos adatok ábrázolásai](https://colab.research.google.com/drive/1k4ct1uQ9m71vV1Ac0nNMu-jO_RS7dmx2#scrollTo=TdZr-VfdjGMG)

Mindkét adatbetöltő osztály munkafüzetben való futtatásra lett elkészítve. Példakód az adatok betöltésére:

```python
import nlhs_tick_data_hungary.data as tick_data

winter_tick_dataloader = tick_data.WinterTickDataloader()
print(winter_tick_dataloader.result)

```

Megjegyzés: Minden adatbetöltő osztály importálva van a `nlhs_tick_data_hungary/data/__init__.py` fájlban.

## Betöltött adatok struktúrája

Mindkét adatbetöltő osztálynak van egy `run` nevezetű metódusa, ami egy `dictionary`-vel tér vissza. Ezek a következőképpen néznek ki:

- TimeseriesDataLoader:
    - `lyme_data`:
        - `lyme_data_year`: Lyme-kóros megbetegedések évi felbontásban (`pd.Series`)
        - `lyme_data_month`: Lyme-kóros megbetegedések havi felbontásban (`pd.Series`)
    - `rainfall_data`:
        - `piliscsaba`: Piliscsabán mért csapadékmennyiségek idősora (`pd.Series`)
        - `pilisszentkereszt`: Pilisszentkereszten mért csapadékmennyiségek idősora (`pd.Series`)
    - `pilis_tick_data`: 
        - `monthly_data`: A Pilis környékén gyűjtött kullancsok idősora, havi felbontásban (`pd.DataFrame`)
        - `regular_data`: A Pilis környékén gyűjtött kullancsok idősora, az indexek megegyeznek az eredeti táblázatban lévőkkel (`pd.DataFrame`)
---

- WinterTickDataLoader:
    - `every_bacteria`: Az összes baktériumot tartalmazó adattábla (`pd.DataFrame`)
    - `removed_catch_all`: Csak azokat a baktériumokat tartalmmazza, aminek a nevében nincs "catch-all" (`pd.DataFrame`)
    - `group_1`: csak az 1-es csoportban lévő baktériumokat tartalmazó adattábla (lásd.: [Baktériumcsoportok](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bakt%C3%A9riumcsoportok)) (`pd.DataFrame`)
    - `group_2`: csak az 2-es csoportban lévő baktériumokat tartalmazó adattábla (lásd.: [Baktériumcsoportok](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bakt%C3%A9riumcsoportok)) (`pd.DataFrame`)
    - `group_3`: csak az 3-as csoportban lévő baktériumokat tartalmazó adattábla (lásd.: [Baktériumcsoportok](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bakt%C3%A9riumcsoportok)) (`pd.DataFrame`)
    

## Implementációs diagram magyarázata

Az `A` osztályból `B`-be pontosan akkor mutat szaggatott nyíl, ha az `A` osztály példányosításra kerül a `B` osztályban.
Az `A` osztályból `B`-be pontosan akkor mutat piros nyíl, ha az `A` osztály örökli a `B` osztályt (vagyis `B` az ősosztály). 

### Idősorelemzéshez szükséges adatok betöltése

`TimeseriesDataLoader` metódusai:
- `run`: példányosítja a `LymeDataLoader`, `RainfallDataLoader` és a `PilisTickDataLoader` osztályokat, majd futtatja mindegyik osztály `run` metódusát. A visszatérési értéküket egy `dictionary`-be tölti be.

---

`LymeDataLoader` metódusai:
- `load_lyme_data`: A `GoogleDataDownloader` osztály példányosításával betölti [Google Drive](https://drive.google.com/drive/folders/1-QY0ZyRbdkSUuw-nNk11cmHwRPJ6gkHp)-ról betöltik a megfelelő `.csv` fájlokat. (Két `pd.Series`-el tér vissza: évi, havi felbontás.)
- `process_lyme_data`: adatok feldolgozása
- `run`: futtatja a `load_lyme_data`, majd a `process_lyme_data` metódusokat. Végül két `pd.Series`-el tér vissza

---

`RainfallDataLoader` metódusai:
- `load_rainfall_data`: csapadékmennyiséggel kapcsolatos adatok betöltése (4 db: Pilisszentkereszt - 2020-23, '24; Piliscsaba - 2002-23, '24) 
- `process_rainfall_data`: feldolgozza, majd az azonos helyszínhez tartozó idősorokat összefűzi
- `run`: futtatja a `load_rainfall_data`, majd a `process_rainfall_data` metódusokat. (Visszatérési értékei a két helyszínhez tartozó `pd.Series`-ek)

---

`PilisTickDataLoader` metódusai:
- `load_raw_data`: Példányosítja a `GoogleSheetDataLoader` nevű osztályt, aminek segítségével betöltésre kerül (Google Sheet-ből) a Pilis környékén gyűjtött kullancsok idősora (egy darab `pd.DataFrame` formájában).
- `preprocess_data`: Példányosítja a `PilisTickDataPreprocessor` osztályt, aminek segítségével feldolgozásra kerül a (Google Sheet-ből) betöltött adat. (Két `pd.DataFrame`-el tér vissza.)
- `run`: Futtatja a `load_raw_data`, majd a `preprocess_data` metódust. Visszatérési értéke egy dictionary, amiben a `preprocess_data` két visszatérési értéke szerepel.

---

`PilisTickDataPreprocessor` metódusai:
- `fill_missing_data`: A hiányzó adatok feltöltése.
- `sum_species`: 
    - Létrehoz további oszlopokat a fajok _adult _stádiumának (`hím `+ `nőstény`). 
    - Létrehoz egy-egy fajra vonatkozó oszlopokat, amikben az adott faj összes talált stádiumának összege szerepel
- `run`: 
    1. Példányosítja a `ColumnsTransformer` osztályt , majd meghívja a `fill_missing_data` metódust.
    2. Példányosítja a `IndexTransformer` osztályt és alkalmazza `run` metódusát.
    3. Az előző pontban kapott két `pd.DataFrame`-en alkalmazza a `sum_species` metódust.

---

`ColumnTransformer` metódusai:
- `rename_unnamed_columns`:
    - Javítja az oszlopok neveit
    - Beállítja mindegyik oszlopban szereplő értékek típusát.
- `split_min_max`: 
    - Két értékkel rendelkező oszlopokat két-két oszlopra bontja
        - _Magyarázat_: Egyes oszlopoknál ("T (°C)" és "RH(%)") megjelenhet két érték is (kötőjellel elválasztva), ezért ezeket az oszlopokat két további oszlopra bontja (az egyikbe kisebbik a másikba a nagyobbik kerül)
- `split_temps_and_rhs`: Az előbb említett két oszlopot további két-két oszlopra bontja a `split_min_max` metódus segítségével (pl.: "Min - RH(%)" és "Max - RH(%)")
- `run`: futtatja először a `rename_unnamed_columns` metódust, majd a `split_temps_and_rhs`. Visszatérési értéke egy `pd.DataFram`. 

---

`IndexTransformer` metódusai:
- `remove_reds`: eltávolítja azokat az adatokat, amik piros színnel vannak megjelölve a Google Sheet-ben (manuálisan vannak megadva az indexek)
- `adjust_months`: Az adatokat havi szinten aggregálja
    - _Magyarázat_: Egy-egy hónap esetén előfordul, hogy kétszer lett feltöltve adat. Ekkor az előbb felvitt adatot az előző hónaphoz rendeli ez a metódus (az utóbb feltöltött adat marad ugyanannál a hónapnál). Vannak azonban olyan hónapok, amikor kettőnél több alkalommal lett feltöltve adat. Ekkor az ehhez a hónaphoz tartozó adatokat összeadjuk.
- `transform_indices_basic`: Beállítja indexként a "Gyűjtési dátum" nevezetű oszlopot. (Visszatérési értéke egy `pd.DataFrame`)
- `transform_indices_monthly_period`: 
    - Az adatokat havi szinten aggragálja az `adjust_months` metódussal és pótolja a hiányzó indexeket. (Visszatérési értéke egy `pd.DataFrame`)
- `run`: először futtatja a `remove_reds`, majd a `transform_indices_basic` és a `transform_indices_monthly_period` metódusokat. Két visszatérési értéke az utóbb futtatott két metódus visszatérési értéke

---

### Télikullancsos adatok betöltése

`WinterTickDataloader` metódusai:
- `load_raw_data`: Példányosítja a `GoogleSheetDataloader` nevű osztályt, aminek segítségével betöltésre kerül (Google Sheet-ből) a télikullancsos adattábla. 
- `preprocess_data`: Példányosítja a `WinterTickDataPreprocessor` osztályt, ami feldolgozza a nyers adattáblát, majd különböző csoportokra bontja. Visszatérési értéke egy `dictionary`.
- `run`: először futtatja a `load_raw_data`, majd a `preprocessor_data` metódusokat. Visszatérési értéke megegyezik a `preprocess_data` metóduséval.

---

`WinterTickDataPreprocessor` metódusai:
- `adjust_df`: Helyrehozza az indexeket, oszlopokat (a könnyebb kezelés érdekében).
- `divide_df_to_groups`: A javított adattáblát felbontja 5 további adattáblára (lásd: [Betöltött adatok struktúrája](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bet%C3%B6lt%C3%B6tt-adatok-strukt%C3%BAr%C3%A1ja))
- `run`: futtatja az `adjust_df`, majd a `divide_df_to_groups` metódusokat. Visszatérési értéke megegyezik a `divide_df_to_groups` metóduséval (`dict`).

---

### Kiegészítés

Az adatok [Google Drive](https://drive.google.com/drive/folders/1-QY0ZyRbdkSUuw-nNk11cmHwRPJ6gkHp)-ban vannak tárolva és az adatbetöltéshez sok linket használunk fel. Ezek a linkek a `config` mappán belül a `links.json` fájlban találhatóak (és innen töltődnek be).

Továbbá a télikullancson talált baktériumok csoportokra bontásához több, hosszú listára van szükségünk (lásd.: [Baktériumcsoportok](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bakt%C3%A9riumcsoportok)). Ezek a hosszabb listák a `config` mappában található `groups.json` fájlból kerülnek betöltésre.

Az adatok feldolgozása során felhasznált hosszabb listák (kullancsfajok nevei, pirossal jelölt dátumok) a `config` mappán belül a `long_lists.json` fájlban találhatóak.

# Függelék

## Baktériumcsoportok:

- 1-es csoport:
    - Neoehrlichia mikurensis
    - B.burgdorferi s.s.
    - B.afzelii
    - Babesia microti
    - Rickettsia Catch-all (23-5s rRNA)
    - Anaplasma phagocytophilum 1
    - Rickettsia helvetica (16s rRNA)
    - Rickettsia massiliae (16s rRNA)
    - Rickettsia sp. (DnS14)/ raoultii (16s rRNA)

- 2-es csoport:
    - Lyme Borrelia catch-all (Rijpkema)
    - Lyme Borrelia catch-all (Anna)
    - Spotted Fever Group catch-all (23-5s rRNA)
    - Rickettsia catch-all (16s rRNA)
    - Theileria/Babesia catch-all
    - Babesia catch-all 1
    - Babesia catch-all 2
    - Theileria catch-all
    - Ehrlichia/Anaplasma catch-all

- 3-as csoport:
    - Lyme Borrelia catch-all (Rijpkema)
    - Lyme Borrelia catch-all (Anna)
    - Spotted Fever Group catch-all (23-5s rRNA)
    - Rickettsia catch-all (16s rRNA)
    - Babesia catch-all 1 
    - Babesia catch-all 2
    - Theileria catch-all
    - Ehrlichia/Anaplasma catch-all
    - Rickettsia Catch-all (23-5s rRNA)
    - Anaplasma phagocytophilum 1