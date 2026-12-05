# Fragilità e fabbisogni degli 11 comuni

Pagine e dati sugli 11 comuni dell'Appennino centrale colpiti dal sisma 2016: Acquasanta Terme, Arquata del Tronto, Roccafluvione (AP), Amandola (FM), Camerino, Matelica, Sarnano (MC), Norcia (PG), Accumoli, Amatrice (RI) e Valle Castellana (TE).

Le pagine leggono i file in `data/`. Aprile tramite un server locale, perché alcuni browser bloccano i file locali con `file://`:

```bash
python3 -m http.server 8761
```

Poi apri http://127.0.0.1:8761/ e scegli la pagina.

## Pagine

| Pagina | Contenuto |
|---|---|
| [crismat_fabbisogni_map.html](crismat_fabbisogni_map.html) | **Mappa interattiva** (ixmaps-gl). Cinque schede:<br>• **Indicatori** – indicatori per comune, con bolle o frecce di variazione sulla mappa<br>• **Scheda comune** – tutti gli indicatori e le serie storiche di un comune<br>• **Fabbisogni** – testo della *Mappatura dei fabbisogni* CRISMAT, collegato alla mappa<br>• **Ascolto** – segnalazioni di interviste e focus group<br>• **Serie storiche** – sparkline 2010–2026 di popolazione e stranieri (UE-27 / extra-UE), imprese e unità locali, anche per settore<br>Livelli di accessibilità: tempi di guida da ospedali, nidi, residenze per anziani e Case della Comunità. |
| [analisi_bisogni_urgenti.html](analisi_bisogni_urgenti.html) | **Report di analisi** della sintesi «Borghi e Territori in Rete · Mappatura dei bisogni» (ottobre 2026), in 9 sezioni:<br>1. sintesi del documento<br>2. matrice delle vulnerabilità<br>3. quattro dimensioni del bisogno<br>4. accesso ai servizi entro 20 minuti<br>5. «case senza comunità»<br>6. bisogni urgenti per comune<br>7. ascolto del territorio<br>8. andamenti 2010–2026, con le unità locali per settore<br>9. incongruenze e cautele |
| [ascolto_territorio.html](ascolto_territorio.html) | **Ascolto del territorio**: le segnalazioni di interviste e focus group del documento, per tema e per comune, ognuna confrontata con i dati. |
| [crismat_fabbisogni_map_flat.html](crismat_fabbisogni_map_flat.html) | Versione precedente della mappa con il motore ixmaps-flat. Non ha livelli di accessibilità, ascolto né serie storiche. |

`crismat_fabbisogni_map copy.html` è una copia della mappa, non elencata come pagina.

## Dati

### File CSV

| File | Contenuto | Fonte |
|---|---|---|
| [serie_popolazione_stranieri_2010_2026.csv](serie_popolazione_stranieri_2010_2026.csv) | Residenti, italiani e stranieri (UE-27 / extra-UE, prime 3 cittadinanze), 1° gennaio 2010–2026 | ISTAT RCS, POSAS e STRASA (demo.istat.it) |
| [serie_attivita_economiche_2014_2023.csv](serie_attivita_economiche_2014_2023.csv) | Imprese attive, unità locali (totali e per settore), quote degli addetti per settore, stranieri tra gli addetti | ISTAT ASIA, tavole «A misura di Comune» |
| [rsa_strutture_verificate.csv](rsa_strutture_verificate.csv) | RSA e residenze protette negli 11 comuni e nei comuni intorno, con stato e fonte | Elenchi regionali, AST/ASL, novembre 2026 |
| [case_comunita_verificate.csv](case_comunita_verificate.csv) | Case della Comunità aperte e programmate negli 11 comuni e intorno, con stato e fonte | Fonti regionali e AST/ASL, novembre 2026 |
| `accessibilita_*_11comuni.csv` (nidi, rsa, case_comunita) | Quota di residenti e di territorio entro 10, 20 e 30 minuti in auto; per le Case della Comunità, sedi aperte e rete completa programmata | Isocrone Valhalla su OpenStreetMap, sezioni di censimento 2021 |
| [infrastrutture_sociali_11comuni.csv](infrastrutture_sociali_11comuni.csv) | Posti nei nidi, scuole, consultori, farmacie, biblioteche, musei | ISTAT, ICCU e fonti regionali |
| [agcom_bbmap_11comuni_2026-09-30.csv](agcom_bbmap_11comuni_2026-09-30.csv) | Copertura fibra FTTH per famiglie e per indirizzi | AGCOM Broadband Map, 30/09/2026 |

### File usati dalla mappa (`data/`)

- `isocrone_ospedali.js`, `isocrone_nidi.js`, `isocrone_rsa.js`, `isocrone_cdc.js`: isocrone di 10, 20 e 30 minuti in auto e sedi dei servizi.
- `serie_storiche.js`: le serie storiche, generate dai due CSV `serie_*`.
- `cratere_sisma_2016.js`: perimetro del cratere del sisma 2016 (138 comuni, allegati 1, 2 e 2-bis del DL 189/2016), disegnato come linea blu sulla mappa.

### Note sui dati

- Il 2026 è una stima ISTAT; la ripartizione degli stranieri per cittadinanza arriva al 2025.
- Dal 2019 i dati demografici recepiscono il censimento permanente: il salto tra 2020 e 2021 è in parte una revisione statistica, non solo un calo reale.
- I conteggi di imprese e unità locali sono ricavati dai tassi e dalle quote pubblicati da ISTAT, e risultano interi esatti.
- I settori delle unità locali seguono la classificazione ISTAT dei distretti industriali 2011.
