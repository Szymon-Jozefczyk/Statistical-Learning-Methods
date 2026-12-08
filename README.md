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

## Struktura

- `data/` – dane (patrz `.gitignore`)
- `notebooks/` – notebooki (do utworzenia)
- `requirements.txt` – zależności z przypiętymi wersjami
- `.devcontainer/` – konfiguracja środowiska

## Zasady pracy

- Nowe zadanie = nowa krótka gałąź od aktualnego `main`.
- Zmiany wchodzą do `main` przez Pull Request.
- Nowe biblioteki dopisujemy do `requirements.txt` i przebudowujemy kontener.