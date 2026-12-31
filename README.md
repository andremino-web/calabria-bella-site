# Ristorante Calabria Bella — Cosenza · template sito web

Sito vetrina statico (HTML/CSS/JS, nessuna build) realizzato come proposta per il **Ristorante Calabria Bella**, Piazza Duomo 20, Cosenza.

## Contenuto

- `index.html` — one-page: hero, storia, menù, cantina, eventi, recensioni, galleria, dove siamo, contatti
- `styles.css` — stile responsive (mobile-first breakpoint a 860px / 560px)
- `script.js` — menu mobile, header allo scroll, animazioni reveal
- `assets/` — illustrazioni SVG originali create per questa anteprima

## Dati usati (fonti pubbliche)

- Nome, indirizzo, telefono, orari e descrizione: pagina Facebook pubblica e vecchio sito `ristorantecalabriabella.it`
- Storia (Giuseppe Sammarro, Nina, Enzo e Luca, 30+ anni di esperienza, sale da 50+ coperti, forno a legna): sezione "Chi siamo" del vecchio sito
- Valutazioni: Google 4.4/5 (~800+ recensioni), Facebook 4.8/5 (62), TripAdvisor 4.2/5 (640)

## Cosa manca da chiedere al ristorante

Foto e video originali di Facebook non sono stati scaricati né inseriti: sono materiale protetto da copyright.
Per la versione definitiva servono:

1. Logo ufficiale (vettoriale o PNG ad alta risoluzione)
2. 5–10 foto: sale, pizza, piatti, esterno su Piazza Duomo, cantina
3. 1–2 reel/video (max 15–30 MB ciascuno, formato MP4)
4. Menù completo con prezzi e nome del titolare per il trattamento dei dati
5. Eventuali piatti del giorno / proposte per gruppi da mettere in evidenza

Le immagini vanno caricate in `assets/media/` e i relativi percorsi aggiornati in `index.html`; le illustrazioni SVG attuali possono restare come fallback.

## Avvio locale

Aprire `index.html` nel browser oppure:

```bash
npx serve .
```

## Pubblicazione su Vercel

1. Importare il repository GitHub su Vercel (framework: *Other*, build command vuota, output: root)
2. Prima di mostrarlo a pagamento al cliente: piano **Pro** (il piano Hobby non è per uso commerciale)
3. Per la consegna: collegare il dominio del cliente o trasferire il progetto su account/team del cliente

## Note

- Il menù non riporta piatti né prezzi inventati: il vecchio sito non li espone e la sezione va completata con i dati reali
- Il logo è un segno tipografico segnaposto, da sostituire con quello ufficiale
- Il form contatti non è presente: al momento la conversione passa da telefono e mappa
