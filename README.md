# Debiuty szachowe

Aplikacja na telefon do nauki debiutów. Każdy ruch ma wyjaśnienie, a strzałki na szachownicy pokazują plan, alternatywy i słabe punkty przeciwnika.

## Instalacja na Androidzie
1. W repozytorium: **Settings → Pages → Source: GitHub Actions** (tylko raz).
2. Otwórz w Chrome: https://buraczekziemniaczek.github.io/Aplikacja-do-nauki-debiut-w-szachowych/
3. Menu ⋮ → **Dodaj do ekranu głównego**. Potem aplikacja działa także offline.

## Oznaczenia
- granatowa strzałka: następny ruch Twojego koloru (skoczek w kształcie L)
- żółto-pomarańczowa: inne dobre ruchy
- czerwona: atak Twojej figury (przerywana: atak możliwy, gdy otworzy się droga)
- czerwone kółko: słaby punkt przeciwnika

## Dodawanie debiutu
Utwórz plik w `src/data/` na wzór `italian.ts` i dopisz go w `src/data/index.ts`. Pola `side` i `styles` decydują o filtrach. `npm test` sprawdza legalność ruchów, prawdziwość ataków i obecność opisów.

## Uruchomienie
```
npm install
npm run dev
npm test
npm run build
```
