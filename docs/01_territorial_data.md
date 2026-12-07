# 01 – Acquisizione ed elaborazione dei dati territoriali

## 1. Obiettivo

La prima fase del progetto Urban15-Salerno consiste nell'acquisizione e nella preparazione dei dati geografici necessari per rappresentare il territorio comunale di Salerno.

L'obiettivo è ottenere una base territoriale coerente sulla quale effettuare le successive analisi demografiche, spaziali e di accessibilità urbana.

## 2. Tecnologie utilizzate

- QGIS
- Git e GitHub
- GeoPackage
- Shapefile

## 3. Fonti dei dati

### 3.1 Confini amministrativi

Il confine amministrativo è stato acquisito dal portale ufficiale ISTAT.

- Anno di riferimento: 2021.
- Versione: non generalizzata.
- Archivio originale: `Limiti2021.zip`.
- Formato: Shapefile.

È stata scelta la versione non generalizzata per conservare un maggiore dettaglio geometrico dei confini.

L'utilizzo di ISTAT consente di mantenere una coerenza territoriale e temporale con i dati censuari.

### 3.2 Sezioni censuarie

Le sezioni censuarie sono state acquisite dal dataset ISTAT relativo alle basi territoriali del 2021.

- Regione: Campania.
- Archivio originale: `R15_21.zip`.
- Formato: Shapefile.

Fonte:
https://www.istat.it/notizia/basi-territoriali-e-variabili-censuarie/

Le sezioni censuarie costituiscono le unità territoriali utilizzate per le successive analisi della popolazione e dell'accessibilità.

## 4. Sistema di riferimento

Il sistema di riferimento adottato per il progetto è:

**WGS 84 / UTM zone 33N – EPSG:32633**

Si tratta di un sistema di coordinate proiettato che utilizza il metro come unità di misura.

La scelta è motivata dalla necessità di eseguire operazioni metriche, tra cui:

- Calcolo delle superfici.
- Calcolo delle distanze.
- Generazione di buffer.
- Analisi di prossimità.
- Integrazione con la rete pedonale.

## 5. Estrazione del confine comunale

Il dataset nazionale dei comuni italiani è stato importato in QGIS.

Mediante un'interrogazione attributiva è stato selezionato esclusivamente il comune di Salerno.

Espressione utilizzata:

`"PRO_COM_T" = '065116'`

Il codice ISTAT permette di identificare univocamente il comune.

La geometria selezionata è stata esportata in formato GeoPackage, impostando EPSG:32633 come sistema di riferimento di destinazione.

File prodotto:

`data/processed/salerno_boundary.gpkg`

La correttezza dell'estrazione è stata verificata mediante la tabella degli attributi, controllando il nome del comune e il codice ISTAT.

## 6. Estrazione delle sezioni censuarie

Il dataset contenente le sezioni censuarie della Campania è stato importato in QGIS.

Per selezionare esclusivamente le sezioni appartenenti al comune di Salerno è stata utilizzata la seguente interrogazione attributiva:

`"PRO_COM" = 65116`

Le geometrie selezionate sono state esportate in formato GeoPackage e riproiettate nel sistema EPSG:32633.

File prodotto:

`data/processed/census_areas.gpkg`

## 7. Scelta del formato GeoPackage

Il GeoPackage è stato preferito allo Shapefile per i dataset elaborati perché:

- Consente di memorizzare geometrie e attributi in un unico file.
- Supporta nomi degli attributi più lunghi.
- Può contenere più layer geografici.
- È compatibile con QGIS e GeoPandas.
- Facilita la condivisione dei risultati tra i membri del progetto.

## 8. Organizzazione dei dati

I dataset originali vengono conservati nella directory `data/raw/`, senza essere modificati.

I dataset elaborati vengono salvati nella directory `data/processed/` e condivisi attraverso GitHub.

Il progetto cartografico è salvato in:

`qgis/urban15.qgz`

## 9. Risultati

Sono stati prodotti due dataset vettoriali poligonali:

| Dataset | Contenuto |
|---|---|
| salerno_boundary.gpkg | Confine amministrativo di Salerno |
| census_areas.gpkg | Sezioni censuarie appartenenti al comune |

Il confine amministrativo costituisce il riferimento territoriale condiviso anche per l'acquisizione della rete pedonale.

La validazione quantitativa completa delle sezioni censuarie sarà effettuata durante la fase di analisi demografica.

## 10. Collegamenti con la teoria GIS

Questa fase applica i seguenti concetti:

- Modello dei dati vettoriale.
- Geometrie poligonali.
- Componente spaziale e semantica dei dati geografici.
- Tabelle degli attributi.
- Interrogazioni attributive.
- Sistemi di riferimento.
- Riproiezione delle coordinate.
- Acquisizione ed elaborazione dei dati geografici.
- Integrazione di fonti eterogenee.
- Ciclo di vita di un GIS.