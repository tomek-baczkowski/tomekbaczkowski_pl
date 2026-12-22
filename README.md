# tomekbaczkowski.pl

Statyczna strona Tomasza Bączkowskiego: aftersales, procesy, wdrożenia systemów i automatyzacje, a także turystyka i hobby.

## Jak to działa

- `src/pages/` – treść każdej podstrony (HTML). Na górze pliku komentarz z ustawieniami: adres (`path`), pozycja menu (`nav`), tytuł i opis dla Google.
- `src/partials/` – powtarzane bloki (`cta.html`: pasek kontaktu na końcu podstron).
- `src/layout.html` – nagłówek, menu, stopka i kształty z logo (SVG) wspólne dla wszystkich stron.
- `src/static/` – CSS, JavaScript, zdjęcia (WebP), kroje pisma, `llms.txt`.
- `build.py` – składa stronę do folderu `_site/` (Python 3, bez dodatkowych bibliotek). Wstawia twarde spacje po jednoliterowych spójnikach, tworzy `sitemap.xml`, `robots.txt` i przekierowania starych adresów (`/aftersales/`, `/kombucha/`, strony o nurkowaniu i fotografii z rejsów ze starego WordPressa → `/turystyka/`).
- `DESIGN.md` – kolory, kroje, odstępy, kształty z logo i komponenty. Nowe elementy projektujemy według niego.

Podgląd lokalnie: `python3 build.py && python3 -m http.server -d _site 8000`, potem http://localhost:8000.

## Mapa strony

| Adres | Plik |
| --- | --- |
| `/` | `index.html` |
| `/skuteczny-aftersales/` | `skuteczny-aftersales.html` |
| `/skuteczny-aftersales/wpisy/` | `wpisy.html` |
| `/dla-firm/` | `dla-firm.html` |
| `/kariera/` | `kariera.html` |
| `/projekty/` | `projekty.html` |
| `/projekty/cogito-crm/` | `cogito-crm.html` |
| `/turystyka/` | `turystyka.html` |
| `/o-mnie/` | `o-mnie.html` |
| `/kontakt/` | `kontakt.html` |
| `/polityka-prywatnosci/` | `polityka-prywatnosci.html` (adres musi zostać: formularze reklam Meta) |

Wersja angielska (`/en/`) powstanie po ukończeniu polskiej.

## Publikacja

Każdy push do gałęzi `main` uruchamia GitHub Actions (`.github/workflows/pages.yml`): budowanie i publikacja na GitHub Pages.
Jednorazowo w ustawieniach repozytorium: Settings → Pages → Source: **GitHub Actions**.

### Domena tomekbaczkowski.pl (jeszcze nieprzepięta)

Do zrobienia przed 19.11.2026, gdy strona jest zaakceptowana:

1. Dodać plik `src/static/CNAME` z jedną linią: `tomekbaczkowski.pl`. Nie dodawać wcześniej: podgląd pod adresem github.io zacząłby przekierowywać na starą stronę.
2. W DNS (cyber_Folks, Edycja strefy DNS): rekordy A dla `tomekbaczkowski.pl` na 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153 oraz CNAME `www` → `tomek-baczkowski.github.io`. Rekordów poczty (MX) nie ruszać.
3. W Settings → Pages wpisać domenę i włączyć „Enforce HTTPS”.
4. Sprawdzić, że `/polityka-prywatnosci/` działa pod nowym adresem. Dopiero potem wyłączyć stary hosting. Strefa DNS żyje dziś w tym hostingu: przed jego wyłączeniem przenieść DNS (np. na FreeDNS cyber_Folks) i odtworzyć rekordy.

## Analityka

Google Analytics 4 (identyfikator `G-KPECM69173`, konto Google Tomka), od 24.11.2026.
Skrypt `src/static/js/analityka.js` wczytuje GA4 dopiero po zgodzie odwiedzającego (okienko na dole strony, wybór zapamiętany w przeglądarce; link „Ustawienia statystyk” w stopce otwiera je ponownie). Kliknięcia e-mail, telefon i WhatsApp trafiają jako zdarzenia `kontakt_email`, `kontakt_telefon`, `kontakt_whatsapp`. Opis w polityce prywatności. Ten sam plik jest w repozytoriach kombuczka, rowerowy-komprachcice i tomekbaczkowski_pl – zmiany wprowadzać we wszystkich.

Google Search Console: weryfikacja plikiem `src/static/google3c1a9864a3aa46fe.html` (nie usuwać), mapa witryny przesłana 24.11.2026.

### Anonimowy licznik ruchu

`src/static/js/ruch.js` działa na każdej podstronie bez cookies, niezależnie od zgody na Google Analytics. Wysyła wejście (podstrona, źródło), kliknięcia kontaktu i wyjście (czas, przewinięcie) do skryptu Google `licznik/Kod.gs`, który zapisuje je w arkuszu „Ruch – tomekbaczkowski.pl” na koncie Google Tomka. Karty: „Ruch na stronie” (surowe dane) i „Ruch – podsumowanie”.

- Wzór: licznik z repozytorium rowerowy-komprachcice, tu bez rodzaju urządzenia i przeglądarki.
- Działa tylko pod adresem tomekbaczkowski.pl (nie w podglądzie) i pomija roboty oraz przeglądarki sterowane automatycznie.
- Testy: wejście z `?utm_source=test`, potem w edytorze skryptu funkcja `usunTestyRuchu`.
- Zmiana skryptu: wklej `licznik/Kod.gs` w Rozszerzenia → Apps Script, potem Wdróż → Zarządzaj wdrożeniami → edytuj → Nowa wersja. Adres `/exec` (w `src/layout.html`) zostaje ten sam.
- Wyłączenie licznika: usuń linię z `ruch.js` w `src/layout.html`.
