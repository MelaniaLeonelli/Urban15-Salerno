# Urban15-Salerno — Confronto tra accessibilità euclidea e reticolare

## 1. Introduzione

Il presente documento descrive la metodologia, le elaborazioni e i risultati del confronto tra il modello di accessibilità euclidea e il modello di accessibilità reticolare sviluppati nell'ambito del progetto Urban15-Salerno.

L'obiettivo è valutare in quale misura la distanza in linea retta costituisca un'approssimazione dell'accessibilità pedonale sulla rete urbana del Comune di Salerno.

Il confronto consente di quantificare la sovrastima dell'accessibilità euclidea, individuare le criticità territoriali e fornire informazioni a supporto delle successive analisi di localizzazione e allocazione dei servizi urbani.

## 2. Obiettivi dell'analisi

Gli obiettivi specifici sono:

- Confrontare le distanze minime e i tempi di percorrenza.
- Quantificare il fattore di deviazione della rete pedonale.
- Analizzare le differenze nella selezione dei servizi.
- Confrontare la raggiungibilità entro 15 minuti.
- Valutare le differenze nella copertura demografica.
- Confrontare gli indici compositi di accessibilità.
- Individuare le sezioni censuarie maggiormente penalizzate.
- Identificare nuove aree prioritarie.
- Rappresentare cartograficamente le differenze.
- Predisporre risultati utilizzabili nelle successive analisi decisionali.

## 3. Dataset di riferimento

I due modelli utilizzano una base informativa comune.

| Indicatore | Valore |
|---|---:|
| Sezioni censuarie complessive | 1.378 |
| Origini della popolazione | 1.067 |
| Servizi urbani | 370 |
| Destinazioni | 397 |
| Categorie di servizi | 6 |
| Popolazione complessiva | 128.136 |
| Popolazione localizzabile | 128.107 |
| Popolazione non localizzabile | 29 |
| Combinazioni origine-categoria per modello | 6.402 |

Le categorie considerate sono:

- Supermercati.
- Farmacie.
- Scuole.
- Aree verdi.
- Trasporto pubblico.
- Strutture sportive.

Le fonti informative principali sono ISTAT 2021 e OpenStreetMap.

## 4. Parametri comuni

Per garantire la confrontabilità dei risultati, entrambi i modelli adottano i medesimi parametri.

| Parametro | Valore |
|---|---|
| Velocità pedonale | 4 km/h |
| Soglia temporale | 15 minuti |
| Soglia temporale in secondi | 900 s |
| Distanza teorica percorribile | 1.000 m |
| Sistema di riferimento | EPSG:32633 |
| Numero di categorie | 6 |
| Ponderazione delle categorie | Uniforme |
| Soglia di priorità | Punteggio 0–2 |

Il modello euclideo costituisce il riferimento teorico, mentre il modello reticolare considera la struttura e la connettività della rete pedonale, includendo i costi di collegamento delle origini e delle destinazioni.

## 5. Validazione dei dataset

Prima dell'integrazione dei risultati sono stati effettuati controlli strutturali e semantici.

La validazione strutturale ha verificato:

- Numero di record.
- Schema degli attributi.
- Unicità delle chiavi.
- Corrispondenza delle origini.
- Corrispondenza delle categorie.
- Conservazione della popolazione.

La validazione semantica ha verificato:

- Validità degli stati di valutazione.
- Coerenza delle distanze e dei tempi.
- Rispetto della soglia temporale.
- Coerenza dei flag di raggiungibilità.
- Gestione dei percorsi inesistenti.
- Presenza degli identificativi delle destinazioni selezionate.

Risultati:

| Validazione | Controlli superati |
|---|---:|
| Strutturale | 18/18 |
| Semantica | 22/22 |
| Totale | 40/40 |

Tutti i controlli sono stati superati.

## 6. Integrazione dei risultati

I dataset di partenza sono:

- `accessibility_euclidean.csv`
- `accessibility_network.csv`

L'integrazione è stata effettuata mediante un'unione uno-a-uno basata sulla chiave composta:

- `section_id`
- `category`

Gli attributi dei due modelli sono stati distinti attraverso i suffissi `_euclidean` e `_network`.

L'attributo `population` è stato mantenuto una sola volta.

Il dataset integrato iniziale comprende 6.402 record e 15 attributi.

Nessuna combinazione è stata eliminata durante l'integrazione.

## 7. Confronto delle distanze e dei tempi

Per ciascuna combinazione confrontabile sono state calcolate le differenze assolute e percentuali tra le distanze e i tempi dei due modelli.

La differenza assoluta di distanza è definita come:

Δd = d_reticolare − d_euclidea

La differenza assoluta di tempo è definita come:

Δt = t_reticolare − t_euclideo

L'incremento percentuale della distanza è definito come:

Incremento (%) = (Δd / d_euclidea) × 100

### 7.1 Risultati

| Indicatore | Valore |
|---|---:|
| Combinazioni complessive | 6.402 |
| Combinazioni confrontabili numericamente | 6.385 |
| Combinazioni prive di percorso reticolare | 17 |
| Differenza media di distanza | 321,7989 m |
| Differenza mediana di distanza | 175,0169 m |
| Differenza massima di distanza | 4.615,8714 m |
| Differenza media di tempo | 4,8270 min |
| Differenza mediana di tempo | 2,6253 min |
| Differenza massima di tempo | 69,2381 min |
| Distanze reticolari inferiori alle euclidee oltre la tolleranza | 0 |

I risultati evidenziano un incremento sistematico delle distanze minime reticolari rispetto a quelle euclidee.

Le combinazioni prive di percorso sono state escluse esclusivamente dal confronto numerico, mantenendole nel dataset complessivo.

## 8. Fattore di deviazione

Il fattore di deviazione, o Detour Factor, è definito come il rapporto tra distanza minima reticolare e distanza minima euclidea.

DF = d_reticolare / d_euclidea

Un valore pari a 1 indica l'uguaglianza tra le due distanze.

Valori superiori a 1 indicano un incremento della distanza reticolare.

Il fattore è stato calcolato soltanto in presenza di distanze finite e di una distanza euclidea strettamente positiva.

Poiché i due modelli possono selezionare destinazioni differenti, l'indicatore rappresenta il rapporto tra i costi minimi di accesso alla categoria, non necessariamente la deviazione del percorso verso una stessa destinazione.

### 8.1 Statistiche complessive

| Indicatore | Valore |
|---|---:|
| Fattori validi | 6.385 |
| Fattori mancanti | 17 |
| Media | 1,8076 |
| Mediana | 1,5231 |
| Media ponderata sulla popolazione | 1,8481 |
| Deviazione standard campionaria | 0,9745 |
| Minimo | 1,0189 |
| Primo quartile | 1,3391 |
| Terzo quartile | 1,9259 |
| 90° percentile | 2,6344 |
| 95° percentile | 3,3000 |
| Massimo | 29,6441 |

La media ponderata indica un incremento relativo medio dell'84,81% sulle combinazioni origine-categoria valide, ponderate per la popolazione associata.

### 8.2 Fattore medio per categoria

| Categoria | Fattore medio non ponderato |
|---|---:|
| Aree verdi | 2,0397 |
| Strutture sportive | 1,9728 |
| Trasporto pubblico | 1,8673 |
| Scuole | 1,7091 |
| Supermercati | 1,7034 |
| Farmacie | 1,5529 |

Le aree verdi presentano il fattore medio più elevato.

## 9. Analisi dei valori estremi

Sono state individuate le dieci combinazioni con maggiore fattore di deviazione e le dieci combinazioni con maggiore differenza assoluta di distanza.

Il 95° percentile è stato utilizzato come soglia statistica esplorativa.

Sono state individuate:

- 320 combinazioni con fattore di deviazione elevato.
- 258 origini interessate.
- 51 combinazioni con fattore superiore a 6.

La sezione censuaria `651160001190` compare cinque volte tra le dieci maggiori differenze assolute di distanza.

I valori estremi sono stati conservati nel dataset, poiché possono rappresentare criticità effettive della rete oppure dipendere da distanze euclidee particolarmente ridotte.

L'individuazione delle cause geografiche specifiche richiede ulteriori verifiche locali.

## 10. Confronto dei servizi selezionati

I due modelli possono selezionare servizi o destinazioni differenti appartenenti alla medesima categoria.

| Indicatore | Combinazioni | Percentuale |
|---|---:|---:|
| Stesso servizio | 4.702 | 73,6413% |
| Servizio differente | 1.683 | 26,3587% |
| Stessa destinazione | 4.649 | 72,8113% |
| Destinazione differente | 1.736 | 27,1887% |

Le percentuali sono calcolate sulle 6.385 combinazioni confrontabili numericamente.

I risultati dimostrano che il servizio più vicino in linea retta non coincide necessariamente con quello caratterizzato dal minore costo di accesso sulla rete pedonale.

## 11. Confronto della raggiungibilità

Le combinazioni origine-categoria sono state classificate secondo cinque condizioni.

| Classe | Combinazioni | Percentuale |
|---|---:|---:|
| Raggiungibile con entrambi | 5.058 | 79,0066% |
| Raggiungibile solo con l'euclideo | 602 | 9,4033% |
| Raggiungibile solo con il reticolare | 0 | 0% |
| Non raggiungibile con entrambi | 742 | 11,5901% |
| Non valutabile | 0 | 0% |

Il modello euclideo individua 5.660 combinazioni raggiungibili, mentre il modello reticolare ne individua 5.058.

La sovrastima complessiva non ponderata è pari a 9,4033 punti percentuali.

### 11.1 Risultati per categoria

| Categoria | Origini raggiungibili euclidee | Origini raggiungibili reticolari | Differenza |
|---|---:|---:|---:|
| Scuole | 843 | 677 | 166 |
| Supermercati | 945 | 837 | 108 |
| Strutture sportive | 1.030 | 925 | 105 |
| Aree verdi | 969 | 885 | 84 |
| Farmacie | 911 | 835 | 76 |
| Trasporto pubblico | 962 | 899 | 63 |

Le scuole rappresentano la categoria maggiormente penalizzata in termini di numero di origini.

## 12. Confronto della copertura demografica

La copertura demografica è stata calcolata ponderando le condizioni di raggiungibilità sulla popolazione associata alle origini.

Il denominatore è costituito dai 128.107 residenti localizzabili.

| Categoria | Copertura euclidea | Copertura reticolare | Differenza in punti percentuali |
|---|---:|---:|---:|
| Scuole | 76,5821% | 63,4017% | 13,1804 |
| Supermercati | 89,0287% | 78,8247% | 10,2040 |
| Farmacie | 84,5980% | 74,4409% | 10,1571 |
| Aree verdi | 91,2034% | 82,6411% | 8,5623 |
| Strutture sportive | 97,3569% | 88,8882% | 8,4687 |
| Trasporto pubblico | 90,0482% | 81,8316% | 8,2166 |

Le scuole presentano la maggiore riduzione della copertura demografica.

![Confronto della copertura demografica](../outputs/maps/comparison_population_coverage.png)

## 13. Indici compositi di accessibilità

Per ciascuna origine è stato calcolato un punteggio intero compreso tra 0 e 6, corrispondente al numero di categorie raggiungibili entro 15 minuti.

L'indice normalizzato è definito come:

Indice = Punteggio / 6

Tutte le categorie possiedono lo stesso peso.

### 13.1 Confronto degli indici

| Indicatore | Euclideo | Reticolare |
|---|---:|---:|
| Punteggio medio | 5,3046 | 4,7404 |
| Punteggio medio ponderato | 5,2882 | 4,7003 |
| Indice medio percentuale | 88,4099% | 79,0066% |
| Indice ponderato percentuale | 88,1362% | 78,3380% |

La differenza tra gli indici ponderati è pari a circa 9,80 punti percentuali.

### 13.2 Distribuzione delle origini per punteggio

| Punteggio | Euclideo | Reticolare |
|---|---:|---:|
| 0 | 35 | 84 |
| 1 | 36 | 52 |
| 2 | 11 | 39 |
| 3 | 27 | 35 |
| 4 | 38 | 42 |
| 5 | 151 | 235 |
| 6 | 769 | 580 |

La percentuale di popolazione caratterizzata da accessibilità completa diminuisce dal 69,49% al 52,41%.

![Distribuzione dei punteggi](../outputs/maps/comparison_score_distribution.png)

## 14. Perdita di accessibilità

Il confronto dei punteggi evidenzia 337 sezioni censuarie caratterizzate da una riduzione dell'accessibilità.

Queste sezioni rappresentano 42.134 residenti, pari al 32,8897% della popolazione localizzabile.

| Categorie perse | Origini | Popolazione |
|---|---:|---:|
| 0 | 730 | 85.973 |
| 1 | 207 | 22.483 |
| 2 | 61 | 11.578 |
| 3 | 27 | 4.213 |
| 4 | 23 | 2.549 |
| 5 | 14 | 1.027 |
| 6 | 5 | 284 |
| Totale | 1.067 | 128.107 |

La popolazione è stata conteggiata una sola volta per ciascuna origine, evitando duplicazioni demografiche.

![Perdita di accessibilità](../outputs/maps/comparison_score_loss.png)

## 15. Confronto delle aree prioritarie

Sono considerate prioritarie le sezioni con punteggio compreso tra 0 e 2.

| Indicatore | Euclideo | Reticolare |
|---|---:|---:|
| Sezioni prioritarie | 82 | 175 |
| Popolazione prioritaria | 9.047 | 21.246 |
| Percentuale della popolazione | 7,06% | 16,58% |

### 15.1 Classificazione comparativa

| Classe | Sezioni | Residenti |
|---|---:|---:|
| Non prioritarie in entrambi i modelli | 892 | 106.861 |
| Prioritarie in entrambi i modelli | 82 | 9.047 |
| Nuove prioritarie reticolari | 93 | 12.199 |
| Prioritarie solo euclidee | 0 | 0 |
| Non valutabili | 0 | 0 |

Il modello reticolare individua 93 nuove sezioni prioritarie, rappresentative di 12.199 residenti.

Tale popolazione corrisponde al 9,5225% della popolazione localizzabile.

![Confronto delle aree prioritarie](../outputs/maps/comparison_priority_areas.png)

## 16. Rappresentazioni grafiche

Sono stati prodotti cinque grafici comparativi:

- Copertura demografica per categoria.
- Distribuzione demografica dei punteggi.
- Perdita delle categorie raggiungibili.
- Distribuzione del fattore di deviazione.
- Confronto delle aree prioritarie.

Per l'istogramma del fattore di deviazione è stato adottato un limite grafico pari a 6.

Sono rappresentate 6.334 combinazioni valide, mentre 51 combinazioni ricadono oltre il limite grafico.

Tutte le osservazioni rimangono incluse nelle statistiche complessive.

![Distribuzione del fattore di deviazione](../outputs/maps/comparison_detour_distribution.png)

## 17. Integrazione geografica

I risultati comparativi sono stati associati alle origini della popolazione e ai poligoni delle sezioni censuarie mediante l'attributo `section_id`.

Sono stati ottenuti un dataset puntuale e un dataset poligonale.

Entrambi utilizzano il sistema di riferimento EPSG:32633.

| Stato | Sezioni | Popolazione |
|---|---:|---:|
| Completamente valutate | 1.067 | 128.107 |
| Non abitate | 310 | 0 |
| Non localizzabili | 1 | 29 |
| Totale | 1.378 | 128.136 |

Le geometrie sono risultate valide e gli identificativi univoci.

Le sezioni non abitate e la sezione fittizia mantengono punteggi mancanti.

## 18. Rappresentazioni cartografiche

Sono state prodotte quattro mappe comparative.

### 18.1 Confronto dei punteggi

Le due rappresentazioni adottano la medesima estensione geografica e scala cromatica.

![Confronto spaziale dei punteggi](../outputs/maps/comparison_accessibility_scores.png)

### 18.2 Distribuzione della perdita di accessibilità

La mappa evidenzia il numero di categorie perse da ciascuna sezione censuaria.

![Distribuzione geografica della perdita](../outputs/maps/comparison_accessibility_loss.png)

### 18.3 Localizzazione delle aree prioritarie

La mappa distingue le aree già prioritarie da quelle individuate esclusivamente mediante l'analisi reticolare.

Sono inoltre rappresentati simboli proporzionali alla popolazione delle nuove sezioni prioritarie.

![Confronto spaziale delle aree prioritarie](../outputs/maps/comparison_priority_areas_map.png)

### 18.4 Distribuzione spaziale del fattore di deviazione

Il fattore medio è stato calcolato aggregando le categorie confrontabili per ciascuna origine.

Sono state adottate cinque classi cartografiche:

- Da 1 a 1,5.
- Oltre 1,5 e fino a 2.
- Oltre 2 e fino a 3.
- Oltre 3 e fino a 5.
- Oltre 5.

Le origini prive di fattori validi vengono rappresentate separatamente.

![Distribuzione spaziale del fattore di deviazione](../outputs/maps/comparison_detour_factor_map.png)

## 19. Esportazione dei risultati

### 19.1 Tabelle CSV

Sono state esportate 20 tabelle nella cartella `outputs/tables/`.

| File | Contenuto |
|---|---|
| accessibility_comparison.csv | Dataset comparativo completo |
| comparison_scores_by_origin.csv | Punteggi comparativi per origine |
| comparison_distance_statistics.csv | Statistiche delle differenze |
| comparison_detour_statistics.csv | Statistiche del fattore di deviazione |
| comparison_detour_by_category.csv | Fattore di deviazione per categoria |
| comparison_detour_by_origin.csv | Fattore di deviazione per origine |
| comparison_detour_class_summary.csv | Distribuzione delle classi |
| comparison_top_detour.csv | Dieci fattori più elevati |
| comparison_top_distance_difference.csv | Dieci differenze di distanza più elevate |
| comparison_high_detour.csv | Combinazioni con fattore elevato |
| comparison_service_selection.csv | Confronto dei servizi selezionati |
| comparison_reachability_summary.csv | Raggiungibilità complessiva |
| comparison_reachability_by_category.csv | Raggiungibilità per categoria |
| comparison_population_coverage.csv | Copertura demografica |
| comparison_score_distribution.csv | Distribuzione dei punteggi |
| comparison_index_summary.csv | Indici complessivi |
| comparison_score_loss.csv | Distribuzione della perdita |
| comparison_priority_summary.csv | Classificazione delle priorità |
| comparison_priority_by_model.csv | Priorità per modello |
| comparison_new_priority_areas.csv | Nuove aree prioritarie |

### 19.2 Dataset GeoPackage

Sono stati esportati cinque dataset nella cartella `data/processed/`.

| File | Geometria | Record |
|---|---|---:|
| comparison_origins.gpkg | Punto | 1.067 |
| comparison_census_areas.gpkg | Multipoligono | 1.378 |
| comparison_affected_origins.gpkg | Punto | 337 |
| comparison_network_priority_origins.gpkg | Punto | 175 |
| comparison_new_priority_origins.gpkg | Punto | 93 |

### 19.3 Rappresentazioni grafiche

I cinque grafici e le quattro mappe sono stati esportati nei formati PNG a 300 DPI e PDF.

Sono stati prodotti complessivamente 18 file grafici e cartografici nella cartella `outputs/maps/`.

## 20. Validazione finale e riproducibilità

La validazione conclusiva è stata effettuata rileggendo direttamente i file esportati.

| Tipologia di controllo | Controlli superati |
|---|---:|
| Tabelle CSV | 60/60 |
| GeoPackage | 35/35 |
| Risultati principali | 31/31 |
| File grafici e cartografici | 18/18 |
| Totale | 144/144 |

Sono stati verificati complessivamente 43 file.

Per i file grafici sono state verificate programmaticamente l'esistenza e la dimensione non nulla; la loro leggibilità è stata esaminata mediante le anteprime del notebook.

Il notebook è stato inoltre sottoposto a riavvio del kernel ed esecuzione integrale mediante Restart e Run All.

L'esecuzione è stata completata senza errori nell'ambiente di sviluppo utilizzato.

## 21. Limitazioni metodologiche

L'interpretazione dei risultati deve considerare le seguenti limitazioni.

### 21.1 Rappresentazione della popolazione

La popolazione residente è associata ai punti rappresentativi delle sezioni censuarie.

Non vengono considerate le coordinate delle singole abitazioni.

L'accessibilità attribuita a ciascuna sezione rappresenta pertanto una stima.

### 21.2 Velocità pedonale costante

Entrambi i modelli utilizzano una velocità di cammino uniforme pari a 4 km/h.

Non vengono considerate individualmente le capacità motorie, l'età, le condizioni fisiche e le differenti velocità degli utenti.

### 21.3 Caratteristiche della rete

I risultati dipendono dalla completezza, dall'accuratezza e dalla connettività della rete pedonale acquisita da OpenStreetMap.

La modellazione non rappresenta necessariamente tutti gli ostacoli presenti nel territorio reale.

### 21.4 Disponibilità dei servizi

La presenza geografica di un servizio non garantisce la sua effettiva disponibilità.

Non sono considerati sistematicamente orari di apertura, capacità, costi, qualità e condizioni di accesso.

### 21.5 Ponderazione delle categorie

Le sei categorie possiedono lo stesso peso.

Questa scelta facilita il confronto, ma non rappresenta necessariamente le differenti esigenze della popolazione.

### 21.6 Fattore di deviazione

Il fattore confronta le distanze minime di accesso alla categoria, anche quando i servizi selezionati dai due modelli sono differenti.

Le combinazioni prive di percorso non partecipano al calcolo delle statistiche numeriche del fattore.

Valori elevati possono dipendere anche da distanze euclidee particolarmente piccole.

### 21.7 Soglia di priorità

La soglia compresa tra 0 e 2 categorie raggiungibili costituisce una scelta progettuale e non uno standard normativo.

### 21.8 Popolazione non localizzabile

I 29 residenti appartenenti alla sezione censuaria fittizia non possono essere associati a una posizione territoriale significativa.

Sono pertanto esclusi dalle analisi di accessibilità e mantenuti separatamente nei riepiloghi demografici.

## 22. Conclusioni

Il confronto evidenzia che il modello euclideo tende a sovrastimare l'accessibilità pedonale rispetto al modello reticolare.

I risultati principali sono:

- 602 combinazioni raggiungibili esclusivamente secondo il modello euclideo.
- Una differenza media di percorrenza pari a circa 322 metri e 4,83 minuti.
- Una riduzione dell'indice ponderato dall'88,1362% al 78,3380%.
- 337 sezioni censuarie caratterizzate da accessibilità ridotta.
- 42.134 residenti rappresentati da sezioni con accessibilità ridotta.
- 93 nuove sezioni prioritarie.
- 12.199 residenti rappresentati dalle nuove sezioni prioritarie.

L'impiego della rete pedonale consente di individuare criticità territoriali non rilevate dalla distanza in linea retta.

I risultati ottenuti costituiscono una base informativa per la successiva analisi di localizzazione e allocazione dei servizi, finalizzata alla valutazione di possibili interventi migliorativi dell'accessibilità urbana.

Il confronto non determina direttamente le posizioni ottimali dei nuovi servizi, ma consente di individuare le aree e la popolazione sulle quali concentrare le successive valutazioni decisionali.
