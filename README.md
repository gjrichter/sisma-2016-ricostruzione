# Sisma 2016–2017 · ricostruzione e comunità

Mappe interattive, pagine e dati sulla ricostruzione dopo il sisma del Centro Italia (2016–2017) nel cratere dell'Appennino centrale (Abruzzo, Lazio, Marche, Umbria). Le mappe usano [ixMaps](https://www.ixmaps.com) (`ixmaps-gl`, caricato da CDN).

Per aprire le pagine in locale serve un server (alcuni browser bloccano `file://`):

```bash
python3 -m http.server 8000
```

poi http://localhost:8000/.

## Contenuti

| Cartella | Tema | Pagine principali |
|---|---|---|
| [`ricostruzione-privata-pubblica/`](ricostruzione-privata-pubblica/) | Ricostruzione privata e pubblica: pratiche, contributi, interventi per comune | `mappa_ricostruzione_privata.html`, `mappa_ricostruzione_privata_pie_gl.html`, `mude/` (contributi MUDE) |
| [`demografia-censimenti/`](demografia-censimenti/) | Popolazione e censimenti 2011–2021–2023, spopolamento, rischi, nidi, infrastrutture sociali, confini del cratere | `sisma_2016_italia_censimenti_compare_procom*.html`, `sisma_2016_italia_popolazione_2002_2026_curve_liberty_bw.html`, `sisma_2016_rischi_comuni_sidebar.html`, `cratere/` |
| [`servizi-isocrone/`](servizi-isocrone/) | Accesso ai servizi (isocrone ospedali), fonti sociali, progetti PNRR e Next Appennino nel cratere | `isocrone/`, `fonti-sociali/`, `nextappennino/` |
| [`comunita-fabbisogni/`](comunita-fabbisogni/) | Fragilità e fabbisogni di 11 comuni: indicatori, ascolto del territorio, serie storiche | `crismat_fabbisogni_map.html`, `analisi_bisogni_urgenti.html`, `ascolto_territorio.html` |
| [`albo-cratere/`](albo-cratere/) | Atti degli albi pretori dei comuni del cratere, con gli script di raccolta | `index.html`, `scrape*.py/js` |

Ogni cartella ha, dove esiste, un proprio README con tabelle di dati e fonti.

## Fonti e note

- **Ricostruzione privata** (`ricostruzione-privata-pubblica/privata.csv`): dati della Struttura commissariale sisma 2016, ottenuti via FOIA di ActionAid e diffusi tramite OnData (aprile 2025); 12.668 pratiche con CUP. Le colonne `indirizzo` e `numero_fascicolo` dell'originale sono state **rimosse** in questo repository.
- **Ricostruzione pubblica** (`pubblica.csv`): interventi con fase di avanzamento al 22 dicembre 2024; link a OpenCUP e ANAC (`cup_cig.csv`).
- **Dati demografici**: ISTAT (censimenti permanenti, ricostruzione della popolazione 2002–2026), sezioni di censimento, OpenStreetMap per nidi e isocrone.
- **Albo cratere** (`albo-cratere/index.html`): atti pubblicati negli albi pretori online; la pagina incorpora i dati raccolti a dicembre 2026. Per aggiornarla: esegui `scrape.py` (e `scrape_egov.js`, `scrape_urbi.js` con Playwright) per creare `albo_2026.json`, poi `build.py`.
- Le singole fonti conservano le proprie condizioni d'uso. Licenza del repository: da definire.
