# Urban15-Salerno

**Analisi GIS dell'accessibilità pedonale ai servizi urbani secondo il modello della città dei 15 minuti**

Università degli Studi di Salerno — Corso di laurea magistrale in Data Science e Machine Learning, anno accademico 2026/2027.

## 1. Obiettivi

Urban15-Salerno è un progetto GIS finalizzato a valutare l'accessibilità ai servizi di prossimità nel Comune di Salerno e a supportare l'individuazione delle aree territoriali maggiormente svantaggiate.

Il progetto confronta un modello basato sulla distanza euclidea con un modello basato sulla rete pedonale, considerando la distribuzione della popolazione residente. A partire dalle criticità individuate, simula la localizzazione di nuovi servizi mediante il Maximum Covering Location Problem (MCLP), distinguendo obiettivi di efficienza ed equità. Valuta inoltre la sensibilità dei risultati dell'accessibilità ai servizi esistenti rispetto alla velocità pedonale.

Le categorie considerate sono supermercati, farmacie, scuole, aree verdi, trasporto pubblico e strutture sportive.

## 2. Dati e parametri

| Elemento | Riferimento |
| --- | --- |
| Territorio | Comune di Salerno, codice ISTAT 065116 |
| Unità territoriale | Sezione censuaria ISTAT 2021 |
| Sistema di riferimento | WGS 84 / UTM zone 33N (EPSG:32633) |
| Velocità pedonale di riferimento | 4 km/h |
| Velocità nell'analisi di sensibilità | 3, 4 e 5 km/h |
| Soglia di accessibilità | 15 minuti (900 secondi), inclusiva |
| Distanze teoriche equivalenti | 750, 1.000 e 1.250 m, rispettivamente |
| Area di acquisizione | Confine comunale esteso di 1.000 m |
| Origini della domanda | 1.067 punti rappresentativi delle sezioni abitate e localizzabili |
| Offerta di servizi | 370 servizi selezionati, rappresentati da 397 destinazioni |
| Categorie nell'indice composito | Sei categorie con uguale peso |
| Aree prioritarie | Score di accessibilità non superiore a 2 |

Le fonti principali sono:

- **ISTAT**: confini amministrativi non generalizzati del 2021 (`Limiti2021.zip`) e sezioni censuarie della Campania (`R15_21.zip`), con dati demografici. Si veda il [portale ISTAT delle basi territoriali](https://www.istat.it/notizia/basi-territoriali-e-variabili-censuarie/) e la [documentazione territoriale](docs/01_territorial_data.md).
- **OpenStreetMap**: rete pedonale, servizi urbani e ingressi, acquisiti tramite OSMnx. Dati © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), disponibili secondo la Open Database License (ODbL).

I dati territoriali originali ISTAT non sono inclusi nella repository. I dati elaborati sono conservati in `data/processed/`; le estrazioni dei servizi e degli ingressi OSM sono conservate in `data/raw/osm/` in formato GeoParquet. I dati censuari e quelli OSM hanno riferimenti temporali differenti.

## 3. Metodologia

1. Preparazione in QGIS del confine comunale e delle sezioni censuarie, riproiezione e analisi demografica.
2. Definizione dell'area estesa di acquisizione, per includere anche servizi e collegamenti esterni al confine comunale.
3. Costruzione delle origini della popolazione mediante punti rappresentativi interni alle sezioni e delle destinazioni dei servizi, utilizzando gli ingressi mappati quando disponibili.
4. Analisi euclidea mediante buffer, distanze minime e valutazione della raggiungibilità per categoria.
5. Costruzione del grafo pedonale orientato, aggancio delle origini e delle destinazioni agli archi della rete mediante nodi virtuali e calcolo dei percorsi minimi, includendo i costi dei connettori.
6. Valutazione reticolare, produzione delle isocrone lineari a 5, 10 e 15 minuti e calcolo degli indicatori demografici.
7. Confronto tra i modelli, analisi delle differenze di distanza e raggiungibilità e identificazione delle aree prioritarie.
8. Location-Allocation mediante MCLP: simulazione dell'introduzione di uno, due o tre nuovi servizi, separatamente per scuole e farmacie, con obiettivi di efficienza (massimizzazione della nuova popolazione servita) ed equità (massimizzazione della nuova popolazione prioritaria servita, poi della nuova popolazione totale servita a parità di beneficio prioritario).
9. Analisi di sensibilità alle velocità pedonali di 3, 4 e 5 km/h, con rete, servizi esistenti e soglia temporale invariati; confronto degli indicatori e verifica di robustezza rispetto al limite dell'area di studio.

Il punteggio di accessibilità di ciascuna origine è il numero di categorie raggiungibili entro la soglia (da 0 a 6). L'indice composito normalizza il punteggio rispetto alle sei categorie; la media ponderata per popolazione attribuisce maggiore peso alle sezioni più abitate. Sono considerate prioritarie le sezioni con punteggio non superiore a 2.

## 4. Risultati principali

La popolazione censuaria complessiva è pari a 128.136 residenti. L'analisi considera 128.107 residenti localizzabili, escludendo dal denominatore dei risultati di accessibilità i 29 residenti della sezione censuaria fittizia. Le sezioni prive di residenti non costituiscono origini della domanda.

### 4.1 Confronto euclideo-reticolare (4 km/h)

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

Si veda la [documentazione del confronto](docs/09_accessibility_comparison.md).

### 4.2 Localizzazione e allocazione di nuovi servizi

A partire da 5.561 nodi candidati interni al Comune, sono stati risolti 12 scenari MCLP (due categorie, due obiettivi e tre numerosità di nuovi servizi). Tutti sono stati risolti all'ottimo rispetto al modello e ai candidati considerati, con gap di ottimalità pari a zero.

I risultati seguenti riguardano gli scenari con tre nuovi servizi, ottimizzati separatamente per ciascuna categoria e obiettivo, alla velocità di riferimento di 4 km/h.

| Categoria e obiettivo | Nuovi residenti serviti | Di cui prioritari | Copertura finale della categoria |
| --- | ---: | ---: | ---: |
| Scuole — efficienza | 21.363 | 3.971 | 80,08% |
| Scuole — equità | 9.127 | 7.911 | 70,53% |
| Farmacie — efficienza | 13.757 | 5.844 | 85,18% |
| Farmacie — equità | 10.660 | 8.330 | 82,76% |

Le coperture iniziali sono pari al 63,40% per le scuole e al 74,44% per le farmacie. Il confronto evidenzia un compromesso tra copertura demografica complessiva e beneficio per la popolazione delle sezioni prioritarie di riferimento. I benefici di scenari distinti non vanno sommati come se fossero interventi simultanei.

![Scenari di ottimizzazione delle localizzazioni](outputs/maps/qgis_location_optimized_scenarios.png)

Si veda la [documentazione della Location-Allocation](docs/11_location_allocation.md).

### 4.3 Analisi di sensibilità della velocità pedonale

| Indicatore reticolare | 3 km/h | 4 km/h | 5 km/h* |
| --- | ---: | ---: | ---: |
| Indice composito ponderato | 66,44% | 78,34% | 83,87% |
| Residenti con accesso a tutte le categorie | 34.002 | 67.147 | 84.626 |
| Percentuale con accesso a tutte le categorie | 26,54% | 52,41% | 66,06% |
| Sezioni prioritarie | 223 | 175 | 143 |
| Residenti nelle sezioni prioritarie | 29.122 | 21.246 | 15.884 |
| Percentuale di residenti nelle sezioni prioritarie | 22,73% | 16,58% | 12,40% |

Scuole e farmacie presentano i maggiori incrementi di copertura tra 3 e 5 km/h (rispettivamente 21,77 e 18,10 punti percentuali). Nel modello a rete e servizi fissi, 143 sezioni, rappresentative di 15.884 residenti, rimangono prioritarie in tutti e tre gli scenari; 630 sezioni, rappresentative di 77.376 residenti, modificano il proprio score tra le velocità estreme.

\* A 5 km/h la distanza teorica percorribile in 15 minuti (1.250 m) supera il buffer nominale di 1.000 m. Per 154 origini (12.883 residenti) non si può escludere un effetto di troncamento geometrico. Il confronto sul sottoinsieme interno comune di 913 origini (115.224 residenti) conferma le principali tendenze: l'indice ponderato cresce di 16,98 punti percentuali tra 3 e 5 km/h, rispetto ai 17,43 punti dell'analisi complessiva. Tale confronto non quantifica l'eventuale errore dovuto a dati esterni mancanti.

![Accessibilità pedonale alle tre velocità](outputs/maps/qgis_speed_accessibility_classes.png)

Si veda la [documentazione dell'analisi di sensibilità](docs/12_walking_speed_sensitivity.md).

I risultati dettagliati di tutte le analisi sono disponibili in [outputs/tables](outputs/tables/).

## 5. Struttura della repository

```text
Urban15-Salerno/
├── data/
│   ├── raw/             # Dati originali locali ed estrazioni OSM condivise
│   └── processed/       # Dataset geografici e dati elaborati
├── docs/                # Documentazione tecnica e modello GIS
│   └── diagrams/        # Diagrammi concettuali e flussi dei dati
├── notebooks/           # Elaborazioni Python e controlli
├── outputs/
│   ├── maps/            # Carte e alcuni grafici comparativi
│   ├── charts/          # Grafici statistici
│   └── tables/          # Risultati tabellari CSV
├── qgis/                # Progetti e prodotti cartografici QGIS
├── src/                 # Cartella riservata a eventuali moduli riutilizzabili
├── requirements.txt     # Dipendenze Python
└── README.md
```

## 6. Ambiente di esecuzione

Il progetto utilizza Python, Jupyter e QGIS. Le librerie principali sono GeoPandas, Shapely, PyProj, Pyogrio, Pandas, NumPy, SciPy, OSMnx, NetworkX, Matplotlib, Pillow e PyArrow.

Gli ambienti di sviluppo utilizzati su Windows comprendono Python 3.12.10 e Python 3.14.5. Le elaborazioni dei notebook 08 e 09 sono state sviluppate con Python 3.12.10; le carte relative sono state prodotte con QGIS 3.44.15. Il file `requirements.txt` contiene versioni fissate delle dipendenze e comprende pacchetti specifici di Windows. La compatibilità con altre versioni di Python e con altri sistemi operativi non è garantita.

Per configurare l'ambiente su Windows (PowerShell), dopo aver ottenuto accesso alla repository privata e installato Python:

```powershell
git clone https://github.com/MelaniaLeonelli/Urban15-Salerno.git
cd Urban15-Salerno
python --version
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
```

Utilizzare una versione di Python compatibile con le dipendenze fissate, preferibilmente una delle versioni utilizzate durante lo sviluppo; l'installazione da zero deve essere verificata nell'ambiente di destinazione.

In Visual Studio Code, aprire la cartella principale della repository, installare le estensioni Python e Jupyter e selezionare l'interprete/kernel dell'ambiente `.venv`. Per QGIS, aprire i progetti dalla cartella `qgis/` mantenendo invariata la struttura delle directory.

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
| [08_location_allocation](notebooks/08_location_allocation.ipynb) | Ottimizzazione MCLP, simulazione e valutazione dei nuovi servizi |
| [09_walking_speed_sensitivity](notebooks/09_walking_speed_sensitivity.ipynb) | Analisi di sensibilità e robustezza territoriale |

Per consultare i risultati non è necessario rieseguire tutti i notebook: gli elaborati sono già disponibili nella repository. Per i test di riproducibilità si raccomanda di utilizzare un clone separato della repository, perché alcune celle esportano o aggiornano i file elaborati. I notebook 08 e 09 individuano la root del progetto anche mediante la presenza della directory `.git`; una copia ZIP priva di tale directory può richiedere un adattamento dei percorsi.

Le acquisizioni OSM dei notebook 00 e 01 possono richiedere una connessione Internet e l'accesso ai servizi esterni. Nuove acquisizioni possono produrre dati differenti da quelli originari. Il notebook 03 utilizza le estrazioni GeoParquet conservate quando disponibili. Per verificare le analisi sui dati già acquisiti, conservare i GeoPackage, i grafi GraphML e le estrazioni condivise; non sostituirli con acquisizioni aggiornate. Le procedure complete di acquisizione e riproduzione non sono equivalenti a una ricostruzione identica da uno snapshot storico.

Per riprodurre le analisi 08 e 09 sui dati elaborati condivisi, utilizzare i relativi input già presenti nella repository. Eventuali soluzioni ottime equivalenti del MCLP possono comportare la selezione di candidati differenti; in tal caso occorre confrontare gli obiettivi e verificare la coerenza delle esportazioni QGIS con i nuovi risultati. Chiudere QGIS prima di rieseguire i notebook che scrivono GeoPackage, per evitare blocchi dei file su Windows.

## 8. Documentazione GIS e cartografia

Il [modello concettuale e logico](docs/08_gis_conceptual_design.md) contiene la descrizione dell'applicazione GIS, la Master Data List, le entità e le relazioni geografiche, il diagramma E-R, le Map e Table Display Form, il Data Flow Diagram e il dizionario dei dati. Le estensioni relative alle ultime analisi sono descritte nei rispettivi documenti tecnici.

Documentazione delle singole fasi:

| Fase | Documento |
| --- | --- |
| Dati territoriali | [01_territorial_data.md](docs/01_territorial_data.md) |
| Demografia | [demographic_analysis.md](docs/demographic_analysis.md) |
| Origini | [04_population_origins.md](docs/04_population_origins.md) |
| Servizi | [05_osm_services.md](docs/05_osm_services.md) |
| Analisi euclidea | [06_euclidean_accessibility.md](docs/06_euclidean_accessibility.md) |
| Analisi reticolare | [07_network_analysis.md](docs/07_network_analysis.md) |
| Valutazione reticolare | [10_network_accessibility.md](docs/10_network_accessibility.md) |
| Confronto | [09_accessibility_comparison.md](docs/09_accessibility_comparison.md) |
| Location-Allocation | [11_location_allocation.md](docs/11_location_allocation.md) |
| Sensibilità alla velocità pedonale | [12_walking_speed_sensitivity.md](docs/12_walking_speed_sensitivity.md) |

I progetti QGIS sono disponibili in `qgis/`:

| Progetto | Contenuto |
| --- | --- |
| [urban15.qgz](qgis/urban15.qgz) | Cartografia di base e analisi territoriali |
| [pedestrian_network.qgz](qgis/pedestrian_network.qgz) | Rete pedonale |
| [network_accessibility.qgz](qgis/network_accessibility.qgz) | Accessibilità reticolare, aree prioritarie e isocrone |
| [location_allocation.qgz](qgis/location_allocation.qgz) | Scenari di localizzazione |
| [walking_speed_sensitivity.qgz](qgis/walking_speed_sensitivity.qgz) | Accessibilità alle tre velocità e sensibilità spaziale |

In caso di layer non trovati, verificare i collegamenti ai dataset in `data/processed/` prima di rigenerare gli elaborati cartografici. Le carte esportate sono consultabili in [outputs/maps](outputs/maps/) e i grafici in [outputs/charts](outputs/charts/).

## 9. Limiti interpretativi

- La velocità pedonale è uniforme in ciascuno scenario; pendenza, condizioni individuali e tempi di attesa non sono modellati esplicitamente.
- Completezza, aggiornamento e informazioni sugli accessi dei servizi dipendono dai dati OSM disponibili.
- La raggiungibilità geografica non garantisce disponibilità, capacità, apertura o accesso effettivo al servizio.
- Le origini demografiche sono punti rappresentativi delle sezioni: le classi attribuite ai poligoni non descrivono necessariamente tutti i punti della loro superficie.
- Le isocrone reticolari rappresentano segmenti orientati della rete raggiungibili secondo il modello, non superfici poligonali di copertura.
- Le localizzazioni MCLP sono soluzioni teoriche riferite ai nodi candidati, senza verifica della fattibilità urbanistica, della disponibilità dei terreni, dei costi o della capacità dei servizi. La domanda scolastica è rappresentata dalla popolazione residente complessiva, non specificamente dalla popolazione in età scolastica.
- Gli scenari MCLP sono indipendenti; l'analisi di sensibilità non riottimizza le localizzazioni alle diverse velocità.
- A 5 km/h il buffer esistente può limitare la copertura rilevata per alcune origini. L'analisi sul sottoinsieme interno verifica la stabilità delle tendenze rispetto a questa limitazione geometrica, senza misurare l'errore effettivo né garantire la completezza dei dati.
- I risultati supportano la pianificazione territoriale e non costituiscono misure osservate degli spostamenti individuali.

## 10. Stato del progetto e prospettive

Le elaborazioni analitiche e cartografiche dei dieci notebook sono completate. Sono disponibili i dataset, le tabelle, i grafici, le carte, i progetti QGIS e la documentazione tecnica delle singole fasi. I notebook comprendono controlli di validazione dei dati e dei risultati; il notebook 09 ha superato 160 controlli espliciti, inclusa la validazione delle esportazioni.

Eventuali sviluppi futuri, esterni all'ambito delle elaborazioni completate, potrebbero riguardare l'integrazione della pendenza e della qualità dei percorsi, la verifica sul campo dei servizi e degli accessi e l'introduzione di vincoli urbanistici, economici e di capacità nella localizzazione di nuovi servizi.
