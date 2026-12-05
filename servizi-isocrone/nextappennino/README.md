# NextAppennino – mappa interventi e stato di attuazione

`nextappennino_mappa.html` – mappa ixmaps di tutta l'area (dati inline, si apre anche da disco).
`nextappennino_mappa_cratere.html` – tutti i 183 comuni del cratere 2009-2016 (elenco ufficiale nextappennino.gov.it, `cratere_comuni.csv`)
con contorno del cratere, sulla base cartografica (lo sfondo grigio delle province confinanti si riattiva con
`SHOW_SFONDO = True` negli script). Geometrie ISTAT incluse nella pagina
(`python3 scripts/make_map_cratere.py <comuni.topojson ISTAT 500m, commit 0153a0e>`).
`nextappennino_mappa_sidebar.html` – mappa del cratere con sidebar: elenco dei progetti dei comuni nell'area visibile
(si aggiorna con zoom e spostamenti), oppure di un solo comune con clic sulla mappa o sul nome; filtri opere/incentivi, stato delle opere (con uno stato scelto valgono solo le opere) e ricerca.
La sidebar (480 px) si allarga o restringe trascinando il divisore (280 px – 75% della finestra; doppio clic = larghezza iniziale);
la larghezza scelta resta salvata nel browser. Vale per la versione ixmaps-flat e ixmaps-gl (codice comune: `scripts/sidebar.html`).
`nextappennino_mappa_gl.html` – stessa mappa con sidebar, motore ixmaps-gl 0.2.60 (MapLibre + deck.gl): comuni del cratere come
GeoJSON con i dati nelle proprietà; contorno del cratere come livello
MapLibre nativi (un tema ixmaps in più fa perdere il primo clic su ixmaps-gl). Sfondo OpenFreeMap Liberty in bianco e nero (colori dello stile convertiti in grigio in pagina, `grayBase`); tooltip brevi (l'elenco
dei progetti è nella sidebar); torte con l'importo PNC delle opere per stato, dimensione = somma dei finanziamenti (Misura A) del comune, senza valori; i filtri della sidebar (opere, incentivi, stato delle opere, ricerca) filtrano anche la mappa: coropleta, torte e schede ricalcolate sui progetti trovati (solo versione gl); schede fisse (INFOBUBBLE) con i totali del comune da scala 1:70.000 in su, circa zoom 12 (`INFO_SCALE`); opacità della coropleta 0,75 fino a zoom 9, poi −0,1 per livello fino a 0,35.
`python3 scripts/make_map_gl.py <comuni.topojson>`.
`nextappennino_progetti_cratere.html` / `.csv` / `.json` – elenco dei progetti per tutti i 183 comuni del cratere, per provincia,
senza i comuni fuori cratere (`python3 scripts/make_list.py cratere`; la mappa con sidebar:
`python3 scripts/make_map_cratere.py <comuni.topojson> --sidebar`). Gli estratti OpenCUP stanno in `data_opencup/`.
`nextappennino_mappa_crismat.html` – stessa mappa limitata alle 6 province della *Mappatura dei bisogni* CRISMAT
(AP, FM, MC, PG, RI, TE), con gli 11 comuni CRISMAT bordati di rosso e un riepilogo dedicato (vedi `../crismat/`).
`nextappennino_progetti_crismat.html` / `.csv` – elenco dei progetti negli 11 comuni CRISMAT, per comune: opere pubbliche con stato ANAC,
incentivi con beneficiario; gli interventi su più comuni sono elencati ma non sommati (`python3 scripts/make_list.py crismat`).

## File
- `nextappennino_interventi.csv` – 2.177 CUP approvati (804 Misura A, 1.373 Misura B) (Misura A opere pubbliche, Misura B incentivi) con comune, importo PNC, stato.
- `nextappennino_comuni.csv` – aggregato per comune (codice ISTAT).
- `data_anac_status.csv` – CUP di Misura A con SAL/fine contratto/collaudo da ANAC.

## Metodo
1. Elenchi CUP Misura A (804 CUP): allegati ordinanze PNC 6-11/2021, integrati con la ricognizione dell'ord. 15/2021 (`data_master_ord15.csv`)
   e l'elenco FOI dell'ord. 40/2022 (`data_ord40.csv`); applicate le correzioni di ord. 18/2022, 40-41/2022, 43/2023, decreti 36-37/2023
   (`data_correzioni_misura_A.csv`: CUP errati, lotti, accorpamenti, CUP slave, definanziamenti). Script `scripts/consolidate_A.py`.
   Misura B: ultimo decreto "Dettaglio CUP" per linea (sisma2016.gov.it).
2. OpenCUP bulk (Centro + Sud): comune, titolo, titolare, costo.
3. ANAC BDNCP: CUP→CIG, poi stati di avanzamento, fine contratto, collaudo (file completi gen 2026 + mensili apr–nov 2026).
   Stato per CUP: collaudato > lavori ultimati (fine contratto su CIG con SAL) > lavori in corso (SAL) > solo affidamenti (CIG senza SAL) > nessuna gara.
   Per i CUP sostituiti vale il massimo fra stato del CUP nuovo e del vecchio.

## Limiti
- Indicatore di avanzamento, non il dato ufficiale ReGiS. Lavori piccoli senza schede SAL risultano "solo affidamenti".
- Misura A: le modifiche con solo cambio di importo/titolo e i decreti "utilizzo economie" 2025-26 non cambiano l'elenco CUP; importi restano quelli d'origine.
  Le linee A1 (servizi centrali), B4 (università/SNA) non sono incluse. Strade statali ANAS (A4.4), ferrovia (A4.2-A4.3) e progetti su >3 comuni
  sono nel CSV ma non in mappa (16 opere, 88,6 M€).
- CUP non trovati in OpenCUP restano non localizzati; gap ANAC feb–mar 2026.
- Misura B: solo concessione; avanzamento solo aggregato (rapporto Commissario: 786 imprese, 155 M€ erogati al 31.3.2026).

Rigenerare: `python3 scripts/consolidate_A.py <dir>`, `python3 scripts/build_dataset.py <dir>`, poi `python3 scripts/make_map.py` (opzioni `--prov`, `--highlight`, `--out`, `--title`, `--view` per la mappa per province)
(`<dir>` = cartella con gli estratti OpenCUP e `data_cup_list*.csv`).
