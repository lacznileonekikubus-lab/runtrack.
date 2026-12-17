RUNTRACK PWA — INSTRUKCJA

ZAWARTOŚĆ
- index.html: aplikacja RunTrack z dotychczasowym dashboardem, wyzwaniami i Wrapped.
- manifest.webmanifest: nazwa, ikona i ustawienia instalacji.
- sw.js: pamięć podręczna aplikacji i uruchamianie offline.
- icons/: ikony aplikacji.

URUCHOMIENIE I INSTALACJA
1. Umieść CAŁY folder runtrack_pwa na hostingu obsługującym HTTPS (np. własny hosting statyczny).
2. Otwórz adres index.html przez HTTPS w przeglądarce.
3. Android / Chrome: użyj przycisku „Zainstaluj” albo menu przeglądarki → Zainstaluj aplikację.
4. iPhone / Safari: Udostępnij → Do ekranu początkowego.
5. Komputer: użyj przycisku instalacji w pasku adresu lub przycisku „Zainstaluj” w aplikacji.

WAŻNE O DANYCH
Dane treningów nadal są zapisywane lokalnie w localStorage pod kluczem runtrack-workouts-v1. PWA nie kasuje ani nie modyfikuje struktury treningów. Jednak przeglądarka traktuje nowy adres HTTPS jako osobne miejsce niż poprzedni plik HTML, a różne urządzenia mają osobne magazyny danych.

PRZENIESIENIE TRENINGÓW
1. Otwórz dotychczasową wersję RunTrack w tej samej przeglądarce, w której zapisano treningi.
2. Użyj „Eksportuj kopię” i zapisz plik runtrack-backup.json.
3. Otwórz nową wersję PWA i użyj „Importuj kopię”, wybierając ten plik.
4. Zachowaj plik JSON jako kopię zapasową.

SYNCHRONIZACJA MIĘDZY URZĄDZENIAMI
Ta wersja jest PWA offline-first, ale NIE ma jeszcze synchronizacji przez internet. Każde urządzenie przechowuje własną kopię. Do bezpiecznej synchronizacji potrzebny będzie osobny backend i logowanie; nie dodano fikcyjnej synchronizacji ani wysyłania danych na serwer.

UWAGA
PWA i Service Worker wymagają HTTPS albo localhost. Samo otwarcie pliku index.html z dysku (file://) nie uruchomi instalacji ani trybu offline PWA.
