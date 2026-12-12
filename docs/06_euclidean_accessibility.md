# Urban15-Salerno — Analisi dell'accessibilità euclidea

## 1. Panoramica generale

L'analisi dell'accessibilità euclidea valuta la potenziale accessibilità ai servizi urbani essenziali all'interno del Comune di Salerno, secondo il concetto della città dei 15 minuti.

L'analisi integra i dati demografici e territoriali ISTAT 2021 con le destinazioni dei servizi ricavate da OpenStreetMap.

Essa fornisce una base di riferimento per il confronto con l'analisi dell'accessibilità sulla rete pedonale e supporta l'individuazione delle aree sottoservite e delle potenziali localizzazioni di nuovi servizi urbani.

## 2. Obiettivi

- Calcolare la copertura territoriale teorica per ciascuna categoria di servizi.
- Individuare la destinazione più vicina per ciascuna origine della popolazione.
- Stimare la popolazione servita entro 15 minuti.
- Analizzare le distanze minime e i tempi di percorrenza pedonale stimati.
- Calcolare un indice composito di accessibilità.
- Individuare le sezioni censuarie sottoservite.
- Produrre dataset spaziali riutilizzabili, tabelle statistiche e mappe tematiche.
- Garantire la confrontabilità con l'analisi dell'accessibilità sulla rete pedonale.

## 3. Dataset di input

| Dataset | Descrizione |
|---|---|
| origins.gpkg | 1.067 origini della popolazione |
| destinations.gpkg | 397 punti di destinazione associati a 370 servizi |
| salerno_boundary.gpkg | Confine comunale ISTAT |
| study_area_buffer1000.gpkg | Area di studio estesa |
| census_areas.gpkg | 1.378 sezioni censuarie ISTAT |

Tutti i calcoli spaziali vengono effettuati nel sistema di riferimento EPSG:32633.

La superficie comunale è pari a circa 59,763769 km², mentre l'area di studio estesa ha una superficie pari a circa 106,928710 km².

## 4. Riferimento demografico

La popolazione comunale complessiva registrata nel dataset del censimento ISTAT 2021 è pari a 128.136 residenti.

| Categoria della popolazione | Sezioni censuarie | Residenti |
|---|---:|---:|
| Valutabile | 1.067 | 128.107 |
| Disabitata | 310 | 0 |
| Sezione fittizia non localizzabile | 1 | 29 |
| Totale | 1.378 | 128.136 |

Ogni sezione censuaria abitata e localizzabile è rappresentata da un punto rappresentativo interno alla relativa geometria.

La popolazione associata a ciascuna origine viene utilizzata come peso demografico.

I 29 residenti non localizzabili vengono esclusi dai calcoli spaziali di accessibilità, ma vengono mantenuti nei totali demografici di riferimento.

## 5. Parametri di accessibilità

L'analisi euclidea e l'analisi sulla rete pedonale adottano parametri metodologici condivisi.

| Parametro | Valore |
|---|---|
| Velocità di cammino | 4 km/h |
| Velocità di cammino in metri al secondo | 1,111111 m/s |
| Tempo massimo di percorrenza | 15 minuti |
| Soglia temporale | 900 secondi |
| Soglia di distanza euclidea | 1.000 metri |
| Tipo di soglia | Inclusiva |
| Categorie di servizi | 6 |
| Pesi delle categorie | Uguali |
| Peso per categoria | 1/6 |

Una destinazione viene considerata raggiungibile quando il tempo di percorrenza stimato è minore o uguale a 900 secondi.

## 6. Categorie di servizi

| Categoria | Servizi | Destinazioni |
|---|---:|---:|
| Supermercati (supermarkets) | 34 | 34 |
| Farmacie (pharmacies) | 19 | 19 |
| Scuole (schools) | 20 | 22 |
| Aree verdi (green_areas) | 90 | 115 |
| Trasporto pubblico (public_transport) | 94 | 94 |
| Strutture sportive (sports) | 113 | 113 |
| Totale | 370 | 397 |

Alcuni servizi sono associati a più punti di destinazione che rappresentano gli ingressi mappati.

Lo stesso dataset delle destinazioni viene utilizzato in entrambi i modelli di accessibilità.

## 7. Analisi dell'accessibilità territoriale

### 7.1 Generazione dei buffer individuali delle destinazioni

È stato generato un buffer con un raggio di 1.000 metri attorno a ciascuna delle 397 destinazioni dei servizi.

Il buffer rappresenta l'accessibilità teorica, assumendo una velocità di cammino costante e una distanza misurata in linea retta.

Le geometrie circolari sono state approssimate utilizzando 64 segmenti per quadrante.

Tutte le 397 geometrie risultanti sono valide e non vuote.

La superficie media di ciascun buffer individuale è pari a circa 3,141277 km².

### 7.2 Aggregazione dei buffer per categoria mediante Dissolve

I buffer individuali delle destinazioni sono stati aggregati in base alla rispettiva categoria di servizio mediante l'operazione di Dissolve.

Questa operazione ha prodotto sei geometrie di tipo multipoligono (MultiPolygon), eliminando le sovrapposizioni interne a ciascuna categoria.

L'operazione di Dissolve impedisce il conteggio multiplo delle superfici di copertura sovrapposte.

### 7.3 Intersezione con il confine comunale

I buffer aggregati sono stati intersecati con il confine comunale mediante l'operazione di Intersection.

Questa operazione limita il calcolo della copertura territoriale al Comune di Salerno, preservando il contributo dei servizi situati al di fuori del confine amministrativo.

### 7.4 Risultati della copertura territoriale

| Categoria | Superficie coperta (km²) | Superficie non coperta (km²) | Copertura (%) |
|---|---:|---:|---:|
| Strutture sportive | 39,9599 | 19,8039 | 66,8630 |
| Supermercati | 25,4798 | 34,2840 | 42,6341 |
| Trasporto pubblico | 24,4225 | 35,3413 | 40,8651 |
| Aree verdi | 23,5828 | 36,1809 | 39,4601 |
| Scuole | 19,9750 | 39,7887 | 33,4233 |
| Farmacie | 15,6099 | 44,1538 | 26,1194 |

Le strutture sportive presentano la maggiore copertura territoriale teorica, mentre le farmacie presentano la copertura minore.

La copertura territoriale non rappresenta direttamente la copertura demografica, poiché i residenti non sono distribuiti uniformemente all'interno del territorio comunale.

## 8. Analisi delle distanze euclidee

### 8.1 Matrice delle distanze origine-destinazione

Le coordinate delle origini della popolazione e delle destinazioni dei servizi sono state estratte dalle rispettive geometrie puntuali nel sistema di riferimento proiettato.

Le distanze euclidee tra tutte le coppie origine-destinazione sono state calcolate utilizzando la funzione cdist della libreria SciPy.

La distanza euclidea è definita come la radice quadrata della somma dei quadrati delle differenze tra le coordinate X e Y di due punti.

La matrice delle distanze risultante contiene:

- 1.067 righe.
- 397 colonne.
- 423.599 distanze tra coppie origine-destinazione.

Tutte le distanze calcolate sono finite e non negative.

| Indicatore | Valore |
|---|---:|
| Distanza minima tra coppie | 3,29 m |
| Distanza massima tra coppie | 12.743,50 m |
| Distanza media tra coppie | 3.666,41 m |

La media complessiva delle distanze tra tutte le coppie costituisce una statistica descrittiva della matrice e non deve essere interpretata come la distanza media che i residenti devono percorrere per raggiungere il servizio più vicino.

### 8.2 Selezione della destinazione più vicina

Per ogni origine della popolazione e per ogni categoria di servizi è stata selezionata la destinazione caratterizzata dalla distanza euclidea minima.

Nel caso di servizi associati a più punti di destinazione, il punto più vicino contribuisce alla determinazione della distanza minima.

In presenza di distanze minime identiche, viene selezionata la prima destinazione secondo l'ordine del dataset.

Il tempo di percorrenza viene calcolato dividendo la distanza espressa in metri per la velocità di cammino espressa in metri al secondo.

Per classificare l'accessibilità vengono utilizzate le distanze numeriche, evitando le eventuali imprecisioni introdotte dall'approssimazione poligonale dei buffer.

### 8.3 Classificazione dell'accessibilità

Gli stati condivisi per la valutazione dell'accessibilità sono:

- **reachable:** il tempo minimo di percorrenza stimato è minore o uguale a 900 secondi.
- **beyond_threshold:** il tempo minimo di percorrenza stimato supera i 900 secondi.
- **unreachable:** non esiste un percorso disponibile nel modello di rete.
- **not_evaluable:** la valutazione è mancante oppure non affidabile.

Nei risultati validati dell'analisi euclidea compaiono soltanto gli stati reachable e beyond_threshold.

| Stato della valutazione | Numero di record |
|---|---:|
| reachable | 5.660 |
| beyond_threshold | 742 |
| unreachable | 0 |
| not_evaluable | 0 |
| Totale | 6.402 |

Questi record rappresentano combinazioni origine-categoria e non singoli residenti.

## 9. Schema condiviso dei risultati di accessibilità

Il risultato principale dell'analisi è organizzato in formato lungo, con sei record per ciascuna origine della popolazione.

Lo schema condiviso dei risultati contiene le seguenti colonne:

| Attributo | Descrizione |
|---|---|
| section_id | Identificativo univoco della sezione censuaria |
| category | Categoria del servizio |
| population | Numero di residenti rappresentati |
| min_distance_m | Distanza euclidea minima |
| min_time_s | Tempo minimo di percorrenza stimato |
| reachable_15min | Indicatore booleano di accessibilità entro 15 minuti |
| evaluation_status | Stato della valutazione dell'accessibilità |
| service_id | Identificativo del servizio selezionato |
| destination_id | Identificativo della destinazione selezionata |

La combinazione degli attributi section_id e category costituisce la chiave univoca utilizzata per il confronto tra i modelli di accessibilità.

Il risultato principale viene salvato nel file:

`outputs/tables/accessibility_euclidean.csv`

## 10. Analisi dell'accessibilità della popolazione

La copertura demografica viene calcolata sommando il numero di residenti rappresentati dalle origini che rientrano nella soglia di accessibilità per ciascuna categoria di servizi.

Le percentuali demografiche vengono calcolate principalmente utilizzando i 128.107 residenti valutabili.

Nel riepilogo demografico esportato vengono inoltre conservate le percentuali calcolate rispetto alla popolazione comunale complessiva.

### 10.1 Risultati della copertura demografica

| Categoria | Residenti serviti | Residenti oltre la soglia | Copertura (%) |
|---|---:|---:|---:|
| Strutture sportive | 124.721 | 3.386 | 97,3569 |
| Aree verdi | 116.838 | 11.269 | 91,2034 |
| Trasporto pubblico | 115.358 | 12.749 | 90,0482 |
| Supermercati | 114.052 | 14.055 | 89,0287 |
| Farmacie | 108.376 | 19.731 | 84,5980 |
| Scuole | 98.107 | 30.000 | 76,5821 |

Le strutture sportive presentano il livello più elevato di accessibilità demografica stimata.

Le scuole presentano il livello più basso di accessibilità demografica stimata, seguite dalle farmacie.

L'accessibilità alle scuole viene valutata considerando l'intera popolazione rappresentata e non esclusivamente i residenti in età scolastica.

## 11. Confronto tra copertura territoriale e demografica

Gli indicatori territoriali e demografici sono stati integrati mediante un'operazione di unione attributiva (Join), utilizzando il campo category.

| Categoria | Copertura territoriale (%) | Copertura demografica (%) | Differenza (punti percentuali) |
|---|---:|---:|---:|
| Strutture sportive | 66,8630 | 97,3569 | 30,4939 |
| Aree verdi | 39,4601 | 91,2034 | 51,7434 |
| Trasporto pubblico | 40,8651 | 90,0482 | 49,1831 |
| Supermercati | 42,6341 | 89,0287 | 46,3946 |
| Farmacie | 26,1194 | 84,5980 | 58,4787 |
| Scuole | 33,4233 | 76,5821 | 43,1588 |

La copertura demografica risulta superiore alla copertura territoriale per tutte e sei le categorie.

Questo risultato indica che nelle aree coperte si concentra una quota di popolazione rappresentata proporzionalmente maggiore rispetto alla superficie territoriale interessata.

La differenza più elevata viene osservata per le farmacie, evidenziando l'importanza dell'integrazione delle informazioni demografiche nelle valutazioni spaziali dell'accessibilità.

## 12. Statistiche delle distanze e dei tempi di percorrenza

Sono state calcolate statistiche descrittive relative alle distanze minime per ciascuna combinazione origine-categoria, comprendenti:

- Valore minimo.
- Valore massimo.
- Media.
- Mediana.
- Deviazione standard.
- Novantesimo percentile.

Sono state inoltre calcolate le distanze medie e i tempi medi di percorrenza ponderati sulla popolazione.

| Categoria | Distanza media ponderata (m) | Tempo medio ponderato approssimativo (min) |
|---|---:|---:|
| Strutture sportive | 334,44 | 5,02 |
| Aree verdi | 393,18 | 5,90 |
| Trasporto pubblico | 472,97 | 7,09 |
| Supermercati | 500,61 | 7,51 |
| Farmacie | 598,82 | 8,98 |
| Scuole | 657,33 | 9,86 |

La ponderazione sulla popolazione tiene conto del differente numero di residenti associato ai punti rappresentativi delle sezioni censuarie.

Le statistiche descrittive complete sono conservate nel file:

`euclidean_distance_statistics.csv`

## 13. Indice composito di accessibilità

A ciascuna origine della popolazione viene assegnato un punto per ogni categoria di servizi raggiungibile entro 15 minuti.

Tutte e sei le categorie possiedono la stessa importanza.

Il punteggio di accessibilità assume valori compresi tra 0 e 6.

L'indice normalizzato di accessibilità viene calcolato dividendo il punteggio di accessibilità per sei.

La tabella di accessibilità in formato lungo è stata trasformata in formato largo mediante un'operazione di Pivot.

Gli indicatori risultanti sono stati integrati con le origini della popolazione mediante un'operazione di unione attributiva.

### 13.1 Indicatori complessivi di accessibilità

| Indicatore | Risultato |
|---|---:|
| Punteggio medio di accessibilità | 5,3046 |
| Punteggio di accessibilità ponderato sulla popolazione | 5,2882 |
| Indice medio di accessibilità | 88,4099% |
| Indice di accessibilità ponderato sulla popolazione | 88,1362% |

L'indice di accessibilità ponderato sulla popolazione rappresenta la proporzione media delle categorie di servizi raggiungibili dai residenti rappresentati.

Non rappresenta la percentuale di residenti che possiedono un'accessibilità completa a tutte e sei le categorie.

### 13.2 Distribuzione della popolazione per punteggio di accessibilità

| Punteggio | Origini | Popolazione | Popolazione (%) |
|---|---:|---:|---:|
| 0 | 35 | 3.251 | 2,5377 |
| 1 | 36 | 4.292 | 3,3503 |
| 2 | 11 | 1.504 | 1,1740 |
| 3 | 27 | 4.688 | 3,6594 |
| 4 | 38 | 4.798 | 3,7453 |
| 5 | 151 | 20.548 | 16,0397 |
| 6 | 769 | 89.026 | 69,4935 |
| Totale | 1.067 | 128.107 | 100 |

Secondo il modello euclideo, 89.026 residenti possono potenzialmente raggiungere tutte e sei le categorie di servizi entro 15 minuti.

Complessivamente, 39.081 residenti non possono raggiungere almeno una categoria di servizi entro la soglia stabilita.

## 14. Aree sottoservite e aree prioritarie

Sono state definite cinque classi di accessibilità per facilitare l'interpretazione dei risultati e supportare le decisioni.

| Classe di accessibilità | Punteggio | Origini | Residenti |
|---|---|---:|---:|
| Accessibilità assente | 0 | 35 | 3.251 |
| Accessibilità molto bassa | 1–2 | 47 | 5.796 |
| Accessibilità parziale | 3–4 | 65 | 9.486 |
| Accessibilità alta | 5 | 151 | 20.548 |
| Accessibilità completa | 6 | 769 | 89.026 |

Le origini caratterizzate da un punteggio di accessibilità compreso tra 0 e 2 sono state classificate come prioritarie per ulteriori approfondimenti.

Il criterio di priorità rappresenta una scelta metodologica specifica del progetto e non uno standard universale di accessibilità.

L'analisi ha individuato:

- 82 sezioni censuarie prioritarie.
- 9.047 residenti nelle sezioni prioritarie.
- Il 7,0621% della popolazione valutabile residente nelle sezioni prioritarie.

Per ciascuna origine della popolazione sono state inoltre registrate le categorie di servizi mancanti, allo scopo di supportare la successiva analisi di localizzazione e allocazione dei servizi.

## 15. Integrazione spaziale con le sezioni censuarie

Gli indicatori di accessibilità sono stati trasferiti dalle origini della popolazione ai poligoni censuari originali ISTAT mediante un'operazione di unione attributiva sinistra (Left Join).

Gli identificativi utilizzati per l'associazione sono SEZ21_ID e section_id.

Tutte le 1.378 sezioni censuarie sono state preservate.

Sono stati mantenuti tre differenti stati di valutazione delle sezioni:

- **evaluated:** sezione valutata.
- **uninhabited:** sezione disabitata.
- **non_localizable:** sezione non localizzabile.

I punteggi di accessibilità rimangono mancanti per le 311 sezioni escluse dall'analisi.

Un punteggio mancante non equivale a un punteggio pari a zero.

Il valore di accessibilità assegnato a ciascun poligono rappresenta il risultato ottenuto in corrispondenza del relativo punto rappresentativo e non l'accessibilità effettiva di ogni singolo nucleo familiare.

## 16. Prodotti cartografici

Sono stati generati tre principali prodotti cartografici:

1. Mappe della copertura territoriale di accessibilità per tutte e sei le categorie di servizi.
2. Mappa del punteggio composito di accessibilità euclidea.
3. Mappa delle aree prioritarie sottoservite.

La mappa del punteggio di accessibilità utilizza sette classi cromatiche discrete, corrispondenti ai punteggi compresi tra 0 e 6.

Le sezioni censuarie disabitate e quelle non localizzabili vengono rappresentate separatamente.

La mappa delle aree prioritarie combina la colorazione tematica dei poligoni con simboli puntuali di dimensione proporzionale alla popolazione.

Le mappe evidenziano una generale concentrazione dei livelli di accessibilità più elevati lungo l'area urbana costiera e livelli di accessibilità inferiori in diverse zone interne.

La localizzazione definitiva dei potenziali interventi deve essere valutata attraverso ulteriori criteri spaziali e analisi sulla rete pedonale.

## 17. Risultati esportati

### 17.1 Dataset spaziali

I dataset spaziali sono conservati nella cartella:

`data/processed/`

| File | Numero di elementi geografici |
|---|---:|
| euclidean_destination_buffers.gpkg | 397 |
| euclidean_category_buffers.gpkg | 6 |
| euclidean_municipal_coverage.gpkg | 6 |
| euclidean_origins_accessibility.gpkg | 1.067 |
| euclidean_census_accessibility.gpkg | 1.378 |
| euclidean_priority_origins.gpkg | 82 |

Tutti i dataset spaziali utilizzano il sistema di riferimento EPSG:32633.

### 17.2 Risultati tabellari

I risultati tabellari sono conservati nella cartella:

`outputs/tables/`

- accessibility_euclidean.csv
- euclidean_territorial_summary.csv
- euclidean_population_summary.csv
- euclidean_coverage_comparison.csv
- euclidean_distance_statistics.csv
- euclidean_score_distribution.csv
- euclidean_class_summary.csv
- euclidean_priority_areas.csv

Tutti i file CSV vengono esportati utilizzando la codifica UTF-8.

### 17.3 Mappe

I prodotti cartografici sono conservati nella cartella:

`outputs/maps/`

- euclidean_territorial_coverage.png
- euclidean_territorial_coverage.pdf
- euclidean_accessibility_score.png
- euclidean_accessibility_score.pdf
- euclidean_priority_areas.png
- euclidean_priority_areas.pdf

## 18. Controllo della qualità

Durante tutte le fasi dell'analisi sono stati effettuati controlli di qualità.

Le principali fasi di validazione comprendono:

- 21 controlli sui dataset di input.
- Validazione geometrica successiva alle operazioni spaziali.
- Validazione delle coordinate e della matrice delle distanze.
- 20 controlli sul dataset di accessibilità.
- Controlli di coerenza demografica.
- Validazione dell'indice composito di accessibilità.
- Validazione dell'integrazione con i poligoni censuari.
- 67 controlli finali sui risultati esportati.

Tutti e 67 i controlli finali sono stati superati con successo.

I dataset esportati sono stati ricaricati direttamente dal disco per verificarne la leggibilità, la struttura, la validità geometrica e la coerenza di determinati attributi.

La validazione conferma la coerenza tecnica dei risultati, ma non verifica in maniera indipendente la completezza o l'accuratezza dei dati rispetto al mondo reale.

È stata verificata l'esistenza dei file cartografici; il controllo visivo finale dell'impaginazione costituisce un'attività separata.

## 19. Limiti metodologici

Il modello di accessibilità euclidea presenta diversi limiti metodologici.

### 19.1 Distanza in linea retta

Le distanze euclidee non tengono conto della rete pedonale effettiva, delle barriere fisiche, della connettività stradale o degli attraversamenti disponibili.

Il modello rappresenta una prossimità teorica e non l'effettiva accessibilità pedonale.

### 19.2 Velocità di cammino costante

Per tutti i residenti viene ipotizzata una velocità di cammino costante pari a 4 km/h.

Non vengono considerate le differenze individuali relative alla mobilità, all'età, alle condizioni fisiche e alle preferenze dei pedoni.

### 19.3 Morfologia del terreno e altitudine

La pendenza e l'altitudine non vengono considerate nel modello euclideo.

Questa limitazione risulta particolarmente rilevante per le zone interne e collinari di Salerno.

### 19.4 Rappresentazione della popolazione

Ogni sezione censuaria abitata viene rappresentata mediante un unico punto interno alla relativa geometria.

La distribuzione spaziale effettiva dei nuclei familiari all'interno della sezione non è conosciuta.

### 19.5 Qualità dei dati OpenStreetMap

La rappresentazione della disponibilità dei servizi dipende dalla completezza dei dati OpenStreetMap, dall'accuratezza delle etichette descrittive (tag) e dai criteri di selezione dei servizi.

L'assenza di attributi relativi all'accesso non garantisce che un servizio sia accessibile al pubblico.

Alcune destinazioni dei servizi utilizzano punti rappresentativi anziché ingressi verificati.

### 19.6 Capacità e qualità dei servizi

L'analisi non considera gli orari di apertura, la capacità dei servizi, la qualità, l'accessibilità economica o i requisiti individuali di accesso.

L'accessibilità al trasporto pubblico rappresenta la prossimità alle infrastrutture di trasporto selezionate e non la frequenza delle corse o la connettività del servizio.

### 19.7 Coerenza temporale

I dati demografici fanno riferimento al censimento ISTAT 2021, mentre i dati relativi ai servizi sono stati acquisiti o elaborati nel mese di dicembre 2026.

La data esatta della versione dei dati OpenStreetMap recuperata attraverso la cache non è stata verificata in maniera indipendente.

### 19.8 Area di studio estesa

Il buffer di 1.000 metri applicato al confine comunale riduce gli effetti di confine in relazione alla soglia di accessibilità.

Tuttavia, le distanze superiori alla soglia fanno riferimento esclusivamente alle destinazioni incluse nel dataset acquisito e potrebbero non individuare il servizio più vicino qualora questo si trovi al di fuori dell'area di studio estesa.

### 19.9 Pesi uniformi delle categorie

Tutte le categorie di servizi contribuiscono con lo stesso peso al calcolo dell'indice composito di accessibilità.

L'utilizzo di pesi alternativi potrebbe produrre risultati differenti e potrebbe essere approfondito attraverso un'analisi di sensibilità.

### 19.10 Classificazione delle aree prioritarie

La soglia di priorità, corrispondente a un numero di categorie raggiungibili compreso tra 0 e 2, rappresenta una scelta metodologica finalizzata a individuare le origini particolarmente sottoservite.

Essa non costituisce uno standard universale né una raccomandazione definitiva di investimento.

## 20. Conclusioni e fasi successive

L'analisi dell'accessibilità euclidea fornisce una base teorica di riferimento per valutare il concetto della città dei 15 minuti nel Comune di Salerno.

I risultati evidenziano che:

- Il 69,49% della popolazione valutabile può potenzialmente raggiungere tutte e sei le categorie di servizi selezionate entro 15 minuti.
- L'indice di accessibilità ponderato sulla popolazione è pari all'88,14%.
- Le scuole e le farmacie presentano i livelli più bassi di copertura demografica tra le categorie selezionate.
- Sono state individuate 82 sezioni censuarie prioritarie, rappresentative di 9.047 residenti.
- La sola copertura territoriale non è sufficiente per valutare l'accessibilità della popolazione.

La successiva fase del progetto prevede il confronto di questi risultati con quelli dell'analisi dell'accessibilità sulla rete pedonale, utilizzando le origini, le destinazioni, i parametri metodologici e lo schema dei risultati condivisi.

Il confronto consentirà di analizzare le differenze tra la prossimità misurata in linea retta e l'accessibilità calcolata sulla rete pedonale.

I risultati integrati supporteranno l'individuazione delle aree sottoservite e la simulazione di potenziali localizzazioni di nuovi servizi urbani.

## 21. Riproducibilità

L'intera analisi euclidea è implementata nel notebook:

`notebooks/04_euclidean_accessibility.ipynb`

L'analisi utilizza Python e le seguenti librerie:

- GeoPandas.
- Pandas.
- NumPy.
- SciPy.
- Matplotlib.

Tutti i dataset di input, i parametri condivisi, i calcoli intermedi e i risultati esportati sono organizzati all'interno del repository del progetto Urban15-Salerno.

I dataset originali di input vengono preservati.

## 22. Fonti dei dati

- **ISTAT:** dataset territoriali e demografici del censimento 2021.
- **OpenStreetMap:** localizzazione dei servizi urbani e degli ingressi mappati.
- **Progetto Urban15-Salerno:** origini della popolazione derivate, destinazioni selezionate e indicatori di accessibilità.

Attribuzione dei dati OpenStreetMap: © OpenStreetMap contributors.