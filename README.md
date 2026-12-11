# SILA — Rhythm of Power

Mobilna aplikacja webowa w HTML, CSS i JavaScript. Publiczny kod; korzystanie z aplikacji wymaga konta i potwierdzonego adresu e-mail.

## Funkcje

- Rejestracja i logowanie przez Firebase Authentication; potwierdzanie e-maila i reset hasła.
- Pakiety lekkiej aktywacji, siłowy i kardio; rysunek poglądowy dwóch faz oraz opis każdego ćwiczenia.
- Rekomendacja przed sesją na podstawie gotowości, preferencji i niedawnego wysiłku. Użytkownik akceptuje lub zmienia plan.
- Zapis serii, powtórzeń, ciężaru jednej hantli lub czasu bloku kardio; pauza i natychmiastowe przerwanie sesji.
- Samopoczucie i satysfakcja po treningu; intensywność z samooceny RPE 1–10. Umowne etykiety: 1–3 lekka, 4–6 umiarkowana, 7–10 wysoka. Obciążenie sesji = czas w minutach × RPE, w jednostkach umownych AU. To nie jest pomiar fizjologiczny z tętna.
- Waga, wzrost i BMI; wykresy wagi, BMI, obciążenia oraz samopoczucia; historia sesji i eksport danych.

## Infrastruktura i prywatność

GitHub Pages służy wyłącznie do plików strony. Firebase Spark obsługuje konta i Cloud Firestore. Brak planu płatnego, podpiętej karty, Analytics, reklam, zewnętrznych usług AI ani Netlify.

Reguły `firestore.rules` dopuszczają dane tylko dla właściciela ścieżki `users/{uid}`, po potwierdzeniu e-maila. Publiczna konfiguracja klienta Firebase nie jest hasłem ani kluczem administracyjnym. Nie umieszczaj w repozytorium danych kont, pomiarów, eksportów użytkowników, haseł ani plików service-account.

Dane bieżącej sesji są roboczo przechowywane w `sessionStorage` karty, osobno dla UID; zakończona sesja i pomiary trafiają do Firestore. Zapis wymaga internetu. Aplikacja nie deklaruje pełnego trybu offline. Dane robocze z aplikacji Twój rytm nie są importowane automatycznie.

## Budowanie i publikacja

```sh
npm ci
npm test
npm run build
```

GitHub Actions publikuje `dist` na GitHub Pages przy zmianie `main`. W ustawieniach Pages wybierz źródło **GitHub Actions**. Konfiguracja Firebase to `src/firebase-config.js`. W Firebase Authentication dodaj `rafauwysocki.github.io` do Authorized domains i włącz Email/Password. Logowanie przez Google pozostaje wyłączone. Opublikuj reguły `firestore.rules` w bazie Firestore.

Limity Spark zatrzymują funkcje po wyczerpaniu bezpłatnych kwot; nie włączaj Blaze, płatnych rozszerzeń, SMS ani usług wymagających konta rozliczeniowego.

## Zakres obliczeń

BMI = kg / (cm/100)², zaokrąglone do 1 miejsca; jest wskaźnikiem orientacyjnym dla dorosłych. Nie służy do ustalania ciężaru ani diagnozy. Historia na ekranie obejmuje do 200 ostatnich pomiarów i 100 ostatnich sesji; pomiar tego samego dnia jest aktualizowany. Waga i BMI na wykresie korzystają ze wzrostu zapisanego przy danym pomiarze.

Rekomendacja preferuje lekki pakiet przy gotowości 1–2/5, zaznaczonym powrocie po przerwie albo wymagającej sesji (RPE ≥7) w ostatnich 24 h. Nie analizuje diagnoz medycznych. Użytkownik zawsze podejmuje decyzję. Pakiety są ogólne, nie stanowią indywidualnej rehabilitacji. Należy przerwać ruch przy bólu, niestabilności lub sygnale poprzedzającym ból.

## Materiały do ćwiczeń

- [NHS — delikatne ćwiczenia kolana](https://www.pah.nhs.uk/resources/soft-tissue-injury-knee/)
- [NHS — ćwiczenia wzmacniające](https://www.nhs.uk/live-well/exercise/strength-exercises/)
- [Mayo Clinic — mięśnie tułowia](https://www.mayoclinic.org/healthy-lifestyle/fitness/in-depth/core-strength/art-20546851)
- [AAOS — ćwiczenia obręczy barkowej](https://orthoinfo.aaos.org/en/recovery/rotator-cuff-and-shoulder-conditioning-program/)

Wybór ćwiczeń, dawkowanie i własne schematy SVG są uproszczoną propozycją ogólną. Rysunki należy czytać razem z opisem.
