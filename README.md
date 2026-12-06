# Dokumenty prawne — WEWO Media

Katalog zawiera dwie strony prawne w sześciu wersjach językowych:

| Dokument | Pliki | Zakres |
|---|---|---|
| Polityka prywatności (z Regulaminem i Impressum) | `privacy-pl.html`, `privacy-en.html`, `privacy-de.html`, `privacy-fr.html`, `privacy-es.html`, `privacy-no.html` | Polityka prywatności §1–§17, Regulamin, Impressum |
| WEWO TAG Policy | `tag-policy-pl.html`, `tag-policy-en.html`, `tag-policy-de.html`, `tag-policy-fr.html`, `tag-policy-es.html`, `tag-policy-no.html` | Instrukcja techniczna, polityka bezpieczeństwa danych, zasady przetwarzania |

## Zasady

- **Wersja polska jest wiążąca.** Wersje obcojęzyczne są tłumaczeniami informacyjnymi i zawierają na górze strony odpowiednie zastrzeżenie.
- Adres administratora we wszystkich wersjach: **ul. Mała 18/10a, 25-012 Kielce**, NIP PL7011167635, KRS 0001061932.
- Numeracja paragrafów (§1, §2…), punkty i litery są identyczne we wszystkich wersjach; bloki kodu, adresy URL, NIP, KRS i nazwy podmiotów nie są tłumaczone.
- Link „Polityka cookies” w stopce i w banerze cookies prowadzi do sekcji §3 „Rodzaje plików cookies” w polityce prywatności (`privacy-<lang>.html#cookies`).

## Wdrożenie

1. Wgraj katalog `legal/` (z `legal.css` i `fonts/`) obok `index.html`.
2. Strona główna linkuje do wersji w aktualnie wybranym języku interfejsu (`legal/privacy-<lang>.html`, `legal/tag-policy-<lang>.html`).
3. Każda strona prawna ma przełącznik języka (PL EN DE FR ES NO) i link powrotny do `../index.html`.
4. `canonical` i `hreflang` wskazują na `https://wewomedia.com/legal/…` — jeśli dokumenty trafią pod inny adres, zaktualizuj je w nagłówkach `<head>`.

## Uwaga prawna

Tłumaczenia wymagają akceptacji prawnej przed publikacją. Tekst źródłowy był publikowany po angielsku; wersja polska została przygotowana jako wersja wiążąca i powinna zostać potwierdzona przez obsługę prawną spółki.
