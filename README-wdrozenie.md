# WEWO Media — strona (pakiet wdrożeniowy) · wersja 3.1

Data: 6 grudnia 2026
Pliki: `index.html`, `og-image.jpg`, katalog `legal/` (12 stron prawnych + style + font), ten plik.

---

## 1. Co zmieniło się w wersji 3

**Paleta z logo, nie z interfejsu.** Wszystkie tokeny kolorów pochodzą teraz z logo WEWO: głęboka czerwień `#C81020` (wypełnienia, przyciski, wykresy, focus), jaśniejsza `#E83830` (hover, gradienty akcentu, poświata), ciepła czerń `#1C0A0E` w gradiencie ciemnych sekcji (`#111111 → #1C0A0E → #111111`). Tekst akcentowy na ciemnym tle to `#FF8B84` (AA ≈ 8:1); sam `#C81020` ma na `#111111` ok. 2,1:1, dlatego jest zarezerwowany dla wypełnień i przycisków z białym tekstem (≈ 8,9:1). Na jasnych sekcjach akcent to `#A50F1C` (AA na `#F9FAFB`). Stare niebieskie i fioletowe wartości zostały usunięte również z SVG, canvasu i skryptów.

**Nowa sekcja „Zespół”** (`#zespol`, pozycja w nawigacji we wszystkich 6 językach) — pięć osób: zdjęcie w kółku (osadzone jako base64, kwadrat z `object-fit: cover`), imię i nazwisko, rola w małym monospace z akcentem, 2–3 zdania opisu. Opisy PL i EN pełne, ES/FR/DE/NO skrócone do jednego–dwóch zdań; nazwy stanowisk po angielsku.

**Nowy adres**: ul. Mała 18/10a, 25-012 Kielce — w stopce, sekcji kontaktu, danych strukturalnych `Organization`, w plakietce hero i we wszystkich wersjach polityki prywatności. NIP PL7011167635 i KRS 0001061932 bez zmian.

**Panel reklamodawcy i wydawcy (nowe w 3.1).** W nagłówku, w menu mobilnym i w stopce (kolumna „Panel”) są przyciski do platformy afiliacyjnej Trackier: „Zaloguj się” → `https://wewo.trackier.io/login.html`, „Załóż konto → Reklamodawca” → `https://wewo.trackier.io/advertiser/register.html`, „Załóż konto → Wydawca” → `https://wewo.trackier.io/register.html`. Wszystkie otwierają się w nowej karcie (`target="_blank"` + `rel="noopener noreferrer"`), są przetłumaczone na 6 języków i nie wymagają żadnej konfiguracji — to zwykłe linki zewnętrzne. Przy szerokości poniżej 1200 px nagłówek zwija nawigację do menu, a przyciski platformy są wtedy w menu mobilnym (i w stopce).

**Prawdziwe strony prawne** zamiast modala z atrapą: `legal/privacy-*.html` (Polityka prywatności §1–§17 + Regulamin + Impressum) i `legal/tag-policy-*.html` (WEWO TAG Policy) — każda w sześciu językach, z pełnym tekstem, spisem treści, przełącznikiem języka i stopką.

## 2. Co jest inne względem obecnej strony

- Ciemna baza z jednym akcentem, wielka typografia Archivo (do 142 px), dane jako element graficzny — strona czyta się jak produkt spółki technologicznej, nie jak szablon agencji.
- Statystyki jako liczniki (50M+, 3,2x, 1500+, 100M+, 96%), case studies z wykresami, podgląd silnika retargetingowego z rozkładem czasu decyzji (47 ms).
- Usługi jako lista wierszy 01–06, proces jako os czasu wypełniająca się przy scrollu, trzy jasne sekcje dla rytmu.
- Zero zdjęć stockowych: wizualizacje generowane w kodzie (canvas, SVG, gradienty). Jedyne zdjęcia to portrety zespołu przekazane przez klienta.
- Teksty napisane od nowa; stare literówki („więcęj”, „mięsiecy”, „zastrzezone”) nie występują.

## 3. Wdrożenie — krok po kroku

1. **Strona główna**: `index.html` (samodzielny plik, bez zewnętrznych requestów).
2. **Katalog `legal/`**: wgraj całość obok `index.html` — 12 stron HTML, `legal.css` i `fonts/archivo-legal.woff2`. Linki w stopce i w banerze cookies prowadzą do wersji w aktualnie wybranym języku (`legal/privacy-<lang>.html`, `legal/tag-policy-<lang>.html`).
3. **Obrazek social**: `og-image.jpg` do katalogu głównego domeny (meta wskazują `https://wewomedia.com/og-image.jpg`).
4. **Formularz — endpoint**: w pierwszym bloku `<script>`:
   ```js
   const CFG = {
     endpoint: 'mailto:contact@wewomedia.com',
     fallbackEmail: 'contact@wewomedia.com'
   };
   ```
   `mailto:` otwiera program pocztowy klienta; adres `https://…` sprawia, że formularz wysyła `POST` z JSON-em (`imie`, `firma`, `email`, `telefon`, `usluga`, `budzet`, `wiadomosc`).
5. **Dane firmy**: stopka, sekcja kontaktu i JSON-LD — ul. Mała 18/10a, 25-012 Kielce, NIP PL7011167635, KRS 0001061932.
6. **Tłumaczenia dokumentów prawnych** — zaakceptowane do publikacji 6 grudnia 2026; wersja polska pozostaje wiążąca, pozostałe są informacyjne (zastrzeżenie na górze każdej strony).
7. **Panel (Trackier)** — nic do podmiany: linki są wpisane na stałe w trzech miejscach (nagłówek, menu mobilne, stopka). Jeśli adresy platformy się zmienią, szukaj w `index.html` frazy `wewo.trackier.io` (9 wystąpień) i podmień wszystkie.

## 4. Formularz

Pola: imię i nazwisko*, firma, e-mail*, telefon, usługa* (6 obszarów + „Nie wiem — doradźcie”), budżet (5 przedziałów), wiadomość, zgoda RODO*. Walidacja w języku interfejsu, błędy przy polu (`aria-invalid`, `role="alert"`), fokus na pierwszym błędnym. Wysyłka bez backendu — `mailto:` albo `POST`.

## 5. Cookies — jak podłączyć GA4 i Pixel

```html
<script type="text/plain" data-consent="analytics">/* GA4 */</script>
<script type="text/plain" data-consent="marketing">/* Meta Pixel */</script>
```

Banner: „Akceptuję wszystkie”, „Tylko niezbędne”, „Ustawienia”. Panel: Niezbędne (zawsze), Analityczne i Marketingowe (domyślnie OFF). Zapis w `localStorage` pod kluczem `wewo_consent` z wersją i datą; podniesienie `CK.version` wymusza ponowną zgodę. Stały przycisk „Ustawienia cookies” w stopce. Skrypty startują dopiero po zgodzie, bez zmiany kodu.

## 6. Wersje językowe strony

PL (domyślny), EN, ES, FR, DE, NO (bokmål). Wybór: `?lang=xx` → `localStorage` → język przeglądarki → polski. Przełącznik w nagłówku (nazwy języków, bez flag) i w menu mobilnym; `<html lang>` i meta aktualizują się przy zmianie. Liczby lokalnie (`3,2x` / `3.2x`), waluta w lokalnym zapisie.

**Wariant A (stan obecny)**: jeden plik, `?lang=`. Tagi `hreflang` w `<head>` wskazują warianty z parametrem.

**Wariant B**: kopie `index.html` w katalogach `/pl/`, `/en/`, `/es/`, `/fr/`, `/de/`, `/no/`, w każdym `?lang=` ustawiony na start, `canonical` i `hreflang` na ścieżki katalogów:
```html
<link rel="alternate" hreflang="pl" href="https://wewomedia.com/pl/">
<link rel="alternate" hreflang="en" href="https://wewomedia.com/en/">
<link rel="alternate" hreflang="es" href="https://wewomedia.com/es/">
<link rel="alternate" hreflang="fr" href="https://wewomedia.com/fr/">
<link rel="alternate" hreflang="de" href="https://wewomedia.com/de/">
<link rel="alternate" hreflang="no" href="https://wewomedia.com/no/">
<link rel="alternate" hreflang="x-default" href="https://wewomedia.com/pl/">
```

## 7. Dokumenty prawne

- `legal/privacy-<lang>.html` — Polityka prywatności (§1–§17), Regulamin, Impressum.
- `legal/tag-policy-<lang>.html` — WEWO TAG Policy: instrukcja techniczna, polityka bezpieczeństwa danych, zasady przetwarzania.
- Każda strona: nagłówek z logo i powrotem do strony, numeracja paragrafów identyczna we wszystkich wersjach, spis treści, przełącznik języka, `hreflang` + `x-default` = EN, `canonical`.
- „Polityka cookies” w stopce i w banerze prowadzi do `legal/privacy-<lang>.html#cookies` (§3 Rodzaje plików cookies).
- Szczegóły i zasady: `legal/README.md`.

## 8. Dostępność i technika

- Semantyczny HTML, jeden `h1`, skip link, `:focus-visible`, `prefers-reduced-motion`, działanie bez JS (polska treść widoczna).
- Kontrast AA: tekst `#9CA3AF` na `#111111` ≈ 7,5:1; akcent tekstowy `#FF8B84` ≈ 8:1; na jasnych sekcjach `#4B5563` ≈ 7,4:1 i `#A50F1C` ≈ 7,5:1.
- Panel cookies jako natywny `<dialog>`: focus trap, ESC, `aria-live`.
- 360 / 768 / 1440 / 1920 px bez poziomego przewijania; strona ~361 KB z fontami, portretami i sześcioma słownikami.

## 9. Sprawdzone przed oddaniem

- [x] Brak starych niebieskich/fioletowych wartości w `index.html` (grep: `5233ff`, `6647ff`, `7c3aed`, `4a2be8`, `9c8cff`, `1c0a2e` — zero trafień).
- [x] Nowy adres w stopce, kontakcie, JSON-LD i polityce prywatności; brak „Nowogrodzk” i „Warszawa” w treści strony.
- [x] Sekcja „Zespół” i pozycja w nawigacji działają na 360 / 768 / 1440 px; pięć portretów osadzonych w pliku.
- [x] Sześć języków przełącza się bez polskich resztek (poza nazwami własnymi); nowe klucze zespołu, adres i linki prawne przetłumaczone.
- [x] Wszystkie 12 stron prawnych otwiera się z pliku lokalnego, mają pełny tekst (19 §/rozdziałów i 99 punktów w polityce, 5 sekcji i 53 punkty w TAG Policy — identycznie w 6 językach), spis treści i działający przełącznik języka.
- [x] Banner cookies: „Tylko niezbędne” nie uruchamia skryptów, „Ustawienia” otwiera panel, wybór trwa po odświeżeniu; linki prowadzą do stron prawnych.
- [x] Formularz: walidacja, fokus na błędzie, `mailto` z tematem i treścią w języku interfejsu.
- [x] Brak błędów w konsoli; brak duplikatów `id`; wszystkie anchory działają.
