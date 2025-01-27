# Linkek

A betöltendő adatok a következő linkeken keresztül tekinthetőek meg:

- Lyme-kóros megbetegedések
    - 2001-től, évi
        - Eredeti: https://www.ksh.hu/stadat_files/ege/hu/ege0028.html
        - Google Drive-ra másolt: https://drive.google.com/file/d/1V4ShcC6lOfAatkru243visXWXSU3tgER/view?usp=sharing
    - 2019-től, havi
        - Eredeti: https://www.ksh.hu/stadat_files/ege/hu/ege0060.html
        - Google Drive-ra másolt: https://drive.google.com/file/d/12Z8fxqLuTHwhSKpNUidTQYPXb5BG_O_s/view?usp=sharing
- Pilisen gyűjtött kullancsok idősora: https://docs.google.com/spreadsheets/d/1SvKYfchSUacG4aFzIotbguylkJejNSpC_8DmpLQvGEs/edit?gid=0
- Télikullancsokon talált baktériumok idősora: https://docs.google.com/spreadsheets/d/1o4zZBbbDHhpNVvDjxH07AXpAVHkGCikxhKT9eJIPv14/edit?gid=904651711#gid=904651711
- Csapadékmennyiségek idősora:
    - Pilisszentkereszt: 
        - 2020-23: https://drive.google.com/file/d/1Nn83N5IUKqdvsQumJlz9WXTrIlyvb8id/view?usp=sharing
        - 2024: https://drive.google.com/file/d/1fi-6_TEXVRCoEtDbPCLxl9Gm3SZDvC43/view?usp=sharing
    - Piliscsaba:
        - 2002-23: https://drive.google.com/file/d/1Mko3NWY3qbRnyP4Tg-SDuvhgmYQnuN_7/view?usp=sharing
        - 2024: https://drive.google.com/file/d/1uyKcKk92V7NZgAD8ejPM1LzLCvc4xZJ6/view?usp=sharing

# Implementációs diagram

![dataloader_implementation_diagram drawio(4)](https://github.com/user-attachments/assets/c74dac47-f640-4dfd-8e3e-125d90d6607d)

## Struktúra

- data:
    - configs:
        - links.json
        - lists.json
    - data_loading:
        - timeseries_related:
            - lyme_dataloader.py
            - pilis_tick_dataloader.py
            - rainfall_dataloader.py
        - winter_tick:
            - winter_tick_dataloader.py
    - data_preprocessing:
        - pilis:
            - adjust_columns.py
            - adjust_indices.py
            - pilis_tick_data_preprocessor.py
        - winter_tick:
            - winter_tick_data_preprocessor.py
    - utils:
        - assisting_methods.py
        - google_data_downloader.py


## Adatok lekérdezése

A projekt során két munkafüzet készült, mindegyikhez külön adatbetöltő osztály tartozik: `TimeseriesDataLoader` és `WinterTickDataloader`.

Mindkét adatbetöltő osztály munkafüzetben való futtatásra lett elkészítve. Példakód az adatok betöltésére:

```python
from nlhs_tick_data_hungary.data.data_loading.winter_tick.winter_tick_dataloader import WinterTickDataloader

winter_tick_dataloader = WinterTickDataloader()
winter_tick_data = winter_tick_dataloader.run()
print(winter_tick_data)

```

## Betöltött adatok struktúrája

Mindkét adatbetöltő osztálynak van egy `run` nevezetű metódusa, ami egy `dictionary`-vel tér vissza. Ezek a következőképpen néznek ki:

- TimeseriesDataloader:
    - `lyme_data`:
        - `lyme_data_year`: Lyme-kóros megbetegedések évi felbontásban (`pd.Series`)
        - `lyme_data_month`: Lyme-kóros megbetegedések havi felbontásban (`pd.Series`)
    - `rainfall_data`:
        - `piliscsaba`: Piliscsabán mért csapadékmennyiségek idősora (`pd.Series`)
        - `pilisszentkereszt`: Pilisszentkereszten mért csapadékmennyiségek idősora (`pd.Series`)
    - `pilis_tick_data`: 
        - `monthly_data`: A Pilis környékén gyűjtött kullancsok idősora, havi felbontásban (`pd.DataFrame`)
        - `regular_data`: A Pilis környékén gyűjtött kullancsok idősora, az indexek megegyeznek az eredeti táblázatban lévőkkel (`pd.DataFrame`)
- WinterTickDataloader:
    - `every_bacteria`: Az összes baktériumot tartalmazó adattábla (`pd.DataFrame`)
    - `removed_catch_all`: Csak azokat a baktériumokat tartalmmazza, aminek a nevében nincs "catch-all" (`pd.DataFrame`)
    - `group_1`: csak az 1-es csoportban lévő baktériumokat tartalmazó adattábla (lásd.: [Baktériumcsoportok](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bakt%C3%A9riumcsoportok)) (`pd.DataFrame`)
    - `group_2`: csak az 2-es csoportban lévő baktériumokat tartalmazó adattábla (lásd.: [Baktériumcsoportok](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bakt%C3%A9riumcsoportok)) (`pd.DataFrame`)
    - `group_3`: csak az 3-as csoportban lévő baktériumokat tartalmazó adattábla (lásd.: [Baktériumcsoportok](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bakt%C3%A9riumcsoportok)) (`pd.DataFrame`)
    

## Implementációs diagram magyarázata

Az `A` osztályból `B`-be pontosan akkor mutat szaggatott nyíl, ha az `A` osztály példányosításra kerül a `B` osztályban.

### Idősorelemzéshez szükséges adatok betöltése

Az idősorok elemzéséhez szükséges adatokat a `TimeseriesDataloader` osztály `run` metódusa tölti be. A `run` metódusban a következő osztályok kerülnek példányosításra: `LymeDataloader`, `RainfallDataloader` és `PilisTickDataloader`. Mindegyik osztálynak van egy `run` metódusa, ami meghívódik a konstruktorban (tehát a példányosításkor megtörténik az adatok betöltése, és feldolgozása).

A `LymeDataloader` és a `RainfallDataloader` osztályok példányosítják a `GoogleDataDownloader` osztályt, aminek segítségével [Google Drive](https://drive.google.com/drive/folders/1-QY0ZyRbdkSUuw-nNk11cmHwRPJ6gkHp)-ról betöltik a megfelelő `.csv` fájlokat a `load_lyme_data` és a `load_rainfall_data` nevű metódusokon belül. A `load_lyme_data` 2 db (évi, havi felbontás), a `load_rainfall_data` 4 db (Pilisszentkereszt - 2020-23, '24; Piliscsaba - 2002-23, '24) `pd.Series`-el tér vissza.
Az adatok betöltése után az adatok feldolgozásra kerülnek a `process_lyme_data` és a `process_rainfall_data` metódusokban. A csapadékmennyiséggel kapcsolatos adatok esetén ugyebár mindkét helyszínhez (Piliscsaba és Pilisszentkereszt) két-két idősor tartozik, ezeket a feldolgozás során összefűzzük (így egy-egy idősorunk (`pd.Series`) lesz Piliscsabához és Pilisszentkereszthez). Az idősorok letöltéséért és feldolgozásáért felelős metódusokat mindkét esetben külön-külön egy `run` függvény futtatja, továbbá szintén mindkét esetben egy dictionary-vel tér vissza a `run` metódus (lásd: [Betöltött adatok struktúrája](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bet%C3%B6lt%C3%B6tt-adatok-strukt%C3%BAr%C3%A1ja)).

A `PilisTickDataloader` osztálynak 3 metódusa van:
- `load_raw_data`: Ez a függvény példányosítja a `GoogleSheetDataloader` nevű osztályt, aminek segítségével betöltésre kerül (Google Sheet-ből) a Pilis környékén gyűjtött kullancsok idősora (egy darab `pd.DataFrame` formájában).
- `preprocess_data`: Példányosítja a `PilisTickDataPreprocessor` osztályt, aminek segítségével feldolgozásra kerül a (Google Sheet-ből) betöltött adat. Két `pd.DataFrame`-el tér vissza. (erről részletesebben a `PilisTickDataPreprocessor` osztálynál)
- `run`: Futtatja a `load_raw_data`, majd a `preprocess_data` metódust. Visszatérési értéke egy dictionary, amiben a `preprocess_data` két visszatérési értéke szerepel.

A `PilisTickDataPreprocessor` osztálynak két metódusa van:
- `fill_missing_data`: A hiányzó adatokat 0-val, vagy `NaN`-al helyettesíti (attól függ, hogy melyik oszlopról van szó).
- `sum_species`: Létrehoz további oszlopokat a fajok adult stádiumának, pl. _I. ricinus adult_, amiben az _I. ricinus nőstény_ és az _I. ricinus hím_ oszlopban szereplő értékeket adja össze. Továbbá létrehoz egy-egy fajra vonatkozó oszlopokat, amikben az adott faj összes talált stádiumának összege szerepel (pl. _I. ricinus_ oszlopban az _I. ricinus nőstény_, _I. ricinus hím_, _I. ricinus nimfa_ és _I. lárva_ oszlopokban lévő értékek összeges szerepel) 
- `run`: példányosítja az `AdjustColumns` osztályt és alkalmazza `run` metódusát, majd meghívja a `fill_missing_data` metódust. Ezt követően pedig példányosítja a `AdjustIndices` osztályt. Végül az `AdjustIndices` `run` metódusának visszatérési értékével tér vissza.

Az `AdjustColumns` osztálynak 4 metódusa van:
- `rename_unnamed_columns`: A betöltés során egyes oszlopok nevei hibásan töltődnek be (pl.: `Unnamed: 0`), ezen oszlopok neveit javítja ki ez a metódus. Illetve beállítja mindegyik oszlopban szereplő értékek típusát. (pl. _Gyűjtők száma_ oszlopot csak `int` értékekre korlátozza)
- `split_min_max`: Egyes oszlopoknál ("T (°C)" és "RH(%)") megjelenhet két érték is (kötőjellel elválasztva), ezért ezeket az oszlopokat két további oszlopra bontjuk (az egyikbe kisebbik a másikba a nagyobbik kerül)
- `split_temps_and_rhs`: Az előbb említett két oszlopot további két-két oszlopra bontja a `splot_min_max` metódus segítségével (pl.: "Min - RH(%)" és "Max - RH(%)")
- `run`: futtatja először a `rename_unnamed_columns` metódust, majd a `split_temps_and_rhs`. Végül visszatér egy darab `pd.DataFrame`-mel. 

Az `AdjustIndices` osztálynak szintén 4 metódusa van:
- `remove_reds`: eltávolítja azokat az adatokat, amik piros színnel vannak megjelölve a Google Sheet-ben (manuálisan vannak megadva az indexek)
- `adjust_indices_basic`: Beállítja indexként a "Gyűjtési dátum" nevezetű oszlopot. Visszatérési értéke egy `pd.DataFrame`
- `adjust_indices_monthly_period`: Az adatokat havi szinten aggragálja. Egy-egy hónap esetén előfordul, hogy kétszer lett feltöltve adat. Ekkor az előbb felvitt adatot az előző hónaphoz rendeli ez a metódus (az utóbb feltöltött adat marad ugyanannál a hónapnál). Vannak azonban olyan hónapok, amikor kettőnél több alkalommal lett feltöltve adat. Ekkor az ehhez a hónaphoz tartozó adatokat összeadjuk. Visszatérési értéke egy `pd.DataFrame`
- `run`: először futtatja a `remove_reds`, majd a `basic_adjustment` és a `monthly_period_adjustment` metódusokat. Két visszatérési értéke a `basic_adjustment` és a `monthly_period_adjustment` visszatérési értéke (két `pd.DataFrame`).


### Télikullancsos adatok betöltése

A `WinterTickDataloader` osztálynak 3 metódusa van:
- `load_raw_data`: Példányosítja a `GoogleSheetDataloader` nevű osztályt, aminek segítségével betöltésre kerül (Google Sheet-ből) a télikullancsos adattábla. Visszatérési értéke egy darab `pd.DataFrame`.
- `preprocess_data`: Példányosítja a `WinterTickDataPreprocessor` osztályt, ami a feldolgozza a nyers adattáblát, majd különböző csoportokra bontja. Visszatérési értéke egy `dictionary`.
- `run`: először futtatja a `load_raw_data`, majd a `preprocessor_data` metódusokat. Visszatérési értéke megegyezik a `preprocess_data` metóduséval.

A `WinterTickDataPreprocessor` osztálynak 3 metódusa van:
- `adjust_df`: Helyrehozza az indexeket, oszlopokat (a könnyebb kezelés érdekében). Visszatérési értéke egy `pd.DataFrame`
- `divide_df_to_groups`: A javított adattáblát felbontja 5 további adattáblára (lásd: [Betöltött adatok struktúrája](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bet%C3%B6lt%C3%B6tt-adatok-strukt%C3%BAr%C3%A1ja))

### Kiegészítés

Az adatok [Google Drive](https://drive.google.com/drive/folders/1-QY0ZyRbdkSUuw-nNk11cmHwRPJ6gkHp)-ban vannak tárolva és az adatbetöltéshez sok linket használunk fel. Ezek a linkek a `config` mappán belül a `links.json` fájlban találhatóak (és innen töltődnek be).

Továbbá például a télikullancson talált baktériumok csoportokra bontásához több, hosszú listára van szükségünk (lásd.: [Baktériumcsoportok](https://github.com/kokenyzoltan42/nlhs_tick_data_hungary/wiki/Adatbet%C3%B6lt%C3%A9s#bakt%C3%A9riumcsoportok)). Ezek a hosszabb listák a `config` mappában található `long_lists.json` fájlból kerülnek betöltésre. 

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