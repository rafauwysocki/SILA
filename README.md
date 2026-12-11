# SILA — Rhythm of Power

Mobilna aplikacja webowa w HTML, CSS i JavaScript.

Stan początkowy: przygotowana baza UI; rejestracja i funkcje wersji 1.0 są w trakcie wdrażania.

Docelowo: Netlify Identity (rejestracja i logowanie), Netlify Database (dane wyłącznie właściciela konta), paczki lekkie / siłowe / kardio, rysunki ćwiczeń SVG, historia pomiarów, BMI, wykresy, rekomendacja przed sesją, zapis serii i powtórzeń, ocena wysiłku i samopoczucia.

Kod jest publiczny. Dane kont, pomiary i historia nie należą do repozytorium. Plan infrastruktury: Free, bez płatnych dodatków i bez automatycznych doładowań.

## Uruchomienie

`npm ci`

`npm run build`

Logowanie musi być sprawdzane na wdrożeniu HTTPS z włączonym Netlify Identity.
