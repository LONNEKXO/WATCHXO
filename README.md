# WATCHXO 9.0 — Noir / Liquid Glass

To pełna aktualizacja interfejsu WATCHXO 8.0. Nie jest to demonstracja: zachowuje konfigurację Supabase i istniejące wywołania funkcji TMDB, bazę, logowanie i PWA.

## Instalacja — GitHub Pages

1. Rozpakuj ZIP.
2. Wgraj jego zawartość do głównego katalogu obecnego repozytorium (tego samego, którego używa GitHub Pages). Zastąp poprzednie wersje `index.html`, `app.js`, `style.css`, `sw.js`, manifestu i ikon.
3. Zatwierdź zmiany (Commit changes) i poczekaj na zakończenie publikacji Pages.
4. Odśwież stronę. Jeśli zainstalowana PWA jeszcze wyświetla 8.0, zamknij wszystkie jej okna i uruchom ponownie. W razie potrzeby otwórz stronę w przeglądarce i odśwież. Nowy service worker ma osobny cache v9.0.0.

**Supabase:** nie wykonuj ponownie wcześniejszych migracji SQL. Wersja 9.0 korzysta z istniejącego zaplecza 8.0. Nie zmieniono tabel, RLS, funkcji RPC, klucza publicznego ani danych kont. Synchronizacja i dostęp między profilami pozostają zgodne z regułami obecnej bazy.

## Zmiany

- Układ desktopowy z nawigacją u góry oraz panelem listy przy kinowej sekcji polecanych produkcji.
- Mobilny układ z pływającym dolnym dockiem, przewijanymi półkami, dwiema kolumnami biblioteki i wysuwanym menu.
- Monochromatyczne szkło, cienie, odbicia, animacje wejścia, slajdów, kart, przycisków, menu i paneli; obsługa preferencji ograniczonego ruchu.
- Przeprojektowane logowanie, wybór profilu, wyszukiwanie, szczegóły, statusy, oceny, sezony oraz powiadomienia.
- Nowa wersja cache PWA oraz bez poziomego przewijania całej strony w sprawdzonych szerokościach.

## Weryfikacja

Kod JavaScript sprawdzony pod kątem składni; porównano wywołania tabel, RPC, Storage i TMDB z wersją 8.0. Wizualne testy w Chrome: desktop 1348 px, układy mobilne 390 i 320 px. Testy na odizolowanych danych przykładowych: wybór profilu, biblioteka, wyszukiwanie na żywo i czyszczenie, otwarcie szczegółów, zapis statusu oraz oznaczenie całego sezonu, menu i dwie indywidualne oceny na wspólnym profilu. Prawdziwe logowanie, zapisy i synchronizacja w produkcyjnej bazie nie były wykonywane. Dane przykładowe nie są częścią tej paczki.
