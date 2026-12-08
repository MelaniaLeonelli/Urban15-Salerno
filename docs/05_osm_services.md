# Urban Services Acquisition and Processing – Urban15-Salerno

**Data di elaborazione:** 08/12/2026

## 1. Obiettivo

L'obiettivo di questa fase consiste nell'acquisizione, elaborazione, selezione e validazione dei servizi urbani necessari alle analisi di accessibilità secondo il modello della città dei 15 minuti.

Il dataset risultante costituisce la base comune per l'analisi di accessibilità euclidea e per l'analisi sulla rete pedonale.

## 2. Ambiente di elaborazione

Notebook: `notebooks/03_osm_services.ipynb`

L'elaborazione è stata effettuata mediante Python 3.14.5, Jupyter Notebook e Visual Studio Code.

Librerie utilizzate:

- GeoPandas: elaborazione dei dati geografici.
- Pandas: elaborazione dei dati tabellari.
- OSMnx: acquisizione dei dati OpenStreetMap.
- Shapely: operazioni geometriche e topologiche.
- Matplotlib: visualizzazione cartografica.
- PyArrow: salvataggio dei dati in formato GeoParquet.
- Pathlib: gestione dei percorsi.
- Itertools: confronto delle coppie di servizi.
- Datetime: registrazione temporale delle acquisizioni.

## 3. Area di studio

L'area di acquisizione coincide con quella utilizzata per la costruzione della rete pedonale.

| Indicatore | Valore |
|---|---:|
| Superficie comunale | 59,76 km² |
| Buffer esterno | 1000 m |
| Superficie dell'area estesa | 106,93 km² |
| Punti di origine contenuti | 1067 |

L'estensione del confine comunale consente di considerare servizi situati nei comuni limitrofi, riducendo gli effetti di confine.

Il poligono è stato riproiettato in EPSG:4326 per l'interrogazione di OpenStreetMap. I dati acquisiti sono stati successivamente convertiti in EPSG:32633 per effettuare elaborazioni metriche.

## 4. Categorie e tag OpenStreetMap

Sono state individuate sei categorie rappresentative delle esigenze quotidiane della popolazione.

| Categoria | Tag OSM |
|---|---|
| Supermercati | shop=supermarket |
| Farmacie | amenity=pharmacy |
| Scuole | amenity=school |
| Aree verdi | leisure=park, garden |
| Trasporto pubblico | highway=bus_stop; public_transport=platform; amenity=bus_station; railway=station, halt |
| Sport | leisure=sports_centre, fitness_centre, pitch, swimming_pool |

La selezione delle categorie costituisce una scelta metodologica del progetto e non una classificazione universale dei servizi necessari alla città dei 15 minuti.

## 5. Acquisizione dei dati

L'acquisizione è stata effettuata mediante la funzione `features_from_polygon()` di OSMnx, utilizzando l'API Overpass.

Sono state completate sei interrogazioni senza errori.

| Categoria | Elementi acquisiti |
|---|---:|
| Supermercati | 34 |
| Farmacie | 19 |
| Scuole | 20 |
| Aree verdi | 91 |
| Trasporto pubblico | 94 |
| Sport | 208 |
| Totale | 466 |

Sono stati conservati gli identificativi OSM, le geometrie originali e gli attributi disponibili.

## 6. Conservazione dei dati grezzi

I dati acquisiti sono stati salvati in formato GeoParquet nella directory `data/raw/osm/`.

È stata inoltre utilizzata la cache locale di OSMnx per evitare interrogazioni ripetute.

I dati grezzi vengono mantenuti separatamente dai dataset elaborati, garantendo la tracciabilità delle operazioni.

## 7. Analisi esplorativa e qualità degli attributi

Sono state analizzate le tipologie geometriche, la completezza degli attributi e la presenza di identificativi duplicati.

| Attributo | Valori disponibili | Completezza |
|---|---:|---:|
| name | 168 | 36,05% |
| operator | 32 | 6,87% |
| access | 7 | 1,50% |
| foot | 0 | 0% |
| fee | 3 | 0,64% |
| opening_hours | 13 | 2,79% |
| wheelchair | 10 | 2,15% |

L'attributo access risulta non specificato per 459 elementi su 466.

L'assenza di informazioni non viene interpretata automaticamente come conferma dell'accessibilità pubblica.

## 8. Analisi delle strutture sportive

La categoria sportiva comprende inizialmente 208 elementi.

| Tipologia | Elementi |
|---|---:|
| Campi sportivi | 102 |
| Piscine | 90 |
| Centri sportivi | 14 |
| Palestre | 2 |

È stata effettuata un'analisi geometrica delle 87 piscine rappresentate mediante poligoni.

| Statistica | Superficie |
|---|---:|
| Minimo | 7,97 m² |
| Primo quartile | 27,28 m² |
| Mediana | 47,04 m² |
| Media | 100,77 m² |
| Terzo quartile | 108,28 m² |
| Massimo | 627,21 m² |

La superficie è stata utilizzata come indicatore esplorativo e non come criterio automatico di esclusione.

## 9. Analisi topologica

Mediante Spatial Join e relazione spaziale `within` sono state individuate strutture sportive contenute all'interno di complessi più ampi.

Risultati:

- 13 campi sportivi interni a centri sportivi.
- 1 piscina interna a un centro sportivo.
- 5 campi sportivi interni ad aree scolastiche.

Il contenimento geometrico non viene interpretato automaticamente come duplicazione o prova di accessibilità privata.

## 10. Pulizia e selezione

A ogni elemento sono stati associati gli attributi selection_status e selection_reason.

Gli stati utilizzati sono:

- Included: elemento selezionato per l'analisi principale.
- Review: elemento con accessibilità incerta.
- Excluded: elemento escluso per una motivazione documentata.

Sono state escluse inizialmente tre piscine esplicitamente private.

Sono state classificate come review 87 piscine con accessibilità incerta e cinque campi sportivi interni alle scuole.

La selezione preliminare comprendeva 371 elementi inclusi, 92 da verificare e tre esclusi.

## 11. Individuazione dei duplicati

Non sono stati rilevati identificativi OSM duplicati all'interno delle categorie.

È stata effettuata una normalizzazione delle denominazioni mediante conversione in minuscolo e rimozione degli spazi.

Le coppie appartenenti alla stessa categoria e aventi lo stesso nome normalizzato sono state confrontate mediante distanza geometrica.

È stata utilizzata una soglia esplorativa di 30 metri.

È stata individuata una coppia di piattaforme di trasporto pubblico denominata Vietri sul Mare, con distanza reciproca di 9,36 metri.

Gli elementi sono stati mantenuti entrambi in assenza di evidenze sufficienti per considerarli duplicati.

## 12. Acquisizione degli ingressi

È stata effettuata un'ulteriore interrogazione OpenStreetMap mediante il tag entrance.

Sono stati acquisiti e salvati 245 elementi.

| Tipologia | Elementi |
|---|---:|
| yes | 222 |
| main | 13 |
| home | 6 |
| emergency | 2 |
| exit | 1 |
| staircase | 1 |

Dopo la selezione delle geometrie puntuali valide e il controllo delle restrizioni esplicite sono stati mantenuti 221 ingressi candidati.

## 13. Associazione spaziale degli ingressi

Gli ingressi sono stati associati ai servizi poligonali mediante Spatial Join e relazione spaziale `intersects`.

| Controllo | Risultato |
|---|---:|
| Servizi poligonali | 251 |
| Associazioni ingresso-servizio | 46 |
| Servizi con ingressi candidati | 17 |
| Ingressi distinti associati | 44 |
| Ingressi con associazione univoca | 42 |
| Ingressi con associazioni ambigue | 2 |
| Associazioni entro 1 m dal perimetro | 43 |
| Associazioni oltre 1 m dal perimetro | 3 |

Sono state mantenute le associazioni non ambigue con distanza dal perimetro non superiore a un metro.

La tolleranza costituisce una scelta metodologica del progetto.

## 14. Generazione dei punti di destinazione

Sono stati adottati quattro metodi:

- original_point: mantenimento delle geometrie puntuali originali.
- mapped_entrance: utilizzo degli ingressi mappati geometricamente associabili.
- representative_point: generazione di un punto interno alla geometria poligonale.
- line_midpoint: generazione del punto a metà della lunghezza della geometria lineare.

Un servizio può essere associato a più destinazioni, introducendo una relazione uno-a-molti tra le due entità.

Sono state inizialmente generate 398 destinazioni per 371 servizi.

## 15. Gestione degli effetti di confine

Durante la validazione è stato individuato un punto rappresentativo esterno all'area di studio, associato al sito archeologico di Pontecagnano.

Mediante intersezione spaziale è stata analizzata la porzione del servizio contenuta nell'area di acquisizione.

| Indicatore | Valore |
|---|---:|
| Superficie originale | 71016,42 m² |
| Superficie interna | 3160,96 m² |
| Percentuale interna | 4,45% |
| Distanza del punto dall'area di studio | 121,63 m |

In assenza di un ingresso attendibile interno all'area di studio, la destinazione è stata esclusa dall'analisi principale.

La geometria originale viene conservata nei dati grezzi e la motivazione dell'esclusione viene registrata.

## 16. Dataset definitivi

| Categoria | Servizi selezionati |
|---|---:|
| Supermercati | 34 |
| Farmacie | 19 |
| Scuole | 20 |
| Aree verdi | 90 |
| Trasporto pubblico | 94 |
| Sport | 113 |
| Totale | 370 |

Distribuzione dei metodi di generazione delle destinazioni:

| Metodo | Destinazioni |
|---|---:|
| representative_point | 237 |
| original_point | 117 |
| mapped_entrance | 40 |
| line_midpoint | 3 |
| Totale | 397 |

Il registro definitivo contiene 370 elementi inclusi, 92 da verificare e quattro esclusi.

## 17. Esportazione

Sono stati prodotti i seguenti dataset:

### destinations.gpkg

Percorso: `data/processed/destinations.gpkg`

Layer: destinations.

397 geometrie puntuali in EPSG:32633.

Attributi principali:

- service_id
- destination_id
- osm_element
- osm_id
- category
- name
- original_geometry_type
- destination_method
- entrance_id
- x_utm
- y_utm

### services.gpkg

Percorso: `data/processed/services.gpkg`

Layer: services.

370 elementi con geometrie originali in EPSG:32633.

### services_selection.csv

Percorso: `data/processed/services_selection.csv`

466 record contenenti gli identificativi, le categorie, i nomi, gli stati di selezione e le motivazioni delle decisioni.

## 18. Validazione finale

I dataset esportati sono stati nuovamente caricati per verificarne la coerenza.

| Controllo | Risultato |
|---|---:|
| Destinazioni esportate | 397 |
| Servizi esportati | 370 |
| Record di selezione | 466 |
| CRS corretto delle destinazioni | True |
| CRS corretto dei servizi | True |
| Destinazioni esclusivamente puntuali | True |
| Geometrie delle destinazioni non valide | 0 |
| Geometrie dei servizi non valide | 0 |
| Identificativi delle destinazioni duplicati | 0 |
| Identificativi dei servizi duplicati | 0 |
| Identificativi del registro duplicati | 0 |
| Corrispondenza servizi-destinazioni | True |
| Coerenza del registro | True |
| Destinazioni esterne all'area di studio | 0 |
| Categorie rappresentate | 6 |

## 19. Visualizzazione cartografica

È stata realizzata una mappa tematica dei servizi urbani, distinguendo le sei categorie attraverso colori differenti.

La mappa comprende il confine amministrativo e l'area estesa di 1000 metri.

Output:

- `outputs/maps/urban_services.png`
- `outputs/maps/urban_services.pdf`

La distribuzione mostra una maggiore concentrazione apparente dei servizi lungo la fascia urbana costiera. Tale osservazione dovrà essere verificata quantitativamente nelle successive analisi.

## 20. Limitazioni metodologiche

- OpenStreetMap non garantisce la completezza dei servizi presenti sul territorio.
- L'accessibilità pubblica non è confermata per tutti gli elementi inclusi.
- Le informazioni sugli orari di apertura sono incomplete.
- I punti rappresentativi non corrispondono necessariamente agli ingressi effettivi.
- Le associazioni geometriche degli ingressi non sono state validate sul campo.
- La ricerca dei duplicati non garantisce l'individuazione di elementi senza nome o con denominazioni differenti.
- Le strutture appartenenti allo stesso complesso possono essere rappresentate da più elementi OSM.
- Le soglie di 30 metri e un metro costituiscono scelte metodologiche esplorative.
- L'esclusione della destinazione esterna non dimostra l'effettiva irraggiungibilità del servizio.
- Il dataset non misura la capacità, la qualità o la disponibilità temporale dei servizi.

Gli elementi classificati come review possono essere utilizzati per una futura analisi di sensibilità.

## 21. Collegamenti con la teoria GIS

- Modello dei dati vettoriali.
- Geometrie puntuali, lineari e poligonali.
- Sistemi di riferimento e riproiezione.
- Interrogazioni attributive.
- Interrogazioni spaziali.
- Relazioni topologiche.
- Spatial Join.
- Contenimento e intersezione.
- Calcolo delle superfici e delle distanze.
- Buffer e gestione degli effetti di confine.
- Qualità dei dati geografici.
- Integrazione dei dati spaziali e alfanumerici.
- Cartografia tematica.
- Modellazione delle relazioni uno-a-molti.

## 22. Conclusioni

La fase di acquisizione ed elaborazione dei servizi urbani ha prodotto 397 punti di destinazione associati a 370 elementi di servizio, suddivisi in sei categorie.

I dataset sono stati validati dal punto di vista geometrico, spaziale e strutturale e costituiscono la base comune per le successive analisi di accessibilità del progetto Urban15-Salerno.

## 23. Fonti

- OpenStreetMap contributors – https://www.openstreetmap.org/copyright
- OSMnx – https://osmnx.readthedocs.io/
- ISTAT – Basi territoriali e dati censuari 2021.