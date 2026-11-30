# Część 1 – Analiza domeny i wzorce dostępu

## 1. Encje (model konceptualny – skrót)
Użytkownik 1–N KartaPłatnicza · Użytkownik 1–N Wypożyczenie · Pojazd 1–N Wypożyczenie · Wypożyczenie 1–1 Płatność · KartaPłatnicza 1–N Płatność · Cennik 1–N Pojazd (po typie).

## 2. Wzorce dostępu
| ID | Zapytanie | Aktor | Cel biznesowy | Dane wejściowe | Dane wyjściowe | Częstość / latencja |
|---|---|---|---|---|---|---|
| Q1 | Odczyt | Użytkownik | Logowanie | email | userID, hasło/dane | Średnia / <100ms |
| Q2 | Zapis | Użytkownik | Rejestracja (unikalny email) | imię, nazwisko, email, tel. | userID, data rej. | Niska / <500ms |
| Q3 | Zapis | Użytkownik | Dodanie karty | userID, nr, ważność, CVC | cardID | Niska / <500ms |
| Q4 | Odczyt | Użytkownik | Mapa dostępnych pojazdów w pobliżu | GPS, promień | lista: vehicleID, typ, bateria, GPS | **Bardzo wysoka / <50ms** |
| Q5 | Odczyt | Użytkownik | Skan QR – dane pojazdu | vehicleID | typ, bateria, status | Wysoka / <50ms |
| Q6 | Zapis | Użytkownik | Start wypożyczenia + status „wypożyczony” | userID, vehicleID | rentalID, start | Wysoka / <100ms (transakcja) |
| Q7 | Zapis | Pojazd | Aktualizacja GPS i baterii | vehicleID, GPS, bateria | – | **Bardzo wysoka (co kilka s) / <20ms** |
| Q8 | Zapis | Użytkownik | Koniec wypożyczenia + status „dostępny” | rentalID, GPS | czas końca | Wysoka / <100ms |
| Q9 | Zapis | System | Naliczenie płatności | rentalID, cardID, cennik | paymentID, kwota, status | Wysoka / <1s (ACID) |
| Q10 | Odczyt | Użytkownik | Historia przejazdów (sort. po dacie) | userID | lista: data, pojazd, czas, kwota | Średnia / <200ms |
| Q11 | Odczyt | Serwis | Pojazdy z niską baterią / w serwisie | próg baterii, status | lista pojazdów + GPS | Niska / <1s |

**Hot Paths:** Q4–Q8 (cykl wypożyczenia i stan pojazdów).

## 3. Dobór modeli
- **SQL**: wszystkie dane i zapytania (Q1–Q11) – unikalność email, ACID.
- **Klucz-wartość**: dodatkowo cache dla Hot Paths Q4–Q8.
- **InfluxDB (NoSQL, szeregi czasowe)**: dodatkowo cały status pojazdu (GPS, bateria, status) zapisywany jako historia w czasie (Q7).
