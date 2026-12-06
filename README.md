# 732G53 Linjär regression – fusklapp inför tentan (V2)

Fusklapp i LaTeX för tentan i 732G53 (regressionsanalys). Tentaomslagen
(2024-10-25 till 2026-10-23) tillåter **två A4-blad, dubbelsidigt, dator- eller
handskrivna**. Fusklappen är därför exakt **4 sidor A4 liggande** = 2 blad
dubbelsidigt. Kontrollera reglerna på omslaget till just din tenta.

- `fusklapp_732G53.tex` – LaTeX-källan (en enda fil)
- `fusklapp_732G53.pdf` – färdig att skriva ut

## Nytt i V2

- Tabellsamlingen delas ut på tentan ⇒ t-, F- och χ²-tabellerna är borttagna. Kvar finns
  en läsguide för tabellsamlingen (§20) och normalkvantiler för QQ-plot för hand (sida 1 och §20).
- Sidhuvud på varje sida med sidetikett och §-intervall, plus färglegend.
- Färgkodade teman (Grund, Räkna, Inferens, Modellbygge, Diagnostik, Tenta) i
  avsnittsrubriker, register och sidhuvud.
- Verktygstabell ”fråga → metod → jämför med” (§8).
- Räknarknep och svarsbladet §3 (LinReg på grafräknaren, avrundning, kontroller).
- Figurer: antagandeskisser uppfyllt/ej uppfyllt (sida 1), anatomi/SSY-stapel/KI–PI-band,
  polynom, indikator/interaktion/kvant×kvant-interaktion.
- Alla figurer 7 % större; brödtexten är oförändrad (8 pt).
- ”Enkelt:”-förklaringar på vardagssvenska vid de svåraste begreppen.
- Ingen R-kod; läsning av R-utskrifter (koefficient- och ANOVA-tabeller) finns kvar.

## Upplägg (ombyggd 2026-12-06)

- **Sida 1 = uppgift 1** (enkel regression för hand). För varje deluppgift a–f finns en
  ifyllnadsmall till vänster och en ruta *Varianter och facit* till höger: hur frågan har
  formulerats och svaren på tentorna 2025-10-23, 2025-12-08, 2026-01-23 och 2026-10-23.
  Testen följer lösningsförslagens 7 steg (kontrollera antaganden, hypoteser,
  signifikansnivå, teststatistika, kritiskt område, uträkning, beslut och tolkning).
  Längst ner: skisser för de fyra antagandena (uppfyllt/ej uppfyllt), QQ-kvantiler,
  kritiska värden som kommit och poängavdrag att undvika.
- **Sida 2 = uppgift 2** (välj bland fyra modeller). Mall för i–iv med varianter och facit
  (R²adj, termerna som skilde, partiella F, tolkning, prediktion), ”Läsa underlaget snabbt”,
  ett ifyllt exempel på ii (2025-12-08) och poängavdrag att undvika.
- **Sida 3–4 = formler och uppslag** (§1–20): beskrivande statistik, enkel regression,
  räknarknep, residualmönster, ANOVA/R-utskrift, F- och t-test, verktygstabell,
  tolkningsmallar, prediktion, partiellt F, R², indikatorer, interaktioner, polynom/centrering,
  multikollinearitet, utvärdera modell, tentatips, vanliga fel och tabellsamlingen.

Facit är omräknade med alla decimaler från tentornas data. Lösningsförslagen avrundar i
mellanleden, så deras svar kan skilja sig. Där det händer står lösningsförslagets värde inom parentes
(t.ex. 2026-10-23 iv: 23.550 med alla decimaler, 24.01 i lösningsförslaget som avrundar
till −0.07 och SömnC ≈ 2).

**Förtydligat (flaggat):** verktygstabellen sa att ”genomsnittlig/förväntad” ⇒ KI. På
2025-12-08 f står ”förväntad ozonnivå med 80 % prediktionsintervall”, och då ska det vara
PI. Nu står det att intervalltypen i frågan avgör.

**Borttaget för att sida 1–2 ska få plats** (innehållet finns nu i mallarna eller har inte kommit
på de fyra senaste tentorna): tentakartan, de gamla recepten för uppgift 1 och 2,
avsnitten Modell och antaganden, Studentiserade residualer, Hypotesprövning, Genomräknat
exempel 2025-10-23, Välj modell 2025-10-23 (allt detta står nu på sida 1–2), samt Simultan
inferens, Modellval och validering, Avvikande och inflytelserika observationer
(leverage, jackknife, DFFITS, Cook), Studiedesign/confounding, Teori och matrisform,
GLM och Teorifrågor.

## Källor

- Kurssidan *Statistisk teori och tillämpningar i R*, Del II Regressionsanalys
  (<https://hietalai.github.io/statistics-in-r/01-regression/00-intro-regression.html>,
  källkod i repot `hietalai/statistics-in-r`, kapitel 1–11), särskilt kap. 6
  (polynom och interaktioner).
- Tentor med lösningsförslag 2024-10-25, 2025-01-20, 2025-02-28 samt tentan 2025-10-23.
  Lösningarna till 2025-10-23 är egna uträkningar (inget officiellt lösningsförslag).
- Tentorna 2025-12-08, 2026-01-23 och 2026-10-23 med rättade svar från studenter med
  höga resultat, och de officiella lösningsförslagen till 2025-10-23, 2025-12-08 och 2026-10-23. Alla siffror på fusklappen
  är omräknade från tentornas data, inte avskrivna från studentsvaren.
- Exempel på det nya svarsbladet (numeriska svar med tre decimaler i rutor, flervalsfrågor).
- Normalkvantilerna för QQ-plot, z((i − 0,5)/n), är kontrollerade numeriskt.

Några tryckfel i underlagen är rättade på fusklappen:

- Jackknife-residualen har roten över hela kvoten (som i kurssidans R-kod).
- s² i enkel regression är SSE/(n − 2). Lösningsförslaget 2024-10-25 skriver n − 1,
  men svaret 21.3 bygger på n − 2.
- Working–Hotelling anges som W² = p·F(p, n − p) (Kutner). Kurssidan skriver
  W² = 2·F(k + 1, n − (k + 1)), vilket bara stämmer för enkel regression (p = 2).
  Scheffé anges som S² = g·F(g, n − p).
- Centrering i en kvadratisk modell: kurssidan tolkar b₁ som förändringen när avståndet
  från medelvärdet ökar med 1. På fusklappen står att b₁ är lutningen i x = x̄ och att
  effekten vid x är b₁ + 2b₂(x − x̄).
- Tentan 2026-10-23 tabell 4 anger Regression-df = k + 1 (t.ex. 5 i stället för 4). Det
  partiella F-testet använder Error-df, som stämmer (sida 2).
- Cook-gränsen i 2025-02-28 uppg. 2 gäller modell 2 (n = 437, p = 10) och delas med
  n − p = 427. Lösningsförslaget delar med 421 (modell 1:s residual-df); gränsen blir ≈ 0.04
  i båda fallen.

## Historik

§-numren i styckena nedan gäller numreringen när ändringen gjordes, inte dagens.

Rättat i fusklappen 2026-10-20: |DFFITS| i verktygstabellen (§2), feltermen +E i
grupplinjerna (§21), MSE-figuren i §26 (SSE/n kan aldrig öka när termer läggs till, MSE kan),
best subsets skilt från de giriga stegvisa algoritmerna (§26) samt två preciserade
sant/falskt-påståenden (§29: två kategorier ⇒ t-test räcker; F = t² gäller tvåsidigt t-test).

§5 heter nu ”Beskrivande statistik och spridningsdiagram” och har fått rutan *Läge och
spridning*: x̄, s² = S_xx/(n − 1), s, kovarians, hur R:s `summary()` läses (som Tabell 2 i
tentan 2025-10-23) och skillnaden mot regressionens s² = MSE = SSE/(n − p), som är det
”beräkna s²” betyder på tentorna (2024-10-25 uppg. 2c). För att få plats togs dubbletter bort:
KI/PI-ordregeln i §6 och §17 (finns kvar i §2), ”responsens histogram behöver inte vara
normalfördelat” i §5 (står i §3, §29, §33) och hierarkiregeln i §16 (står i §21, §33).

Borttaget 2026-12-05: avsnittet Sant/falskt (tidigare §29). Avsnitten efter det har
numrerats om: GLM §29, teorisvar §30, tentatips §31, vanliga fel §32, tabellsamlingen §33.
Responsens histogram och hierarkiregeln står kvar i §3 och §32 resp. §21 och §32.
Sidan 4:s tomma tredje kolumn fylldes sedan av ombyggnaden ovan.

## Kompilera

```sh
pdflatex fusklapp_732G53.tex
pdflatex fusklapp_732G53.tex   # andra körningen fyller i §- och sidhänvisningarna
```

Fungerar även direkt i Overleaf. Paket som används: `extarticle`, `geometry`,
`fancyhdr`, `babel` (swedish), `mathptmx`, `helvet`, `amsmath`, `multicol`, `xcolor`,
`enumitem`, `booktabs`, `tabularx`, `tikz`, `newunicodechar`, `pifont`, `microtype`
(alla ingår i TeX Live).

## Utskrift

Skriv ut **i färg** (färgerna bär betydelse men allt går att läsa även i gråskala),
i 100 % skala (inte ”anpassa till sida”) och dubbelsidigt med
**vänd längs kortsidan**, så att baksidan blir rättvänd när bladet vänds åt sidan.
