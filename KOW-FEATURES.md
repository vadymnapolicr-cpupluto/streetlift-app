# Streetlifting app — inventario completo feature (stile King of Weighted, descrizione originale)

Stato = app di Vadym PRIMA della v3.0 (v2.1). Descrizioni nostre, nessun codice/testo KoW copiato.
Totale feature elencate: **96** (minimo richiesto: 60).


## Account, profilo, impostazioni, dati

1. **Login account cloud** — accesso con email/password, sessione persistente. Stato prima v3: **mancante**.
2. **Sync multi-device** — stessi dati telefono/web in tempo reale. Stato prima v3: **mancante**.
3. **Profilo atleta** — nome, foto, età, altezza, categoria. Stato prima v3: **parziale**.
4. **Peso corporeo attuale e storico** — BW usato per calcoli calisthenics, grafico. Stato prima v3: **presente**.
5. **Unità kg/lb** — conversione pesi in tutta l'app. Stato prima v3: **mancante**.
6. **Lingua interfaccia** — IT/EN e altre lingue. Stato prima v3: **parziale**.
7. **Dark mode / tema** — scuro/chiaro, colore accento. Stato prima v3: **parziale**.
8. **Notifiche** — promemoria allenamento, fine recupero. Stato prima v3: **mancante**.
9. **Privacy piano** — privato/pubblico, condivisione coach. Stato prima v3: **mancante**.
10. **Backup automatico** — copia dati periodica ripristinabile. Stato prima v3: **parziale**.
11. **Export dati completo** — JSON/CSV/PDF di piano e storico. Stato prima v3: **parziale**.
12. **Import dati/programma** — JSON/CSV/Excel, ripristino backup. Stato prima v3: **parziale**.

## Struttura piano

13. **Piani multipli** — più cicli salvati, attiva/archivia. Stato prima v3: **parziale**.
14. **Blocchi e settimane** — Hypertrophy/Conditioning/Singles/Strength/1RM/deload. Stato prima v3: **presente**.
15. **Giorni nominati 1/2/3** — priorità lift per giorno. Stato prima v3: **presente**.
16. **Giorni di riposo** — rest day espliciti nel calendario. Stato prima v3: **mancante**.
17. **Settimana deload** — carichi ridotti generati dal piano. Stato prima v3: **mancante**.
18. **Duplica piano** — copia intero ciclo. Stato prima v3: **mancante**.
19. **Duplica settimana** — copia settimana con carichi. Stato prima v3: **mancante**.
20. **Duplica giorno** — copia giorno in altra settimana. Stato prima v3: **mancante**.
21. **Duplica esercizio** — copia slot nel giorno. Stato prima v3: **presente**.
22. **Riordina esercizi** — sposta su/giù o drag. Stato prima v3: **mancante**.
23. **Espandi/comprimi piano** — settimana/giorno/esercizio. Stato prima v3: **presente**.
24. **Ricerca esercizio** — cerca in libreria/piano. Stato prima v3: **mancante**.
25. **Filtri esercizi** — per categoria/lift/attrezzatura. Stato prima v3: **mancante**.
26. **Preferiti** — esercizi marcati stella. Stato prima v3: **mancante**.
27. **Libreria esercizi** — catalogo varianti pull/dip/MU/squat. Stato prima v3: **parziale**.
28. **Esercizi custom** — crea/modifica esercizio proprio. Stato prima v3: **presente**.
29. **Sostituisci esercizio** — swap mantenendo set prescritti. Stato prima v3: **presente**.
30. **Programmi pronti** — template scaricabili. Stato prima v3: **mancante**.

## Prescrizione esercizio

31. **Set×reps×kg prescritti** — per singolo set. Stato prima v3: **presente**.
32. **Range reps/RPE** — 4-5 reps, RPE 8-9. Stato prima v3: **parziale**.
33. **%1RM prescritto** — percentuale su totale BW+aggiunto. Stato prima v3: **presente**.
34. **RPE target decimale** — anche >10 per overshoot. Stato prima v3: **presente**.
35. **RIR target/log** — reps in riserva, conversione RPE. Stato prima v3: **presente**.
36. **Tempo esecuzione** — es. 3-1-3, pause in basso/alto. Stato prima v3: **mancante**.
37. **Pausa/paused reps** — fermo isometrico prescritto. Stato prima v3: **parziale**.
38. **Banda elastica** — assistenza/resistenza banda, colore/kg. Stato prima v3: **mancante**.
39. **Catene** — carico variabile catene. Stato prima v3: **mancante**.
40. **Cintura/belt** — flag uso cintura per set. Stato prima v3: **mancante**.
41. **Presa/grip** — pronata/supina/neutra/false grip. Stato prima v3: **mancante**.
42. **Magnesia/chalk e attrezzatura** — checklist gear. Stato prima v3: **mancante**.
43. **Note per esercizio** — coach notes/tutorial. Stato prima v3: **parziale**.
44. **Note per set** — nota singola serie. Stato prima v3: **mancante**.
45. **Checklist tecnica** — voci spuntabili. Stato prima v3: **presente**.
46. **Superset** — A/B/C alternati. Stato prima v3: **presente**.
47. **Giant set** — 3+ esercizi in sequenza. Stato prima v3: **mancante**.
48. **Circuito** — round a tempo/reps. Stato prima v3: **mancante**.
49. **Back-off separato** — variante per ogni main. Stato prima v3: **presente**.
50. **Warm-up sets prescritti** — serie riscaldamento nel piano. Stato prima v3: **mancante**.

## Sessione e logging

51. **Start sessione da piano** — giorno corrente con prescritto visibile. Stato prima v3: **presente**.
52. **Sessione libera off-plan** — allenamento senza piano. Stato prima v3: **mancante**.
53. **Data retrodatabile** — log passato, modifica data. Stato prima v3: **presente**.
54. **Timer sessione** — durata totale trascorso. Stato prima v3: **presente**.
55. **Rest timer** — countdown, pausa, +/- , preset, beep/vibra. Stato prima v3: **presente**.
56. **Countdown/countup/stopwatch** — timer generici. Stato prima v3: **parziale**.
57. **EMOM timer** — ogni minuto segnali round. Stato prima v3: **mancante**.
58. **Log kg/reps/RPE/RIR** — input grandi in palestra. Stato prima v3: **presente**.
59. **Colore set** — verde/nero/arancio/rosso undershoot-overshoot. Stato prima v3: **presente**.
60. **Tipi di set** — warm-up/work/drop/cluster/AMRAP/failure. Stato prima v3: **mancante**.
61. **Drop set** — scalata peso senza recupero. Stato prima v3: **mancante**.
62. **Cluster set** — mini-set con micro-pause. Stato prima v3: **mancante**.
63. **AMRAP** — max reps, timer cap. Stato prima v3: **mancante**.
64. **Aggiungi/rimuovi set** — extra set in sessione. Stato prima v3: **parziale**.
65. **Set precedente visibile** — ultima volta stesso esercizio. Stato prima v3: **presente**.
66. **Note sessione** — testo libero. Stato prima v3: **presente**.
67. **Video per set/esercizio** — upload o link video tecnica. Stato prima v3: **mancante**.
68. **Pain flag** — dolore sede/intensità, stop esercizio. Stato prima v3: **mancante**.
69. **Readiness check-in** — sonno, energia, DOMS, umore pre-session. Stato prima v3: **mancante**.
70. **Sonno/HRV/HR manuale** — inserimento metriche recupero. Stato prima v3: **mancante**.

## Suggerimenti, progressi, strumenti

71. **Suggerimento peso** — stima separata dal prescritto con dettaglio. Stato prima v3: **presente**.
72. **e1RM stimata** — formula etichettata, non max vero. Stato prima v3: **presente**.
73. **Max testati** — 1RM reali per lift, totale streetlifting. Stato prima v3: **presente**.
74. **PR board** — record per esercizio/reps. Stato prima v3: **parziale**.
75. **Grafici progressi** — e1RM, volume, BW. Stato prima v3: **presente**.
76. **Tabella %1RM** — percentuali e carichi per lift. Stato prima v3: **mancante**.
77. **Calcolatore 1RM/RPE** — peso da reps/RPE e viceversa. Stato prima v3: **presente**.
78. **Calcolatore dischi** — plate per lato, bilanciere/belt. Stato prima v3: **presente**.
79. **Warm-up calculator** — percentuali verso top set. Stato prima v3: **presente**.
80. **Attempt planner gara** — 1ª/2ª/3ª prova, salti. Stato prima v3: **presente**.
81. **Calendario allenamenti** — mese con giorni allenati. Stato prima v3: **presente**.
82. **Streak** — settimane/giorni consecutivi costanza. Stato prima v3: **parziale**.
83. **Badge/achievements** — traguardi sessioni/PR/totali. Stato prima v3: **mancante**.
84. **Compliance** — aderenza % al piano. Stato prima v3: **presente**.
85. **Volume/fatica** — tonnellaggio, set duri per lift. Stato prima v3: **parziale**.
86. **Confronto cicli** — stessa settimana ciclo precedente. Stato prima v3: **mancante**.
87. **Share workout** — testo/immagine sessione condivisibile. Stato prima v3: **mancante**.
88. **Export PDF scheda** — stampa/PDF piano o sessione. Stato prima v3: **mancante**.
89. **Offline** — uso senza rete, dati locali. Stato prima v3: **parziale**.
90. **PWA installabile** — icona home screen, standalone. Stato prima v3: **mancante**.

## Coaching/competizioni (backend)

91. **Coaching multiutente** — coach assegna piani e feedback. Stato prima v3: **mancante**.
92. **Team/gruppi** — roster atleti, classifica interna. Stato prima v3: **mancante**.
93. **Competizione live** — giudici, flight, tentativi, leaderboard. Stato prima v3: **mancante**.
94. **Video hosting/analisi** — upload, commenti timestamp. Stato prima v3: **mancante**.
95. **Push native** — notifiche sistema iOS/Android. Stato prima v3: **mancante**.
96. **App store native** — iOS/Android pubblicate. Stato prima v3: **mancante**.

## Riepilogo prima v3
Presenti: 32 · Parziali: 17 · Mancanti: 47 · Totale: 96.

## Dopo v3
Implementate in locale tutte le fattibili senza backend. Restano backend-only: login/sync cloud, privacy/condivisione server, programmi/coaching multiutente, team, competizione live, video hosting, push native, app store. Video = link esterno; notifiche = Notification API browser; offline/PWA = manifest inline + dati localStorage (service worker completo richiede file separato servito).
