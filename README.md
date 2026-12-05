# Sisma 2016–2017 · ricostruzione e comunità

Mappe interattive, pagine e dati sulla ricostruzione dopo il sisma del Centro Italia (2016–2017) nel cratere dell'Appennino centrale (Abruzzo, Lazio, Marche, Umbria). Le mappe usano [ixMaps](https://www.ixmaps.com) (`ixmaps-gl`, caricato da CDN).

Le pagine sono online su https://gjrichter.github.io/sisma-2016-ricostruzione/ (link nella tabella). Per aprirle in locale serve un server (alcuni browser bloccano `file://`):

```bash
python3 -m http.server 8000
```

poi http://localhost:8000/.

## Contenuti

| Cartella | Tema | Pagine principali |
|---|---|---|
| [`ricostruzione-privata-pubblica/`](ricostruzione-privata-pubblica/) | Ricostruzione privata e pubblica: pratiche, contributi, interventi per comune | [Mappa ricostruzione privata](https://gjrichter.github.io/sisma-2016-ricostruzione/ricostruzione-privata-pubblica/mappa_ricostruzione_privata.html), [torte per comune](https://gjrichter.github.io/sisma-2016-ricostruzione/ricostruzione-privata-pubblica/mappa_ricostruzione_privata_pie_gl.html), [contributi MUDE](https://gjrichter.github.io/sisma-2016-ricostruzione/ricostruzione-privata-pubblica/mude/mude_centro_italia_contributi_gl.html), [progetti MUDE](https://gjrichter.github.io/sisma-2016-ricostruzione/ricostruzione-privata-pubblica/mude/mude_centro_italia_progetti_gl.html) |
| [`demografia-censimenti/`](demografia-censimenti/) | Popolazione e censimenti 2011–2021–2023, spopolamento, rischi, nidi, infrastrutture sociali, confini del cratere | [Confronto censimenti 2011–2021](https://gjrichter.github.io/sisma-2016-ricostruzione/demografia-censimenti/sisma_2016_italia_censimenti_compare_procom.html), [con 2023](https://gjrichter.github.io/sisma-2016-ricostruzione/demografia-censimenti/sisma_2016_italia_censimenti_compare_procom_2023.html), [popolazione 2002–2026](https://gjrichter.github.io/sisma-2016-ricostruzione/demografia-censimenti/sisma_2016_italia_popolazione_2002_2026_curve_liberty_bw.html), [rischi per comune](https://gjrichter.github.io/sisma-2016-ricostruzione/demografia-censimenti/sisma_2016_rischi_comuni_sidebar.html), [nidi](https://gjrichter.github.io/sisma-2016-ricostruzione/demografia-censimenti/sisma_2016_nidi_popolazione.html), [infrastrutture sociali](https://gjrichter.github.io/sisma-2016-ricostruzione/demografia-censimenti/sisma_2016_social_infrastructure.html), [metodo di confronto](https://gjrichter.github.io/sisma-2016-ricostruzione/demografia-censimenti/censimenti_2011_2021_metodo_di_confronto.html), [cratere](https://gjrichter.github.io/sisma-2016-ricostruzione/demografia-censimenti/cratere/cratere_sisma_2016_map.html) |
| [`servizi-isocrone/`](servizi-isocrone/) | Accesso ai servizi (isocrone ospedali), fonti sociali, progetti PNRR e Next Appennino nel cratere | [Isocrone ospedali](https://gjrichter.github.io/sisma-2016-ricostruzione/demografia-censimenti/sisma_2016_isochrone_ospedali.html), [Next Appennino nel cratere](https://gjrichter.github.io/sisma-2016-ricostruzione/servizi-isocrone/nextappennino/nextappennino_mappa_cratere.html), [progetti Next Appennino](https://gjrichter.github.io/sisma-2016-ricostruzione/servizi-isocrone/nextappennino/nextappennino_progetti_cratere.html); dati in `isocrone/`, `fonti-sociali/` |
| [`comunita-fabbisogni/`](comunita-fabbisogni/) | Fragilità e fabbisogni di 11 comuni: indicatori, ascolto del territorio, serie storiche | [Mappa fabbisogni](https://gjrichter.github.io/sisma-2016-ricostruzione/comunita-fabbisogni/crismat_fabbisogni_map.html), [analisi bisogni urgenti](https://gjrichter.github.io/sisma-2016-ricostruzione/comunita-fabbisogni/analisi_bisogni_urgenti.html), [ascolto del territorio](https://gjrichter.github.io/sisma-2016-ricostruzione/comunita-fabbisogni/ascolto_territorio.html) |
| [`albo-cratere/`](albo-cratere/) | Atti degli albi pretori dei comuni del cratere, con gli script di raccolta | [Albo del cratere](https://gjrichter.github.io/sisma-2016-ricostruzione/albo-cratere/index.html); script `scrape*.py/js` |

Ogni cartella ha, dove esiste, un proprio README con tabelle di dati e fonti.

## Fonti e note

- **Ricostruzione privata** (`ricostruzione-privata-pubblica/privata.csv`): dati della Struttura commissariale sisma 2016, ottenuti via FOIA di ActionAid e diffusi tramite OnData (aprile 2025); 12.668 pratiche con CUP. Le colonne `indirizzo` e `numero_fascicolo` dell'originale sono state **rimosse** in questo repository.
- **Ricostruzione pubblica** (`pubblica.csv`): interventi con fase di avanzamento al 22 dicembre 2024; link a OpenCUP e ANAC (`cup_cig.csv`).
- **Dati demografici**: ISTAT (censimenti permanenti, ricostruzione della popolazione 2002–2026), sezioni di censimento, OpenStreetMap per nidi e isocrone.
- **Albo cratere** (`albo-cratere/index.html`): atti pubblicati negli albi pretori online; la pagina incorpora i dati raccolti a dicembre 2026. Per aggiornarla: esegui `scrape.py` (e `scrape_egov.js`, `scrape_urbi.js` con Playwright) per creare `albo_2026.json`, poi `build.py`.
- Le singole fonti conservano le proprie condizioni d'uso. Licenza del repository: da definire.
