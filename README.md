# Urban15-Salerno

**Analisi GIS dell'accessibilità pedonale ai servizi urbani secondo il modello della città dei 15 minuti**

Università degli Studi di Salerno — Corso di laurea magistrale in Data Science e Machine Learning, anno accademico 2026/2027.

## 1. Obiettivi

Urban15-Salerno è un progetto GIS finalizzato a valutare l'accessibilità ai servizi di prossimità nel comune di Salerno e a supportare l'individuazione delle aree territoriali maggiormente svantaggiate.

Il progetto confronta un modello basato sulla distanza euclidea con un modello basato sulla rete pedonale, considerando la distribuzione della popolazione residente. L'analisi costituisce una base conoscitiva per la valutazione di scenari di localizzazione di nuovi servizi.

Le categorie considerate sono supermercati, farmacie, scuole, aree verdi, trasporto pubblico e strutture sportive.

## 2. Dati e parametri

| Elemento | Riferimento |
| --- | --- |
| Territorio | Comune di Salerno, codice ISTAT 065116 |
| Unità territoriale | Sezione censuaria ISTAT 2021 |
| Sistema di riferimento | WGS 84 / UTM 33N (EPSG:32633) |
| Velocità pedonale convenzionale | 4 km/h |
| Soglia di accessibilità | 15 minuti (900 secondi), inclusiva |
| Distanza euclidea equivalente | 1.000 m |
| Area di acquisizione | Confine comunale esteso di 1.000 m |
| Origini della domanda | 1.067 punti rappresentativi delle sezioni abitate e localizzabili |
| Offerta di servizi | 370 servizi selezionati, rappresentati da 397 destinazioni |

Le fonti principali sono:

- **ISTAT**: confini amministrativi non generalizzati del 2021 (`Limiti2021.zip`) e sezioni censuarie della Campania (`R15_21.zip`), con dati demografici. Si veda il [portale ISTAT delle basi territoriali](https://www.istat.it/notizia/basi-territoriali-e-variabili-censuarie/) e la [documentazione territoriale](docs/01_territorial_data.md).
- **OpenStreetMap**: rete pedonale, servizi urbani e ingressi, acquisiti tramite OSMnx. Dati © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), disponibili secondo la Open Database License (ODbL).

I dati territoriali originali ISTAT non sono inclusi nella repository. I dati elaborati sono conservati in `data/processed/`; le estrazioni dei servizi e degli ingressi OSM sono conservate in `data/raw/osm/` in formato GeoParquet. I dati censuari e quelli OSM hanno riferimenti temporali differenti.

## 3. Metodologia

1. Preparazione in QGIS del confine comunale e delle sezioni censuarie, riproiezione e analisi demografica.
2. Definizione dell'area estesa di acquisizione, per includere anche servizi e collegamenti esterni al confine comunale.
3. Costruzione delle origini della popolazione mediante punti rappresentativi interni alle sezioni e delle destinazioni dei servizi, utilizzando gli ingressi mappati quando disponibili.
4. Analisi euclidea mediante buffer, distanze minime e valutazione della raggiungibilità per categoria.
5. Costruzione del grafo pedonale orientato, aggancio delle origini e delle destinazioni alla rete e calcolo dei percorsi minimi, includendo i costi dei connettori.
6. Valutazione reticolare, produzione delle isocrone lineari a 5, 10 e 15 minuti e calcolo degli indicatori demografici.
7. Confronto tra i modelli, analisi delle differenze di distanza e raggiungibilità e identificazione delle aree prioritarie.

Il punteggio di accessibilità di ciascuna origine è il numero di categorie raggiungibili entro la soglia (da 0 a 6). L'indice composito normalizza il punteggio rispetto alle sei categorie; la media ponderata per popolazione attribuisce maggiore peso alle sezioni più abitate. Sono considerate prioritarie le sezioni con punteggio non superiore a 2.

## 4. Risultati principali

La popolazione censuaria complessiva è pari a 128.136 residenti. L'analisi considera 128.107 residenti localizzabili, escludendo dal denominatore dei risultati di accessibilità i 29 residenti della sezione censuaria fittizia. Le sezioni prive di residenti non costituiscono origini della domanda.

| Indicatore | Modello euclideo | Modello reticolare |
| --- | ---: | ---: |
| Indice medio di accessibilità ponderato per popolazione | 88,14% | 78,34% |
| Residenti con accesso a tutte le sei categorie | 89.026 | 67.147 |
| Percentuale con accesso a tutte le categorie | 69,49% | 52,41% |
| Sezioni prioritarie | 82 | 175 |
| Residenti nelle sezioni prioritarie | 9.047 | 21.246 |
| Percentuale di residenti nelle sezioni prioritarie | 7,06% | 16,58% |

Il modello euclideo sovrastima l'accessibilità rispetto al modello reticolare adottato. Il confronto individua 93 ulteriori sezioni prioritarie, corrispondenti a 12.199 residenti. La differenza nell'indice medio ponderato è di circa 9,80 punti percentuali.

![Confronto della copertura demografica per categoria](outputs/maps/comparison_population_coverage.png)

I risultati dettagliati sono disponibili in [outputs/tables](outputs/tables/) e nella [documentazione del confronto](docs/09_accessibility_comparison.md).

## 5. Struttura della repository

```text
Urban15-Salerno/
├── data/
│   ├── raw/             # Dati originali ed estrazioni OSM
│   └── processed/       # Dataset geografici e dati elaborati
├── docs/                # Documentazione tecnica e modello GIS
│   └── diagrams/        # Diagrammi concettuali e flussi dei dati
├── notebooks/           # Elaborazioni Python e controlli
├── outputs/
│   ├── maps/            # Carte e alcuni grafici comparativi
│   ├── charts/          # Grafici statistici
│   └── tables/          # Risultati tabellari CSV
├── qgis/                # Progetti e prodotti cartografici QGIS
├── requirements.txt     # Dipendenze Python
└── README.md
```

## 6. Ambiente di esecuzione

Il progetto utilizza Python, Jupyter e QGIS. Le librerie principali sono GeoPandas, Shapely, PyProj, Pyogrio, Pandas, NumPy, SciPy, OSMnx, NetworkX, Matplotlib e PyArrow.

Per configurare l'ambiente su Windows (PowerShell), dopo aver ottenuto accesso alla repository privata:

```powershell
git clone https://github.com/MelaniaLeonelli/Urban15-Salerno.git
cd Urban15-Salerno
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

In Visual Studio Code, aprire la cartella principale della repository, installare le estensioni Python e Jupyter e selezionare l'interprete/kernel dell'ambiente `.venv`. L'ambiente di sviluppo comprende Python 3.14.5 su Windows; alcuni notebook sono stati sviluppati anche con un ambiente Python differente. Il file delle dipendenze condiviso deve essere verificato sulla piattaforma di destinazione. La compatibilità con tutti i sistemi operativi non è garantita.

## 7. Riproduzione delle analisi

I GeoPackage territoriali già elaborati costituiscono l'input iniziale dei notebook. Per ricostruirli dai dati originali, acquisire gli archivi ISTAT indicati nella sezione 2 e seguire le procedure QGIS in [01_territorial_data.md](docs/01_territorial_data.md) e [demographic_analysis.md](docs/demographic_analysis.md).

I notebook sono organizzati secondo il seguente ordine logico di esecuzione:

| Notebook | Funzione |
| --- | --- |
| [00_study_area](notebooks/00_study_area.ipynb) | Verifica del confine e definizione dell'area di acquisizione |
| [01_pedestrian_network](notebooks/01_pedestrian_network.ipynb) | Acquisizione e validazione del grafo pedonale |
| [02_population_origins](notebooks/02_population_origins.ipynb) | Costruzione delle origini della popolazione |
| [03_osm_services](notebooks/03_osm_services.ipynb) | Acquisizione, selezione e rappresentazione dei servizi |
| [04_euclidean_accessibility](notebooks/04_euclidean_accessibility.ipynb) | Analisi euclidea |
| [05_network_analysis](notebooks/05_network_analysis.ipynb) | Aggancio alla rete e calcolo dei percorsi |
| [06_network_accessibility_assessment](notebooks/06_network_accessibility_assessment.ipynb) | Indicatori reticolari, isocrone e aree prioritarie |
| [07_accessibility_comparison](notebooks/07_accessibility_comparison.ipynb) | Confronto tra i modelli |

Per consultare i risultati non è necessario rieseguire tutti i notebook: gli elaborati sono già disponibili nella repository. Per i test di riproducibilità si raccomanda di utilizzare una copia separata della repository, perché alcune celle esportano o aggiornano i file elaborati.

Le acquisizioni OSM dei notebook 00 e 01 possono richiedere una connessione Internet e l'accesso ai servizi esterni. Nuove acquisizioni possono produrre dati differenti da quelli originari. Il notebook 03 utilizza le estrazioni GeoParquet conservate quando disponibili. Per verificare le analisi sui dati già acquisiti, conservare i GeoPackage, i grafi GraphML e le estrazioni condivise; non sostituirli con acquisizioni aggiornate. Le procedure complete di acquisizione e riproduzione non sono equivalenti a una ricostruzione identica da uno snapshot storico.

## 8. Documentazione GIS e cartografia

Il [modello concettuale e logico](docs/08_gis_conceptual_design.md) contiene la descrizione dell'applicazione GIS, la Master Data List, le entità e le relazioni geografiche, il diagramma E-R, le Map e Table Display Form, il Data Flow Diagram e il dizionario dei dati.

Documentazione delle singole fasi: [dati territoriali](docs/01_territorial_data.md), [demografia](docs/demographic_analysis.md), [origini](docs/04_population_origins.md), [servizi](docs/05_osm_services.md), [analisi euclidea](docs/06_euclidean_accessibility.md), [rete pedonale](docs/07_network_analysis.md), [valutazione reticolare](docs/10_network_accessibility.md) e [confronto](docs/09_accessibility_comparison.md).

I progetti QGIS sono disponibili in `qgis/`. In caso di layer non trovati, verificare i collegamenti ai dataset in `data/processed/` prima di rigenerare gli elaborati cartografici.

## 9. Limiti interpretativi

- La posizione dei residenti è approssimata mediante un punto rappresentativo per sezione censuaria.
- La velocità pedonale è costante; pendenza, condizioni individuali e tempi di attesa non sono modellati esplicitamente.
- Completezza, aggiornamento e informazioni sugli accessi dei servizi dipendono dai dati OSM disponibili.
- La raggiungibilità geografica non garantisce disponibilità, capacità, apertura o accesso effettivo al servizio.
- Le isocrone reticolari rappresentano segmenti orientati della rete raggiungibili secondo il modello, non superfici poligonali di copertura.
- I risultati supportano la pianificazione territoriale e non costituiscono misure osservate degli spostamenti individuali.

## 10. Sviluppi in corso

È in fase di sviluppo l'analisi di localizzazione e allocazione di nuovi servizi, finalizzata alla valutazione di scenari di miglioramento dell'accessibilità. La metodologia, i risultati e le relative estensioni del modello GIS saranno documentati dopo il completamento e la validazione di tale fase.
