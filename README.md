# Streetlifting App (Vadym)

App originale single-file, dark mobile-first, in italiano. Nessun codice King of Weighted.

## Deploy
- Statica: `index.html` è l'intera app. Su Vercel: importa questo repo, framework preset "Other", nessuna build command, output root.
- Aggiornamenti: modifica `index.html`, commit su GitHub, Vercel redeploy automatico.

## Dati
- Persistenza `localStorage` nel browser del dispositivo (come il Simulatore GdF): niente account, niente server.
- Backup/trasferimento: tab **Altro → Export JSON**; import incollando il JSON o da file. Storico esportabile anche in CSV.
- Attenzione: svuotare i dati del browser cancella lo storico se non hai esportato.

## Contenuto seed
Cycle 2: 1RM Week, Hypertrophy, Conditioning, Singles, Strength.
Giorni: Mon `1 PullUp 2 Squat`, Tue `1 Dip 3 MU`, Thu `1 MU 2 PullUp 3 Dip`, Fri `1 Squat 2 MU`, Sat `2 Dip 3 Squat 3 Pullup`.
Slot main / weakness / isolation secondo pattern; hamstring extra Mon/Fri fuori conteggio.
Massimali testati: Pull +50, Dip +57.5, MU +12.5, Squat 125, BW 73, totale 245.
Carichi main prescritti inseriti 2026-12-29; weakness/isolation senza kg, da riempire dal log.

## Funzioni (mancanze KoW corrette)
- Peso prescritto in grande **in sessione**; suggerimento separato, etichettato stima, non lo sostituisce.
- Sessioni retrodatabili, data modificabile.
- Log kg/reps/RPE decimali/RIR/colore per set (verde sotto, nero target, arancio leggero sopra, rosso sopra).
- Set della volta precedente visibili in sessione.
- Recupero configurabile per esercizio, anche 0, con timer.
- Un nome per lift (Competition Squat), back-off per ogni main.
- e1RM solo come stima etichettata, ancorata ai max testati.
- Storico, progressi per esercizio, import/export JSON, export CSV.

## v2 (29 dic 2026)
Inventario funzioni KoW in KOW-FEATURES.md. Aggiunti: espandi/comprimi piano e settimana intera,
edit prescritto, copia/swap/rimuovi/custom exercise, superset, checklist, %1RM, dettaglio suggerimento,
timer sessione, rest timer pausa/+/-15/preset/vibrazione, grafici SVG progressi/volume, compliance,
calendario storico, strumenti (RPE/1RM, warm-up+tentativi PR, dischi, log peso corporeo).
Dati compatibili: stessa chiave localStorage streetlifting-vadym-v1.
