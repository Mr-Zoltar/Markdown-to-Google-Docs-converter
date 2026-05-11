# Design: Markdown to Google Docs Converter

**Date:** 2026-05-11  
**Status:** Approved (zaktualizowany o hosting + AdSense)

---

## Context

Narzędzie do konwersji plików `.md` na HTML, który po wklejeniu do Google Docs zachowuje formatowanie (nagłówki, bold/italic, listy, tabele, kod). Docelowo hostowane publicznie (GitHub Pages / Netlify / Vercel) z reklamami Google AdSense. USP: całe przetwarzanie odbywa się w przeglądarce użytkownika — żadne dane nie są wysyłane na serwer.

---

## Architektura

**Pliki główne:** `index.html`, `privacy.html`  
**Biblioteka:** `marked.js` z CDN (jsDelivr) — internet zawsze dostępny na hostowanej stronie, lokalny fallback odpada  
**Stack:** Vanilla JS, CSS custom properties dla motywów  
**Hosting:** statyczny (GitHub Pages / Netlify / Vercel) — zero backendu  
**Monetyzacja:** Google AdSense (async skrypt w `<head>`, kontenery reklamowe w layoucie)

---

## Układ interfejsu (Split View)

```
┌─────────────────────────────────────────────────────┐
│  NAGŁÓWEK: tytuł + badge "100% lokalnie" + ☀️/🌙   │
│  (gradient: light = #4c6ef5→#228be6, dark = ciemny) │
├─────────────────────────────────────────────────────┤
│  [REKLAMA AdSense — baner poziomy 728x90 lub auto]  │
├────────────────────────┬────────────────────────────┤
│  PANEL LEWY            │  PANEL PRAWY               │
│  [Wczytaj plik .md]    │  [Kopiuj do schowka]       │
│                        │                            │
│  <textarea>            │  <div> podgląd HTML        │
│  (markdown wejście)    │  (live preview)            │
│                        │                            │
└────────────────────────┴────────────────────────────┘
│  [REKLAMA AdSense — baner poziomy, stopka]          │
│  FOOTER: © + link do Privacy Policy                 │
└─────────────────────────────────────────────────────┘
```

**Responsywność:** poniżej 768px panele układają się pionowo (flex-direction: column).

---

## Motywy

| Motyw | Nagłówek | Tło paneli | Akcent |
|-------|----------|------------|--------|
| Light | gradient `#4c6ef5 → #228be6` | biały / `#f8f9ff` | `#4c6ef5` |
| Dark | gradient `#1a1b2e → #16213e` | `#1e1f23` / `#25262b` | `#339af0` |

Przełącznik w nagłówku zapisuje wybór do `localStorage`.

---

## Komponenty

### Panel lewy — wejście

- Przycisk `Wczytaj plik .md` → `<input type="file" accept=".md,.txt">` (hidden, triggerowany kliknięciem)
- `<textarea>` — placeholder z przykładowym markdown
- Wczytanie pliku lub zmiana w textarea triggeruje `renderMarkdown()` na żywo (event: `input`)

### Panel prawy — wyjście

- `<div id="preview">` — `innerHTML` = wynik `marked.parse(input)`
- Przycisk `Kopiuj do schowka` — nieaktywny gdy preview jest pusty
- Po kopiowaniu: przycisk zamienia się na `Skopiowano!` na 2 sekundy

### Kopiowanie do schowka

```js
// Metoda primarna (Chrome 97+, Edge, Safari 13.1+)
const blob = new Blob([htmlContent], { type: 'text/html' });
await navigator.clipboard.write([new ClipboardItem({ 'text/html': blob })]);

// Fallback (Firefox, starsze przeglądarki)
// zaznaczenie div#preview + document.execCommand('copy')
// + komunikat: "Zaznaczono treść — użyj Ctrl+C"
```

### marked.js — konfiguracja

```js
marked.setOptions({
  breaks: true,   // \n → <br> (zachowanie jak w GitHub)
  gfm: true,      // GitHub Flavored Markdown (tabele, strike)
});
```

---

## Obsługiwane elementy Markdown

| Element | Markdown | HTML |
|---------|----------|------|
| Nagłówki | `# H1` … `###### H6` | `<h1>` … `<h6>` |
| Pogrubienie | `**text**` | `<strong>` |
| Kursywa | `*text*` | `<em>` |
| Przekreślenie | `~~text~~` | `<del>` |
| Lista punktowana | `- item` | `<ul><li>` |
| Lista numerowana | `1. item` | `<ol><li>` |
| Blok kodu | ` ```lang ``` ` | `<pre><code>` |
| Inline code | `` `code` `` | `<code>` |
| Tabela | `\| col \| col \|` | `<table>` |
| Link | `[text](url)` | `<a href>` |
| Obrazek | `![alt](url)` | `<img>` |
| Linia pozioma | `---` | `<hr>` |
| Cytat | `> text` | `<blockquote>` |

---

## Obsługa błędów

| Sytuacja | Zachowanie |
|----------|-----------|
| Pusty textarea | Przycisk "Kopiuj" = `disabled` |
| `ClipboardItem` nieobsługiwany | Fallback: zaznaczenie + `execCommand` + toast z instrukcją |
| Plik inny niż .md/.txt | Komunikat błędu pod przyciskiem wczytywania |

---

## Dodatkowe strony i SEO

### `privacy.html` — wymagana przez AdSense
- Informacja o cookies AdSense (reklamy behawioralne)
- Potwierdzenie: brak przetwarzania danych użytkownika przez właściciela strony
- Link do polityki prywatności Google

### SEO meta tagi w `index.html`
```html
<title>Markdown to Google Docs Converter — Free Online Tool</title>
<meta name="description" content="Convert Markdown to Google Docs format instantly. 100% client-side — your files never leave your browser.">
<meta property="og:title" content="Markdown to Google Docs Converter">
<meta property="og:description" content="Free, private, instant Markdown conversion.">
<link rel="canonical" href="https://your-domain.com/">
```

### Badge prywatności (w nagłówku)
```
🔒 100% in your browser — no data sent anywhere
```

### Google AdSense
```html
<!-- w <head> -->
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>

<!-- kontenery reklamowe: baner pod nagłówkiem + baner w stopce -->
<ins class="adsbygoogle" style="display:block" data-ad-client="ca-pub-XXXXXXXX" data-ad-slot="XXXXXXXX" data-ad-format="auto"></ins>
```
`ca-pub-XXXXXXXXXXXXXXXX` i `data-ad-slot` uzupełniane po zatwierdzeniu konta AdSense.

---

## Struktura plików

```
Markdown to Google Docs converter/
├── index.html          # główna aplikacja
├── privacy.html        # polityka prywatności (wymagana przez AdSense)
└── docs/
    └── superpowers/
        └── specs/
            └── 2026-05-11-markdown-to-google-docs-design.md
```

---

## Weryfikacja (test plan)

1. Otwórz `index.html` w Chrome/Firefox/Edge
2. Wklej markdown z nagłówkami, bold, listą, tabelą i blokiem kodu
3. Sprawdź live preview — musi renderować na żywo przy każdym keystroke
4. Kliknij "Kopiuj do schowka" → wklej (`Ctrl+V`) do Google Docs
5. Zweryfikuj: H1 jako "Heading 1", bold jako bold, tabela jako tabela
6. Wczytaj plik `.md` z dysku — textarea i preview muszą się zaktualizować
7. Przełącz motyw light/dark — sprawdź kontrast i gradient nagłówka
8. Sprawdź responsywność: zwęź okno < 768px — panele pionowo
9. Sprawdź `privacy.html` — musi być dostępna i linkowana z footera
10. Po wdrożeniu: zweryfikuj że AdSense skrypt się ładuje (DevTools → Network)
