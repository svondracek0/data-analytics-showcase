# Osnova a scénář pro 15minutovou ukázku (Showcase Video)

Tento dokument slouží jako strukturovaný průvodce a scenář pro natočení 15minutové praktické ukázky k vyučovacímu modulu statistických metod a vizualizace dat v Plotly.

---

## Přehled 15minutové ukázky

| Část | Téma | Čas | Hlavní cíl | Notebook kód / graf |
|---|---|---|---|---|
| **Úvod** | Kontext kurzu & Jednotný příběh | 0:00 – 1:30 | Představit A/B test e-shopu a proč běžná intuice selhává | Buňky 1–2 |
| **Blok 1** | Zrádnost malého vzorku | 1:30 – 5:30 | Ukázat šum a rozptyl průměru při malém $n$ vs. $n=100$ | Buňky 3–5 |
| **Blok 2** | Hypotézy a P-hodnota | 5:30 – 11:30 | Vysvětlit $H_0$ a vizualizovat p-hodnotu v simulaci 20 000 hody | Buňky 6–9 |
| **Blok 3** | Velikost efektu vs. Významnost | 11:30 – 14:00 | Vyznačit konfidenční intervaly a křivku citlivosti vzorku | Buňky 10–11 |
| **Závěr** | Shrnutí & Odnesení do praxe | 14:00 – 15:00 | 3 hlavní poučení pro datovou analýzu v praxi | Buňka 12 |

---

## Detailní scénář prezentace

### 1. Úvod: Kontext kurzu (1:30 min)
- **Klíčová myšlenka**: Rozhodování na základě dat vypadá jednoduše, dokud si neuvědomíme, že v datech je vždy přítomen náhodný šum.
- **Případová studie**: E-shop testuje novou verzi nákupního košíku (`Variant`) proti původní verzi (`Control`).
- **Co divákovi předat**: Cílem není učit se těžké vzorce, ale získat **vizuální intuici**, jak statistika odlišuje skutečný efekt od náhody.

---

### 2. Blok 1: Zrádnost malého vzorku (4:00 min)
- **Demonstrace**:
  - Ukážeme první měření na malém vzorku ($n=10$ návštěvníků).
  - Spustíme simulaci 2 000 opakování odběrů vzorků různé velikosti ($n=5, 15, 50, 150$).
- **Vizuální prvek**: Interaktivní Plotly histogram a boxplot odchylek průměru.
- **Komentář spíkra**: *"Všimněte si, že u malého vzorku $n=5$ může náhoda snadno vyvolat iluzi 30% nárůstu konverzí. Čím větší vzorek máme, tím více se výsledky shlukují kolem reálné hodnoty."*

---

### 3. Blok 2: Hypotézy a P-hodnota v simulaci (6:00 min)
- **Demonstrace**:
  - Definujeme Nulovou hypotézu ($H_0$): *Nová verze tlačítka nemá žádný efekt.*
  - Vytvoříme "Svět bez efektu" (Null distribution) pomocí simulace (Permutační test / Monte Carlo, 30 000 simulací).
  - Vyneseme do Plotly histogramu pozorovaný rozdíl v konverzním poměru.
- **Vizuální prvek**: Plotly histogram simulovaného světa s červeně zvýrazněným chvostem (oblast p-hodnoty).
- **Komentář spíkra**: *"P-hodnota není pravděpodobnost, že lék či tlačítko funguje. P-hodnota nám říká, jak překvapivá jsou naše naměřená data ve světě, kde ve skutečnosti žádný efekt neexistuje."*

---

### 4. Blok 3: Velikost efektu vs. Velikost vzorku (2:30 min)
- **Demonstrace**:
  - Zobrazíme konfidenční intervaly (95% CI) pro oba konverzní poměry.
  - Ukážeme křivku závislosti p-hodnoty na velikosti vzorku při konstantním efektu.
- **Vizuální prvek**: Křivka $p$-hodnoty protínající červenou hranici $\alpha = 0.05$.
- **Komentář spíkra**: *"Statistická významnost závisí na velikosti vzorku. S miliónem uživatelů bude i mikroskopický, zanedbatelný rozdíl statisticky významný. Proto musíme vždy sledovat jak p-hodnotu, tak věcnou velikost efektu."*

---

### 5. Závěr a Takeaways (1:00 min)
- **Shrnutí 3 pravidel**:
  1. *Nikdy nevěř malým vzorkům bez konfidenčních intervalů.*
  2. *P-hodnota měří překvapivost dat při nulovém efektu, ne byznysový úspěch.*
  3. *Statistická významnost neříká, zda je efekt prakticky užitečný.*

---

## Pokyny pro přednášejícího

1. **Práce s notebookem**:
   - Používejte dedikovaný notebook `statistical_methods_showcase_cz.ipynb`.
   - Všechny grafy jsou interaktivní – přejíždějte kurzorem po bodech (hover tooltips) pro ukázku konkrétních dat.
2. **Dodržování pravidel repozitáře**:
   - Textový výklad v notebooku je v **češtině**.
   - Kód, názvy proměnných a popisky v Plotly grafech jsou v **angličtině** (dle `.agents/AGENTS.md`).
