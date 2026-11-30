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
        varchar nr_pojazdu PK,FK
        timestamp data_rozpoczecia PK
        bigint id_uzytkownika FK
        timestamp data_zakonczenia
        decimal konc_lat
        decimal konc_lon
    }
    PLATNOSC {
        varchar nr_pojazdu PK,FK
        timestamp data_rozpoczecia PK,FK
        timestamp data_transakcji PK
        varchar numer_karty FK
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
| `wypozyczenie:{nr_pojazdu}` | {id_uzytkownika, start} – aktywny przejazd | Q6, Q8 |

Po Q8 zakończony przejazd zapisywany jest do WYPOZYCZENIE w SQL (Q9, Q10), a klucz usuwany.

## 3. InfluxDB – szeregi czasowe (Q7)
Measurement `pojazd_status`: tagi `nr_pojazdu`, `typ`; pola `lat`, `lon`, `bateria`, `status`; znacznik czasu.

## 4. Dlaczego tak
| Dane | Model | Powód |
|---|---|---|
| Użytkownicy, karty, cennik, płatności, historia | SQL | unikalność email, FK, transakcje ACID przy płatności |
| Stan pojazdu, aktywny przejazd | Klucz-wartość | dostęp po kluczu, latencja <50ms, bardzo dużo odczytów |
| Strumień GPS/bateria | InfluxDB | zapis co kilka s, dane uporządkowane czasem |

Grafowy, dokumentowy i szerokich kolumn – brak uzasadnienia: relacje są proste (1:N), struktura danych stała.
