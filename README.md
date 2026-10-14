# Wiki biostatistiek – broncode

Dit is de Git-repository achter de [wiki biostatistiek](https://github.com/pdmoerland/wiki-biostatistiek/wiki)
van Amsterdam UMC: antwoorden op veelgestelde vragen over statistiek in medisch onderzoek.
De inhoud is in september 2026 gemigreerd van de oude MediaWiki (wikistatistiek.amc.nl).

## Structuur

- Elke pagina is een Markdown-bestand; de bestandsnaam is de paginatitel (`Lineaire-regressie.md` → pagina *Lineaire regressie*).
- `Home.md` is de startpagina, `_Sidebar.md` de inhoudsopgave per thema.
- Afbeeldingen en bijlagen (PDF, DOC) staan in de hoofdmap.

## Bewerken

```
git clone https://github.com/pdmoerland/wiki-biostatistiek.wiki.git
```

- Interne links zonder `.md`: `[t-toets](T-toets)`.
- Gebruik decimale komma's in de tekst (0,05, niet 0.05).
- Nieuwe pagina? Voeg hem ook toe aan `_Sidebar.md` en, waar passend, aan `Home.md`.

Zie ook [Meeschrijven](Meeschrijven) en [Auteurschap](Auteurschap).
Vragen: edsconsult@amsterdamumc.nl
