# Bidra till kompendiet

Kompendiet ska täcka syllabusen för International Olympiad on Astronomy and Astrophysics (IOAA). Alla som vill hjälpa till är välkomna, oavsett om du rättar ett stavfel, skriver en uppgift eller ett helt kapitel.

## Hitta något att göra

- Alla planerade förbättringar finns som [ärenden (issues)](https://github.com/AU-s-Elevforbund/kompendie-astronomiolympiaden/issues). Varje ärende motsvarar en lucka mot IOAA:s syllabus eller en del av förbättringsplanen.
- Ärenden märkta **good first issue** passar bra som första bidrag.
- Milstolparna **v1.1**, **v1.5** och **v2.0** visar i vilken ordning arbetet görs.
- Skriv en kommentar i ärendet innan du börjar, så att två personer inte skriver samma sak.

Etiketter:

| Etikett | Betyder |
|---|---|
| `syllabus: ...` | Vilket område i IOAA:s syllabus ärendet gäller |
| `typ: teori` | Ny eller utökad teoritext |
| `typ: övningar` | Nya uppgifter |
| `typ: lösningar` | Fullständiga lösningar till befintliga uppgifter |
| `typ: figurer` | Nya, omritade eller licenskontrollerade figurer |
| `typ: rättelse` | Fel i befintlig text |
| `typ: struktur` | Infrastruktur, mallar, notation, stil |

## Arbetsflöde

1. **Skapa en gren.** I GitHubs webbredigerare görs det automatiskt när du sparar en ändring och väljer *Create a new branch*. Lokalt: `git switch -c kort-beskrivning`.
2. **Gör ändringen** enligt [STILGUIDE.md](STILGUIDE.md).
3. **Öppna en pull request** mot `main`. Mallen frågar efter syllabuspunkt, källor och licens för figurer. Skriv `Closes #12` i beskrivningen om ändringen löser ärende 12.
4. **Kontrollera PDF:en.** GitHub Actions bygger kompendiet för varje pull request. Ladda ner PDF:en under fliken *Checks* och titta på det du har ändrat. Bygget misslyckas om LaTeX-koden har fel; läs loggen för att se vilken rad.
5. **Granskning.** Någon annan läser igenom ändringen och slår ihop den när den är klar.

### Bygga lokalt (valfritt)

Kompendiet kompileras med XeLaTeX och biber. Du behöver TeX Live och typsnittet Open Sans. Med latexmk:

```sh
latexmk -xelatex main.tex
```

VS Code med tillägget LaTeX Workshop ger förhandsvisning direkt i editorn.

## Licens och källor

Kompendiet är licensierat under [CC BY-SA 4.0](LICENSE). Allt som läggs in måste gå att ge ut under den licensen. Därför gäller:

**Får läggas in**
- Text, uppgifter och figurer som du har skapat själv.
- Material med licensen CC0, CC BY eller CC BY-SA (ange källa och licens).
- Material som är fritt att använda, som de flesta bilder från NASA (ange källa, och kontrollera att bilden inte kommer från en annan institution).

**Får inte läggas in, men gärna hänvisas till**
- Uppgifter och lösningar från gamla IOAA-prov. Hänvisa med år, rond och uppgiftsnummer och länka till [ioaastrophysics.org](https://ioaastrophysics.org/resources/problems-from-past-ioaa).
- Uppgifter från problemsamlingar och läroböcker (Sule, Zelko, Salvati, Karttunen m.fl.). Sules IOAA-problembok får bara spridas icke-kommersiellt, och IOAA:s uppgifter förblir IOAA:s.
- Bilder från förlag, nyhetssajter och sajter utan tydlig licens.
- Material med NC (icke-kommersiell) eller ND (inga bearbetningar) i licensen. De är inte förenliga med CC BY-SA.

Det går bra att skriva en egen uppgift inspirerad av en IOAA-uppgift, med nya siffror och egen formulering. Ange då i en kommentar vilken uppgift den bygger på.

Genom att skicka in en pull request godkänner du att ditt bidrag ges ut under CC BY-SA 4.0.

## Kontakt

Frågor om innehållet: [astronomiolympiaden@rymdelev.se](mailto:astronomiolympiaden@rymdelev.se).
