# Stilguide

Stilguiden gör att kompendiet ser ut och läses som en bok även när många skriver i det. Den gäller ny text. Äldre text rättas efter hand (se ärendet om enhetlig notation).

## Språk

- Skriv på svenska, i du-form och i aktiv form: "Vi beräknar avståndet" i stället för "Avståndet beräknas".
- Första gången ett fackord används skrivs den engelska termen inom parentes, eftersom IOAA:s prov och de flesta läroböcker är på engelska: *timvinkel (hour angle)*. Lägg också in termen i terminologilistan.
- Decimalkomma, som i resten av kompendiet. Paketet `icomma` gör att `2,5` blir rätt i matematikläge.
- Skriv ut enheter med `siunitx`: `\qty{5,2}{\parsec}` eller `\SI{5,2}{\parsec}`, och `\si{\kilo\meter\per\second}` för en enhet ensam. Skriv inte enheter som vanlig text i matematikläge.
- Stora tal skrivs med tiopotens: `$3,8 \times 10^{-8}$`.

## Notation

Använd de här beteckningarna. Avvik bara om en källa eller uppgift kräver det, och säg i så fall till i texten.

| Storhet | Beteckning | Kommentar |
|---|---|---|
| Skenbar magnitud | $m$ | Index för band: $m_V$, $m_B$ |
| Absolut magnitud | $M$ | Bolometrisk: $M_\text{bol}$ |
| Massa | $M$, $m$ | Om det kan förväxlas med magnitud, skriv $\mathcal{M}$ eller förklara |
| Luminositet | $L$ | Solens: $L_\odot$ |
| Flöde (flux) | $F$ | |
| Avstånd | $d$ | Parsek som standard för stjärnor |
| Parallax | $p$ | I bågsekunder |
| Rektascension | $\alpha$ | I timmar, minuter, sekunder |
| Deklination | $\delta$ | |
| Timvinkel | $H$ | |
| Höjd (altitud) | $h$ | |
| Azimut | $A$ | Räknas 0° till 360° från norr mot öster, som i IOAA:s syllabus |
| Geografisk latitud | $\varphi$ | Inte $\Phi$ |
| Geografisk longitud | $\lambda$ | Ekliptisk longitud skrivs $\lambda_\text{ekl}$ om det kan förväxlas |
| Ekliptikans lutning | $\varepsilon$ | |
| Stjärntid | $\theta$ | Lokal stjärntid $\theta_\text{L}$ |
| Halv storaxel | $a$ | Skalfaktorn i kosmologi skrivs också $a$, sammanhanget avgör |
| Excentricitet | $e$ | |
| Rödförskjutning | $z$ | |
| Hubblekonstanten | $H_0$ | |
| Temperatur | $T$ | Effektiv temperatur $T_\text{eff}$ |

Solens, jordens och planeternas symboler: `\odot` för solen och `\earth` för jorden (definierat i `preamble.tex`). Index som är ord skrivs upprätt: `M_\text{bol}`, inte `M_{bol}`.

## Struktur i ett kapitel

1. Kort inledning: vad kapitlet handlar om och vilka delar av IOAA:s syllabus det täcker.
2. Teori i avsnitt (`\section`) och underavsnitt (`\subsection`).
3. Minst ett **arbetat exempel** per avsnitt, i en `tcolorbox`, med fullständig lösning.
4. **Uppgifter** sist i kapitlet.
5. Lösningar i facit, i samma ordning.

Varje kapitel ligger i en egen mapp med sina figurer: `7. Solsystemet/Solsystemet.tex` och `7. Solsystemet/figurer`. Nya mappar inkluderas i `main.tex`.

## Uppgifter

- Varje uppgift börjar med `\task` och märks med svårighet med `\svarighet{X}`:

  ```latex
  \task \svarighet{B} En stjärna har parallaxen 0,02 bågsekunder ...
  ```

- Svårighetsgraderna följer samma skala som Sules IOAA-problembok:

  | Grad | Betyder |
  |---|---|
  | A | Direkt tillämpning av en formel |
  | B | Två eller tre steg, nivå för nationell kvaltävling |
  | C | Kräver att flera delar av kursen kombineras, nivå för nationell final |
  | D | IOAA-nivå |

- Skriv efter uppgiften, i en kommentar, vilken syllabuspunkt den tränar: `% syllabus: Coordinates and Times / Equation of time`.
- Kopiera aldrig in uppgifter från IOAA, andra olympiader eller läroböcker. Skriv egna uppgifter, eller hänvisa till originalet med år, rond och nummer (se [CONTRIBUTING.md](CONTRIBUTING.md#licens-och-källor)).
- Ange alltid de konstanter som behövs, eller hänvisa till konstanttabellen.

## Facit och lösningar

- Ett svar i facit anges med `\answer` och med rätt antal värdesiffror och enhet.
- Fullständiga lösningar skrivs så att en elev kan följa varje steg. Skriv vilka antaganden som görs.

## Ekvationer och hänvisningar

- Numrerade ekvationer får en etikett: `\label{eq:fluxformeln}`. Prefix: `eq:` för ekvationer, `fig:` för figurer, `tab:` för tabeller, `sec:` för avsnitt.
- Använd små bokstäver och inga mellanslag i etiketter: `eq:apparent-magnitud`, inte `eq: apparent magnitud`.
- Hänvisa med `\ref` eller `\autoref`, aldrig med hårdkodade nummer.

## Figurer

- **Licens först.** Lägg bara in figurer som ni har gjort själva, eller som har licensen CC0, CC BY eller CC BY-SA (eller är fria, som de flesta NASA-bilder). Ange källa och licens i bildtexten: `\caption{Spektrum av en F-stjärna. Källa: IAU OAE, CC BY 4.0.}`.
- Diagram och skisser ritas helst i TikZ eller pgfplots, eller sparas som PDF eller SVG. Foton sparas som JPEG, skärmdumpar och ritningar som PNG.
- Skala ner foton till högst cirka 2000 pixlar bredd innan de läggs in. Stora filer gör repot tungt.
- Filnamn utan mellanslag och å, ä, ö: `parallax-skiss.pdf`, inte `Parallax skiss.pdf`. (Äldre filer har mellanslag; de byts efter hand.)
- Varje figur får `\caption` och `\label{fig:...}` och hänvisas till i texten.

## Källor

- Litteratur och data läggs i `references.bib` och citeras med `\cite{}`.
- Uppgifter hämtade från eller inspirerade av gamla IOAA-prov anges med år, rond och nummer, till exempel *IOAA 2019, teori, uppgift 3*.
