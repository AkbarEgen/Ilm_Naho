# Ilm an-Naḥw

Interaktive lesesider i arabisk grammatikk. Trykk på et arabisk ord for å få transkripsjon og norsk oversettelse.

# Dette er en test
## Struktur

```
index.html                 Oversikten over alle leksjonene
dars/
  alamat-al-fil.html       At-Tuḥfa as-Saniyya, side 14–15: verbets kjennetegn
```

## Legge til en ny leksjon

1. Legg den nye HTML-filen i `dars/`.
2. Legg til én linje i `LESSONS`-lista nederst i `index.html`:

```js
{file:"dars/filnavn.html", ar:"arabisk tittel", no:"Norsk tittel",
 book:"at-Tuḥfa as-Saniyya", pages:"16–17", p:16, date:"2026-12-14", quiz:5,
 topics:"søkeord som skal gi treff"}
```

`p` er første sidetall og bestemmer rekkefølgen. `quiz` er antall quizspørsmål (sett `0` hvis leksjonen ikke har quiz).

## Publisering

Siden er ren HTML, CSS og JavaScript uten byggesteg, så den kan publiseres direkte med GitHub Pages:
Settings → Pages → Deploy from a branch → `main` / `(root)`.
