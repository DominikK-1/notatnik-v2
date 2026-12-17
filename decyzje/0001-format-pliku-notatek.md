# 0001 — Format pliku z notatkami

**Kontekst:** Zgodnie z konstytucją (pkt 3) notatki muszą być zapisane jako zwykły plik tekstowy, który da się bez problemu przeczytać i poprawić w dowolnym edytorze. W moim notatniku z Budowy 2 (`notatnik`) wyszło w praktyce, jak łatwo stracić tę czytelność: w rundach 1 i 5 (oraz w końcowej wersji `NoteStorage.cs`) bez sztywno zapisanego formatu aplikacja zapisywała dane do `%APPDATA%\Notatnik\notes.json`. Plik JSON miał identyfikatory GUID, łamanie linii jako `\r\n` oraz polskie znaki zakodowane jako ucieczki Unicode (`\u015B`, `\u0107`). Zupełnie inaczej wyglądały rundy 2–4, w których program zapisywał wszystko do jednego pliku `notatki.md` w UTF-8 bez BOM — tam wielolinijkowe wpisy, myślniki w tytułach i polskie znaki były od razu czytelne gołym okiem.

**Decyzja:** Wszystkie notatki przechowujemy w jednym pliku `notatki.md` kodowanym w UTF-8 bez BOM, w układzie sprawdzonym w rundzie 4 mojego notatnika z Budowy 2: każda notatka zaczyna się od nagłówka `## YYYY-MM-DD HH:mm — Tytuł`, po nim jest jedna pusta linia, a dalej treść (również wielolinijkowa). Kolejne wpisy oddziela pojedyncza pusta linia, a najnowsza notatka znajduje się na górze pliku.

**Odrzucone:**
- `notes.json` w `%APPDATA%\Notatnik\notes.json` (format z rundy 1 i 5 mojego notatnika z Budowy 2) — mimo wygodnej serializacji w C# i zapisu przez plik tymczasowy `.tmp`, ucieczki Unicode dla polskich znaków, `\r\n` i techniczne pola (`Id`, `UpdatedAt`) sprawiają, że ręczna edycja w zwykłym edytorze jest niewygodna i łatwo zepsuć składnię JSON.
- Osobny plik `.md` lub `.txt` na każdą notatkę — przy większej liczbie krótkich notatek katalog szybko robi się zaśmiecony i trudniej przejrzeć całą zawartość naraz w edytorze.

**Skutki:** Plik `notatki.md` da się od razu otworzyć, przejrzeć i poprawić w dowolnym edytorze bez uruchamiania programu. Ta decyzja wprowadza jednak konkretne trudności, które trzeba będzie zabezpieczyć w specyfikacji:
- kolejność „najnowsza na górze” oznacza konieczność przepisania całego pliku przy każdym zapisie, więc nieostrożny zapis może uszkodzić albo skasować wcześniejsze notatki (warto przenieść bezpieczny zapis przez plik tymczasowy `.tmp`, który miał `NoteStorage.cs` z rundy 5);
- format Markdown wymaga własnego parsera, który jest wrażliwy na treść i ręczne poprawki — linia w treści zaczynająca się od `## YYYY-MM-DD HH:mm — ...` może zostać błędnie rozpoznana jako kolejna notatka, a zmiana formatu daty albo usunięcie spacji wokół pauzy w edytorze zepsuje odczyt wpisu;
- brak technicznego pola `Id` i dokładność daty tylko do minut (`HH:mm`) sprawiają, że trzeba pilnować spójności kolejności i edycji, gdy dwie notatki powstaną w tej samej minucie.
