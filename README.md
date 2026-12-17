# Notatnik v2 — Zadanie 4.2

Nowe repozytorium dla notatnika budowanego od specyfikacji. Pierwszy commit zawiera wyłącznie konstytucję projektu (`konstytucja.md`) oraz pierwszą decyzję o formacie zapisu danych (`decyzje/0001-format-pliku-notatek.md`), bez kodu aplikacji.

## Rozsortowanie dwunastu zdań

### Plik reguł
- Metoda nie może być dłuższa niż dwadzieścia linii.
- Nie zmieniaj plików, o które nie było prośby.
- Wszystkie pliki w UTF-8. *(dwuznaczne — zależy od tego, jakich plików dotyczy zdanie: jeśli chodzi o pliki źródłowe i sposób zapisywania kodu przez agenta w repozytorium, należy do **pliku reguł**; jeśli natomiast ma gwarantować, że wszystkie pliki danych użytkownika pozostaną zawsze czytelne z polskimi znakami niezależnie od przyszłych funkcji, trafia do **konstytucji**, a w odniesieniu do konkretnego pliku zapisu — do **specyfikacji**).*

### Specyfikacja
- Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.
- Notatki sortujemy od najnowszej.
- Program uruchamia się w mniej niż dwie sekundy. *(dwuznaczne — zależy od tego, jaką rolę pełni ten warunek: jako mierzalne kryterium akceptacji sprawdzane przy odbiorze konkretnej wersji lub funkcji należy do **specyfikacji**; jeśli jednak ma być stałą granicą na cały czas życia programu, której żadna nowa funkcja nie może złamać, trafia do **konstytucji**).*

### Konstytucja
- Program nie wymaga połączenia z internetem.
- Program jest dla jednej osoby na jednym komputerze.
- Komunikaty o błędach są po polsku.
- Dane nigdy nie opuszczają komputera użytkownika.

### Zapis decyzji
- Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.
- Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.

## Zasada z szablonu konstytucji Spec Kit

- **Zasada:** `II. CLI Interface` — każda biblioteka wystawia swoją funkcjonalność przez interfejs wiersza poleceń z tekstowym protokołem wejścia/wyjścia (`stdin`/argumenty → `stdout`, błędy → `stderr`) oraz obsługą zarówno formatu JSON, jak i formatu czytelnego dla człowieka.
- **Dlaczego dla notatnika byłaby bez sensu:** Dla prostego, jednoosobowego notatnika z interfejsem okienkowym i zapisem w jednym pliku tekstowym dokładanie osobnego interfejsu wiersza poleceń oraz obsługi formatu JSON byłoby bez sensu, bo tylko niepotrzebnie rozbudowałoby mały program, którego nikt nie będzie obsługiwał skryptami w terminalu.

## Źródła

- Szablon konstytucji GitHub Spec Kit (`templates/constitution-template.md`): https://github.com/github/spec-kit/blob/main/templates/constitution-template.md (data odczytania: 2026-12-17)
