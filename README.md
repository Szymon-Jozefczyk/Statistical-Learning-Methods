# Statistical Learning Methods

Repozytorium do projektu z przedmiotu *Statystyczne Reguły Decyzyjne*: czyszczenie danych, analiza eksploracyjna (EDA) i modele uczenia statystycznego w Pythonie. Pracujemy w jednym, powtarzalnym środowisku opartym na Dockerze.

## Wymagania

- Docker Desktop
- VS Code z rozszerzeniem Dev Containers

## Uruchomienie

1. `git clone https://github.com/Szymon-Jozefczyk/Statistical-Learning-Methods.git`
2. Otwórz folder w VS Code.
3. `Ctrl+Shift+P` → **Dev Containers: Reopen in Container**
   (pierwsze uruchomienie instaluje biblioteki z `requirements.txt`).
4. Sprawdź środowisko:
   `python -c "import scipy, sklearn; print('ok')"`

## Przygotowanie danych

1. Umieść plik źródłowy w `data/raw/household_power_consumption.txt`. Katalog `data/` jest pomijany przez Git.
2. W kontenerze otwórz `notebooks/01_data_preparation.ipynb`. W **Select Kernel** wybierz Python z kontenera (`/usr/local/bin/python`).
3. Wybierz **Restart Kernel**, a następnie **Run All**. Katalogiem roboczym może być katalog główny projektu lub `notebooks/`.

Notebook tworzy w `data/processed/` dwa pliki. `daily_energy_consumption.csv` zawiera dzienne zużycie w kWh i wskaźniki jakości. Dni z kompletnością poniżej 99% pozostają w szeregu bez wartości zużycia. `daily_exogenous_features.csv` zawiera 15 dodatkowych zmiennych do przyszłych eksperymentów.

## Struktura

- `data/` – dane (patrz `.gitignore`)
- `notebooks/` – notebooki analityczne
- `reports/figures/` – 4 wykresy PNG
- `reports/tables/` – 5 tabel CSV
- `requirements.txt` – zależności z przypiętymi wersjami
- `.devcontainer/` – konfiguracja środowiska

## Zasady pracy

- Nowe zadanie = nowa krótka gałąź od aktualnego `main`.
- Zmiany wchodzą do `main` przez Pull Request.
- Nowe biblioteki dopisujemy do `requirements.txt` i przebudowujemy kontener.
