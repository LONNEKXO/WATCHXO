# WATCHXO 9.1 — Noir Glass / konta jednoosobowe

## Wdrożenie

1. W Supabase → Authentication → Users konto Ulki powinno już istnieć.
2. Uruchom osobny plik WATCHXO-9.1-Ulka.sql w SQL Editor. Powinien zwrócić dokładnie jeden profil Ulka z is_shared = false.
3. W Supabase → Edge Functions → tmdb dodaj UID Ulki do ALLOWED_USERS. Jeśli używasz dostarczonej wcześniej wersji 6.0, możesz zastąpić cały kod osobnym plikiem tmdb-watchxo-9.1.ts, a następnie wdrożyć funkcję. Zachowaj istniejące sekrety, w tym TMDB_ACCESS_TOKEN.
4. Rozpakuj ZIP, wgraj jego zawartość do głównego katalogu obecnego repozytorium GitHub Pages i zatwierdź zmiany.
5. Otwórz WATCHXO, wpisz login Ulka i hasło ustawione w Supabase.

## Zmiany

- Obsługa konta Ulki z jednym osobistym profilem.
- Automatyczne wejście do osobistego profilu, bez ekranu wyboru profili.
- MATCHXO dostępne tylko tam, gdzie są co najmniej dwa osobiste profile i profil wspólny.
- Na koncie jednoosobowym zamiast MATCHXO widoczne są Ulubione, a opcja zmiany profilu jest ukryta.
- Dotychczasowy design, osobiste biblioteki, awatary, kategorie, oceny, wyszukiwarka, odcinki, statystyki i PWA pozostają bez zmian.
- Nowy cache PWA v9.1.0; w razie starego wyglądu po wdrożeniu zamknij wszystkie okna i odśwież.

## Uwaga

SQL tworzy tylko profil i nie edytuje polityk RLS ani synchronizacji istniejących kont. Zakłada istniejący schemat public.profiles (id, user_id, name, slug, is_shared) i dotychczasowe polityki własności według user_id.
Plik Edge Function wdrażaj wyłącznie w Supabase, nie w GitHub Pages. Hasło jest zarządzane wyłącznie w Supabase. Obecna architektura logowania przechowuje powiązania loginów z adresami e-mail i UID w kodzie klienta (widoczne w źródle strony); nie przechowuje haseł.
