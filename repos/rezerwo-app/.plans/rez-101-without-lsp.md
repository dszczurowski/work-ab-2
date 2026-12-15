# REZ-101: poprawiony plan (weryfikacja bez LSP)

Ten plik łączy poprawione wersje `.plans/REZ-101.md` (część A) i `.plans/REZ-101-changes.md` (część B). Oryginały zostały bez zmian.
Część C opisuje każdą poprawkę, symbol, którego dotyczy, i fragment kodu, który ją uzasadnia. Część D wymienia, czego nie potwierdziłem.

Metoda weryfikacji: bez LSP C#. Kod czytałem bezpośrednio. Bibliotekę `api/lib/Rezerwo.Finance.Weeks.dll` sprawdziłem przez refleksję i wywołania w tymczasowym projekcie poza repo. Format zapisu dat w SQLite i `FakeTimeProvider` sprawdziłem w drugim takim projekcie z tymi samymi wersjami pakietów co w repo: `Dapper` 2.1.66, `Microsoft.Data.Sqlite` 10.0.11 i `Microsoft.Extensions.TimeProvider.Testing` 9.10.0.

---

## A. Plan (`REZ-101.md`, poprawiony)

# REZ-101: Tygodniowa liczba rezerwacji sal

Status: szkic. Otwarte pytanie rozstrzygnięto w OpenWiki.

Zwracaj `weekly_booking_count` jako liczbę całkowitą dla każdej sali z `GET /rooms`.
Użyj typu `Room` dla tej trasy. `Room` jest konstruowany tylko w `RoomsController.List`.
Zachowaj aktywne sale bez pasujących rezerwacji. Zwracaj dla nich zero.
Zachowaj filtr biura i filtr wyposażenia bez rozróżniania wielkości liter.
Nie zmieniaj odpowiedzi administracyjnych, odpowiedzi o dostępności ani innych tras.
Interfejs użytkownika, wykresy i eksporty są poza zakresem. Kontrakt `GET /rooms` w `../rezerwo-e2e` trzeba jednak zaktualizować (patrz B).

## Reguła tygodnia

Pobierz bieżący czas z `TimeProvider`.
Wyznacz bieżący tydzień osobno w strefie czasowej każdego biura (`offices.time_zone`).
Zlicz potwierdzone rezerwacje (`status='confirmed'`), których początek przypada od początku tygodnia włącznie do końca tygodnia wyłącznie.

**Nie używaj `OccupancyWindow.ForOffice`.** Ta metoda wyznacza tydzień od poniedziałku 00:00 czasu lokalnego, a nie od 06:00, więc nie realizuje polityki tygodnia finansowego.

## Tydzień finansowy (rozstrzygnięte pytanie)

Źródło: OpenWiki, wiki `workshop`, strona `openwiki/week-policy.md`, sekcja `finance-week` („Finance week”).

- Tydzień biura zaczyna się w poniedziałek o 06:00 czasu lokalnego biura (włącznie).
- Kończy się przed 06:00 czasu lokalnego w następny poniedziałek (wyłącznie).
- Granice wyznacza się w strefie czasowej każdego biura osobno.
- Rezerwacje potwierdzone zlicza się według czasu rozpoczęcia (`starts_at_utc`).

Przykładowe granice dla tygodnia od poniedziałku 2026-11-23 (w tym okresie nie ma zmiany czasu):

| Biuro | Strefa | Początek (UTC, włącznie) | Koniec (UTC, wyłącznie) |
|---|---|---|---|
| Warszawa | `Europe/Warsaw` (UTC+1) | 2026-11-23T05:00:00Z | 2026-11-30T05:00:00Z |
| Lizbona | `Europe/Lisbon` (UTC+0) | 2026-11-23T06:00:00Z | 2026-11-30T06:00:00Z |

### API `FinanceWeek` (sprawdzone refleksją i wywołaniami)

Typ `Rezerwo.Finance.Weeks.FinanceWeek` ma dokładnie trzy publiczne metody statyczne:

| Metoda | Zwraca | Uwagi |
|---|---|---|
| `LocalDay(DateTimeOffset instant, TimeZoneInfo zone)` | `DateOnly` | lokalna data biura, a nie chwila w UTC |
| `Bounds(DateOnly date, TimeZoneInfo zone)` | `ValueTuple<DateTime, DateTime>` | poniedziałek 06:00 tygodnia zawierającego `date` i następny poniedziałek 06:00 **w czasie lokalnym biura**, `DateTimeKind.Unspecified` |
| `FollowingMidnightUtc(DateOnly day, TimeZoneInfo zone)` | `DateTimeOffset` | następna lokalna północ w UTC. Używa jej `Availability`, ale do wyznaczania tygodnia się nie nadaje |

Pułapki wynikające z tego zachowania:

- `Bounds` zwraca czas lokalny. Dla Warszawy i Lizbony daje te same wartości (np. `2026-11-23 06:00`–`2026-11-30 06:00`). Bezpośrednie porównanie ich z `starts_at_utc` przesuwa więc okno o offset strefy.
- `Bounds` dostaje tylko datę, bez godziny. W poniedziałek przed 06:00 czasu lokalnego zwraca tydzień, który jeszcze się nie zaczął. Przykład: dla 2026-11-30T02:00:00Z w Warszawie zwraca początek 2026-11-30T05:00:00Z, chociaż `now` należy do tygodnia od 2026-11-23. To samo dotyczy 2026-11-29T23:30:00Z: w Warszawie to już poniedziałek 00:30, a w Lizbonie jeszcze niedziela 23:30.
- Przy zmianie czasu tydzień nie trwa 7 × 24 h. Przykład: tydzień od 2027-03-22 trwa w Warszawie od 05:00Z do 2027-03-29T04:00:00Z, a w Lizbonie od 06:00Z do 2027-03-29T05:00:00Z. Każdą granicę trzeba więc przeliczyć osobno, a nie liczyć końca jako `start + 7 dni`.

## Kroki implementacji

1. Wstrzyknij `TimeProvider` do konstruktora `RoomsController` (`RoomsController(Db db, TimeProvider time)`). W `Program.cs` jest już zarejestrowany jako singleton. Pobierz `now = time.GetUtcNow()`.
2. Rozszerz zapytanie w `List` o `JOIN offices o ON o.id=r.office_id` i dodaj `time_zone` do projekcji `RoomRow`. Dziś `RoomRow` ani jego SQL nie zawierają strefy biura.
3. Dla każdej strefy biura występującej w wyniku (`TimeZoneInfo.FindSystemTimeZoneById(time_zone)`, tak jak w `Availability`) wyznacz `day = FinanceWeek.LocalDay(now, zone)` i `(start, endExclusive) = FinanceWeek.Bounds(day, zone)`.
4. Przelicz **obie** granice na UTC osobno: `TimeZoneInfo.ConvertTimeToUtc(start, zone)` i `TimeZoneInfo.ConvertTimeToUtc(endExclusive, zone)`.
5. Jeśli `now < startUtc` (poniedziałek przed 06:00 czasu lokalnego), weź tydzień wcześniejszy: `Bounds(day.AddDays(-7), zone)`, i przelicz jego granice według kroku 4.
6. Zlicz potwierdzone rezerwacje dla każdej sali warunkiem `startUtc <= starts_at_utc < endUtc`. Granice przekazuj do SQL jako `DateTime` z `Kind=Utc` (`.UtcDateTime`, jak w `Availability` i `BookingService`), a nie jako tekst ISO z `T`/`Z`. Kolumna `starts_at_utc` jest typu `TEXT` w formacie `yyyy-MM-dd HH:mm:ss`, a porównanie jest tekstowe. Granice są wyznaczane per biuro: przekaż je w zapytaniu per biuro (np. `CASE`/`UNION` albo osobne zapytanie dla każdego biura) albo policz w pamięci po pobraniu rezerwacji.
7. Zachowaj aktywne sale bez pasujących rezerwacji i zwróć dla nich zero (`LEFT JOIN` albo słownik z wartością domyślną 0).
8. Zmapuj wyniki na `Room` w `RoomsController.List`.

## Kryteria akceptacji

- Użyj `ApiFactory.Clock` i odizolowanej bazy SQLite z `ApiFactory`.
- Seed (`SqliteExtensions.SeedAsync`) uruchamia się przy starcie hosta i używa zegara z tej chwili. **Utwórz klienta (`CreateClient`) przed zmianą zegara.** Inaczej seed dostanie przesunięty `now`. Dla 2026-11-25 powstałoby wtedy 16 nadchodzących rezerwacji (26–29.11) w salach warszawskich 1–5 w testowanym tygodniu, a dokładne liczniki byłyby inne. Przy domyślnym zegarze (2026-12-01T09:00:00Z) seed nie tworzy rezerwacji aktywnych sal w tygodniu od 2026-11-23: historyczne są z 1–14.11, `Bzura` (17–20.11) jest nieaktywna, a nadchodzące zaczynają się 2.12.
- Potem ustaw zegar przez `Clock.AdjustTime` na chwilę wcześniejszą niż domyślna data w fabryce. `SetUtcNow` rzuca `ArgumentOutOfRangeException` przy cofaniu czasu.
- Wstawiaj rezerwacje testowe parametrami `DateTime` (UTC) przez Dapper albo przez API, a nie literałami `'2026-11-23T05:00:00Z'` w SQL. Format tekstowy byłby inny niż ten, który zapisuje aplikacja, i porównania granic dałyby błędny wynik.
- Sprawdź odpowiedź HTTP jako JSON (`JsonElement`), bez nowego typu odpowiedzi C#.
- Sprawdź Warszawę i Lizbonę w chwili między granicami ich tygodni, np. 2026-11-25T12:00:00Z (środa, przed domyślnym 2026-12-01T09:00:00Z).
- Dodaj rezerwacje na obu granicach tygodnia: Warszawa 2026-11-23T05:00:00Z (liczona) i 2026-11-30T05:00:00Z (nieliczona), Lizbona 2026-11-23T06:00:00Z (liczona) i 2026-11-30T06:00:00Z (nieliczona). Dodaj też rezerwację o 2026-11-23T05:30:00Z w Lizbonie. Jest poza tygodniem Lizbony, choć mieści się w tygodniu Warszawy.
- Zegar w poniedziałek przed 06:00 czasu lokalnego (np. 2026-11-30T02:00:00Z) liczy jeszcze tydzień od 2026-11-23, a nie tydzień od 2026-11-30.
- Rezerwacja potwierdzona na początku tygodnia jest uwzględniona, a na końcu nie.
- Rezerwacja, która tylko nachodzi na tydzień, bo zaczęła się przed nim, jest wyłączona z licznika.
- Rezerwacja anulowana nie jest uwzględniona. Sala bez pasujących rezerwacji nadal jest na liście z licznikiem zero.
- Stały zegar daje osobne granice tygodnia dla Warszawy i Lizbony.
- Nadal działają filtry `officeId` i `equipment`, drugi bez rozróżniania wielkości liter.
- Tylko `GET /rooms` zwraca nowe pole.
- Sprawdź dokładne identyfikatory sal i ich liczniki (aktywne: Warszawa 1–5, Lizbona 7–9; sala 6 `Bzura` jest nieaktywna i nie występuje na liście).
- Test e2e `../rezerwo-e2e/tests/api-rooms.spec.ts` przechodzi z nowym polem.

---

## B. Lista zmian w plikach (`REZ-101-changes.md`, poprawiona)

# REZ-101: Lista zmian w plikach

Ścieżki są podane względem katalogu głównego klonu warsztatowego.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

Zmień konstruktor na `RoomsController(Db db, TimeProvider time)`. W `List` dołącz `offices` do zapytania i dodaj `time_zone` do pliku-lokalnego rekordu `RoomRow`. Dla każdej strefy wyznacz `FinanceWeek.LocalDay(time.GetUtcNow(), zone)` (`DateOnly`), a potem `FinanceWeek.Bounds(day, zone)`. `Bounds` zwraca granice w czasie lokalnym (`DateTimeKind.Unspecified`). Obie granice przelicz osobno na UTC przez `TimeZoneInfo.ConvertTimeToUtc(..., zone)`. Jeśli `now` jest przed początkiem (poniedziałek przed 06:00), użyj `Bounds(day.AddDays(-7), zone)`. Granice przekazuj do SQL jako `DateTime` UTC i porównuj z `starts_at_utc`: początek włącznie, koniec wyłącznie, tylko `status='confirmed'`. Nie używaj `OccupancyWindow.ForOffice` (północ zamiast 06:00). Nie zmieniaj `Availability`. Uzupełnij konstrukcję `Room` w `List` o licznik.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

Dodaj parametr `int weekly_booking_count` do pozycyjnego rekordu `Room`. Jedyne miejsce, które go konstruuje, to `RoomsController.List`. Nie zmieniaj `Office` ani `RoomRequest`.

## Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Użyj `ApiFactory`. Najpierw `CreateClient()` (seed z domyślnym zegarem), potem `Clock.AdjustTime(...)`. Rezerwacje testowe wstawiaj parametrami `DateTime` UTC. Sprawdź obie granice tygodnia dla Warszawy i Lizbony, poniedziałek przed 06:00 czasu lokalnego, rezerwację zaczętą przed tygodniem, anulowane rezerwacje, liczniki zerowe i oba filtry sal. Odpowiedź czytaj jako `JsonElement`.

## Zmień `repos/rezerwo-e2e/tests/api-rooms.spec.ts`

Test `GET /rooms zwraca uzgodniony zestaw pól sali` porównuje dokładną, posortowaną listę kluczy. Dodaj do niej `"weekly_booking_count"`, w kolejności alfabetycznej po `"office_id"`. Możesz też sprawdzić, że wartość jest nieujemną liczbą całkowitą.

---

## C. Poprawki i ich uzasadnienie w kodzie

| # | Poprawka | Symbol | Co w kodzie ją uzasadnia |
|---|---|---|---|
| 1 | Dodano zmianę testu e2e | `../rezerwo-e2e/tests/api-rooms.spec.ts`, test „GET /rooms zwraca uzgodniony zestaw pól sali” | Test robi `expect(Object.keys(room).sort()).toEqual([...7 pól])`. Nowe pole złamie go, jeśli tej listy nie zaktualizujemy. Pierwotna lista zmian go pomijała. |
| 2 | Zakaz użycia `OccupancyWindow.ForOffice` | `Rezerwo.Api.Rooms.OccupancyWindow.ForOffice` | Metoda liczy `today.AddDays(-offset)` od `TimeZoneInfo.ConvertTime(now, zone).Date`, czyli od poniedziałku 00:00. Potwierdza to `OccupancyWindowTests.Office_local_midnight_rotates_the_bucket` (granica 2026-12-13T23:00:00Z, czyli północ w Warszawie). Nazwa sugeruje „tydzień biura”, ale nie spełnia polityki 06:00. |
| 3 | Strefę trzeba dołączyć z `offices` | `RoomRow` (`file sealed record`), SQL w `RoomsController.List` | `RoomRow` ma tylko pola tabeli `rooms`, a zapytanie to `SELECT ... FROM rooms WHERE ...`, bez JOIN. Strefa jest w `offices.time_zone` (`001_init.up.sql`). Pierwotny zapis „pobierz strefę przez projekcję `RoomRow`” zakładał pole, którego tam nie ma. |
| 4 | Konkretny podpis konstruktora | `RoomsController(Db db)` | Dziś konstruktor przyjmuje tylko `Db`. `TimeProvider` jest zarejestrowany w `Program.cs` (`AddSingleton<TimeProvider>(TimeProvider.System)`) i podmieniany w `ApiFactory`, więc wystarczy dodać parametr. |
| 5 | Granice przekazywać jako `DateTime` UTC, nie jako tekst ISO | `bookings.starts_at_utc TEXT`, `Db.SqliteDateTimeOffsetHandler.SetValue`, `RoomsController.Availability` | `Microsoft.Data.Sqlite` 10.0.11 zapisuje `DateTime` jako `2026-11-23 05:00:00` (sprawdzone). Porównanie w SQLite jest tekstowe, a `'2026-11-23T05:00:00Z' < '2026-11-23 05:00:01'` zwraca 0. Kod repo zawsze przekazuje `.UtcDateTime` (`Availability`, `BookingService`, `SeedAsync`). |
| 6 | Kolejność: `CreateClient` przed `AdjustTime` | `Program.cs` (`db.SeedAsync(...)` przy starcie), `SqliteExtensions.SeedAsync`, `ApiFactory.Clock` | Seed używa `time.GetUtcNow()` w chwili startu hosta. Nadchodzące rezerwacje tworzy od `now.Date.AddDays(1)` w salach 1–5. Gdy zegar przestawi się na 2026-11-25 przed startem, trafią one do testowanego tygodnia Warszawy. |
| 7 | `AdjustTime`, nie `SetUtcNow` | `FakeTimeProvider` (9.10.0) | Sprawdzone: `SetUtcNow` na wcześniejszą chwilę rzuca `ArgumentOutOfRangeException`, a `AdjustTime` cofa zegar. Plan już wskazywał `AdjustTime`, dodano uzasadnienie. |
| 8 | Zakres pozycyjnego rekordu `Room` | `Rezerwo.Api.Rooms.Room` | `new Room(` występuje tylko w `RoomsController.List`. `AdminRoomsController` zwraca typ anonimowy `{ id }`. Dodanie parametru nie łamie innych tras. |
| 9 | Dokładniejsze typy `FinanceWeek` | `FinanceWeek.Bounds`, `LocalDay`, `FollowingMidnightUtc` | Refleksja: `Bounds` zwraca `ValueTuple<DateTime, DateTime>`, `Kind=Unspecified`. Dla daty w niedzielę (Lizbona, 2026-11-29) zwraca tydzień od poprzedniego poniedziałku, a dla poniedziałku tydzień od tego poniedziałku. Wszystkie granice z planu (05:00Z/06:00Z, DST 2027-03-29T04:00Z) potwierdziły się. Dodano przykład Lizbony dla DST. |
| 10 | Dodano przypadek północy UTC | `FinanceWeek.LocalDay` | Dla 2026-11-29T23:30:00Z `LocalDay` zwraca w Warszawie poniedziałek 2026-11-30, a w Lizbonie niedzielę 2026-11-29. Krok 5 (cofnięcie o tydzień) jest więc potrzebny także przy przełomie doby UTC, nie tylko między 00:00 a 06:00 UTC. |
| 11 | Dokładne identyfikatory sal | `SqliteExtensions.SeedAsync` (tablica `rooms`) | Aktywne sale: 1–5 (biuro 1) i 7–9 (biuro 2). Sala 6 ma `is_active=0`, a `List` filtruje `is_active=1`. |

Elementy pierwotnego planu potwierdzone bez zmian: granice w tabeli, `Bounds` w czasie lokalnym, potrzeba osobnej konwersji obu granic, cofnięcie o tydzień w poniedziałek przed 06:00, kryteria filtrów (`StringComparer.OrdinalIgnoreCase` w `List`).

## D. Czego nie potwierdziłem

- **Nie użyłem LSP C#.** Zgodnie z nazwą pliku (`without-lsp`) weryfikacja była bez LSP. Nie mam zdekompilowanego ciała `FinanceWeek`. Zachowanie znam tylko z wywołań dla wybranych dat (listopad 2026, marzec 2027, październik 2026), więc nie wykluczam innych przypadków brzegowych, np. stref bez DST czy dat granicznych roku.
- Granice 06:00 nie wypadają na zmianę czasu w `Europe/Warsaw` i `Europe/Lisbon` (zmiany są o 01:00–03:00). Dlatego `ConvertTimeToUtc` nie trafi na czas nieistniejący ani niejednoznaczny. Nie sprawdzałem, jak zachowałby się dla innych stref.
- Treść strony OpenWiki `openwiki/week-policy.md#finance-week` przejąłem z pierwotnego planu. Nie czytałem jej ponownie w tej sesji.
- Nie uruchomiłem `./check.sh api` ani testów e2e, bo zmiany dotyczą tylko planu. Nie sprawdziłem też, czy UI w `web/` zależy od dokładnego zestawu pól `/rooms`.
