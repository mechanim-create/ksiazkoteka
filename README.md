# KSIĄŻKOTEKA 0.1.0

Lokalny katalog i skaner ISBN domowej biblioteczki działający offline (PWA dla Android/iOS/PC oraz natywna paczka Android przez Capacitor).

## Główne funkcje
- **Skaner ISBN / EAN-13** (aparat + szybkie skanowanie seryjne + walidacja sumy kontrolnej EAN-13 i ISBN-10).
- **Katalogi książek bez obowiązkowych kluczy API:** Google Books, Open Library oraz polska Biblioteka Narodowa (`data.bn.org.pl`).
- **4 widoki półki:** Standard (`2 / 3 / 4` kolumny z animacją FLIP i grzbietem/zakładką), Okładki (`4 / 5 / 6` kolumn), Cover Flow 3D z opisami (Google Books / Wikipedia) oraz alfabetyczna Lista A–Z.
- **Śledzenie czytania:** statusy (`Do przeczytania`, `W trakcie`, `Przeczytana`, `Lista życzeń`, `Pożyczona`), oceny gwiazdkowe, serie, liczba stron i kostka losująca kolejną książkę (z całej półki albo tylko z „Do przeczytania”).
- **Grupowanie różnych wydań tej samej książki** + **ostrzeżenie przed duplikatami ISBN** (z automatycznym porównywaniem ISBN-10 i ISBN-13).
- **Bibliografie autorów** i **Radar premier** (wewnątrz aplikacji, bez powiadomień push).
- **2 motywy (`Archiwum` domyślny + ciemny `Beton`)** i **2 języki (`PL / EN`)** z flagami SVG w „Więcej”.
- **Pełna kopia zapasowa JSON** oraz trwały zapis offline (IndexedDB + Service Worker).
