# Drukarka Tronic – wydania

Gotowy program `DrukarkaTronic.exe` (Windows 10/11) do drukowania z komputera na termicznej
mini drukarce **Tronic** (Lidl, „Thermo Printer”) przez Bluetooth LE.

Edytor wydruków z gotowymi szablonami, kreator etykiet na filament, edytor rysunków
(napisy, figury, pędzel, obrazki, kody QR / kreskowe), numeracja seryjna.

## Instalacja
1. Pobierz `DrukarkaTronic.exe` z [najnowszego wydania](../../releases/latest).
2. Włóż go do osobnego folderu (obok utworzą się `konfiguracja/`, `dane/` i `dziennik/`).
3. Uruchom. Plik nie jest podpisany cyfrowo, więc Windows SmartScreen może pokazać ostrzeżenie –
   „Więcej informacji” → „Uruchom mimo to”.

Drukarki nie trzeba parować w Windows. Przed drukiem z komputera wyłącz jej połączenie z telefonem.

## Aktualizacje
Program przy starcie sprawdza to repozytorium. Gdy jest nowsza wersja, pyta o zgodę, pobiera
plik, sprawdza sumę SHA-256 i podmienia się po zamknięciu. Wyłączysz to w menu ⋯.

Suma kontrolna każdego wydania jest w pliku `DrukarkaTronic.exe.sha256`.
