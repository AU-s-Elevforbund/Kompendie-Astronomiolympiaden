# Kompendium för Astronomiolympiaden

Teorikompendium för den svenska Astronomiolympiadens finalvecka, utgivet av Astronomisk Ungdoms Elevförbund.

**Senaste versionen som PDF:** [AO-kompendium.pdf](https://github.com/AU-s-Elevforbund/kompendie-astronomiolympiaden/releases/latest/download/AO-kompendium.pdf)

Alla tidigare versioner finns under [Releases](https://github.com/AU-s-Elevforbund/kompendie-astronomiolympiaden/releases).

## Struktur

| Fil eller mapp | Innehåll |
|---|---|
| `main.tex` | Huvudfil, framsida och förord |
| `preamble.tex` | Paket, typsnitt, färger och egna kommandon |
| `1. Astronomi/` till `6. Statistik/` | Ett kapitel per mapp, med kapitlets figurer |
| `Facit.tex` | Facit till uppgifterna |
| `references.bib` | Referenser |
| `Fonts/`, `Bilder/` | Typsnitt (Exo) och logotyper |

Dokumentet kompileras med **XeLaTeX** och biber. Typsnittet Open Sans måste finnas installerat om du bygger lokalt.

## Hur man bidrar

1. Gör ändringen på en egen gren, antingen direkt i GitHubs webbredigerare eller lokalt.
2. Öppna en pull request mot `main`. GitHub Actions bygger PDF:en automatiskt, och du kan ladda ner den under fliken **Checks** eller **Actions** för att kontrollera resultatet.
3. När ändringen är granskad slås den ihop med `main`.

Skriv gärna en mening per rad i `.tex`-filerna. Då blir ändringarna lättare att granska.

## Ge ut en ny version

Gå till **Releases → Draft a new release** och skapa en ny tagg, till exempel `v1.1`. PDF:en byggs och läggs till i releasen efter några minuter.

## Licens

Texten är licensierad under [Creative Commons Erkännande-DelaLika 4.0 Internationell (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.sv), se [LICENSE](LICENSE).

Figurer som är hämtade från andra källor omfattas av sina egna licenser, som anges i respektive bildtext.
