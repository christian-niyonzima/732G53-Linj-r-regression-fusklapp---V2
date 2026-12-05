# 732G53 Linjär regression – fusklapp inför tentan (V2)

Fusklapp i LaTeX för tentan i 732G53 (regressionsanalys). Tentaomslagen
(2024-10-25 till 2026-10-23) tillåter **två A4-blad, dubbelsidigt, dator- eller
handskrivna**. Fusklappen är därför exakt **4 sidor A4 liggande** = 2 blad
dubbelsidigt. Kontrollera reglerna på omslaget till just din tenta.

- `fusklapp_732G53.tex` – LaTeX-källan (en enda fil)
- `fusklapp_732G53.pdf` – färdig att skriva ut

## Nytt i V2

- Tabellsamlingen delas ut på tentan ⇒ t-, F- och χ²-tabellerna är borttagna. Kvar finns
  en läsguide för tabellsamlingen och normalkvantiler för QQ-plot för hand (§33).
- Sidhuvud på varje sida med sidetikett och §-intervall, plus färglegend.
- Färgkodade teman (Grund, Räkna, Inferens, Modellbygge, Diagnostik, Tenta) i
  avsnittsrubriker, register och sidhuvud.
- Verktygstabell §13 ”fråga → metod → jämför med”.
- Räknarknep och svarsbladet §5 (LinReg på grafräknaren, avrundning, kontroller).
- Nya figurer: anatomi/SSY-stapel/KI–PI-band, testsvansar, polynom, kvant×kvant-interaktion,
  inflytelserika punkter, residualmönster rad 2, under-/överanpassning.
- Alla figurer 7 % större; brödtexten är oförändrad (8 pt).
- ”Enkelt:”-förklaringar på vardagssvenska vid de svåraste begreppen.
- Facit från tidigare tentor (2024-10-25, 2025-02-28, 2025-12-08, 2026-01-23) för att kontrollera räknartekniken (§15).
- Ingen R-kod; läsning av R-utskrifter (koefficient- och ANOVA-tabeller) finns kvar.

## Ombyggd i tentans ordning (2026-12-05)

De fyra senaste tentorna (2025-10-23, 2025-12-08, 2026-01-23, 2026-10-23) har samma upplägg:
uppgift 1 (≈13 p) är enkel regression för hand (a figur, b modell, c antaganden eller
studentiserade residualer, d KI för lutningen eller ensidigt t-test, e ANOVA + F-test,
f KI/PI vid x₀) och uppgift 2 (7 p) är att välja bland fyra modeller (i för-/nackdelar,
ii partiellt F, iii tolka, iv prediktion). Fusklappen följer nu den ordningen:
sida 1–2 = uppgift 1, sida 3–4 = uppgift 2 plus tentatips, vanliga fel och tabellsamlingen.

**Nytt**

- §1 *Tentakarta*: varje deluppgift → avsnitt och sida (ersätter det gamla registret).
- §2 *Uppgift 1 steg för steg (a–f)* med vad rättarna drog av poäng för (tolkning av b₁,
  alla fyra antagandena med skisser, KI täcker sanna β₁, slutsats i sammanhanget, KI eller PI)
  och exempel från 2026-10-23: modellen 42.640 − 0.0936·Aktivitet och det ensidiga testet
  t = −3.031 < −t(7; 0.90) = −1.415.
- §7 *Studentiserade residualer på α %* (som lösningsförslaget 2026-10-23: rᵢ = eᵢ/(s√(1 − hᵢ))
  mot ±t(n − k − 1; 1 − α/2); |r₅| = 1.88 < 1.895 ⇒ ingen avvikande).
- §18 *Uppgift 2 steg för steg (i–iv)* med 2026-10-23 genomräknad (partiellt F = 0.874 ⇒ modell 3,
  prediktion 23.55) och facit för 2025-12-08 (F = 15.216 ⇒ modell 4, prediktion 19.906 med
  centrering) och 2026-01-23 (F = 3.996 > 3.23 ⇒ modell 1, prediktion 65.230).
- §6: en tredje figurrad med oberoende (e mot ordning: inget mönster mot vågor/trend).
- §15: facit för uppgift 1 på 2025-12-08 och 2026-01-23 (summor, b₀, b₁, KI, F, intervall vid x₀).
- §32 *Vanliga fel*: nya punkter och tillägg från de rättade tentasvaren (KI i stället för PI, ”täcker den
  skattade lutningen”, beslut som motsäger testet, icke-nästlade modeller och fel s, ingen
  oberoende-skiss, R²ₐ är inte andelen förklarad variation, kvadrera före centrering).

**Förtydligat (flaggat):** i §13 stod att ”genomsnittlig/förväntad” ⇒ KI. På 2025-12-08 f står
”förväntad ozonnivå med 80 % prediktionsintervall”, och då ska det vara PI. Raden säger nu att
intervalltypen i frågan avgör (”förväntad” anger bara ŷ₀).

**Krympt eller borttaget för att få plats** (inget av det har kommit på de fyra senaste tentorna):

- Borttaget: *Utblick: logistisk regression och GLM* och *Teorifrågor – korta modellsvar*
  (svaren om polynom, Simpsons paradox och kategoriska variabler finns kvar i §23, §29, §10 och §21).
- *Teori* och *Matrisform* är sammanslagna till §30 (kortat): kvar är normalekvationerna,
  väntevärdesriktighet, Gauss–Markov, β̂ = (X′X)⁻¹X′Y, H och s²(β̂) = MSE(X′X)⁻¹. Borta är
  residualegenskaperna (Σŷᵢeᵢ = 0 m.m.), Var(b₀), Cov(b₀, b₁), R = corr(Y, Ŷ), J-formlerna för
  SSY/SSR och X′X för enkel regression.
- §29 Studiedesign: Nicolas Cage-exemplet, två ”Enkelt:”-rader, medicinstudie-exemplet och
  pingvinexemplet 2025-02-28 är borta; definitionerna står kvar.
- §27 Modellval: ”Enkelt:”-raderna om AIC och MSPR (samma sak står i tabellen) och
  exemplet 2025-01-20 är borta.
- §17 Simultan inferens: en ”Enkelt:”-rad är borta; alla formler står kvar.

## Innehåll

| Sida | Sidhuvud och avsnitt |
|---|---|
| 1 | UPPGIFT 1 a–c (§1–7): tentakarta · recept a–f · spridningsdiagram · enkel regression · räknarknep · antaganden · studentiserade residualer |
| 2 | UPPGIFT 1 d–f & INFERENS (§8–17): residualmönster · hypotesprövning · t-test/KI · ANOVA · F-test · vilket verktyg · tolkningsmallar · genomräknat exempel · prediktion · simultan inferens |
| 3 | UPPGIFT 2 i–iv (§18–25): recept + exempel · partiellt F · R² · indikatorer · interaktioner · polynom/centrering · multikollinearitet · utvärdera modell |
| 4 | VÄLJ MODELL & TENTATIPS (§26–33): välj modell · modellval · inflytelserika obs. · confounding · teori/matris · tentatips · vanliga fel · tabellsamlingen |

## Källor

- Kurssidan *Statistisk teori och tillämpningar i R*, Del II Regressionsanalys
  (<https://hietalai.github.io/statistics-in-r/01-regression/00-intro-regression.html>,
  källkod i repot `hietalai/statistics-in-r`, kapitel 1–11), särskilt kap. 6
  (polynom och interaktioner).
- Tentor med lösningsförslag 2024-10-25, 2025-01-20, 2025-02-28 samt tentan 2025-10-23.
  Lösningarna till 2025-10-23 är egna uträkningar (inget officiellt lösningsförslag).
- Tentorna 2025-12-08, 2026-01-23 och 2026-10-23 med rättade svar från studenter med
  höga resultat, och lösningsförslaget till 2026-10-23 uppg. 1c. Alla siffror på fusklappen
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
  partiella F-testet använder Error-df, som stämmer (§18).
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
