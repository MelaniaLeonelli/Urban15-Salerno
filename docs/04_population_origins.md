# Population Origins – Urban15-Salerno

**Data di elaborazione:** 08/12/2026

## 1. Obiettivo

L'obiettivo di questa fase consiste nella generazione di punti rappresentativi della popolazione residente nel comune di Salerno, da utilizzare come origini comuni nelle analisi di accessibilità euclidea e sulla rete pedonale.

## 2. Dataset di input

| Dataset | Descrizione |
|---|---|
| census_areas.gpkg | Sezioni censuarie ISTAT 2021 |
| salerno_boundary.gpkg | Confine amministrativo comunale ISTAT 2021 |

Entrambi i dataset utilizzano il sistema di riferimento WGS 84 / UTM 33N (EPSG:32633).

## 3. Ambiente di elaborazione

L'elaborazione è stata effettuata mediante Python e Jupyter Notebook, utilizzando Visual Studio Code.

Notebook: `notebooks/02_population_origins.ipynb`

Librerie utilizzate:

- GeoPandas: elaborazione dei dati geografici.
- Pandas: elaborazione dei dati tabellari.
- Shapely: operazioni geometriche tramite GeoPandas.
- Matplotlib: visualizzazione cartografica.
- Pathlib: gestione dei percorsi dei file.

Sono stati utilizzati percorsi relativi alla repository per garantire la portabilità del notebook.

## 4. Validazione automatizzata dei dati

Sono stati riprodotti mediante Python i controlli di qualità precedentemente effettuati in QGIS.

| Controllo | Risultato |
|---|---:|
| Sezioni censuarie | 1378 |
| Popolazione complessiva | 128136 |
| Valori demografici mancanti | 0 |
| Popolazione negativa | 0 |
| Identificativi mancanti | 0 |
| Identificativi duplicati | 0 |
| Geometrie non valide | 0 |
| Geometrie vuote | 0 |
| Superfici non positive | 0 |
| Valori di densità mancanti | 0 |
| Sezioni fittizie di tipo 100 | 1 |

## 5. Classificazione delle sezioni censuarie

Le sezioni sono state suddivise mediante interrogazioni attributive in tre categorie.

| Categoria | Sezioni | Popolazione |
|---|---:|---:|
| Abitate non fittizie | 1067 | 128107 |
| Disabitate non fittizie | 310 | 0 |
| Fittizie | 1 | 29 |
| Totale | 1378 | 128136 |

Sono state considerate idonee alla generazione delle origini esclusivamente le sezioni con popolazione positiva e COD_TIPO_S diverso da 100.

La popolazione associata alla sezione fittizia viene mantenuta nelle statistiche demografiche complessive, ma considerata non localizzabile ai fini delle analisi di accessibilità.

## 6. Generazione dei punti rappresentativi

Per ciascuna delle 1067 sezioni abitate non fittizie è stato generato un punto mediante la funzione `representative_point()`.

Questa funzione permette di ottenere un punto interno alla geometria poligonale, evitando il problema dei centroidi che possono ricadere all'esterno di poligoni concavi.

Ogni punto conserva l'identificativo della sezione e la popolazione associata.

Sono state inoltre estratte le coordinate metriche X e Y nel sistema di riferimento UTM 33N.

## 7. Struttura del dataset delle origini

| Attributo | Descrizione |
|---|---|
| section_id | Identificativo univoco della sezione censuaria |
| population | Popolazione residente rappresentata |
| area_km2 | Superficie della sezione originale |
| pop_density | Densità abitativa della sezione originale |
| geometry | Geometria puntuale |
| x_utm | Coordinata Est in metri |
| y_utm | Coordinata Nord in metri |

Gli identificativi sono stati convertiti in stringhe per facilitarne la gestione e l'integrazione tra dataset.

## 8. Validazione spaziale e demografica

È stata utilizzata la relazione spaziale `within` per verificare il contenimento dei punti nelle rispettive sezioni censuarie e nel confine comunale.

| Controllo | Risultato |
|---|---:|
| Punti generati | 1067 |
| Punti interni alla propria sezione | 1067 |
| Punti esterni alla propria sezione | 0 |
| Punti esterni al comune | 0 |
| Geometrie mancanti | 0 |
| Geometrie non valide | 0 |
| Geometrie vuote | 0 |
| Identificativi duplicati | 0 |
| Origini con popolazione non positiva | 0 |
| Origini fittizie | 0 |
| Popolazione rappresentata | 128107 |
| Differenza rispetto alla popolazione idonea | 0 |

## 9. Visualizzazione cartografica

È stata realizzata una mappa mediante GeoPandas e Matplotlib.

La rappresentazione comprende:

- Confine amministrativo comunale.
- Sezioni censuarie ISTAT 2021.
- Punti rappresentativi della popolazione.
- Simboli proporzionali alla popolazione residente.
- Legenda dei simboli proporzionali.
- Titolo e indicazione delle fonti.

L'area dei simboli è proporzionale alla popolazione associata, mediante un fattore grafico pari a 0.15.

La legenda utilizza quattro valori di riferimento: 50, 200, 500 e 875 abitanti.

## 10. Esportazione dei dataset

### 10.1 Origini geografiche

File: `data/processed/origins.gpkg`

- Layer: origins.
- Formato: GeoPackage.
- Geometria: Point.
- Sistema di riferimento: EPSG:32633.
- Numero di elementi: 1067.
- Popolazione rappresentata: 128107.

### 10.2 Dataset demografico

File: `data/processed/population.csv`

Il dataset contiene tutte le 1378 sezioni censuarie e conserva la popolazione complessiva di 128136 abitanti.

Attributi:

- section_id
- population
- area_km2
- pop_density
- is_fictitious
- eligible_for_analysis

L'attributo eligible_for_analysis identifica le sezioni abitate non fittizie idonee alle analisi di accessibilità.

### 10.3 Output cartografici

- `outputs/maps/population_origins.png`
- `outputs/maps/population_origins.pdf`

## 11. Validazione dei file esportati

I dataset sono stati nuovamente caricati dopo l'esportazione.

È stata verificata la conservazione del sistema di riferimento, della tipologia geometrica, della popolazione complessiva e del numero di elementi.

È stata inoltre confermata la corrispondenza tra gli identificativi presenti nel GeoPackage delle origini e quelli delle sezioni idonee presenti nel CSV.

Non sono stati rilevati identificativi duplicati.

## 12. Limitazioni metodologiche

L'utilizzo di un singolo punto rappresentativo per sezione censuaria costituisce un'approssimazione della distribuzione spaziale della popolazione.

Il punto non rappresenta necessariamente la posizione effettiva delle abitazioni o il centro della distribuzione residenziale.

Questa limitazione può essere particolarmente rilevante nelle sezioni territorialmente più estese.

I 29 residenti associati alla sezione fittizia non vengono classificati come privi di accessibilità, ma come popolazione non valutabile per assenza di una localizzazione attendibile.

## 13. Collegamenti con la teoria GIS

- Modello dei dati vettoriali.
- Geometrie poligonali e puntuali.
- Trasformazioni geometriche.
- Interrogazioni attributive.
- Relazioni spaziali e topologiche.
- Contenimento spaziale.
- Sistemi di riferimento proiettati.
- Qualità dei dati geografici.
- Cartografia mediante simboli proporzionali.
- Integrazione dei dati spaziali e alfanumerici.

## 14. Conclusioni

Sono stati generati e validati 1067 punti rappresentativi, associati a 128107 residenti, pari a circa il 99.977% della popolazione complessiva ISTAT 2021 del comune di Salerno.

I dataset costituiscono la base demografica comune per le successive analisi di accessibilità urbana del progetto Urban15-Salerno.