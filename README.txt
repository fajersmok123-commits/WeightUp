# WeightUp – wersja PWA (naprawiona)

## Zawartość
- `index.html` – główny plik aplikacji wymagany przez GitHub Pages.
- `WeightUP.html` – zgodnościowa kopia aplikacji pod poprzednią nazwą.
- `manifest.webmanifest` – nazwa, ikony i ustawienia instalacji PWA.
- `sw.js` – Service Worker z cache plików aplikacji i trybem offline.
- `icons/` – ikony PNG dla przeglądarki, Androida i ekranu głównego.

## Publikacja na GitHub Pages
1. Rozpakuj ZIP.
2. Otwórz folder `WeightUp-main`.
3. Wgraj **całą zawartość** tego folderu do głównego katalogu repozytorium (tak, aby `index.html` był w katalogu głównym repozytorium, a nie w dodatkowym podfolderze).
4. W GitHub przejdź do Settings → Pages i włącz publikację z właściwej gałęzi oraz katalogu (zwykle `main` / `/(root)`).
5. Otwórz adres GitHub Pages przez HTTPS. Po pierwszym załadowaniu aplikacja może zostać zainstalowana z menu przeglądarki.

## Ważne
- Nie uruchamiaj PWA przez `file://`; Service Worker wymaga HTTPS (localhost jest wyjątkiem).
- Dane treningowe nadal są przechowywane lokalnie w przeglądarce (`localStorage`). Nie ma synchronizacji ani automatycznej kopii zapasowej w chmurze.
- Po aktualizacji wersji aplikacji Service Worker używa nowego cache `weightup-v3`. Jeśli przeglądarka nadal pokazuje starą wersję, zamknij i ponownie otwórz stronę lub wyczyść dane witryny.
