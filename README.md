# Mina mål

Enkel räknare för vardagsvanor och mål, med statistik och prognoser. Ren statisk webbapp (HTML, CSS, JS). Det användaren registrerar sparas bara lokalt på den egna enheten.

## Deploy
Importera repot i Vercel. Framework Preset "Other", lämna build-inställningarna tomma.
Vid ny version: höj `VERSION` i `sw.js`, annars kan gamla filer ligga kvar i cachen.

## Besöksstatistik
Slå på Web Analytics i Vercel (projektet, fliken Analytics, Enable). Skriptet finns redan i `index.html`. Det räknar anonyma besök, inte vad någon registrerar.

## Meddelande till alla användare
Redigera `notice.json` och pusha. Alla som öppnar appen online ser ett meddelande överst på startsidan tills de trycker Uppfattat.

```json
{ "id": "2027-03-flytt", "text": "Appen flyttar till en ny adress. Ta en säkerhetskopia och öppna den nya adressen.", "link": "https://exempel.se/ny-adress", "until": "2027-06-01" }
```

- `id` måste ändras för varje nytt meddelande, annars visas det inte igen för den som redan har tryckt bort det.
- `link` och `until` är valfria. Länken måste börja med https://.
- För att ta bort ett meddelande: sätt `text` till tom sträng.
- Meddelandet når bara dem som öppnar appen och har nätet på.
