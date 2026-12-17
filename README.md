# NB-Porownanie.exe – instalacja i aktualizacja

**Pobierz:** [najnowsze wydanie](https://github.com/TMA-Automation/PRG_NB-Porownanie-release/releases/latest) → plik `NB-Porownanie.exe`. Źródła: repo prywatne `PRG_NB-Porownanie`.

Porównanie dwóch wersji projektu NB-Designer: które ekrany i elementy się zmieniły,
obrazy ekranów przed/po, raport HTML. Nie wymaga Pythona.

## Instalacja

1. Utwórz folder **`C:\NB-Porownanie\`** i skopiuj do niego `NB-Porownanie.exe`.
2. Na pulpicie zrób tylko **skrót** do tego pliku.

**Nie uruchamiaj exe z OneDrive, Pulpitu, Dokumentów ani Pobranych.** Pulpit i Dokumenty
są w firmie synchronizowane z OneDrive, a exe rozpakowuje się przy starcie – OneDrive
blokuje plik i pojawia się „Failed to load Python DLL” albo „Permission denied”.
Aplikacja sama pokazuje pomarańczowe ostrzeżenie, gdy działa z takiego miejsca.

## Pierwsze uruchomienie – możliwe komunikaty Windows

- **SmartScreen** („System Windows ochronił komputer”): *Więcej informacji → Uruchom mimo to*.
  Wróci po każdej aktualizacji (plik nie jest podpisany cyfrowo).
- **Plik zablokowany** (pobrany z internetu): prawy klik → *Właściwości → Odblokuj*.
- **„Failed to load Python DLL … LoadLibrary”** mimo lokalnego folderu: zainstaluj
  Microsoft Visual C++ 2015–2022 x64: https://aka.ms/vs/17/release/vc_redist.x64.exe

## Aktualizacja

Po starcie aplikacja sprawdza nową wersję (repo `TMA-Automation/PRG_NB-Porownanie-release`,
do zmiany pod ⚙). Gdy jest nowsza – żółty pasek **„⬆ Dostępna aktualizacja”** →
**„⬇ Pobierz i zainstaluj”**: plik pobiera się, jest sprawdzany, aplikacja zamyka się
i uruchamia już nowa wersja. Brak internetu nie powoduje błędów.

