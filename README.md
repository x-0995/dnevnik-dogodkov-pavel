# Dnevnik dogodkov (primer)

Majhna spletna aplikacija za predmet **Spletno programiranje (SP)**, Alma Mater Europaea, 2026/27. Na njej v predavanjih pokažemo, kje teče koda, kaj je DOM, kako deluje dogodek in kako aplikacija s pomočjo localStorage ohrani podatke.

Aplikacija je narejena iz treh datotek (HTML, CSS in JavaScript) in ne uporablja knjižnic. Ne potrebuje namestitve ali strežnika.

## Kako jo odprem

- Objavljena različica: povezava je v Moodlu (GitHub Pages).
- Lokalno: prenesite repozitorij (Code > Download ZIP) in odprite `index.html` v brskalniku.

## Kaj si oglejte v DevTools (F12)

| Zavihek | Kaj vidite |
| --- | --- |
| Elements | DOM: seznam `ul#seznam` se ob vsakem dodajanju spremeni; desno zavihek Event Listeners |
| Console | napake in izpisi; tu lahko stran spremenite z ukazom |
| Sources | `script.js`; s klikom na številko vrstice postavite prelomno točko |
| Application | Local storage: zapis `dogodki` v obliki JSON |

Poskusite še: v DevTools izklopite JavaScript (Ctrl+Shift+P > Disable JavaScript) in osvežite stran. Kaj ne deluje več in zakaj?

## Datoteke

- `index.html` – vsebina in obrazec
- `style.css` – videz
- `script.js` – vedenje: stanje, shranjevanje, prikaz seznama, poslušalec dogodka

## Licenca

MIT – glejte `LICENSE`.


## Error review

The reference copy already contained these three corrections.

| Error | Cause | Fix | How I checked |
|---|---|---|---|
| 1 — Fixed Number One | `.seznam` searches for a class. | Use `#seznam` to find the list by ID. | Opened the page and checked that the event list displayed. |
| 2 — Fixed Number Two | The list was saved without JSON conversion. | Use `JSON.stringify(dogodki)`. | Added an event with a location and reloaded the page. It remained. |
| 3 — Fixed Number Three | Events were sorted by name. | Sort by `datum` instead. | Added events for 20, 21 and 22 December. They appeared in date order. |
