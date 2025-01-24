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

## Implementációs diagram magyarázata