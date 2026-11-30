# MobiGo — dokumentacja modelu danych (ERD i model relacyjny)

## Cel i zakres

Diagram to konceptualny model danych MobiGo: 6 encji i 6 związków, każdy element wynika z opisu rzeczywistości biznesowej (`reality.md`). Model konceptualny nie zawiera kluczy obcych, typów danych ani tabel technicznych — te elementy zostały rozwinięte w sekcji z modelem relacyjnym.

Notacja ERD: crow's foot (Mermaid). Na diagramie są tylko nazwy atrybutów.

| Symbol | Znaczenie |
| --- | --- |
| dwie kreski | dokładnie 1 |
| kółko + „kurza stopka” | 0..N |
| linia ciągła | związek identyfikujący — encja po stronie N jest słaba |
| linia przerywana | związek nieidentyfikujący |

---

## Model konceptualny (ERD)

### Encje

Identyfikatory są naturalne — jedynym sztucznym jest `id_uzytkownika`, bo opis go wymienia.

| Encja | Co oznacza | Identyfikator | Atrybuty |
| --- | --- | --- | --- |
| UZYTKOWNIK | osoba zarejestrowana w aplikacji | id_uzytkownika (email unikalny — login) | imie, nazwisko, email, telefon, data_rejestracji |
| KARTA_PLATNICZA | karta dodana do opłacania przejazdów („metoda płatności”) | numer_karty | data_waznosci, kod_cvc |
| TYP_POJAZDU | rower elektryczny lub hulajnoga z własną stawką („cennik”) | nazwa | stawka_za_minute |
| POJAZD | konkretny pojazd w mieście | nr_identyfikacyjny (= kod QR) | poziom_baterii, status, ostatnia_lokalizacja |
| WYPOZYCZENIE | jeden przejazd od skanu QR do zakończenia | pojazd + data_godzina_rozpoczecia (encja słaba) | data_godzina_zakonczenia, lokalizacja_koncowa, czas_trwania (pochodny) |
| PLATNOSC | obciążenie karty za zakończony przejazd | wypożyczenie + data_transakcji (encja słaba) | kwota, status |

Lokalizacje to atrybuty złożone (szerokość, długość GPS), nie osobne encje.

### Związki i liczności

Wszystkie związki są typu 1:N, więc nie potrzeba encji asocjacyjnych — WYPOZYCZENIE łączy użytkownika z pojazdem.

| # | Związek | Liczność | Uzasadnienie |
| --- | --- | --- | --- |
| R1 | UZYTKOWNIK posiada KARTA_PLATNICZA | 1 : 0..N | karta należy do jednego użytkownika; konto istnieje, zanim doda kartę |
| R2 | UZYTKOWNIK dokonuje WYPOZYCZENIE | 1 : 0..N | każdy przejazd ma jednego użytkownika |
| R3 | POJAZD jest wypożyczany w WYPOZYCZENIE | 1 : 0..N, identyfikujący | przejazd dotyczy jednego pojazdu |
| R4 | TYP_POJAZDU klasyfikuje POJAZD | 1 : 0..N | pojazd ma jeden typ, typ wyznacza stawkę |
| R5 | WYPOZYCZENIE jest rozliczane przez PLATNOSC | 1 : 0..N, identyfikujący | 0 — przejazd trwa; N — ponowienia po nieudanej płatności |
| R6 | KARTA_PLATNICZA obciążana PLATNOSC | 1 : 0..N | płatność obciąża jedną wybraną kartę |

### Reguły biznesowe

Tych reguł z opisu nie da się narysować na diagramie, więc obowiązują obok niego.

- **B1** E-mail jest unikalny i służy jako login.
- **B2** Wypożyczenie wymaga co najmniej jednej karty.
- **B3** Rozpoczęcie zmienia status pojazdu na „wypożyczony”, zakończenie na „dostępny”.
- **B4** Kwota = czas_trwania $\times$ stawka_za_minute typu wypożyczonego pojazdu.
- **B5** Płatność powstaje dopiero po zakończeniu wypożyczenia.
- **B6** Obciążana karta musi należeć do użytkownika, który wypożyczył pojazd.
- **B7** Zakończenie jest późniejsze niż rozpoczęcie.

### Założenia i decyzje

- Ta sama karta nie występuje u dwóch użytkowników, więc numer karty ją identyfikuje.
- Pojazd nie może mieć dwóch wypożyczeń rozpoczętych w tej samej chwili.
- Płatność identyfikuje wypożyczenie i data transakcji.
- Cennik to stawka w TYP_POJAZDU, nie osobna encja — opis nie mówi o historii cen.
- KARTA_PLATNICZA zamiast ogólnej METODA_PLATNOSCI — opis zna tylko karty.
- `kod_cvc` zostaje, bo jest w opisie, mimo konfliktu z PCI DSS.
- Celowo pominięto encje bez pokrycia w opisie: stacje, strefy, promocje, osobny cennik.

---

## Model relacyjny

### Założenia transformacji (ERD $\rightarrow$ Model Relacyjny)

1. **Atrybuty złożone:** `ostatnia_lokalizacja` oraz `lokalizacja_koncowa` zostały rozbite na składowe atomowe (`_lat`, `_lon`) w celu spełnienia pierwszej postaci normalnej (**1NF**).
2. **Atrybuty pochodne:** `czas_trwania` w `WYPOZYCZENIE` oznaczono jako kolumnę wyliczalną/opcjonalną (można ją wyliczać w locie lub przechowywać dla wydajności rozliczeń).
3. **Encje słabe:** Klucze główne (PK) dla `WYPOZYCZENIE` i `PLATNOSC` są kluczami złożonymi, w których skład wchodzą klucze obce (FK) encji nadrzędnych.
4. **Identyfikatory naturalne:** Zachowano klucze ze specyfikacji (`numer_karty`, `nazwa`, `nr_identyfikacyjny`).

### Schemat relacyjny (zapis tekstowy)

* **UZYTKOWNIK** (<ins>id_uzytkownika</ins>, imie, nazwisko, email **[UNIQUE, NOT NULL]**, telefon, data_rejestracji)
* **KARTA_PLATNICZA** (<ins>numer_karty</ins>, *id_uzytkownika* **[FK -> UZYTKOWNIK]**, data_waznosci, kod_cvc)
* **TYP_POJAZDU** (<ins>nazwa</ins>, stawka_za_minute)
* **POJAZD** (<ins>nr_identyfikacyjny</ins>, *nazwa_typu_pojazdu* **[FK -> TYP_POJAZDU]**, poziom_baterii, status, ostatnia_lokalizacja_lat, ostatnia_lokalizacja_lon)
* **WYPOZYCZENIE** (<ins>*nr_identyfikacyjny_pojazdu* **[FK -> POJAZD]**, data_godzina_rozpoczecia</ins>, *id_uzytkownika* **[FK -> UZYTKOWNIK]**, data_godzina_zakonczenia, lokalizacja_koncowa_lat, lokalizacja_koncowa_lon, *czas_trwania*)
* **PLATNOSC** (<ins>*nr_identyfikacyjny_pojazdu*, *data_godzina_rozpoczecia* **[FK -> WYPOZYCZENIE]**, data_transakcji</ins>, *numer_karty* **[FK -> KARTA_PLATNICZA]**, kwota, status)

*(Legenda: <ins>podkreślenie</ins> = klucz główny PK, kursywa = klucz obcy FK lub atrybut pochodny)*

### Szczegółowy słownik relacji i więzów integralności

#### 1. `UZYTKOWNIK`
| Atrybut | Typ danych (propozycja) | Ograniczenia (Constraints) | Opis / Uwagi |
| :--- | :--- | :--- | :--- |
| **id_uzytkownika** | `INT` / `BIGINT` | `PRIMARY KEY` | Sztuczny identyfikator (jedyny w modelu) |
| imie | `VARCHAR(50)` | `NOT NULL` | |
| nazwisko | `VARCHAR(50)` | `NOT NULL` | |
| email | `VARCHAR(100)` | `UNIQUE`, `NOT NULL` | Reguła **B1** (login) |
| telefon | `VARCHAR(20)` | `NOT NULL` | |
| data_rejestracji | `TIMESTAMP` | `NOT NULL` | |

#### 2. `KARTA_PLATNICZA`
| Atrybut | Typ danych (propozycja) | Ograniczenia (Constraints) | Opis / Uwagi |
| :--- | :--- | :--- | :--- |
| **numer_karty** | `VARCHAR(19)` | `PRIMARY KEY` | Identyfikator naturalny (założenie unikalności) |
| **id_uzytkownika** | `INT` | `FOREIGN KEY`, `NOT NULL` | Relacja **R1** (właściciel karty) |
| data_waznosci | `DATE` / `VARCHAR(5)` | `NOT NULL` | Format np. `MM/RR` lub ostatni dzień miesiąca |
| kod_cvc | `VARCHAR(4)` | `NOT NULL` | Zachowane zgodnie z opisem rzeczywistości |

#### 3. `TYP_POJAZDU`
| Atrybut | Typ danych (propozycja) | Ograniczenia (Constraints) | Opis / Uwagi |
| :--- | :--- | :--- | :--- |
| **nazwa** | `VARCHAR(50)` | `PRIMARY KEY` | Np. `'hulajnoga'`, `'rower elektryczny'` |
| stawka_za_minute | `DECIMAL(6, 2)` | `NOT NULL`, `CHECK (> 0)` | Wyznacza koszt przejazdu |

#### 4. `POJAZD`
| Atrybut | Typ danych (propozycja) | Ograniczenia (Constraints) | Opis / Uwagi |
| :--- | :--- | :--- | :--- |
| **nr_identyfikacyjny** | `VARCHAR(30)` | `PRIMARY KEY` | Odpowiednik kodu QR na pojeździe |
| **nazwa_typu_pojazdu** | `VARCHAR(50)` | `FOREIGN KEY`, `NOT NULL` | Relacja **R4** (klasyfikacja pojazdu) |
| poziom_baterii | `SMALLINT` | `NOT NULL`, `CHECK (0..100)` | Wartość procentowa |
| status | `VARCHAR(20)` | `NOT NULL` | Np. `'dostępny'`, `'wypożyczony'`, `'serwis'` (**B3**) |
| ostatnia_lokalizacja_lat | `DECIMAL(9, 6)` | `NOT NULL` | Rozbity atrybut złożony (szerokość GPS) |
| ostatnia_lokalizacja_lon | `DECIMAL(9, 6)` | `NOT NULL` | Rozbity atrybut złożony (długość GPS) |

#### 5. `WYPOZYCZENIE` *(Encja słaba zależna od `POJAZD`)*
| Atrybut | Typ danych (propozycja) | Ograniczenia (Constraints) | Opis / Uwagi |
| :--- | :--- | :--- | :--- |
| **nr_identyfikacyjny_pojazdu** | `VARCHAR(30)` | `PRIMARY KEY`, `FOREIGN KEY` | Relacja identyfikująca **R3** |
| **data_godzina_rozpoczecia** | `TIMESTAMP` | `PRIMARY KEY` | Dyskryminator encji słabej |
| **id_uzytkownika** | `INT` | `FOREIGN KEY`, `NOT NULL` | Relacja **R2** |
| data_godzina_zakonczenia | `TIMESTAMP` | `NULL` | `NULL` w trakcie trwania przejazdu; reguła **B7** (`> rozpoczęcie`) |
| lokalizacja_koncowa_lat | `DECIMAL(9, 6)` | `NULL` | Rozbity atrybut złożony (`NULL` przed końcem jazdy) |
| lokalizacja_koncowa_lon | `DECIMAL(9, 6)` | `NULL` | Rozbity atrybut złożony (`NULL` przed końcem jazdy) |
| *czas_trwania* | `INT` | `NULL` *(kolumna wyliczalna)* | Atrybut pochodny (w minutach) używany we wzorze **B4** |

#### 6. `PLATNOSC` *(Encja słaba zależna od `WYPOZYCZENIE`)*
| Atrybut | Typ danych (propozycja) | Ograniczenia (Constraints) | Opis / Uwagi |
| :--- | :--- | :--- | :--- |
| **nr_identyfikacyjny_pojazdu** | `VARCHAR(30)` | `PRIMARY KEY`, `FOREIGN KEY` | Część złożonego FK z relacji identyfikującej **R5** |
| **data_godzina_rozpoczecia** | `TIMESTAMP` | `PRIMARY KEY`, `FOREIGN KEY` | Część złożonego FK z relacji identyfikującej **R5** |
| **data_transakcji** | `TIMESTAMP` | `PRIMARY KEY` | Dyskryminator encji słabej (pozwala na ponowienia) |
| **numer_karty** | `VARCHAR(19)` | `FOREIGN KEY`, `NOT NULL` | Relacja **R6** |
| kwota | `DECIMAL(8, 2)` | `NOT NULL`, `CHECK (>= 0)` | Wyliczana wg reguły **B4** |
| status | `VARCHAR(20)` | `NOT NULL` | Np. `'zakończona'`, `'nieudana'` |

### Odwzorowanie reguł biznesowych w bazie danych (SQL / Logika)

* **B1, B3, B7:** Realizowane bezpośrednio przez ograniczenia na poziomie tabel (`UNIQUE`, `CHECK (data_godzina_zakonczenia > data_godzina_rozpoczecia)`).
* **B2, B4, B5, B6:** Wymagają logiki aplikacyjnej lub wyzwalaczy bazodanowych (**Triggers**):
  * Przy próbie `INSERT` do `WYPOZYCZENIE` należy zweryfikować, czy w `KARTA_PLATNICZA` istnieje rekord dla danego `id_uzytkownika` (**B2**).
  * Przy `INSERT` do `PLATNOSC` należy sprawdzić, czy w powiązanym rekordzie `WYPOZYCZENIE` pole `data_godzina_zakonczenia IS NOT NULL` (**B5**) oraz czy `PLATNOSC.numer_karty` należy do tego samego `id_uzytkownika`, który widnieje w `WYPOZYCZENIE` (**B6**).