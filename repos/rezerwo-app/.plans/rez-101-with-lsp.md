# REZ-101: poprawiony plan (weryfikacja z LSP C#)

Ten plik łączy poprawione wersje `.plans/REZ-101.md` (część A) i `.plans/REZ-101-changes.md` (część B). Oryginały zostały bez zmian.
Część C opisuje każdą poprawkę: symbol, którego dotyczy, i to, co w kodzie ją uzasadnia. Część D wymienia, czego nie potwierdziłem.

Metoda weryfikacji: LSP C# (`csharp-ls`) w kontenerze `dotnet`, zgodnie z `../../AGENTS.md`. Wbudowane narzędzie LSP Claude Code nie ma serwera C# (`csharp-ls` nie jest w `$PATH` hosta).
- `csharp-definition PLIK WIERSZ KOLUMNA [metody]`: definicje i lista metod.
- Kopia tego skryptu w `/tmp` kontenera z tym samym przebiegiem LSP. Kopia wypisuje pełne źródło z `csharp/metadata` (zdekompilowane typy z `Rezerwo.Finance.Weeks.dll` i `Microsoft.Extensions.TimeProvider.Testing`) oraz wyniki `textDocument/references` i `textDocument/hover`.

---

## A. Plan (`REZ-101.md`, poprawiony)

# REZ-101: Tygodniowa liczba rezerwacji sal

Status: szkic. Otwarte pytanie rozstrzygnięto w OpenWiki.

Zwracaj `weekly_booking_count` jako liczbę całkowitą dla każdej sali z `GET /rooms`.
Użyj typu `Room` dla tej trasy. `Room` jest konstruowany tylko w `RoomsController.List`.
Zachowaj aktywne sale bez pasujących rezerwacji. Zwracaj dla nich zero.
Zachowaj filtr biura i filtr wyposażenia bez rozróżniania wielkości liter.
Nie zmieniaj odpowiedzi administracyjnych, odpowiedzi o dostępności (`Availability`) ani innych tras.
Interfejs użytkownika, wykresy i eksporty są poza zakresem. Kontrakt `GET /rooms` w `../rezerwo-e2e` trzeba jednak zaktualizować (patrz B).

## Reguła tygodnia

Pobierz bieżący czas z `TimeProvider`.
Wyznacz bieżący tydzień osobno w strefie czasowej każdego biura (`offices.time_zone`).
Zlicz potwierdzone rezerwacje (`status='confirmed'`), których początek przypada od początku tygodnia włącznie do końca tygodnia wyłącznie.

**Nie używaj `OccupancyWindow.ForOffice`.** Ta metoda wyznacza tydzień od poniedziałku 00:00 czasu lokalnego, a nie od 06:00.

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

### API `FinanceWeek` (sprawdzone przez LSP: zdekompilowane źródło)

`Rezerwo.Finance.Weeks.FinanceWeek` to `public static class` z trzema metodami (`documentSymbol`):

```csharp
public static DateTimeOffset FollowingMidnightUtc(DateOnly day, TimeZoneInfo zone)
    => TimeZoneInfo.ConvertTimeToUtc(day.AddDays(1).ToDateTime(TimeOnly.MinValue), zone);

public static DateOnly LocalDay(DateTimeOffset instant, TimeZoneInfo zone)
    => DateOnly.FromDateTime(TimeZoneInfo.ConvertTime(instant, zone).DateTime);

public static (DateTime start, DateTime endExclusive) Bounds(DateOnly date, TimeZoneInfo zone)
{
    ArgumentNullException.ThrowIfNull(zone, "zone");
    DateTime item = date.AddDays((0 - (date.DayOfWeek + 6)) % 7).ToDateTime(new TimeOnly(6, 0));
    return (start: item, endExclusive: item.AddDays(7.0));
}
```

| Metoda | Zwraca | Zachowanie wynikające ze źródła |
|---|---|---|
| `LocalDay(DateTimeOffset instant, TimeZoneInfo zone)` | `DateOnly` | data kalendarzowa `instant` w strefie biura |
| `Bounds(DateOnly date, TimeZoneInfo zone)` | `(DateTime start, DateTime endExclusive)` | poniedziałek 06:00 tygodnia zawierającego `date` (pon. → ten sam dzień, niedz. → 6 dni wstecz) i +7 dni kalendarzowych. **`zone` służy tylko do sprawdzenia `null`**. Wynik to czysta data i godzina lokalna z `DateOnly.ToDateTime`, bez `SpecifyKind`, więc `Kind=Unspecified` |
| `FollowingMidnightUtc(DateOnly day, TimeZoneInfo zone)` | `DateTimeOffset` | lokalna północ następnego dnia w UTC. Używana tylko w `Availability` (`findReferences`) i do tygodnia się nie nadaje |

Pułapki wynikające z tego kodu:

- `Bounds` nie używa strefy, więc dla Warszawy i Lizbony zwraca identyczne wartości (np. `2026-11-23 06:00`–`2026-11-30 06:00`). Bezpośrednie porównanie ich z `starts_at_utc` przesuwa okno o offset strefy. Obie granice trzeba przeliczyć przez `TimeZoneInfo.ConvertTimeToUtc(DateTime, TimeZoneInfo)`. Według hovera ta metoda zwraca `DateTime` z `Kind=Utc` i rzuca `ArgumentException` dla czasu nieistniejącego w strefie albo dla `Kind=Utc`/`Local` z niepasującą strefą. `Kind=Unspecified` z `Bounds` jest więc poprawnym wejściem.
- `Bounds` dostaje tylko datę, bez godziny. W poniedziałek przed 06:00 czasu lokalnego zwraca tydzień, który jeszcze się nie zaczął. Przykład: dla 2026-11-30T02:00:00Z w Warszawie `LocalDay` = 2026-11-30 (poniedziałek), a `Bounds` zaczyna się o 2026-11-30 06:00 lokalnie (05:00Z), chociaż `now` należy do tygodnia od 2026-11-23. To samo dotyczy 2026-11-29T23:30:00Z: w Warszawie to już poniedziałek 00:30, a w Lizbonie jeszcze niedziela 23:30.
- `endExclusive = start.AddDays(7)` to dodanie 7 dni kalendarzowych w czasie lokalnym, a nie 7 × 24 h. Po `ConvertTimeToUtc` tydzień ze zmianą czasu trwa 167 h albo 169 h. Przykład: tydzień od 2027-03-22 trwa w Warszawie od 05:00Z do 2027-03-29T04:00:00Z, a w Lizbonie od 06:00Z do 2027-03-29T05:00:00Z. Koniec trzeba przeliczać osobno, a nie liczyć jako `startUtc + 7 dni`.

## Kroki implementacji

1. Zmień konstruktor na `RoomsController(Db db, TimeProvider time)`. `TimeProvider` jest zarejestrowany w `Program.cs` (`AddSingleton<TimeProvider>(TimeProvider.System)`) i podmieniany w `ApiFactory`. Pobierz `now = time.GetUtcNow()`.
2. Rozszerz zapytanie w `List` o `JOIN offices o ON o.id=r.office_id` i dodaj `time_zone` do projekcji `RoomRow`. Dziś `RoomRow` ani jego SQL nie zawierają strefy biura.
3. Dla każdej strefy biura z wyniku (`TimeZoneInfo.FindSystemTimeZoneById(time_zone)`, jak w `Availability`) wyznacz `day = FinanceWeek.LocalDay(now, zone)` i `(start, endExclusive) = FinanceWeek.Bounds(day, zone)`.
4. Przelicz **obie** granice na UTC osobno: `TimeZoneInfo.ConvertTimeToUtc(start, zone)` i `TimeZoneInfo.ConvertTimeToUtc(endExclusive, zone)`.
5. Jeśli `now < startUtc` (poniedziałek przed 06:00 czasu lokalnego), weź tydzień wcześniejszy: `Bounds(day.AddDays(-7), zone)`, i przelicz jego granice według kroku 4.
6. Zlicz potwierdzone rezerwacje dla każdej sali warunkiem `startUtc <= starts_at_utc < endUtc`. Granice przekazuj do SQL jako `DateTime` UTC (`.UtcDateTime` albo wynik `ConvertTimeToUtc`), tak jak robią to `Availability`, `SeedAsync` i `SqliteDateTimeOffsetHandler.SetValue`. Nie przekazuj tekstu ISO z `T`/`Z`: `starts_at_utc` jest kolumną `TEXT` i porównanie jest tekstowe. Granice są wyznaczane per biuro: przekaż je per biuro (np. `CASE`/`UNION` albo osobne zapytanie dla każdego biura) albo policz w pamięci po pobraniu rezerwacji.
7. Zachowaj aktywne sale bez pasujących rezerwacji i zwróć dla nich zero (`LEFT JOIN` albo słownik z wartością domyślną 0).
8. Zmapuj wyniki na `Room` w `RoomsController.List`.

## Kryteria akceptacji

- Użyj `ApiFactory.Clock` (`FakeTimeProvider`) i odizolowanej bazy SQLite z `ApiFactory`.
- Seed (`SqliteExtensions.SeedAsync`, wywoływany tylko z `Program.cs:34` przy starcie hosta) używa `time.GetUtcNow()` z chwili startu. **Utwórz klienta (`CreateClient`) przed zmianą zegara.** Inaczej nadchodzące rezerwacje seedu (`now.Date.AddDays(1 + i/4)`, sale 1–5) trafią do testowanego tygodnia. Przy domyślnym zegarze (2026-12-01T09:00:00Z) seed nie tworzy rezerwacji aktywnych sal w tygodniu od 2026-11-23: historyczne są z 1–14.11, `Bzura` (17–20.11) jest nieaktywna, a nadchodzące zaczynają się 2.12.
- Potem ustaw zegar przez `Clock.AdjustTime` na chwilę wcześniejszą niż domyślna data w fabryce. `SetUtcNow` rzuca `ArgumentOutOfRangeException` („Cannot go back in time”) przy cofaniu czasu.
- Wstawiaj rezerwacje testowe parametrami `DateTime` (UTC) przez Dapper albo przez API, a nie literałami ISO w SQL.
- Sprawdź odpowiedź HTTP jako JSON (`JsonElement`), bez nowego typu odpowiedzi C#.
- Sprawdź Warszawę i Lizbonę w chwili między granicami ich tygodni, np. 2026-11-25T12:00:00Z (środa, przed domyślnym 2026-12-01T09:00:00Z).
- Dodaj rezerwacje na obu granicach tygodnia: Warszawa 2026-11-23T05:00:00Z (liczona) i 2026-11-30T05:00:00Z (nieliczona), Lizbona 2026-11-23T06:00:00Z (liczona) i 2026-11-30T06:00:00Z (nieliczona). Dodaj też rezerwację o 2026-11-23T05:30:00Z w Lizbonie. Jest poza tygodniem Lizbony, choć mieści się w tygodniu Warszawy.
- Zegar w poniedziałek przed 06:00 czasu lokalnego (np. 2026-11-30T02:00:00Z) liczy jeszcze tydzień od 2026-11-23, a nie tydzień od 2026-11-30.
- Rezerwacja potwierdzona na początku tygodnia jest uwzględniona, a na końcu nie.
- Rezerwacja, która tylko nachodzi na tydzień, bo zaczęła się przed nim, jest wyłączona z licznika.
- Rezerwacja anulowana nie jest uwzględniona. Sala bez pasujących rezerwacji nadal jest na liście z licznikiem zero.
- Stały zegar daje osobne granice tygodnia dla Warszawy i Lizbony.
- Nadal działają filtry `officeId` i `equipment`, drugi bez rozróżniania wielkości liter (`StringComparer.OrdinalIgnoreCase`).
- Tylko `GET /rooms` zwraca nowe pole.
- Sprawdź dokładne identyfikatory sal i ich liczniki (aktywne: Warszawa 1–5, Lizbona 7–9; sala 6 `Bzura` jest nieaktywna i nie występuje na liście).
- Test e2e `../rezerwo-e2e/tests/api-rooms.spec.ts` przechodzi z nowym polem.

---

## B. Lista zmian w plikach (`REZ-101-changes.md`, poprawiona)

# REZ-101: Lista zmian w plikach

Ścieżki są podane względem katalogu głównego klonu warsztatowego.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

Zmień konstruktor na `RoomsController(Db db, TimeProvider time)`. W `List` dołącz `offices` do zapytania i dodaj `time_zone` do pliku-lokalnego rekordu `RoomRow`. Dla każdej strefy wyznacz `FinanceWeek.LocalDay(time.GetUtcNow(), zone)` (`DateOnly`), a potem `FinanceWeek.Bounds(day, zone)`. `Bounds` ignoruje strefę i zwraca granice w czasie lokalnym (`DateTimeKind.Unspecified`). Obie granice przelicz osobno na UTC przez `TimeZoneInfo.ConvertTimeToUtc(..., zone)`. Jeśli `now` jest przed początkiem (poniedziałek przed 06:00), użyj `Bounds(day.AddDays(-7), zone)`. Granice przekazuj do SQL jako `DateTime` UTC i porównuj z `starts_at_utc`: początek włącznie, koniec wyłącznie, tylko `status='confirmed'`. Nie używaj `OccupancyWindow.ForOffice` ani `FinanceWeek.FollowingMidnightUtc`. Nie zmieniaj `Availability`. Uzupełnij konstrukcję `Room` w `List` o licznik.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

Dodaj parametr `int weekly_booking_count` do pozycyjnego rekordu `Room`. Jedyne miejsce, które go konstruuje, to `RoomsController.List`. Nie zmieniaj `Office` ani `RoomRequest`.

## Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Użyj `ApiFactory`. Najpierw wywołaj `CreateClient()`, żeby seed użył domyślnego zegara, potem `Clock.AdjustTime(...)`. Rezerwacje testowe wstawiaj parametrami `DateTime` UTC. Sprawdź obie granice tygodnia dla Warszawy i Lizbony, poniedziałek przed 06:00 czasu lokalnego, rezerwację zaczętą przed tygodniem, anulowane rezerwacje, liczniki zerowe i oba filtry sal. Odpowiedź czytaj jako `JsonElement`.

## Zmień `repos/rezerwo-e2e/tests/api-rooms.spec.ts`

Test „GET /rooms zwraca uzgodniony zestaw pól sali” porównuje dokładną, posortowaną listę kluczy (`expect(Object.keys(room).sort()).toEqual([...])`). Dodaj do niej `"weekly_booking_count"`, na ostatniej pozycji w kolejności alfabetycznej.

---

## C. Poprawki i ich uzasadnienie w kodzie

| # | Poprawka | Symbol | Co w kodzie ją uzasadnia (dowód LSP) |
|---|---|---|---|
| 1 | `Bounds` ignoruje strefę: wyjaśniono, dlaczego wynik jest taki sam dla obu biur | `FinanceWeek.Bounds` | Zdekompilowane źródło (`csharp/metadata`): `zone` występuje tylko w `ArgumentNullException.ThrowIfNull(zone, "zone")`. Granica to `date.AddDays(-(DayOfWeek+6)%7).ToDateTime(new TimeOnly(6,0))`, a koniec to `item.AddDays(7.0)`. Pierwotny plan opisywał efekt („te same wartości”), ale nie przyczynę. |
| 2 | Koniec tygodnia to +7 dni **lokalnie**, a nie 7 × 24 h | `FinanceWeek.Bounds` (`item.AddDays(7.0)`) | `AddDays` na `DateTime` `Unspecified` nie zna strefy. Różnicę 167/169 h przy zmianie czasu daje dopiero `ConvertTimeToUtc` na końcu. Uzasadnia to krok 4 (osobna konwersja obu granic). |
| 3 | Potwierdzono warunki poprawnej konwersji do UTC | `TimeZoneInfo.ConvertTimeToUtc(DateTime, TimeZoneInfo)` | Hover: zwraca `DateTime` z `Kind=Utc` i rzuca `ArgumentException`, gdy `Kind=Utc`/`Local` nie pasuje do strefy albo czas jest nieistniejący. `Bounds` daje `Unspecified`, więc konwersja jest dozwolona. Ten sam wzorzec stosuje `OccupancyWindow.ForOffice`. |
| 4 | Zakaz użycia `OccupancyWindow.ForOffice` | `Rezerwo.Api.Rooms.OccupancyWindow.ForOffice` | Liczy `TimeZoneInfo.ConvertTime(now, zone).Date` cofnięte do poniedziałku, czyli 00:00, a nie 06:00. `findReferences`: używają jej tylko `OccupancyWindowTests` (wiersze 13–14, granica 2026-12-13T23:00:00Z = północ w Warszawie). |
| 5 | Zakaz użycia `FollowingMidnightUtc` do tygodnia | `FinanceWeek.FollowingMidnightUtc` | Źródło: `ConvertTimeToUtc(day.AddDays(1).ToDateTime(TimeOnly.MinValue), zone)`, czyli granica doby, nie tygodnia. `findReferences`: jedyne użycie to `RoomsController.Availability` (wiersz 62), którego nie zmieniamy. |
| 6 | Strefę trzeba dołączyć z `offices` | `RoomRow` (`file sealed record`), SQL w `RoomsController.List` | `findReferences(RoomRow)`: deklaracja i `QueryAsync<RoomRow>` w `List`. Rekord ma tylko pola z `rooms`, a SQL nie ma JOIN. Strefa jest w `offices.time_zone` (`001_init.up.sql`). Pierwotny zapis „pobierz strefę przez projekcję `RoomRow`” zakładał pole, którego tam nie ma. |
| 7 | Konkretny podpis konstruktora | `RoomsController` | `findReferences(RoomsController)` zwraca tylko deklarację, bo kontroler tworzy DI. Dodanie parametru nie łamie wywołań. `TimeProvider` jest zarejestrowany w `Program.cs:10` i podmieniany w `ApiFactory`. |
| 8 | Zakres zmiany rekordu `Room` | `Rezerwo.Api.Rooms.Room` | `findReferences(Room)`: deklaracja, typ zwracany `List` (wiersz 14) i `new Room(` w `List` (wiersz 35). Innych użyć nie ma, więc dodanie parametru pozycyjnego nie wpływa na inne trasy. |
| 9 | Kolejność: `CreateClient` przed `AdjustTime` | `SqliteExtensions.SeedAsync`, `ApiFactory.Clock` | `findReferences(SeedAsync)`: jedyne wywołanie to `Program.cs:34`, przy starcie hosta. Seed bierze `time.GetUtcNow()` i tworzy nadchodzące rezerwacje od `now.Date.AddDays(1)` w salach 1–5. |
| 10 | `AdjustTime`, nie `SetUtcNow` | `FakeTimeProvider.SetUtcNow`, `FakeTimeProvider.AdjustTime` | Hover `ApiFactory.Clock` → `FakeTimeProvider`. Źródło: `SetUtcNow` przy `value < _now` wywołuje `Throw.ArgumentOutOfRangeException(... "Cannot go back in time")`, a `AdjustTime` ustawia `_now = value` bez sprawdzenia. |
| 11 | Granice przekazywać jako `DateTime` UTC, nie tekst ISO | `bookings.starts_at_utc TEXT`, `Db.SqliteDateTimeOffsetHandler.SetValue`, `RoomsController.Availability` | `SetValue` ustawia `parameter.Value = value.UtcDateTime`. `Availability` i `SeedAsync.InsertBooking` przekazują `DateTime`. Ten sam typ parametru zapewnia ten sam format tekstu w kolumnie `TEXT`. |
| 12 | Przypadek północy UTC i poniedziałku przed 06:00 | `FinanceWeek.LocalDay` | Źródło: `DateOnly.FromDateTime(TimeZoneInfo.ConvertTime(instant, zone).DateTime)`, czyli data lokalna biura, a nie UTC. 2026-11-29T23:30:00Z to w Warszawie poniedziałek, a w Lizbonie niedziela. Krok 5 jest potrzebny w obu biurach. |
| 13 | Dokładne identyfikatory sal | `SqliteExtensions.SeedAsync` (tablica `rooms`) | Aktywne sale: 1–5 (biuro 1) i 7–9 (biuro 2). Sala 6 ma `is_active=0`, a `List` filtruje `is_active=1`. |
| 14 | Dodano zmianę testu e2e | `../rezerwo-e2e/tests/api-rooms.spec.ts` | `expect(Object.keys(room).sort()).toEqual([...])` porównuje dokładny zestaw kluczy. Nowe pole złamie test bez aktualizacji. Ten plik nie jest C#, więc sprawdziłem go grepem, nie przez LSP. |

Elementy pierwotnego planu potwierdzone bez zmian: sygnatury i typy zwracane `FinanceWeek` (hover i źródło), granice w tabeli, czas lokalny z `Bounds`, osobna konwersja obu granic, cofnięcie o tydzień w poniedziałek przed 06:00, filtry (`StringComparer.OrdinalIgnoreCase` w `List`).

## D. Czego nie potwierdziłem

- **Dokładny format tekstu, w którym `Microsoft.Data.Sqlite` zapisuje parametr `DateTime`** (oczekiwany `yyyy-MM-dd HH:mm:ss`). To wnętrze biblioteki, do którego LSP nie prowadzi z kodu repo. Nie uruchamiałem kodu w tej sesji. Zalecenie z kroku 6 opiera się na zgodności typu parametru z resztą kodu, a nie na sprawdzonym formacie.
- **Zachowanie `ConvertTimeToUtc` dla stref, w których 06:00 wypada na zmianę czasu.** Dla `Europe/Warsaw` i `Europe/Lisbon` zmiany są w nocy, więc 06:00 zawsze istnieje. Dla innych stref `ConvertTimeToUtc` może rzucić `ArgumentException` (hover). Seed ma tylko te dwie strefy.
- **Wartości UTC w przykładach** (05:00Z/06:00Z, DST 2027-03-29T04:00Z/05:00Z) wyliczyłem z kodu `Bounds` i reguł stref, ale nie wykonałem ich w tej sesji.
- **Treść polityki w OpenWiki** (`openwiki/week-policy.md#finance-week`) przejąłem z pierwotnego planu. Nie czytałem jej ponownie.
- `findReferences` nie obejmuje kodu TypeScript. Nie sprawdzałem, czy UI w `web/` zależy od dokładnego zestawu pól `/rooms`.
- Nie uruchomiłem `./check.sh api` ani testów e2e, bo zmiana dotyczy tylko planu.
