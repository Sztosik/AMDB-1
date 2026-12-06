# Architektury i modele danych biznesowych - Warsztat 2

Autorzy: Przemysław Cwalina, Przemysław Bogdański, Jędrzej Stasik, Krzysztof Andrzejewski, Tomasz Paś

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
- **SQL**: Q1-Q3, Q9-Q11 – unikalność email, ACID.
- **Klucz-wartość**: Q4–Q6, Q8.
- **InfluxDB (NoSQL, szeregi czasowe)**: dodatkowo cały status pojazdu (GPS, bateria, status) zapisywany jako historia w czasie (Q7).

# Część 2 – Model relacyjny, NoSQL, hybryda

## 1. Model relacyjny (SQL)
Z ERD: encja → tabela, 1:N → FK po stronie N, encja słaba → PK złożony z FK, atrybut złożony (GPS) → lat/lon.

```mermaid
erDiagram
    UZYTKOWNIK ||--o{ KARTA_PLATNICZA : posiada
    UZYTKOWNIK ||--o{ WYPOZYCZENIE : dokonuje
    TYP_POJAZDU ||--o{ POJAZD : klasyfikuje
    POJAZD ||--o{ WYPOZYCZENIE : "jest wypozyczany"
    WYPOZYCZENIE ||--o{ PLATNOSC : "rozliczane przez"
    KARTA_PLATNICZA ||--o{ PLATNOSC : obciazana

    UZYTKOWNIK {
        bigint id_uzytkownika PK
        varchar imie
        varchar nazwisko
        varchar email UK
        varchar telefon
        timestamp data_rejestracji
    }
    KARTA_PLATNICZA {
        varchar numer_karty PK
        bigint id_uzytkownika FK
        date data_waznosci
        varchar kod_cvc
    }
    TYP_POJAZDU {
        varchar nazwa PK
        decimal stawka_za_minute
    }
    POJAZD {
        varchar nr_identyfikacyjny PK
        varchar nazwa_typu FK
        smallint poziom_baterii
        varchar status
        decimal ost_lat
        decimal ost_lon
    }
    WYPOZYCZENIE {
        bigint id_wypozyczenia PK
        varchar nr_pojazdu FK
        bigint id_uzytkownika FK
        timestamp data_rozpoczecia
        timestamp data_zakonczenia
        decimal konc_lat
        decimal konc_lon
    }
    PLATNOSC {
        bigint id_platnosci PK
        bigint id_wypozyczenia FK
        varchar numer_karty FK
        timestamp data_transakcji
        decimal kwota
        varchar status
    }
```

Obsługuje: Q1–Q3, Q9–Q11.

## 2. Klucz-wartość (Q4–Q6, Q8)
| Klucz | Wartość | Zapytanie |
|---|---|---|
| `pojazd:{nr}` | {typ, bateria, status, lat, lon} | Q5, Q6, Q8 |
| `obszar:{geohash}` | zbiór nr dostępnych pojazdów | Q4 |
| `wypozyczenie:{rentalID}` | {id_uzytkownika, nr_pojazdu, start, cardID} – aktywny przejazd | Q6, Q8 |

Po Q8 zakończony przejazd zapisywany jest do WYPOZYCZENIE w SQL (Q9, Q10), a klucz usuwany.

## 3. InfluxDB – szeregi czasowe (Q7)
Measurement `pojazd_status`: tagi `nr_pojazdu`, `typ`; pola `lat`, `lon`, `bateria`, `status`; znacznik czasu. Surowe punkty trzymane 30–90 dni, agregaty dłużej.

## 4. Dlaczego tak
| Dane | Model | Powód |
|---|---|---|
| Użytkownicy, karty, cennik, płatności, historia | SQL | unikalność email, FK, transakcje ACID przy płatności |
| Stan pojazdu, aktywny przejazd | Klucz-wartość | dostęp po kluczu, latencja <50ms, bardzo dużo odczytów |
| Strumień GPS/bateria | InfluxDB | zapis co kilka s, dane uporządkowane czasem |

**SQL jako system-of-record.** Dane finansowe i osobowe wymagają silnych gwarancji: unikalny email, spójne FK, transakcyjne naliczenie płatności i możliwość audytu. Tabele `UZYTKOWNIK`, `KARTA_PLATNICZA`, `WYPOZYCZENIE` i `PLATNOSC` są znormalizowane, a historia przejazdów (Q10) korzysta z indeksu po użytkowniku i dacie. SQL nie obsługuje jednak dobrze hot path - Q4 wymagałoby kosztownych zapytań przestrzennych, a Q7 generowałoby ogromny wolumen zapisów.

**Klucz-wartość dla hot path.** Q4–Q6 i Q8 to najczęstsze operacje, wykonywane po znanym kluczu: `pojazd:{nr}`, `obszar:{geohash}`, `wypozyczenie:{rentalID}`. Redis daje dostęp w czasie stałym, proste aktualizacje statusu i naturalne skalowanie poziome. Cena: stan jest zdenormalizowany i ostatecznie spójny, więc po restarcie lub awarii trzeba go odtworzyć z SQL/InfluxDB. Dlatego Redis jest materializacją widoku, a nie źródłem prawdy.

**InfluxDB dla telemetrii.** Q7 zapisuje pomiary co kilka sekund i nigdy ich nie nadpisuje. Model szeregów czasowych daje naturalną historię, retencję i agregacje, których SQL nie zapewnia bez partycjonowania i własnych jobów. InfluxDB nie uczestniczy w transakcji płatności, więc jego opóźnienie nie blokuje rozliczeń.

**Dlaczego nie inne modele.** Dokumentowy (MongoDB) kusiłby zagnieżdżeniem wypożyczenia z płatnościami, ale duplikowałby dane użytkownika i pojazdu oraz utrudniał raportowanie finansowe. Grafowy (Neo4j) sprawdziłby się przy rekomendacjach i wykrywaniu nadużyć, ale relacje w MobiGo są proste (1:N), więc traversal nie wnosi wartości. Szerokie kolumny (Cassandra) byłyby alternatywą dla InfluxDB przy większej skali telemetrii, lecz tracimy funkcje time-series.

**Hybryda i jej koszt.** Połączenie SQL + Redis + InfluxDB daje niską latencję, skalę i historię, ale wprowadza wiele źródeł prawdy. Trzeba jawnie rozstrzygnąć, które dane są autorytatywne, a które odtwarzalne, oraz obsłużyć spójność przez outbox, idempotencję płatności i cykliczną uzgadnianie stanu. To dodatkowa złożoność operacyjna - trzy systemy, trzy backupy, trzy strategie monitoringu. Mimo tego zysk przewyższa koszt, bo hot path i telemetria mają zupełnie inne wymagania niż rozliczenia.
