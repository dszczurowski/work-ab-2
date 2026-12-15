# REZ-101: Lista zmian w plikach

Ścieżki są podane względem katalogu głównego klonu warsztatowego.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomsController.cs`

Wstrzyknij `TimeProvider` do `RoomsController`. Pobierz strefę czasową biura przez projekcję `RoomRow`. Wyznacz `FinanceWeek.LocalDay(now, zone)` (`DateOnly`), potem `FinanceWeek.Bounds(day, zone)`, który zwraca granice w czasie lokalnym. Obie granice przelicz osobno na UTC przez `TimeZoneInfo.ConvertTimeToUtc(..., zone)`. Jeśli `now` jest przed początkiem (poniedziałek przed 06:00), użyj `Bounds(day.AddDays(-7), zone)`. Dopiero granice w UTC porównuj z `starts_at_utc` (początek włącznie, koniec wyłącznie). Zaktualizuj istniejący typ odpowiedzi `Room` zwracany przez `List`.

## Zmień `repos/rezerwo-app/api/src/Rezerwo.Api/Rooms/RoomModels.cs`

Dodaj `weekly_booking_count` do `Room`. Nie zmieniaj typów używanych przez pozostałe trasy.

## Dodaj `repos/rezerwo-app/api/tests/Rezerwo.Api.Tests/WeeklyRoomCountTests.cs`

Użyj stałego zegara dla Warszawy i Lizbony. Sprawdź obie granice tygodnia, poniedziałek przed 06:00 czasu lokalnego, anulowane rezerwacje, liczniki zerowe i oba filtry sal.
