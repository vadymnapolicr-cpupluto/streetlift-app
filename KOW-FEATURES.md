# King of Weighted — inventario funzioni (descrizione originale)

Fonti: uso reale di Vadym (dicembre 2026, vedi memory/topics/streetlifting-king-of-weighted.md),
app-spec.md, pagina pubblica calcolatore kingofweighted.com/calculator e scheda App Store
"King Of Weighted App" (King Of Weighted GmbH). Descrizione scritta da noi, nessun codice/testo copiato.
Stato = rispetto all'app di Vadym (streetlift-app) PRIMA di questo aggiornamento; l'ultima colonna
indica cosa è stato aggiunto in questo passaggio.

## 1. Account, piani e struttura
| Funzione KoW | Dettaglio | Stato prima | Dopo |
|---|---|---|---|
| Account cloud, login, sync multi-device | dati su server, web+mobile | mancante (localStorage) | mancante: serve backend |
| Piani multipli, nome, obiettivo (Strength), visibilità privata/pubblica | Cycle 1/2 privati | parziale: un piano seed | parziale |
| Blocchi → settimane → giorni → esercizi | blocchi da 1 settimana, progressione sequenziale, "mark as current", calendario piano | parziale: settimane/giorni fissi | + espandi/comprimi, vista settimana intera |
| Attiva/disattiva piano, blocco corrente | avanzamento automatico a sessione completata | mancante | parziale: settimana selezionabile |
| Giorni con nome libero | es. "1 PullUp 2 Squat" | presente | presente |
| Copia piano/blocco/giorno/esercizio, swap esercizio | duplicazione e sostituzione da libreria | mancante | aggiunto copia/swap nel piano |
| Libreria esercizi + esercizi custom | nomi standard, varianti, creazione custom (Good Morning, back-off) | parziale: nomi fissi seed | + libreria dai nomi in piano, aggiungi custom |
| Import programma Excel/CSV/Sheets | KoW NON ce l'ha | presente JSON, CSV export | presente (vantaggio nostro) |
| Programmi pronti / coaching assegnati | piani del coach, programmi venduti | mancante | mancante |

## 2. Prescrizione esercizio
| Funzione | Dettaglio | Stato prima | Dopo |
|---|---|---|---|
| Set × reps × kg prescritti | per singolo set, valori diversi per set | presente | presente |
| %1RM | percentuale del massimale mostrata in sessione (es. 18.75 kg = 77%) | mancante | aggiunto % su prescritto e suggerito |
| RPE target per set, decimali, >10 | 10.5/11 accettati | presente (decimali) | presente |
| RIR | KoW non ha campo RIR | presente (vantaggio) | presente |
| Recupero per esercizio | KoW forza default 2:00 anche se azzerato | presente configurabile anche 0 | + preset, +/-15s, pausa |
| Note coach/tutorial per esercizio | "Coach Notes / Tutorial" collassabile | parziale: note sessione | + checklist/note esercizio |
| Superset | raggruppamento esercizi | mancante | aggiunto gruppo superset A/B/C |
| Checklist | voci da spuntare per esercizio/sessione | mancante | aggiunta checklist sessione |
| Back-off come esercizio separato | varianti "Back-off" (manca Competition Squat Back-off in libreria) | presente per ogni main | presente |
| Range reps/RPE | es. 4-5 reps, RPE 8-9 nel programma originale | parziale: split in set fissi | parziale |
| Peso prescritto visibile in sessione | KoW NON lo mostra: solo in edit piano; in sessione vince il suggerimento | presente (vantaggio chiave) | presente + %1RM |

## 3. Sessione e logging
| Funzione | Dettaglio | Stato prima | Dopo |
|---|---|---|---|
| Start sessione, timer sessione | cronometro 2:00 rest + Start, contatore esercizi 0/7 | parziale | + timer sessione trascorso, progresso esercizi |
| Log kg/reps/RPE per set, add set | input grandi, check set | presente | presente |
| Colori per set | KoW non li ha (codifica RPE ±) | presente verde/nero/arancio/rosso | presente |
| Retrodatare / modificare data | KoW web non lo permette | presente | presente |
| Settimana precedente collassabile | "Previous week: 18. Dez."; set completi solo in History | presente set completi | presente |
| Video per set | icona camera, upload per coach | mancante | mancante: storage video fuori scope statico |
| Note sessione | campo libero | presente | presente |
| Sessione off-plan / libera | log fuori piano | mancante | parziale: custom exercise in giorno |
| Timer recupero con avviso | countdown tra set | presente base | + pausa, +/-15, vibrazione/beep, preset |

## 4. Suggerimenti, PR engine, e1RM
| Funzione | Dettaglio | Stato prima | Dopo |
|---|---|---|---|
| Suggerimento peso in sessione | calcolato da storico/reps/RPE target; solo in sessione, non nel template | presente separato e etichettato stima | + dettaglio calcolo: %, base max, delta vs prescritto |
| e1RM per esercizio | media/stima da log (Pull 46.9, Dip 57.3, MU 13.4, Squat 93.2 pre-allineamento) | presente ancorata a max testati | presente |
| "PR in reach" | proiezione e1RM PR se set a RPE basso (54→55.5) | assente di proposito (formula gonfiata) | + pianificatore tentativi PR reale |
| Best 1RM / effective e1RM, media 4 settimane | statistiche esercizio | parziale: miglior set | + grafico andamento |
| Progressione automatica / compliance / fatica | trend, aderenza al piano, fatigue tracking (scheda store) | mancante | + compliance %, volume settimanale, streak |
| Calcolatore 1RM/RPE pubblico | formule Epley/Brzycki/Lander adattate con peso corporeo, tabella RPE×reps tipo Tuchscherer | parziale: stima interna | + calcolatore RPE/1RM dedicato |
| Identità esercizio unica | KoW spezza Low Bar vs Competition Squat | presente | presente |

## 5. Storico e progressi
| Funzione | Dettaglio | Stato prima | Dopo |
|---|---|---|---|
| History sessioni, achieved set | lista con data, esercizi, set | presente | presente |
| Progressi per esercizio, grafici | andamento e1RM/volume | parziale: KPI testuali | + grafici SVG e1RM stimata e volume |
| Calendario allenamenti | vista calendario piano/storico | mancante | + calendario mensile con sessioni |
| Streak / costanza | non evidenziata in KoW | mancante | aggiunta streak settimanale |
| Peso corporeo | usato nei calcoli calisthenics | parziale: valore singolo | + log peso corporeo con storico |
| Totale streetlifting | somma 4 lift | presente 245 | presente + tentativi |

## 6. Coaching, team, competizioni (scheda store)
| Funzione | Dettaglio | Stato | Dopo |
|---|---|---|---|
| Coaching: assegna piani, feedback, compliance atleti | piattaforma coach | mancante | mancante: multiutente/backend |
| Video analysis/feedback | upload e revisione | mancante | mancante |
| Competizioni live: giudici, tentativi, flight, leaderboard, timer | gestione evento real-time | mancante | solo pianificatore tentativi personale |
| Warm-up/attempt tracking atleta in gara | gestione tentativi live | mancante | parziale: calcolatore warm-up + tentativi |
| 27 lingue, app native iOS/Android | store | italiano web | italiano web |

## 7. Strumenti aggiunti da noi oltre KoW
Calcolatore dischi (plate), calcolatore warm-up a percentuali, calcolatore RPE→peso e set→e1RM,
pianificatore tentativi PR, log peso corporeo, calendario/streak, export CSV/JSON, colori+RIR,
prescritto sempre visibile. Restano fuori, perché richiedono server/multiutente: account e sync,
coaching/team, video, competizioni live con giudici e leaderboard, notifiche native, store app.
