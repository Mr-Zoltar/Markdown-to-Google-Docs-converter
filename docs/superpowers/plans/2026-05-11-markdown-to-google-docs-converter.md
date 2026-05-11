# Markdown to Google Docs Converter — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Zbudować single-file aplikację webową (`index.html`) konwertującą Markdown → HTML gotowy do wklejenia do Google Docs, z obsługą motywów light/dark i miejscem na Google AdSense.

**Architecture:** Vanilla JS + marked.js (CDN jsDelivr). Zero backendu — całe przetwarzanie w przeglądarce. Split view: textarea po lewej, live preview + copy button po prawej. `privacy.html` wymagany przez AdSense.

**Tech Stack:** HTML5, CSS3 (custom properties), Vanilla JS ES2020, marked.js 9.x

**Spec:** `docs/superpowers/specs/2026-05-11-markdown-to-google-docs-design.md`

---

## Struktura plików

```
Markdown to Google Docs converter/
├── index.html       ← cała aplikacja (HTML + CSS + JS inline)
├── privacy.html     ← polityka prywatności (wymagana przez AdSense)
└── docs/
    └── superpowers/
        ├── specs/
        │   └── 2026-05-11-markdown-to-google-docs-design.md
        └── plans/
            └── 2026-05-11-markdown-to-google-docs-converter.md
```

---

## Task 1: Git init + struktura projektu

**Files:**
- Create: `.gitignore`
- Create: `docs/superpowers/plans/2026-05-11-markdown-to-google-docs-converter.md` (kopia planu)

- [ ] **Krok 1: Zainicjuj repozytorium git**

```bash
cd "C:/Users/wikto/Downloads/Markdown to Google Docs converter"
git init
```

Oczekiwany output: `Initialized empty Git repository in ...`

- [ ] **Krok 2: Utwórz `.gitignore`**

Plik: `.gitignore`
```
.superpowers/
.DS_Store
Thumbs.db
```

- [ ] **Krok 3: Utwórz katalog na plan**

```bash
mkdir -p docs/superpowers/plans
```

- [ ] **Krok 4: Skopiuj plan do projektu**

Skopiuj zawartość tego pliku do `docs/superpowers/plans/2026-05-11-markdown-to-google-docs-converter.md`.

- [ ] **Krok 5: Commit początkowy**

```bash
git add .gitignore docs/
git commit -m "chore: init project with spec and plan"
```

---

## Task 2: HTML skeleton — head z meta tagami i CDN

**Files:**
- Create: `index.html`

- [ ] **Krok 1: Utwórz `index.html` z kompletnym `<head>`**

Plik: `index.html`
```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Markdown to Google Docs Converter — Free Online Tool</title>
  <meta name="description" content="Convert Markdown to Google Docs format instantly. 100% client-side — your files never leave your browser.">
  <meta property="og:title" content="Markdown to Google Docs Converter">
  <meta property="og:description" content="Free, private, instant Markdown conversion. No uploads, no accounts.">
  <meta property="og:type" content="website">
  <link rel="canonical" href="https://your-domain.com/">
  <!-- Google AdSense — zastąp ca-pub-XXXXXXXXXXXXXXXX swoim Publisher ID po zatwierdzeniu konta -->
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
  <!-- marked.js -->
  <script src="https://cdn.jsdelivr.net/npm/marked@9/marked.min.js"></script>
</head>
<body>
  <p>Szkielet działa</p>
</body>
</html>
```

- [ ] **Krok 2: Otwórz w przeglądarce i zweryfikuj**

Otwórz `index.html` (dwuklik). Powinna się załadować strona z tekstem "Szkielet działa". W DevTools → Console nie powinno być błędów. W DevTools → Network sprawdź że `marked.min.js` się załadował (status 200).

- [ ] **Krok 3: Commit**

```bash
git add index.html
git commit -m "feat: add HTML skeleton with meta tags and marked.js CDN"
```

---

## Task 3: CSS — system motywów (light/dark + layout)

**Files:**
- Modify: `index.html` — dodaj `<style>` w `<head>` przed `</head>`

- [ ] **Krok 1: Dodaj blok `<style>` do `<head>` w `index.html`**

Wstaw przed `</head>`:
```html
  <style>
    /* ── Custom properties ── */
    :root[data-theme="light"] {
      --bg:             #f0f4ff;
      --panel-bg:       #ffffff;
      --border:         #c3d0ff;
      --text:           #212529;
      --text-muted:     #6c757d;
      --header-from:    #4c6ef5;
      --header-to:      #228be6;
      --accent:         #4c6ef5;
      --accent-hover:   #3b5bdb;
      --input-bg:       #f8f9fa;
      --preview-bg:     #ffffff;
      --btn-text:       #ffffff;
      --shadow:         0 2px 8px rgba(76,110,245,.15);
    }
    :root[data-theme="dark"] {
      --bg:             #1a1b1e;
      --panel-bg:       #25262b;
      --border:         #373a40;
      --text:           #c1c2c5;
      --text-muted:     #909296;
      --header-from:    #1a1b2e;
      --header-to:      #16213e;
      --accent:         #339af0;
      --accent-hover:   #228be6;
      --input-bg:       #1e1f23;
      --preview-bg:     #2c2e33;
      --btn-text:       #ffffff;
      --shadow:         0 2px 8px rgba(0,0,0,.4);
    }

    /* ── Reset ── */
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    /* ── Body ── */
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    /* ── Header ── */
    header {
      background: linear-gradient(135deg, var(--header-from), var(--header-to));
      padding: 12px 20px;
    }
    .header-inner {
      max-width: 1400px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      gap: 12px;
    }
    header h1 {
      color: #fff;
      font-size: 1.15rem;
      font-weight: 700;
      white-space: nowrap;
    }
    .privacy-badge {
      color: rgba(255,255,255,.85);
      font-size: .72rem;
      background: rgba(255,255,255,.15);
      padding: 3px 9px;
      border-radius: 12px;
      white-space: nowrap;
    }
    #theme-toggle {
      margin-left: auto;
      background: rgba(255,255,255,.2);
      border: none;
      border-radius: 6px;
      padding: 6px 10px;
      cursor: pointer;
      font-size: 1rem;
      transition: background .2s;
    }
    #theme-toggle:hover { background: rgba(255,255,255,.3); }

    /* ── Ad banners ── */
    .ad-wrap {
      max-width: 1400px;
      margin: 8px auto 0;
      padding: 0 20px;
      width: 100%;
      min-height: 90px;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    /* ── Main split layout ── */
    main.split {
      display: flex;
      flex: 1;
      gap: 16px;
      max-width: 1400px;
      width: 100%;
      margin: 12px auto;
      padding: 0 20px;
    }
    .panel {
      flex: 1;
      background: var(--panel-bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      display: flex;
      flex-direction: column;
      overflow: hidden;
      box-shadow: var(--shadow);
      min-height: 500px;
    }
    .panel-header {
      padding: 10px 14px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      gap: 8px;
      background: var(--panel-bg);
    }
    .panel-label {
      font-size: .8rem;
      font-weight: 600;
      color: var(--text-muted);
      text-transform: uppercase;
      letter-spacing: .05em;
    }

    /* ── Buttons ── */
    .btn {
      background: var(--accent);
      color: var(--btn-text);
      border: none;
      padding: 6px 14px;
      border-radius: 6px;
      cursor: pointer;
      font-size: .85rem;
      font-weight: 500;
      transition: background .2s;
    }
    .btn:hover:not(:disabled) { background: var(--accent-hover); }
    .btn:disabled {
      background: var(--border);
      color: var(--text-muted);
      cursor: not-allowed;
    }
    .btn-label {
      display: inline-block;
      background: var(--accent);
      color: var(--btn-text);
      padding: 6px 14px;
      border-radius: 6px;
      cursor: pointer;
      font-size: .85rem;
      font-weight: 500;
      transition: background .2s;
    }
    .btn-label:hover { background: var(--accent-hover); }

    /* ── Textarea (lewa strona) ── */
    #md-input {
      flex: 1;
      border: none;
      outline: none;
      resize: none;
      padding: 14px;
      font-family: 'Fira Code', 'Cascadia Code', 'Courier New', monospace;
      font-size: .88rem;
      line-height: 1.65;
      background: var(--input-bg);
      color: var(--text);
    }
    #file-error {
      font-size: .78rem;
      color: #fa5252;
    }

    /* ── Preview (prawa strona) ── */
    #preview {
      flex: 1;
      padding: 16px;
      overflow-y: auto;
      background: var(--preview-bg);
      color: var(--text);
      line-height: 1.7;
    }
    #preview h1 { font-size: 1.8em; margin: .4em 0 .3em; border-bottom: 2px solid var(--border); padding-bottom: .2em; }
    #preview h2 { font-size: 1.4em; margin: .5em 0 .3em; border-bottom: 1px solid var(--border); padding-bottom: .15em; }
    #preview h3 { font-size: 1.15em; margin: .5em 0 .2em; }
    #preview h4, #preview h5, #preview h6 { margin: .4em 0 .2em; }
    #preview p { margin: .5em 0; }
    #preview ul, #preview ol { padding-left: 1.6em; margin: .4em 0; }
    #preview li { margin: .2em 0; }
    #preview blockquote {
      border-left: 4px solid var(--accent);
      padding: .3em 1em;
      margin: .5em 0;
      color: var(--text-muted);
      background: var(--input-bg);
      border-radius: 0 4px 4px 0;
    }
    #preview code {
      background: var(--input-bg);
      padding: 1px 5px;
      border-radius: 3px;
      font-family: 'Fira Code', monospace;
      font-size: .88em;
    }
    #preview pre {
      background: var(--input-bg);
      border: 1px solid var(--border);
      padding: 12px 14px;
      border-radius: 6px;
      overflow-x: auto;
      margin: .5em 0;
    }
    #preview pre code { background: none; padding: 0; border-radius: 0; }
    #preview table { border-collapse: collapse; width: 100%; margin: .5em 0; }
    #preview th, #preview td {
      border: 1px solid var(--border);
      padding: 6px 12px;
      text-align: left;
    }
    #preview th { background: var(--input-bg); font-weight: 600; }
    #preview tr:nth-child(even) td { background: var(--input-bg); }
    #preview img { max-width: 100%; border-radius: 4px; }
    #preview a { color: var(--accent); }
    #preview hr { border: none; border-top: 2px solid var(--border); margin: 1em 0; }
    #preview del { opacity: .6; }

    /* ── Footer ── */
    footer {
      text-align: center;
      padding: 12px 20px;
      font-size: .78rem;
      color: var(--text-muted);
      border-top: 1px solid var(--border);
      margin-top: auto;
    }
    footer a { color: var(--accent); text-decoration: none; }
    footer a:hover { text-decoration: underline; }

    /* ── Responsive ── */
    @media (max-width: 768px) {
      main.split { flex-direction: column; padding: 10px; }
      .panel { min-height: 280px; }
      .privacy-badge { display: none; }
    }
  </style>
```

- [ ] **Krok 2: Otwórz w przeglądarce i zweryfikuj CSS**

Przeładuj stronę. Tło powinno mieć kolor `#f0f4ff` (jasnoniebieskie). Tekst "Szkielet działa" widoczny na tle.

- [ ] **Krok 3: Commit**

```bash
git add index.html
git commit -m "feat: add CSS theming with light/dark custom properties"
```

---

## Task 4: HTML body — struktura layoutu

**Files:**
- Modify: `index.html` — zastąp `<body>…</body>`

- [ ] **Krok 1: Zastąp `<body>` kompletnym layoutem**

Zastąp:
```html
<body>
  <p>Szkielet działa</p>
</body>
```

Nową treścią:
```html
<body>

  <header>
    <div class="header-inner">
      <h1>Markdown → Google Docs</h1>
      <span class="privacy-badge">🔒 100% in your browser — no uploads</span>
      <button id="theme-toggle" aria-label="Toggle dark/light mode">🌙</button>
    </div>
  </header>

  <!-- Reklama AdSense — góra -->
  <div class="ad-wrap">
    <ins class="adsbygoogle"
         style="display:block"
         data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
         data-ad-slot="XXXXXXXXXX"
         data-ad-format="auto"
         data-full-width-responsive="true"></ins>
  </div>

  <main class="split">

    <!-- Panel lewy: wejście -->
    <section class="panel">
      <div class="panel-header">
        <span class="panel-label">Markdown</span>
        <label class="btn-label" for="file-input">📂 Wczytaj plik .md</label>
        <input type="file" id="file-input" accept=".md,.txt" hidden>
        <span id="file-error"></span>
      </div>
      <textarea
        id="md-input"
        placeholder="# Wpisz lub wklej Markdown&#10;&#10;**bold**, *italic*, ~~strike~~&#10;&#10;- lista&#10;- punktowana&#10;&#10;| kol1 | kol2 |&#10;|------|------|&#10;| a    | b    |&#10;&#10;```js&#10;console.log('hello')&#10;```"
        spellcheck="false"
        aria-label="Markdown input"
      ></textarea>
    </section>

    <!-- Panel prawy: wyjście -->
    <section class="panel">
      <div class="panel-header">
        <span class="panel-label">Podgląd HTML</span>
        <button id="copy-btn" class="btn" disabled aria-label="Copy to clipboard">
          📋 Kopiuj do schowka
        </button>
      </div>
      <div id="preview" aria-live="polite"></div>
    </section>

  </main>

  <!-- Reklama AdSense — dół -->
  <div class="ad-wrap">
    <ins class="adsbygoogle"
         style="display:block"
         data-ad-client="ca-pub-XXXXXXXXXXXXXXXX"
         data-ad-slot="YYYYYYYYYY"
         data-ad-format="auto"
         data-full-width-responsive="true"></ins>
  </div>

  <footer>
    <a href="privacy.html">Privacy Policy</a> &middot;
    © 2026 Markdown to Google Docs Converter &middot;
    Free tool — all processing happens locally in your browser
  </footer>

  <script>
    // JS w Task 5
  </script>

</body>
```

- [ ] **Krok 2: Otwórz w przeglądarce i zweryfikuj layout**

Powinieneś zobaczyć:
- Nagłówek z gradientem niebieski→niebieski i przyciskiem 🌙
- Dwa panele side-by-side z nagłówkami "MARKDOWN" i "PODGLĄD HTML"
- Textarea po lewej (z placeholder)
- Przycisk "Kopiuj do schowka" nieaktywny (wyszarzony)
- Footer z linkiem "Privacy Policy"

- [ ] **Krok 3: Commit**

```bash
git add index.html
git commit -m "feat: add split-view HTML layout with header and footer"
```

---

## Task 5: JS — renderowanie Markdown i upload pliku

**Files:**
- Modify: `index.html` — zastąp `// JS w Task 5` kodem JS

- [ ] **Krok 1: Zastąp komentarz `// JS w Task 5` pełnym skryptem**

Zastąp:
```html
  <script>
    // JS w Task 5
  </script>
```

Pełnym skryptem:
```html
  <script>
    /* ── marked.js config ── */
    marked.setOptions({ breaks: true, gfm: true });

    /* ── DOM refs ── */
    const mdInput  = document.getElementById('md-input');
    const preview  = document.getElementById('preview');
    const copyBtn  = document.getElementById('copy-btn');
    const fileInput = document.getElementById('file-input');
    const fileError = document.getElementById('file-error');
    const themeToggle = document.getElementById('theme-toggle');

    /* ── Rendering ── */
    function renderMarkdown() {
      const md = mdInput.value.trim();
      preview.innerHTML = md ? marked.parse(md) : '';
      copyBtn.disabled = !md;
    }

    mdInput.addEventListener('input', renderMarkdown);

    /* ── File upload ── */
    fileInput.addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      if (!/\.(md|txt)$/i.test(file.name)) {
        fileError.textContent = 'Wybierz plik .md lub .txt';
        setTimeout(() => { fileError.textContent = ''; }, 3000);
        fileInput.value = '';
        return;
      }
      const reader = new FileReader();
      reader.onload = (ev) => {
        mdInput.value = ev.target.result;
        renderMarkdown();
      };
      reader.readAsText(file, 'UTF-8');
    });

    /* ── Clipboard copy ── */
    copyBtn.addEventListener('click', async () => {
      const html = preview.innerHTML;
      try {
        const blob = new Blob([html], { type: 'text/html' });
        await navigator.clipboard.write([new ClipboardItem({ 'text/html': blob })]);
        showCopyToast('✅ Skopiowano!');
      } catch {
        /* Fallback dla Firefox i starszych przeglądarek */
        const range = document.createRange();
        range.selectNodeContents(preview);
        const sel = window.getSelection();
        sel.removeAllRanges();
        sel.addRange(range);
        try {
          document.execCommand('copy');
          showCopyToast('✅ Skopiowano!');
        } catch {
          showCopyToast('Zaznaczono — użyj Ctrl+C');
        }
        sel.removeAllRanges();
      }
    });

    function showCopyToast(msg) {
      const original = copyBtn.textContent;
      copyBtn.textContent = msg;
      setTimeout(() => { copyBtn.textContent = '📋 Kopiuj do schowka'; }, 2000);
    }

    /* ── Theme toggle ── */
    const root = document.documentElement;

    function applyTheme(theme) {
      root.setAttribute('data-theme', theme);
      themeToggle.textContent = theme === 'dark' ? '☀️' : '🌙';
      localStorage.setItem('theme', theme);
    }

    /* Przywróć zapisany motyw */
    applyTheme(localStorage.getItem('theme') || 'light');

    themeToggle.addEventListener('click', () => {
      applyTheme(root.getAttribute('data-theme') === 'light' ? 'dark' : 'light');
    });

    /* ── Init AdSense ── */
    (window.adsbygoogle = window.adsbygoogle || []).push({});
    (window.adsbygoogle = window.adsbygoogle || []).push({});
  </script>
```

- [ ] **Krok 2: Zweryfikuj renderowanie Markdown**

Otwórz (lub przeładuj) `index.html`. Wklej do textarea:
```
# Nagłówek H1

**Pogrubiony** tekst i *kursywa* oraz ~~przekreślenie~~.

- punkt 1
- punkt 2

| Imię  | Wiek |
|-------|------|
| Anna  | 28   |
| Piotr | 35   |

```js
console.log('hello world')
```
```
Po każdym znaku prawy panel powinien aktualizować się na żywo z wyrenderowanym HTML. Przycisk "Kopiuj do schowka" powinien się aktywować.

- [ ] **Krok 3: Zweryfikuj upload pliku**

Utwórz testowy plik `test.md` na pulpicie z dowolną treścią Markdown. Kliknij "Wczytaj plik .md" i wybierz go. Textarea i preview muszą się zaktualizować.

- [ ] **Krok 4: Zweryfikuj kopiowanie do Google Docs**

Kliknij "Kopiuj do schowka". Otwórz [docs.google.com](https://docs.google.com), utwórz nowy dokument, wklej (`Ctrl+V`). Sprawdź:
- H1 wyświetlony jako duży nagłówek
- bold/italic zachowane
- tabela jako tabela

- [ ] **Krok 5: Zweryfikuj theme toggle**

Kliknij 🌙 — tło zmienia się na ciemne, przycisk zmienia się na ☀️. Przeładuj stronę — motyw powinien zostać zapamiętany (localStorage).

- [ ] **Krok 6: Zweryfikuj responsywność**

W DevTools (F12) → Toggle device toolbar → ustaw szerokość < 768px. Panele powinny się ułożyć jeden pod drugim.

- [ ] **Krok 7: Commit**

```bash
git add index.html
git commit -m "feat: add markdown rendering, file upload, clipboard copy, theme toggle"
```

---

## Task 6: privacy.html — polityka prywatności

**Files:**
- Create: `privacy.html`

- [ ] **Krok 1: Utwórz `privacy.html`**

Plik: `privacy.html`
```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Privacy Policy — Markdown to Google Docs Converter</title>
  <meta name="robots" content="noindex">
  <!-- Google AdSense — zastąp ca-pub-XXXXXXXXXXXXXXXX swoim Publisher ID -->
  <script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX" crossorigin="anonymous"></script>
  <style>
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
      max-width: 800px;
      margin: 40px auto;
      padding: 0 20px;
      line-height: 1.7;
      color: #212529;
    }
    h1 { font-size: 1.8rem; margin-bottom: .5em; }
    h2 { font-size: 1.2rem; margin: 1.5em 0 .4em; }
    p { margin: .5em 0; }
    a { color: #4c6ef5; }
    .back { display: inline-block; margin-bottom: 2em; color: #4c6ef5; text-decoration: none; }
    .back:hover { text-decoration: underline; }
    footer { margin-top: 3em; font-size: .8rem; color: #6c757d; border-top: 1px solid #dee2e6; padding-top: 1em; }
  </style>
</head>
<body>

  <a href="index.html" class="back">← Back to converter</a>

  <h1>Privacy Policy</h1>
  <p><strong>Last updated:</strong> 2026-05-11</p>

  <h2>Data Processing</h2>
  <p>
    This website converts Markdown text to HTML entirely within your browser using JavaScript.
    <strong>No files, text, or personal data are ever sent to any server.</strong>
    All processing happens locally on your device.
  </p>

  <h2>Google AdSense</h2>
  <p>
    This site uses Google AdSense to display advertisements. Google AdSense may use cookies
    and similar technologies to show personalized ads based on your browsing history.
    We do not control this process and do not receive any personal data from Google.
  </p>
  <p>
    You can learn more about how Google uses data and opt out of personalized advertising at:
    <a href="https://policies.google.com/technologies/ads" target="_blank" rel="noopener">
      Google Advertising Policies
    </a>
  </p>

  <h2>Cookies</h2>
  <p>
    This website stores one value in your browser's <code>localStorage</code>:
    your selected color theme (light/dark). This is not a cookie and is never
    transmitted to any server. Google AdSense may set its own cookies for
    advertising purposes as described above.
  </p>

  <h2>Contact</h2>
  <p>
    If you have questions about this privacy policy, contact us at:
    <a href="mailto:wiktorruta.kontakt@gmail.com">wiktorruta.kontakt@gmail.com</a>
  </p>

  <footer>
    © 2026 Markdown to Google Docs Converter
  </footer>

</body>
</html>
```

- [ ] **Krok 2: Zweryfikuj stronę**

Otwórz `privacy.html`. Sprawdź że link "← Back to converter" działa (otwiera `index.html`). Sprawdź że link "Privacy Policy" w footerze `index.html` otwiera tę stronę.

- [ ] **Krok 3: Commit**

```bash
git add privacy.html
git commit -m "feat: add privacy policy page (required for AdSense)"
```

---

## Task 7: Finalna weryfikacja + AdSense placeholder check

**Files:** brak zmian kodu

- [ ] **Krok 1: Pełny test manualny**

Otwórz `index.html` i przejdź przez checklistę:

| Test | Oczekiwany wynik |
|------|-----------------|
| Wklej MD z H1-H6 | Preview pokazuje nagłówki różnych rozmiarów |
| Wklej MD z tabelą | Preview pokazuje tabelę HTML |
| Wklej MD z blokiem kodu | Preview pokazuje `<pre><code>` z monospace |
| Wczytaj plik `.md` z dysku | Textarea i preview zaktualizowane |
| Wczytaj plik `.jpg` | Komunikat błędu "Wybierz plik .md lub .txt" |
| Pusta textarea | Przycisk "Kopiuj" jest `disabled` |
| Kliknij "Kopiuj" → Ctrl+V do Google Docs | Formatowanie zachowane |
| Kliknij 🌙 | Dark mode z ciemnym gradientem nagłówka |
| Kliknij ☀️ | Powrót do light mode |
| Przeładuj stronę | Motyw zapamiętany z localStorage |
| Zwęź okno < 768px | Panele pionowo |
| Kliknij "Privacy Policy" w footerze | Otwiera `privacy.html` |

- [ ] **Krok 2: Sprawdź strukturę plików**

```bash
ls -la
```

Oczekiwana struktura:
```
index.html
privacy.html
docs/superpowers/specs/2026-05-11-markdown-to-google-docs-design.md
docs/superpowers/plans/2026-05-11-markdown-to-google-docs-converter.md
.gitignore
```

- [ ] **Krok 3: Sprawdź AdSense placeholders**

W `index.html` i `privacy.html` znajdź wszystkie wystąpienia `ca-pub-XXXXXXXXXXXXXXXX` i `data-ad-slot`. Te wartości zostaną uzupełnione po zatwierdzeniu konta Google AdSense. Na razie to jest poprawny placeholder.

- [ ] **Krok 4: Commit finalny**

```bash
git add .
git commit -m "chore: final verification — all features working"
```

---

## Post-deploy: uzupełnienie AdSense ID

Po zatwierdzeniu konta Google AdSense:
1. Zastąp `ca-pub-XXXXXXXXXXXXXXXX` swoim Publisher ID w `index.html` i `privacy.html`
2. Zastąp `data-ad-slot="XXXXXXXXXX"` i `data-ad-slot="YYYYYYYYYY"` ID slotów z panelu AdSense
3. `git commit -m "feat: add AdSense publisher and slot IDs"`
4. Wdróż na GitHub Pages / Netlify / Vercel (push repozytorium)
