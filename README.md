# Wizytówka online – projekt zaliczeniowy (HTML5)

Jednostronicowa strona-wizytówka zbudowana w **semantycznym HTML5** i czystym CSS (bez frameworków i bez JavaScriptu).

## Struktura projektu

```
wizytowka/
├── index.html   # struktura strony
├── style.css    # style (responsywne, tryb jasny/ciemny)
└── README.md    # opis projektu
```

## Użyte elementy semantyczne

| Element | Zastosowanie |
|---|---|
| `<header>`, `<nav>` | nagłówek strony i menu nawigacyjne |
| `<main>` | główna treść dokumentu |
| `<section>` + `aria-labelledby` | sekcje tematyczne (hero, o mnie, umiejętności, projekty, kontakt) |
| `<article>` | samodzielne fragmenty (opis, karty projektów) |
| `<aside>` | informacje poboczne („szybkie fakty”) |
| `<figure>`, `<figcaption>` | zdjęcie profilowe z podpisem |
| `<dl>`, `<dt>`, `<dd>` | lista definicji (fakty o mnie) |
| `<address>` | dane kontaktowe |
| `<time datetime>` | daty w formacie maszynowym |
| `<footer>` | stopka |

Dodatkowo:
- mikrodane **schema.org/Person** (`itemscope`, `itemprop`),
- dostępność: link „Przejdź do treści”, atrybuty `alt`, `aria-label`, widoczny focus, kontrast kolorów,
- responsywność (CSS Grid/Flexbox, `clamp()`), `prefers-color-scheme`, `prefers-reduced-motion`.

## Jak dostosować

1. W `index.html` zamień dane przykładowe (imię, opis, uczelnia, kontakt, linki) na własne.
2. Podmień zdjęcie zastępcze w `<img>` na własne (np. `img/zdjecie.jpg`).
3. Zamień `3Seb4stian` na swój login GitHub.

## Publikacja na GitHub Pages

1. Utwórz repozytorium na GitHubie (np. `wizytowka`).
2. Wgraj pliki:
   ```bash
   git init
   git add .
   git commit -m "Dodaj strone-wizytowke"
   git branch -M main
   git remote add origin https://github.com/3Seb4stian/Sebastian.git
   git push -u origin main
   ```
3. W repozytorium: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, wybierz gałąź `main` i folder `/ (root)`.
4. Po chwili strona będzie dostępna pod adresem `https://3Seb4stian.github.io/Sebastian/`.

## Walidacja

- HTML: https://validator.w3.org/
- CSS: https://jigsaw.w3.org/css-validator/
- Dostępność: Lighthouse w Chrome DevTools

## Licencja

MIT – dowolne użycie z zachowaniem informacji o autorze.
