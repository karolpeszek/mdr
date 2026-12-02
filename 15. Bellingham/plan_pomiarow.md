# Plan pomiarów — Bellingham (F1, analiza fourierowska)

Cel: wyznaczyć współczynniki Fouriera ($b_k$, $k = 1, 3, \dots, 11$) sygnału prostokątnego
i trójkątnego filtrem szeregowym RLC oraz zmierzyć krzywe rezonansowe dla $f_0 = 3, 5, 7$ kHz
i $R = 100, 200, 500\ \Omega$.

## Przed pomiarami — zanotować (do Opisu układu)

- [ ] Zdjęcie układu → `schema.jpg`
- [ ] Model generatora; jego impedancja wyjściowa (zwykle 50 Ω — wchodzi do $R$ obwodu!)
- [ ] Model oscyloskopu; jak mierzona amplituda (funkcja Measure Vpp / kursory), czy uśredniane
- [ ] Dekady $L$, $R$, $C$: rozdzielczość i klasa dokładności (z tabliczki)
- [ ] Opór własny cewki (jeśli jest na tabliczce lub da się zmierzyć multimetrem)
- [ ] Rozdzielczość odczytu częstotliwości generatora → kolumna `u_f`

## Konwencje w CSV

| wielkość | jednostka | uwagi |
|---|---|---|
| `f` | kHz | częstotliwość generatora |
| `C_t`, `C_d`, `C` | nF | `C_t` = teoretyczne $1/(4\pi^2 f^2 L)$ dla $L = 0{,}1$ H (wpisane) |
| `A_*`, `U_*` | V | **napięcie międzyszczytowe (Vpp)**, amplitudę = Vpp/2 policzy notebook |
| `u_*` | jak wielkość | niepewność odczytu dla danego punktu |
| `div_in`, `div_out` | V/dz. | nastawa skali CH2 (WE) i CH1 (WY) — do niepewności wzmocnienia ±3 % pełnej skali (8 dz.) |
| `U_out` | V | prostokąt/trójkąt: Vpp składowej $f_k$ na CH1 — dla $k=1$ Pk-Pk, dla $k\ge3$ kursory ΔY szczyt–dołek w obrębie jednej połówki prostokąta; kilka odczytów rozdzielonych `;` |

- CH I = wejście (WE, sygnał z generatora), CH II = wyjście (WY, spadek napięcia na $R$).
- $R$ musi być od strony masy — masa generatora i oscyloskopu jest wspólna.
- Niepewność amplitudy: wpisywać przy każdym punkcie, bo zmienia się z zakresem V/div
  (np. ½ najmniejszej działki lub zakres wahań odczytu Measure — zanotować, którą metodę przyjęto).
- Wpisane częstotliwości w krzywych rezonansowych to propozycje — jeśli rezonans
  wypada gdzie indziej, zagęścić wokół faktycznego maksimum (dopisać wiersze, kolejność dowolna).

---

## Nastawy układu RLC

Wartości startowe ze skryptu: $L = 0{,}1$ H, $R = 100\ \Omega$, $C_t = 253{,}3$ nF → $f_1 = 1$ kHz.
Przy dostrajaniu do innych $f_k$ zmieniana jest **tylko pojemność**:
$C_k = \dfrac{1}{4\pi^2 f_k^2 L} = \dfrac{253{,}3\ \text{nF}}{k^2}$.

### Stałe nastawy

| dekada | nastawa | pokrętła |
|---|---|---|
| indukcyjność | $L = 0{,}1$ H | ×0,1 H → **1**; ×0,01 H, ×0,001 H, ×100 µH → 0 |
| opór | $R = 100\ \Omega$ | ×100 Ω → **1**; pozostałe → 0 |
| opór (krzywe rez., $f_0 = 5$ kHz) | $R = 200\ \Omega$ / $500\ \Omega$ | ×100 Ω → **2** / **5**; pozostałe → 0 |

### Pojemność dla kolejnych harmonicznych (PeakTech 3275, krok 0,1 nF)

| $k$ | $f_k$ [kHz] | $C_k$ teor. [nF] | nastawa [nF] | ×1 µF | ×100 nF | ×10 nF | ×1 nF | ×0,1 nF | $f_0$ przy nastawie [Hz] | przesunięcie $f_0$ na krok 0,1 nF [Hz] |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 253,30 | 253,3 | 0 | 2 | 5 | 3 | 3 | 1000 | 0,2 |
| 3 | 3 | 28,14 | 28,1 | 0 | 0 | 2 | 8 | 1 | 3002 | 5 |
| 5 | 5 | 10,13 | 10,1 | 0 | 0 | 1 | 0 | 1 | 5008 | 25 |
| 7 | 7 | 5,17 | 5,2 | 0 | 0 | 0 | 5 | 2 | 6979 | 66 |
| 9 | 9 | 3,13 | 3,1 | 0 | 0 | 0 | 3 | 1 | 9039 | 142 |
| 11 | 11 | 2,09 | 2,1 | 0 | 0 | 0 | 2 | 1 | 10983 | 253 |

To są wartości **startowe**. Faktyczne $C_d$ znajduje się przy $f = f_k$ na generatorze,
zmieniając $C$ (najpierw pokrętło ×1 nF, potem ×0,1 nF) do maksimum amplitudy na WY.
Pojemności pasożytnicze połączeń dodają się do nastawy, więc spodziewane $C_d$ są nieco
**mniejsze** od teoretycznych — najbardziej widoczne dla $k = 9$ i $11$.

Od $k = 7$ jeden krok 0,1 nF przesuwa rezonans o ponad 60 Hz, a dla $k = 11$ o ~250 Hz
(porównywalnie z szerokością krzywej $\Delta f \approx R/(2\pi L) \approx 160$ Hz dla samego
opornika 100 Ω) — wybrać nastawę z największą amplitudą i przyjąć $u_{C_d} \approx 0{,}05$–$0{,}1$ nF.

---

## 1. Badanie tłumienia układu → `tuning_sine.csv`

Ustawienia: $L = 0{,}1$ H, $R = 100\ \Omega$, sygnał **sinusoidalny**.

Dla każdego $k = 1, 3, 5, 7, 9, 11$:
1. Ustawić $f = k$ kHz na generatorze.
2. Ustawić $C \approx C_t$ (kolumna `C_t`, pokrętła wg tabeli w „Nastawach układu RLC”), potem zmieniać $C$ na dekadzie, aż amplituda WY
   będzie maksymalna → `C_d` (+ `u_C_d` ≈ najmniejszy krok, przy którym widać zmianę).
3. Odczytać Vpp na WE → `A_in`, na WY → `A_out`.

Wynik: $A_k = A_{k,\text{WY}}/A_{k,\text{WE}}$ — „wkład układu”, potrzebny w części 2.
Spodziewane $A_k \lesssim 1$ (straty: opór cewki, impedancja generatora). Przy dużych $k$
$C_d$ może wyraźnie odbiegać od $C_t$ (pojemności pasożytnicze ~ setki pF) — to normalne, zanotować.

## 2. Analiza sygnałów prostokątnego i trójkątnego → `square.csv`, `triangle.csv`

**Generator cały czas na $f = 1$ kHz, amplitudy nie ruszać w trakcie serii.**
Ustawić możliwie dużą amplitudę (składowe dla $k = 11$ są bardzo małe, zwłaszcza dla trójkąta).

Dla każdego $k$:
1. Ustawić na dekadzie $C = C_d(k)$ z części 1 → kolumna `C`.
2. Odczytać Vpp na WE → `U_in` (powinno być stałe — jeśli się zmienia, zapisać faktyczne),
   Vpp na WY → `U_out`. Na WY dominuje sinusoida o częstotliwości $k$ kHz; jeśli przebieg jest
   „brudny” (domieszka sąsiednich harmonicznych), mierzyć amplitudę składowej $k$ kHz kursorami
   i zanotować to.
3. To samo dla sygnału trójkątnego.

Kontrola na bieżąco — stosunek $(U_{k,\text{WY}}/A_k) / (U_{1,\text{WY}}/A_1)$ powinien wynosić $b_k/b_1$:

| $k$ | 1 | 3 | 5 | 7 | 9 | 11 |
|---|---|---|---|---|---|---|
| prostokąt $1/k$ | 1 | 0,333 | 0,200 | 0,143 | 0,111 | 0,091 |
| trójkąt $1/k^2$ | 1 | 0,111 | 0,040 | 0,020 | 0,012 | 0,008 |

Teoria (amplituda sygnału $U$ = Vpp/2): prostokąt $b_k = 4U/(k\pi)$,
trójkąt $|b_k| = 8U/(k\pi)^2$ (znaki naprzemienne +, −, +, … — fazy nie mierzymy).

## 3. Krzywe rezonansowe → `resonance_f*_R*.csv`

Sygnał **sinusoidalny**, $L = 0{,}1$ H. Dla każdej serii ustawić $C = C_d$ dla danego $f_0$
z części 1 i przemiatać $f$ od 1 do 10 kHz wg wpisanych punktów. Zapisywać zarówno
`A_in` (generator może „siadać” w rezonansie przez swoją impedancję wyjściową), jak i `A_out`.

| plik | $f_0$ | $C$ | $R$ |
|---|---|---|---|
| `resonance_f3_R100.csv` | 3 kHz | $C_d(3)$ | 100 Ω |
| `resonance_f5_R100.csv` | 5 kHz | $C_d(5)$ | 100 Ω |
| `resonance_f7_R100.csv` | 7 kHz | $C_d(7)$ | 100 Ω |
| `resonance_f5_R200.csv` | 5 kHz | $C_d(5)$ | 200 Ω |
| `resonance_f5_R500.csv` | 5 kHz | $C_d(5)$ | 500 Ω |

Szerokość połówkowa (w mocy) $\Delta f \approx R_\text{całk}/(2\pi L)$ nie zależy od $f_0$:
dla $R_\text{całk} \approx 150$–$200\ \Omega$ to ok. 250–300 Hz, dla 500 Ω ok. 900 Hz.
Siatka ma kroki 50 Hz w odległości do ±0,2 kHz od $f_0$ — przy 100 Ω nie pomijać tych punktów.
Amplitudy WE nie zmieniać w obrębie serii (najlepiej w ogóle między seriami).

---

## Po pomiarach (opracowanie — do notebooka)

- $A_k$ i $b_k^\text{exp} = U_{k,\text{WY}}/A_k$ z propagacją niepewności, porównanie z teorią (test $3\sigma$).
- Rekonstrukcja obu sygnałów do $k = 11$ z $b_k^\text{exp}$ i $b_k^\text{teor}$.
- Dopasowanie $f(\omega) = \omega P_1/\sqrt{(P_2-\omega^2)^2 + P_3\omega^2}$ do krzywych;
  $P_2 = 1/(LC)$, $P_3 = (R/L)^2$, $P_1 = RU/L$; przy ustalonym $L$ wyznaczyć $R$, $C$, $U$.
- Wpływ $R$ na szerokość krzywej (seria $f_0 = 5$ kHz: 100/200/500 Ω).
