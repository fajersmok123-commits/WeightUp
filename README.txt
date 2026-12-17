# WeightUp – wersja PWA

## Zawartość
- `WeightUP.html` – aplikacja WeightUp z dodanymi odwołaniami PWA i rejestracją Service Workera.
- `manifest.webmanifest` – nazwa, ikona i ustawienia instalacji.
- `sw.js` – podstawowy cache aplikacji do uruchamiania offline.
- `icons/icon.svg` – ikona aplikacji.

## Ważne
PWA nie zainstaluje się poprawnie po zwykłym otwarciu pliku `WeightUP.html` z dysku.
Pliki trzeba opublikować pod adresem HTTPS (np. GitHub Pages), a następnie otworzyć ten adres w przeglądarce telefonu.

Dane aplikacji nadal są przechowywane lokalnie w przeglądarce (`localStorage`). Ta wersja nie dodaje synchronizacji ani automatycznej kopii zapasowej w chmurze.
