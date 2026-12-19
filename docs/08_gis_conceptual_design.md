# Urban15-Salerno — Progettazione concettuale del GIS

## 1. Descrizione dell'applicazione GIS

### 1.1 Identificazione dell'applicazione

| Attributo | Descrizione |
|---|---|
| Nome dell'applicazione | Urban15-Salerno |
| Tipologia di applicazione | GIS per l'analisi spaziale e il supporto alle decisioni |
| Area di studio | Comune di Salerno |
| Area di studio estesa | Confine comunale con buffer di 1.000 metri |
| Ambito applicativo | Pianificazione urbana e accessibilità pedonale |
| Sistema di riferimento spaziale | EPSG:32633 |
| Riferimento demografico | Censimento ISTAT 2021 |
| Dati sui servizi urbani e sulla rete pedonale | OpenStreetMap |

### 1.2 Finalità dell'applicazione

Urban15-Salerno è un Sistema Informativo Geografico (GIS) progettato per valutare l'accessibilità urbana all'interno del Comune di Salerno, secondo il concetto della città dei 15 minuti.

L'applicazione integra dati geografici, demografici e relativi ai servizi urbani per analizzare la relazione tra la distribuzione della popolazione e l'accessibilità ai servizi essenziali.

Vengono considerati due modelli complementari di accessibilità:

- Accessibilità euclidea, basata sulle distanze in linea retta.
- Accessibilità su rete, basata sulla rete pedonale.

Il confronto tra questi modelli ha l'obiettivo di individuare le disuguaglianze nell'accessibilità, le aree sottoservite e le potenziali opportunità di miglioramento della distribuzione dei servizi urbani.

L'applicazione comprende inoltre la simulazione di nuove scuole e farmacie mediante il Maximum Covering Location Problem (MCLP) non capacitivo, con obiettivi di efficienza ed equità lessicografica, e l'analisi di sensibilità dell'accessibilità ai servizi esistenti alle velocità pedonali di 3, 4 e 5 km/h, a soglia temporale invariata.

### 1.3 Utenti potenziali

I potenziali utenti dell'applicazione GIS comprendono:

- Amministrazioni comunali.
- Urbanisti.
- Dipartimenti di pianificazione territoriale.
- Enti responsabili della pianificazione dei servizi pubblici.
- Ricercatori e analisti di dati spaziali.

L'applicazione è finalizzata a supportare la valutazione dell'accessibilità urbana e le decisioni relative alla pianificazione territoriale.

### 1.4 Domande di ricerca

L'applicazione GIS intende rispondere alle seguenti domande di ricerca:

1. Quale percentuale del territorio comunale è teoricamente coperta da ciascuna categoria di servizi urbani?
2. Quale percentuale della popolazione può raggiungere ciascuna categoria di servizi entro 15 minuti?
3. Quanti residenti possono raggiungere tutte e sei le categorie di servizi?
4. Quali sezioni censuarie presentano i livelli di accessibilità più bassi?
5. Quali differenze emergono tra l'accessibilità euclidea e l'accessibilità calcolata sulla rete pedonale?
6. Dove potrebbero essere collocati nuovi servizi urbani per migliorare l'accessibilità della popolazione?
7. Quali differenze emergono tra le soluzioni che massimizzano la nuova popolazione servita e quelle che privilegiano la nuova copertura dei residenti nelle sezioni prioritarie?
8. Quanto variano gli indicatori di accessibilità al variare della velocità pedonale e quali sezioni rimangono prioritarie?
9. Le principali tendenze della sensibilità sono confermate considerando soltanto le origini non potenzialmente esposte al limite dell'area di studio a 5 km/h?

### 1.5 Categorie di servizi

L'applicazione considera sei categorie di servizi urbani:

- Supermercati.
- Farmacie.
- Scuole.
- Aree verdi.
- Trasporto pubblico.
- Strutture sportive.

Tutte le categorie di servizi contribuiscono con lo stesso peso al calcolo dell'indice composito di accessibilità.

### 1.6 Principali funzionalità dell'applicazione

L'applicazione GIS comprende le seguenti funzionalità:

- Integrazione dei dati territoriali e demografici.
- Acquisizione e pre-elaborazione dei dati spaziali.
- Armonizzazione dei sistemi di riferimento delle coordinate.
- Validazione geometrica e topologica.
- Generazione delle origini della popolazione.
- Individuazione delle destinazioni associate ai servizi.
- Generazione delle aree di buffer.
- Aggregazione spaziale mediante operazioni di Dissolve.
- Intersezione spaziale mediante operazioni di Intersection.
- Calcolo delle distanze euclidee.
- Analisi della rete pedonale.
- Aggancio delle origini e delle destinazioni alla rete pedonale (Snapping).
- Calcolo dei cammini minimi.
- Costruzione della rete aumentata mediante nodi virtuali e suddivisione degli archi.
- Generazione di isocrone lineari cumulative a 5, 10 e 15 minuti.
- Valutazione dell'accessibilità ponderata sulla popolazione.
- Calcolo dell'indice composito di accessibilità.
- Produzione di cartografia tematica.
- Individuazione delle aree sottoservite.
- Confronto tra i modelli di accessibilità.
- Generazione di posizioni candidate dai nodi originali della rete coperti dal confine comunale.
- Costruzione della matrice di copertura reticolare origine-candidato e ottimizzazione MCLP non capacitiva.
- Confronto tra efficienza e equità lessicografica e allocazione della sola nuova domanda coperta.
- Ricalcolo degli indicatori di accessibilità per scenario di intervento.
- Analisi di sensibilità della velocità pedonale con rete, servizi e soglia invariati.
- Analisi della stabilità delle priorità e verifica di robustezza rispetto al limite dell'area di studio.

### 1.7 Risultati prodotti dall'applicazione

I principali risultati dell'applicazione comprendono:

- Mappe della densità abitativa.
- Mappe delle origini della popolazione.
- Mappe della distribuzione dei servizi urbani.
- Mappe della copertura territoriale dei servizi.
- Mappe della rete pedonale.
- Mappe delle isocrone reticolari e statistiche di copertura della rete orientata.
- Indicatori di accessibilità euclidea.
- Indicatori di accessibilità sulla rete pedonale.
- Mappe dei punteggi complessivi di accessibilità.
- Mappe delle aree prioritarie sottoservite.
- Statistiche sulla copertura demografica.
- Indicatori comparativi di accessibilità.
- Dodici scenari indipendenti di localizzazione di nuovi servizi (scuole e farmacie, due obiettivi, uno, due o tre nuovi servizi).
- Mappe delle localizzazioni selezionate e dei cambiamenti di copertura, indicatori dei benefici e dell'allocazione della domanda.
- Indicatori e mappe dell'accessibilità ai servizi esistenti a 3, 4 e 5 km/h.
- Mappe e statistiche di stabilità delle priorità, incremento del punteggio e potenziale esposizione al limite dell'area di studio.

### 1.8 Caratteristiche operative

| Caratteristica | Descrizione |
|---|---|
| Esecuzione dell'applicazione | Elaborazione analitica su richiesta |
| Scala geografica principale | Livello comunale e delle sezioni censuarie |
| Chiave principale di interrogazione spaziale | Identificativo della sezione censuaria |
| Chiavi secondarie di interrogazione | Categoria, identificativo del servizio, identificativo del candidato, scenario di localizzazione e configurazione di analisi (inclusa la velocità) |
| Elaborazione dei dati | Elaborazione in blocco (Batch Processing) |
| Frequenza di aggiornamento dei dati | Dipendente dalla disponibilità delle fonti |
| Requisiti relativi ai tempi di risposta | Nessun requisito di risposta in tempo reale definito |
| Utilizzo previsto | Valutazione dell'accessibilità e supporto alle decisioni |

### 1.9 Stato del progetto

L'analisi dell'accessibilità euclidea è stata implementata e validata.

L’analisi reticolare, la valutazione demografica e le isocrone sono state implementate e validate nei notebook 05 e 06.

L’analisi comparativa è stata completata e validata nel notebook 07. La localizzazione e allocazione dei servizi e l'analisi di sensibilità sono state completate e validate rispettivamente nei notebook 08 e 09. La documentazione metodologica è disponibile in [11_location_allocation.md](11_location_allocation.md) e [12_walking_speed_sensitivity.md](12_walking_speed_sensitivity.md).

L'applicazione rappresenta un prototipo accademico di supporto alle decisioni e non un sistema operativo di pianificazione comunale.

## 2. Elenco generale dei dati (Master Data List)

### 2.1 Introduzione

La Master Data List, ovvero l'elenco generale dei dati, identifica le entità, gli attributi e i corrispondenti oggetti spaziali necessari al funzionamento dell'applicazione GIS Urban15-Salerno.

Seguendo la metodologia di analisi dei requisiti di un GIS, le entità vengono classificate in entità spaziali ed entità convenzionali.

Le entità spaziali possiedono una rappresentazione geografica esplicita, mentre le entità convenzionali descrivono informazioni che non richiedono una geometria indipendente.

Le seguenti tabelle descrivono la struttura concettuale proposta per il GIS. I nomi degli attributi rappresentano sia campi già esistenti nei dataset sia attributi concettuali proposti.

### 2.2 Entità spaziali

| Entità | Attributi | Oggetto spaziale |
|---|---|---|
| Comune | municipality_id, name, area_km2, total_population, census_year | Multipoligono (MultiPolygon) |
| Area di studio | study_area_id, municipality_id, buffer_distance_m, area_km2 | Poligono / Multipoligono |
| Sezione censuaria | section_id, section_type, population, area_km2, population_density, census_year | Multipoligono (MultiPolygon) |
| Origine della popolazione | section_id, population, area_km2, pop_density, x_utm, y_utm | Punto (Point) |
| Servizio urbano | service_id, osm_element, osm_id, category, name, access, selection_status, selection_reason | Punto / Linea / Poligono e corrispondenti geometrie multipartite |
| Destinazione del servizio | destination_id, service_id, category, name, destination_method, original_geometry_type, entrance_id, x_utm, y_utm | Punto (Point) |
| Nodo pedonale | node_id, x_utm, y_utm, component_id, is_virtual | Punto (Point) |
| Arco pedonale | source_node_id, target_node_id, edge_key, length_m, travel_time_s, pedestrian_attributes, walking_speed_kmh, parent_u, parent_v, parent_key, is_split_segment | Linea (LineString) o geometria lineare equivalente |
| Buffer della destinazione | destination_id, analysis_id, radius_m, buffer_area_km2 | Poligono (Polygon) |
| Copertura per categoria | category, analysis_id, coverage_scope, covered_area_km2, uncovered_area_km2, coverage_pct | Poligono / Multipoligono |
| Segmento di isocrona reticolare | analysis_id, category_id, threshold_min, threshold_s, edge_u, edge_v, edge_key, segment_type, start_fraction, reachable_fraction, downstream_time_s, segment_start_time_s, modeled_length_m, geometry_length_m | Linea (LineString) |
| Posizione candidata | candidate_id, x_utm, y_utm, node_degree, is_isolated, connector_time_s | Punto (Point) |
| Nuovo servizio simulato | scenario_id, candidate_id, category, objective, facility_count, allocated_origins, allocated_population, allocated_priority_population, mean_travel_time_s, max_travel_time_s, x_utm, y_utm | Punto (Point) |

### 2.3 Entità convenzionali

| Entità | Attributi | Oggetto spaziale |
|---|---|---|
| Categoria di servizio | category_id, category_name, description | Nessuno |
| Configurazione di analisi | analysis_id, analysis_method, walking_speed_kmh, time_threshold_s, category_weights, processing_date, snapping_method | Nessuno |
| Valutazione dell'accessibilità | analysis_id, section_id, category, population, min_distance_m, min_time_s, reachable_15min, evaluation_status, service_id, destination_id | Nessuno |
| Accessibilità composita | analysis_id, section_id, accessibility_score, accessibility_index, accessibility_pct, missing_categories, accessibility_class, missing_service_categories, priority_area | Nessuno |
| Aggancio dell'origine | analysis_id, section_id, routing_node_id, connector_distance_m, connector_time_s, routing_x, routing_y, is_virtual, routing_component_id, snapping_status | Nessuno |
| Aggancio della destinazione | analysis_id, destination_id, routing_node_id, connector_distance_m, connector_time_s, routing_x, routing_y, is_virtual, routing_component_id, snapping_status | Nessuno |
| Scenario di localizzazione | scenario_id, category, objective, facility_count, baseline_analysis_id (concettuale), newly_covered_population, newly_covered_priority_population, scenario_coverage_pct, scenario_weighted_index_pct | Nessuno |
| Risultato dello scenario per origine | scenario_id, section_id, population, baseline_reachable, scenario_reachable, newly_covered, baseline_priority, scenario_score, baseline_min_time_s, scenario_min_time_s, nearest_new_candidate_id, allocated_candidate_id, min_time_to_new_service_s, scenario_index_pct, scenario_accessibility_class, coverage_change | Nessuno |

Il nuovo servizio simulato rappresenta una selezione del candidato in uno scenario, non un servizio OSM esistente. Il riferimento `baseline_analysis_id` identifica concettualmente la configurazione reticolare di base a 4 km/h; non è una colonna dei CSV di localizzazione.

Per la sensibilità si riutilizzano Configurazione di analisi, Valutazione dell'accessibilità e Accessibilità composita. La velocità distingue le configurazioni; `walking_speed_kmh` è esplicito nelle tabelle long di sensibilità. Distanza dal limite dell'area di studio, gruppo di esposizione, stabilità delle priorità e incrementi dei punteggi sono attributi derivati, non nuove entità autonome.

### 2.4 Dominio delle categorie di servizi

L'entità Categoria di servizio contiene sei identificativi di categoria ammessi.

| Identificativo della categoria | Descrizione |
|---|---|
| supermarkets | Supermercati e servizi di vendita alimentare classificati come supermercati |
| pharmacies | Farmacie |
| schools | Scuole |
| green_areas | Parchi e giardini selezionati |
| public_transport | Fermate, piattaforme e stazioni del trasporto pubblico selezionate |
| sports | Strutture sportive selezionate |

Tutte e sei le categorie possiedono lo stesso peso nell'attuale configurazione dell'analisi di accessibilità.

### 2.5 Fonti dei dati ed entità derivate

Le entità provengono da dataset geografici esterni oppure vengono generate attraverso operazioni analitiche eseguite dal GIS.

| Entità | Fonte o metodo di generazione |
|---|---|
| Comune | Dati territoriali ISTAT 2021 |
| Area di studio | Operazione di Buffer applicata al confine comunale |
| Sezione censuaria | Dati del censimento ISTAT 2021 |
| Origine della popolazione | Generazione di punti rappresentativi delle sezioni censuarie abitate |
| Servizio urbano | Acquisizione dei dati OpenStreetMap e selezione dei servizi |
| Destinazione del servizio | Punti originali, ingressi mappati, punti rappresentativi o punti medi delle geometrie lineari |
| Nodo pedonale | Rete OpenStreetMap e nodi virtuali ottenuti per proiezione sugli archi |
| Arco pedonale | Rete OpenStreetMap, ponderazione e suddivisione degli archi |
| Segmento di isocrona reticolare | Estrazione di porzioni orientate degli archi del grafo aumentato entro una soglia temporale |
| Buffer della destinazione | Operazione di Buffer applicata alle destinazioni dei servizi |
| Copertura per categoria | Operazioni di Dissolve e Intersection con il confine comunale |
| Categoria di servizio | Classificazione definita nel progetto |
| Configurazione di analisi | Parametri metodologici condivisi |
| Valutazione dell'accessibilità | Calcolo dell'accessibilità euclidea o sulla rete pedonale |
| Accessibilità composita | Aggregazione delle valutazioni di accessibilità per origine della popolazione |
| Aggancio dell'origine | Associazione spaziale tra le origini della popolazione e i nodi della rete pedonale |
| Aggancio della destinazione | Associazione spaziale tra le destinazioni dei servizi e i nodi della rete pedonale |
| Posizione candidata | Selezione con `covered_by` dei nodi originali della rete rispetto al confine comunale ISTAT |
| Scenario di localizzazione | Combinazione di categoria (scuole o farmacie), obiettivo e numero di nuovi servizi; soluzione MCLP sulla matrice di copertura |
| Nuovo servizio simulato | Selezione di un candidato nello scenario e aggregazione dei risultati di allocazione |
| Risultato dello scenario per origine | Ricalcolo dei tempi, della copertura e del punteggio per origine e scenario; allocazione della sola nuova domanda coperta |
| Valutazioni e indicatori di sensibilità (derivati) | Ricalcolo dei tempi dai costi reticolari di base, aggregazione per origine e confronto delle velocità; distanza dal limite dell'area di studio |

### 2.6 Sistema di riferimento spaziale

I dataset spaziali utilizzati per le analisi metriche di accessibilità sono rappresentati nel sistema di riferimento WGS 84 / UTM zona 33N (EPSG:32633).

Questo sistema di riferimento proiettato consente di effettuare calcoli di distanza, superficie e buffer utilizzando unità di misura metriche.

I dataset originali possono utilizzare sistemi di riferimento differenti e vengono armonizzati durante la fase di pre-elaborazione.

### 2.7 Riferimento temporale

I dati demografici e territoriali fanno riferimento al censimento ISTAT 2021.

I dati relativi ai servizi e alla rete pedonale di OpenStreetMap sono stati acquisiti o elaborati nel mese di dicembre 2026.

La data effettiva di aggiornamento dei dati OpenStreetMap recuperati attraverso la cache non è stata verificata in maniera indipendente.

È quindi necessario distinguere le date di riferimento delle fonti dalle date di elaborazione dei dati.

### 2.8 Informazioni derivate e materializzate

Alcune entità convenzionali possono essere associate a entità spaziali esistenti per generare dataset geografici tematici.

Ad esempio, l'entità Accessibilità composita è associata all'entità Origine della popolazione e può essere trasferita ai poligoni delle sezioni censuarie attraverso l'identificativo condiviso della sezione.

I layer geografici risultanti costituiscono rappresentazioni derivate delle informazioni di accessibilità e non entità indipendenti del mondo reale.

Analogamente, le aree prioritarie vengono derivate dai punteggi di accessibilità secondo il criterio di priorità definito nel progetto.

Le geometrie originali delle origini della popolazione, delle destinazioni dei servizi e delle sezioni censuarie vengono preservate.

I risultati di localizzazione per origine e scenario sono materializzati come punti e come poligoni censuari tramite `section_id`. I poligoni conservano anche le sezioni escluse dall'analisi. I nuovi servizi simulati assumono la geometria dei candidati selezionati. Le rappresentazioni spaziali della sensibilità conservano una geometria per sezione, con gli attributi delle tre velocità in forma wide; non rappresentano nuove entità territoriali. Le matrici di copertura, i riepiloghi aggregati e le viste comparative sono strutture analitiche o materializzazioni derivate.

### 2.9 Stato dell'implementazione

I dataset territoriali, demografici, relativi ai servizi e all'accessibilità euclidea sono stati implementati e validati.

Anche il dataset della rete pedonale è stato costruito e validato.

L’aggancio, la valutazione reticolare, le isocrone e il confronto tra modelli sono implementati e validati.

I nomi concettuali sono armonizzati con i dati esportati: node_id corrisponde all’identificativo del nodo del grafo, source_node_id, target_node_id, edge_key a u, v, key; category_id a category. I costi length_m e travel_time_s corrispondono a length e travel_time del grafo. snapping_method e snapping_status sono attributi concettuali, non colonne esportate. Le chiavi degli archi valgono nel rispettivo grafo: il modello rappresenta il grafo aumentato come rete analitica principale, mentre il grafo originale è conservato separatamente come fonte e riferimento di sensibilità. I riferimenti parent_u, parent_v, parent_key riguardano il grafo originale, non necessariamente archi ancora presenti nel grafo aumentato.

L'entità Configurazione di analisi introduce un identificativo concettuale dell'analisi per distinguere i differenti metodi analitici e le eventuali configurazioni future.

Tale identificativo non costituisce una colonna aggiuntiva nello schema a nove colonne attualmente concordato per i file CSV di accessibilità.

La Master Data List comprende anche le entità introdotte per la localizzazione e allocazione e le informazioni derivate dell'analisi di sensibilità. Le nuove entità rappresentano 5.561 candidati, 12 scenari, 24 selezioni scenario-candidato (10 localizzazioni distinte nell'esecuzione documentata) e 12.804 risultati scenario-origine. Le valutazioni di sensibilità sono 19.206 e i relativi punteggi 3.201; essi estendono le configurazioni analitiche esistenti, senza duplicare le entità territoriali.

## 3. Identificativi delle entità, relazioni e cardinalità

### 3.1 Identificazione delle entità

Ogni entità è associata a un identificativo univoco oppure a una combinazione di identificativi.

Tali identificativi consentono l'identificazione delle entità, l'integrazione degli attributi, il mantenimento dell'integrità referenziale e il confronto tra differenti modelli analitici.

I seguenti identificativi rappresentano le chiavi logiche proposte per le entità concettuali.

| Entità | Identificativo |
|---|---|
| Comune | municipality_id |
| Area di studio | study_area_id |
| Sezione censuaria | section_id |
| Origine della popolazione | section_id |
| Servizio urbano | service_id |
| Destinazione del servizio | destination_id |
| Categoria di servizio | category_id |
| Nodo pedonale | node_id |
| Arco pedonale | source_node_id, target_node_id, edge_key |
| Configurazione di analisi | analysis_id |
| Buffer della destinazione | analysis_id, destination_id |
| Copertura per categoria | analysis_id, category_id, coverage_scope |
| Valutazione dell'accessibilità | analysis_id, section_id, category_id |
| Accessibilità composita | analysis_id, section_id |
| Aggancio dell'origine | analysis_id, section_id |
| Aggancio della destinazione | analysis_id, destination_id |
| Segmento di isocrona reticolare | analysis_id, category_id, threshold_min, edge_u, edge_v, edge_key |
| Posizione candidata | candidate_id |
| Scenario di localizzazione | scenario_id |
| Nuovo servizio simulato | scenario_id, candidate_id |
| Risultato dello scenario per origine | scenario_id, section_id |

Per la sensibilità, gli identificativi fisici delle valutazioni e dei punteggi sono rispettivamente (`section_id`, `category`, `walking_speed_kmh`) e (`section_id`, `walking_speed_kmh`), equivalenti alle chiavi concettuali che impiegano la configurazione di analisi nel perimetro di questa elaborazione.

Gli identificativi composti sono necessari quando un singolo attributo non è sufficiente a identificare univocamente un'istanza dell'entità.

L'identificativo dell'arco pedonale include una chiave dell'arco che consente di distinguere gli archi orientati paralleli che collegano la stessa coppia di nodi della rete.

L'identificativo concettuale analysis_id distingue le differenti configurazioni analitiche e non rappresenta un campo aggiuntivo nei file CSV di accessibilità attualmente condivisi.

### 3.2 Cardinalità delle relazioni

Le relazioni descrivono le associazioni tra le entità presenti nel GIS.

Le cardinalità minime e massime specificano il numero di istanze della relazione alle quali ciascuna istanza di un'entità può partecipare.

Le seguenti relazioni descrivono la struttura concettuale proposta per Urban15-Salerno.

| Entità A | Relazione | Cardinalità A | Cardinalità B | Entità B |
|---|---|---|---|---|
| Comune | Possiede | (1,N) | (1,1) | Area di studio |
| Comune | Contiene | (1,N) | (1,1) | Sezione censuaria |
| Sezione censuaria | È rappresentata da | (0,1) | (1,1) | Origine della popolazione |
| Categoria di servizio | Classifica | (0,N) | (1,1) | Servizio urbano |
| Servizio urbano | Possiede | (0,N) | (1,1) | Destinazione del servizio |
| Area di studio | Include | (0,N) | (1,1) | Destinazione del servizio |
| Nodo pedonale | È il nodo sorgente di | (0,N) | (1,1) | Arco pedonale |
| Nodo pedonale | È il nodo di arrivo di | (0,N) | (1,1) | Arco pedonale |
| Origine della popolazione | Possiede valutazioni | (0,N) | (1,1) | Valutazione dell'accessibilità |
| Categoria di servizio | È valutata in | (0,N) | (1,1) | Valutazione dell'accessibilità |
| Configurazione di analisi | Produce valutazioni | (0,N) | (1,1) | Valutazione dell'accessibilità |
| Destinazione del servizio | È selezionata in | (0,N) | (0,1) | Valutazione dell'accessibilità |
| Origine della popolazione | Possiede risultati compositi | (0,N) | (1,1) | Accessibilità composita |
| Configurazione di analisi | Produce risultati compositi | (0,N) | (1,1) | Accessibilità composita |
| Origine della popolazione | Possiede risultati di aggancio | (0,N) | (1,1) | Aggancio dell'origine |
| Destinazione del servizio | Possiede risultati di aggancio | (0,N) | (1,1) | Aggancio della destinazione |
| Nodo pedonale | È associato a | (0,N) | (0,1) | Aggancio dell'origine |
| Nodo pedonale | È associato a | (0,N) | (0,1) | Aggancio della destinazione |
| Destinazione del servizio | Genera | (0,N) | (1,1) | Buffer della destinazione |
| Categoria di servizio | Possiede geometrie di copertura | (0,N) | (1,1) | Copertura per categoria |
| Configurazione di analisi | Genera buffer | (0,N) | (1,1) | Buffer della destinazione |
| Configurazione di analisi | Genera coperture | (0,N) | (1,1) | Copertura per categoria |
| Configurazione di analisi | Produce risultati di aggancio | (0,N) | (1,1) | Aggancio dell'origine |
| Configurazione di analisi | Produce risultati di aggancio | (0,N) | (1,1) | Aggancio della destinazione |
| Configurazione di analisi | Genera | (0,N) | (1,1) | Segmento di isocrona reticolare |
| Categoria di servizio | Classifica | (0,N) | (1,1) | Segmento di isocrona reticolare |
| Arco pedonale | È origine di | (0,N) | (1,1) | Segmento di isocrona reticolare |
| Nodo pedonale | Costituisce la posizione di | (0,1) | (1,1) | Posizione candidata |
| Comune | Copre geometricamente | (0,N) | (1,1) | Posizione candidata |
| Categoria di servizio | Classifica | (0,N) | (1,1) | Scenario di localizzazione |
| Configurazione di analisi | Costituisce la base di | (0,N) | (1,1) | Scenario di localizzazione |
| Scenario di localizzazione | Seleziona | (1,N) | (1,1) | Nuovo servizio simulato |
| Posizione candidata | È selezionata come | (0,N) | (1,1) | Nuovo servizio simulato |
| Scenario di localizzazione | Produce | (1,N) | (1,1) | Risultato dello scenario per origine |
| Origine della popolazione | Possiede | (0,N) | (1,1) | Risultato dello scenario per origine |
| Nuovo servizio simulato | È il nuovo servizio più vicino raggiungibile nel grafo per | (0,N) | (0,1) | Risultato dello scenario per origine |
| Nuovo servizio simulato | Riceve nuova domanda da | (0,N) | (0,1) | Risultato dello scenario per origine |

Le cardinalità descrivono il modello concettuale generale, che supporta molteplici configurazioni di analisi.

L'implementazione attuale utilizza una sola area di studio estesa e un insieme condiviso di origini della popolazione e destinazioni dei servizi.

### 3.3 Relazione tra sezione censuaria e origine della popolazione

Ogni sezione censuaria abitata e localizzabile è associata esattamente a un'origine rappresentativa della popolazione.

Le sezioni censuarie disabitate e le sezioni fittizie non localizzabili non generano origini della popolazione.

Ogni origine della popolazione deve essere associata esattamente a una sezione censuaria.

La relazione presenta quindi una partecipazione facoltativa dal lato della sezione censuaria e una partecipazione obbligatoria dal lato dell'origine della popolazione.

Il dataset attuale contiene 1.378 sezioni censuarie e 1.067 origini della popolazione.

### 3.4 Relazione tra servizio urbano e destinazione del servizio

Un servizio urbano può essere associato a molteplici punti di destinazione.

Una destinazione può rappresentare:

- Una geometria puntuale originale.
- Un ingresso mappato.
- Un punto rappresentativo di un poligono.
- Il punto medio di una geometria lineare.

Ogni destinazione appartiene esattamente a un servizio urbano.

I servizi esclusi dall'analisi di accessibilità possono non possedere alcuna destinazione associata nel modello analitico.

Per i servizi selezionati è richiesta almeno una destinazione valida.

Il dataset analitico attuale contiene 370 servizi urbani selezionati e 397 punti di destinazione.

### 3.5 Relazioni della rete pedonale

La rete pedonale è rappresentata come un grafo orientato composto da nodi e archi.

Ogni arco orientato possiede esattamente un nodo sorgente e un nodo di arrivo.

Un nodo può essere associato a molteplici archi entranti e uscenti.

La presenza di nodi isolati è ammessa nel dataset della rete pedonale e tali nodi non devono essere automaticamente eliminati dalla rappresentazione concettuale.

Il modello di rete supporta archi paralleli, componenti disconnesse e una connettività dipendente dalla direzione di percorrenza. Il grafo originale contiene 6.623 nodi e 17.894 archi orientati; quello aumentato contiene 7.995 nodi e 20.638 archi, compresi 1.372 nodi virtuali. La suddivisione conserva lunghezze e costi dei singoli archi originali. I nodi virtuali non rappresentano nuove intersezioni fisiche.

### 3.6 Valutazione dell'accessibilità come entità associativa

L'entità Valutazione dell'accessibilità rappresenta l'associazione tra le entità Origine della popolazione, Categoria di servizio e Configurazione di analisi.

Per ogni configurazione di analisi completata, ciascuna origine della popolazione riceve esattamente una valutazione per ognuna delle sei categorie di servizi.

Ogni valutazione può fare riferimento a una destinazione selezionata e al corrispondente servizio urbano.

Tale riferimento è facoltativo per supportare i casi di non raggiungibilità (unreachable) e di impossibilità di valutazione (not_evaluable).

La combinazione degli attributi analysis_id, section_id e category_id identifica univocamente una valutazione dell'accessibilità.

Per il modello euclideo attuale:

- Origini della popolazione: 1.067.
- Categorie di servizi: 6.
- Valutazioni dell'accessibilità: 6.402.

Il modello basato sulla rete pedonale adotta la stessa struttura origine-categoria.

Per i due modelli principali sono disponibili 12.804 valutazioni complessive, integrate in 6.402 coppie origine-categoria. Il modello nearest-node di sensibilità costituisce una configurazione separata.

### 3.7 Relazione dell'accessibilità composita

L'entità Accessibilità composita sintetizza le valutazioni dell'accessibilità relative alle singole categorie associate a un'origine della popolazione, considerando una specifica configurazione di analisi.

Per ogni configurazione di analisi completata, a ciascuna origine della popolazione è associato al massimo un risultato composito di accessibilità.

Il punteggio di accessibilità viene derivato dal numero di categorie di servizi raggiungibili.

Le valutazioni incomplete non devono essere automaticamente classificate come categorie non accessibili.

Se una categoria non è valutabile, il punteggio completo e l’indice rimangono mancanti. Nelle elaborazioni attuali tutte le 1.067 origini sono valutate per le sei categorie.

### 3.8 Relazioni di aggancio alla rete pedonale (Snapping)

Le entità Aggancio dell'origine e Aggancio della destinazione associano rispettivamente le origini della popolazione e le destinazioni dei servizi ai nodi della rete pedonale.

Ogni risultato di aggancio fa riferimento a un elemento spaziale di input e a una configurazione di analisi.

Un risultato di aggancio valido identifica un corrispondente nodo della rete.

Un risultato di aggancio non riuscito o non affidabile può non possedere alcuna associazione valida con un nodo della rete.

Più origini o destinazioni possono essere associate allo stesso nodo della rete pedonale.

La distanza di aggancio e il tempo di collegamento stimato vengono conservati per supportare il calcolo dell'accessibilità sulla rete.

Il metodo principale proietta i punti sull’arco più vicino, riutilizza i nodi agli estremi e crea nodi virtuali per le posizioni interne distinte. I punti originali rimangono invariati. I connettori rettilinei sono inclusi nei costi di accesso; non costituiscono percorsi verificati sul campo. Il nearest-node resta il riferimento di sensibilità.

### 3.9 Relazioni delle coperture spaziali derivate

L'entità Buffer della destinazione rappresenta la geometria di copertura teorica generata a partire da una destinazione di servizio, considerando una specifica configurazione di analisi euclidea.

La configurazione attuale genera un buffer circolare per ogni destinazione.

L'entità Copertura per categoria rappresenta l'unione dei buffer delle destinazioni associate a una determinata categoria di servizio.

Il modello distingue tra la copertura complessiva della categoria, non limitata al territorio comunale, e la copertura ottenuta mediante intersezione con il confine comunale.

L'analisi euclidea attuale comprende:

- 397 buffer individuali delle destinazioni.
- 6 geometrie di copertura aggregate per categoria mediante Dissolve.
- 6 geometrie di copertura limitate al territorio comunale.

### 3.9.1 Segmenti di isocrona reticolare

Ogni segmento appartiene a una configurazione reticolare, a una categoria e a un arco orientato del grafo aumentato. Per ciascuna combinazione arco-categoria-soglia è esportato al massimo un segmento di lunghezza positiva. Le soglie cumulative sono 300, 600 e 900 secondi. Il dataset contiene 182.833 record per 18 combinazioni categoria-soglia. Il tempo verso il servizio include il connettore della destinazione, ma non quello dell’origine demografica. I segmenti sono porzioni lineari e non poligoni di copertura né nuovi archi del grafo. Le direzioni opposte sono distinte.

### 3.9.2 Localizzazione e allocazione dei servizi

Ogni candidato coincide con un nodo originale della rete coperto dal Comune; i nodi virtuali non sono ammessi come candidati. `candidate_id` corrisponde all'identificativo del nodo originale, preservato nella rete aumentata. Un candidato può essere selezionato in più scenari indipendenti oppure in nessuno. Ogni scenario riguarda una sola categoria, un solo obiettivo (`efficiency` o `equity`) e un numero di nuovi servizi pari a 1, 2 o 3. Il numero di selezioni è esattamente `facility_count`.

Ogni scenario produce un risultato per ciascuna delle 1.067 origini. Il nuovo servizio più vicino, se raggiungibile attraverso il grafo (anche oltre 900 secondi), è individuato da `nearest_new_candidate_id`; l'allocazione della sola nuova domanda coperta è individuata da `allocated_candidate_id`, nullo negli altri casi. Entrambi i riferimenti, quando valorizzati, identificano una selezione dello stesso scenario mediante la coppia (`scenario_id`, `candidate_id`).

Il criterio di priorità durante l'ottimizzazione è quello della situazione reticolare iniziale, con punteggio non superiore a due. Le soluzioni non costituiscono nuovi servizi realmente esistenti e non alterano il grafo o il dataset OSM. La matrice origine-candidato è una struttura analitica sparsa, non un nuovo archivio relazionale esportato.

### 3.9.3 Analisi di sensibilità

Le tre configurazioni reticolari differiscono per la velocità uniforme (3, 4 e 5 km/h), ma condividono la rete, gli agganci, le origini, le destinazioni, le categorie e la soglia inclusiva di 900 secondi. I costi temporali, incluso il contributo dei connettori, sono ricalcolati dai tempi di base a 4 km/h; non sono rigenerate le isocrone né riottimizzate le localizzazioni. L'analisi a 4 km/h coincide con il riferimento reticolare. Per ogni configurazione sono presenti 6.402 valutazioni origine-categoria e 1.067 risultati compositi.

La distanza di ciascuna origine dal limite dell'area di studio permette di distinguere il sottoinsieme interno (almeno 1.250 m) dalle origini potenzialmente esposte nello scenario a 5 km/h. Il gruppo è mantenuto fisso nei tre scenari; non è una misura dell'errore effettivo. Gli attributi wide di sensibilità sono derivati mediante associazioni tra risultati della stessa origine a velocità diverse.

### 3.10 Vincoli di integrità referenziale

Devono essere rispettati i seguenti vincoli di integrità:

1. Gli identificativi delle sezioni censuarie devono essere univoci.
2. Ogni origine della popolazione deve fare riferimento a una sezione censuaria esistente.
3. Ogni destinazione deve fare riferimento a un servizio urbano esistente.
4. Ogni servizio urbano deve appartenere a una categoria di servizio ammessa.
5. Ogni arco pedonale deve fare riferimento a nodi sorgente e di arrivo esistenti.
6. Ogni valutazione dell'accessibilità deve fare riferimento a un'origine, a una categoria e a una configurazione di analisi esistenti.
7. Le combinazioni origine-categoria devono essere univoche all'interno di ciascuna configurazione di analisi.
8. Quando è disponibile una destinazione selezionata, la relativa categoria e l'identificativo del servizio devono essere coerenti con la valutazione dell'accessibilità.
9. I risultati dell'accessibilità composita devono essere coerenti con le valutazioni delle singole categorie da cui derivano.
10. Le informazioni mancanti e non valutabili devono rimanere distinguibili dal valore numerico zero e dagli esiti negativi delle valutazioni di accessibilità.
11. Ogni risultato di aggancio valido deve fare riferimento a un nodo esistente della rete pedonale.
12. La popolazione rappresentata dalle origini deve rimanere coerente con la popolazione censuaria idonea all'analisi.

13. Ogni segmento di isocrona deve riferirsi a un arco del grafo aumentato e a una categoria esistente; la frazione raggiungibile è maggiore di zero e non superiore a uno, e non diminuisce al crescere della soglia.

14. Ogni posizione candidata deve riferirsi a un nodo originale esistente, non virtuale, coperto dal confine comunale.
15. Le coppie scenario-candidato e scenario-origine devono essere univoche; ogni scenario deve selezionare esattamente `facility_count` candidati e produrre 1.067 risultati per origine.
16. Gli identificativi di candidato più vicino e allocato, quando valorizzati, devono riferirsi a un candidato selezionato nello stesso scenario; soltanto le origini nuove beneficiarie sono allocate e ciascuna a un solo nuovo servizio.
17. La copertura dopo l'intervento non può diminuire rispetto alla situazione iniziale; le nuove coperture e i benefici prioritari sono calcolati senza duplicare la popolazione all'interno dello scenario.
18. Le valutazioni e i punteggi della sensibilità devono essere univoci per le rispettive chiavi composte; l'accessibilità a 4 km/h coincide con il riferimento e lo score non diminuisce all'aumentare della velocità nel modello a dati fissi.

### 3.11 Considerazioni sull'implementazione

Le relazioni concettuali proposte descrivono l'organizzazione logica delle informazioni all'interno del GIS.

L'implementazione attuale utilizza dataset in formato GeoPackage, tabelle CSV e notebook di analisi, anziché un unico database relazionale centralizzato.

Di conseguenza, diverse relazioni e diversi vincoli di integrità vengono garantiti attraverso procedure di validazione implementate in Python, anziché mediante vincoli di chiave esterna definiti a livello di database.

Alcuni identificativi e alcune relazioni concettuali sono stati proposti per consentire future estensioni del sistema e non sono materializzati come tabelle indipendenti del database.

Il modello integra le analisi reticolari, comparative, di localizzazione e allocazione e di sensibilità. Le chiavi e i vincoli proposti descrivono l'organizzazione logica; non implicano l'esistenza di chiavi esterne SQL fisicamente dichiarate nei file esportati.

## 4. Relazioni spaziali e topologiche

### 4.1 Introduzione

La progettazione concettuale di un Sistema Informativo Geografico richiede la rappresentazione sia delle relazioni convenzionali tra entità sia delle relazioni derivanti dalla loro posizione e struttura geografica.

Seguendo la metodologia del modello entità-relazione esteso illustrata nel corso, le relazioni vengono suddivise in tre tipologie:

- Relazioni convenzionali di database.
- Relazioni spaziali definite mediante la topologia.
- Relazioni spaziali definite mediante le coordinate e le relative operazioni spaziali.

Questa distinzione consente di rappresentare non soltanto le associazioni logiche tra le informazioni, ma anche le operazioni geografiche necessarie al funzionamento dell'applicazione GIS.

### 4.2 Simbologia del modello entità-relazione esteso

| Tipologia di relazione | Simbolo | Significato |
|---|---|---|
| Convenzionale | Rombo | Associazione tradizionale tra entità |
| Spaziale topologica | Esagono allungato | Connettività e contiguità |
| Spaziale basata sulle coordinate | Doppio esagono allungato | Coincidenza, contenimento e prossimità |

La simbologia adottata nel diagramma concettuale segue la metodologia presentata nella dispensa del corso "Il ciclo di vita di un GIS".

### 4.3 Relazioni convenzionali

Le relazioni convenzionali rappresentano associazioni logiche tra entità che non richiedono necessariamente l'esecuzione di operazioni spaziali.

Nel progetto Urban15-Salerno, tali relazioni vengono generalmente gestite attraverso identificativi condivisi e operazioni di unione attributiva.

| Entità A | Relazione | Entità B |
|---|---|---|
| Comune | Possiede | Area di studio |
| Categoria di servizio | Classifica | Servizio urbano |
| Servizio urbano | Possiede | Destinazione del servizio |
| Sezione censuaria | È rappresentata da | Origine della popolazione |
| Origine della popolazione | Possiede valutazioni | Valutazione dell'accessibilità |
| Categoria di servizio | È valutata in | Valutazione dell'accessibilità |
| Configurazione di analisi | Produce | Valutazione dell'accessibilità |
| Destinazione del servizio | È selezionata in | Valutazione dell'accessibilità |
| Origine della popolazione | Possiede risultati compositi | Accessibilità composita |
| Configurazione di analisi | Produce | Accessibilità composita |
| Categoria di servizio | Classifica | Scenario di localizzazione |
| Configurazione di analisi | Costituisce la base di | Scenario di localizzazione |
| Nodo pedonale | Identifica | Posizione candidata |
| Scenario di localizzazione | Seleziona | Nuovo servizio simulato |
| Posizione candidata | È selezionata come | Nuovo servizio simulato |
| Scenario di localizzazione | Produce | Risultato dello scenario per origine |
| Origine della popolazione | Possiede | Risultato dello scenario per origine |
| Nuovo servizio simulato | È il nuovo servizio più vicino o riceve nuova domanda da | Risultato dello scenario per origine |

Una relazione convenzionale può essere accompagnata da un ulteriore vincolo spaziale.

Ad esempio, l'associazione tra una sezione censuaria e la relativa origine della popolazione è definita attraverso l'identificativo condiviso della sezione. Contemporaneamente, deve essere rispettato il vincolo geografico secondo cui l'origine si trova all'interno della relativa geometria censuaria.

### 4.4 Relazioni spaziali topologiche

Le relazioni spaziali topologiche descrivono proprietà relative alla struttura e ai collegamenti degli oggetti geografici.

Nel modello concettuale vengono considerate principalmente la connettività e la contiguità.

#### 4.4.1 Connettività della rete pedonale

La rete pedonale viene rappresentata mediante una struttura nodo-arco.

Ogni arco orientato collega un nodo sorgente a un nodo di arrivo.

| Entità A | Relazione topologica | Entità B |
|---|---|---|
| Nodo pedonale | È connesso come sorgente a | Arco pedonale |
| Nodo pedonale | È connesso come destinazione a | Arco pedonale |

La connettività viene codificata attraverso gli identificativi dei nodi associati agli archi.

Questa struttura consente di rappresentare:

- Collegamenti tra nodi.
- Archi entranti e uscenti.
- Archi orientati.
- Archi paralleli.
- Componenti connesse e disconnesse.
- Nodi isolati.

La connettività costituisce il presupposto per il calcolo dei cammini minimi e per la valutazione dell'accessibilità sulla rete pedonale.

La semplice intersezione geometrica tra due archi non implica necessariamente una connessione nella rete. La connessione deve essere determinata attraverso la struttura del grafo.

#### 4.4.2 Contiguità tra sezioni censuarie

La contiguità descrive l'adiacenza spaziale tra sezioni censuarie che condividono una porzione del proprio confine.

| Entità A | Relazione topologica | Entità B |
|---|---|---|
| Sezione censuaria | È contigua a | Sezione censuaria |

La relazione di contiguità potrebbe essere utilizzata per individuare raggruppamenti territoriali di sezioni caratterizzate da bassi livelli di accessibilità.

Tale informazione potrebbe supportare l'identificazione di aree prioritarie territorialmente omogenee.

Nell'implementazione attuale non è stata costruita una struttura topologica arco-poligono né una matrice di adiacenza delle sezioni censuarie.

La contiguità rappresenta pertanto una possibile estensione del modello e non una funzionalità già implementata.

### 4.5 Relazioni spaziali basate sulle coordinate

Le relazioni spaziali basate sulle coordinate vengono determinate attraverso la posizione geografica degli oggetti e le relative operazioni spaziali.

Nel progetto assumono particolare importanza il contenimento, la prossimità e la sovrapposizione spaziale.

#### 4.5.1 Contenimento

Il contenimento consente di verificare la posizione di un oggetto geografico rispetto a una geometria areale.

| Entità A | Relazione spaziale | Entità B |
|---|---|---|
| Comune | Contiene | Sezione censuaria |
| Comune | Contiene | Origine della popolazione |
| Sezione censuaria | Contiene | Origine della popolazione |
| Area di studio | Comprende | Comune |
| Area di studio | Comprende | Origine della popolazione |
| Area di studio | Comprende | Destinazione del servizio |
| Comune | Copre (confine incluso) | Posizione candidata |

Ogni origine della popolazione deve trovarsi all'interno della propria sezione censuaria e del territorio comunale.

Le destinazioni dei servizi devono essere comprese nell'area di studio estesa.

L'estensione dell'area di studio consente di considerare anche servizi situati al di fuori del confine amministrativo comunale.

Questi vincoli vengono verificati mediante operazioni spaziali di contenimento e copertura geometrica. Per i candidati si utilizza `covered_by`, che include anche l'eventuale coincidenza con il confine comunale. I cammini verso i candidati possono attraversare la rete esterna al Comune entro l'area acquisita.

#### 4.5.2 Prossimità

La prossimità descrive la distanza tra due o più oggetti geografici.

| Entità A | Relazione spaziale | Entità B |
|---|---|---|
| Origine della popolazione | È in prossimità di | Destinazione del servizio |
| Origine della popolazione | È associata spazialmente a | Nodo pedonale |
| Destinazione del servizio | È associata spazialmente a | Nodo pedonale |

La relazione di prossimità tra origini e destinazioni costituisce la base dell'analisi euclidea.

Le distanze vengono calcolate utilizzando le coordinate metriche delle geometrie puntuali nel sistema di riferimento EPSG:32633.

Una destinazione viene considerata raggiungibile secondo il modello euclideo quando la distanza non supera i 1.000 metri, equivalenti a 15 minuti di percorrenza a una velocità costante di 4 km/h.

La prossimità viene utilizzata anche nelle operazioni di aggancio delle origini e delle destinazioni alla rete pedonale.

L'aggancio spaziale a un nodo della rete non garantisce automaticamente la disponibilità di un collegamento pedonale reale. La validità dell'associazione deve essere valutata attraverso i criteri metodologici dell'analisi di rete.

#### 4.5.3 Coincidenza parziale e sovrapposizione spaziale

La coincidenza spaziale può essere completa oppure parziale.

Nel progetto, le operazioni di sovrapposizione consentono di determinare le porzioni di territorio interessate dalle coperture teoriche dei servizi.

| Entità A | Relazione spaziale | Entità B |
|---|---|---|
| Copertura per categoria | Si sovrappone a | Comune |
| Buffer della destinazione | Può sovrapporsi a | Buffer della destinazione |

Le sovrapposizioni tra buffer appartenenti alla stessa categoria vengono aggregate mediante l'operazione di Dissolve.

Successivamente, le geometrie aggregate vengono intersecate con il confine comunale mediante l'operazione di Intersection.

Questa elaborazione permette di determinare la superficie del territorio comunale teoricamente accessibile per ciascuna categoria di servizi.

Le sovrapposizioni tra coperture appartenenti a categorie differenti sono ammesse, poiché ciascuna categoria rappresenta una dimensione distinta dell'accessibilità urbana.

### 4.6 Relazioni spaziali derivate e operazioni GIS

Le geometrie derivate vengono prodotte mediante operazioni spaziali eseguite sui dataset di origine.

| Entità di origine | Operazione GIS | Entità risultante |
|---|---|---|
| Comune | Buffer di 1.000 metri | Area di studio |
| Sezione censuaria abitata e localizzabile | Generazione del punto rappresentativo | Origine della popolazione |
| Servizio urbano | Selezione dell'ingresso o generazione del punto rappresentativo | Destinazione del servizio |
| Destinazione del servizio | Buffer di 1.000 metri | Buffer della destinazione |
| Buffer delle destinazioni | Dissolve per categoria | Copertura complessiva per categoria |
| Copertura complessiva e Comune | Intersection | Copertura comunale per categoria |
| Origini e destinazioni | Calcolo delle distanze euclidee | Valutazione dell'accessibilità euclidea |
| Origini, destinazioni e archi pedonali | Proiezione nearest-edge, nodi virtuali e aggancio | Risultati di aggancio e rete aumentata |
| Rete pedonale e risultati di aggancio | Calcolo dei cammini minimi | Valutazione dell'accessibilità sulla rete |
| Archi orientati della rete aumentata | Estrazione di porzioni raggiungibili per categoria e soglia | Segmenti di isocrona reticolare |
| Nodi originali della rete e confine comunale | Selezione mediante `covered_by` | Posizioni candidate |
| Origini, agganci e candidati | Cammini minimi orientati e verifica della soglia | Matrice di copertura reticolare |
| Matrice di copertura e domanda incrementale | Ottimizzazione MCLP e allocazione | Selezioni e risultati per scenario |
| Origini e limite dell'area di studio | Distanza minima geometrica dal limite | Gruppo di potenziale esposizione |
| Valutazioni reticolari di base | Ricalcolo proporzionale dei tempi a velocità diverse | Valutazioni di sensibilità |

Le operazioni spaziali descrivono il processo di generazione delle informazioni derivate e non costituiscono necessariamente relazioni autonome da memorizzare nel database.

### 4.7 Vincoli di integrità spaziale

Il modello concettuale prevede i seguenti vincoli di integrità spaziale:

1. Le geometrie utilizzate nelle analisi devono essere valide, non vuote e non mancanti.
2. I dataset utilizzati nelle elaborazioni metriche devono adottare un sistema di riferimento spaziale coerente.
3. Ogni origine della popolazione deve essere contenuta nella propria sezione censuaria.
4. Ogni origine della popolazione deve essere contenuta nel territorio comunale.
5. Le destinazioni selezionate devono essere comprese nell'area di studio estesa.
6. Ogni arco pedonale deve riferirsi a nodi sorgente e di arrivo esistenti.
7. Le coperture aggregate per categoria devono rappresentare l'unione geometrica dei buffer appartenenti alla medesima categoria.
8. Le coperture comunali devono essere comprese nel confine amministrativo del Comune.
9. La superficie coperta da ciascuna categoria non deve superare la superficie comunale.
10. Le distanze e i tempi di percorrenza validi devono essere finiti e non negativi.
11. Le sezioni censuarie disabitate o non localizzabili non devono generare origini della popolazione.
12. I risultati di accessibilità non valutabili devono essere distinti dai risultati di mancata accessibilità.
13. I candidati devono coincidere con nodi originali coperti dal Comune; le geometrie dei servizi simulati coincidono con quelle dei candidati selezionati.
14. I layer di scenario e di sensibilità devono preservare le geometrie delle origini e delle sezioni; le sezioni non valutate conservano gli indicatori numerici mancanti.
15. Il sottoinsieme interno della sensibilità è definito dalla distanza minima dal limite dell'area di studio di almeno 1.250 m. La classificazione non garantisce la completezza dei dati OSM né quantifica l'errore di troncamento.

La presenza di geometrie valide non garantisce automaticamente la correttezza semantica delle informazioni geografiche.

È pertanto necessario integrare la validazione geometrica con controlli attributivi, demografici e metodologici.

### 4.8 Implementazione delle relazioni spaziali

Le relazioni convenzionali vengono implementate principalmente attraverso identificativi condivisi e operazioni di unione attributiva.

Le relazioni di contenimento, prossimità e sovrapposizione vengono determinate mediante operazioni sulle geometrie e sulle coordinate.

La connettività della rete pedonale viene rappresentata attraverso la struttura del grafo e gli identificativi dei nodi e degli archi.

L'implementazione attuale utilizza geometrie vettoriali, dataset GeoPackage e procedure analitiche sviluppate in Python.

Non tutte le relazioni concettuali sono materializzate come strutture indipendenti all'interno del database.

### 4.9 Stato di implementazione delle relazioni

| Relazione o operazione | Stato |
|---|---|
| Associazioni convenzionali tramite identificativi | Implementata |
| Contenimento delle origini nelle sezioni censuarie | Implementata e validata |
| Contenimento delle destinazioni nell'area di studio | Implementata e validata |
| Prossimità euclidea tra origini e destinazioni | Implementata e validata |
| Sovrapposizione e aggregazione dei buffer | Implementata e validata |
| Intersezione delle coperture con il Comune | Implementata e validata |
| Connettività della rete pedonale | Implementata nella costruzione del grafo |
| Aggancio delle origini e delle destinazioni alla rete | Implementata e validata |
| Calcolo dei cammini minimi | Implementata e validata |
| Contiguità tra sezioni censuarie | Possibile estensione futura |
| Selezione geometrica dei candidati | Implementata e validata |
| Copertura reticolare origine-candidato, MCLP e allocazione | Implementata e validata |
| Integrazione spaziale degli scenari | Implementata e validata |
| Ricalcolo dei tempi e indicatori di sensibilità | Implementata e validata |
| Distanza dal limite dell'area di studio e sottoinsieme interno | Implementata e validata |

La distinzione tra relazioni implementate e possibili estensioni consente di mantenere il modello concettuale coerente con lo stato effettivo del progetto.

### 4.10 Riferimenti metodologici

- Materiale didattico del corso: "Il ciclo di vita di un GIS".
- Modello geografico dei dati.
- Modello entità-relazione esteso.
- Relazioni spaziali definite mediante topologia e coordinate.
- Documentazione metodologica del progetto Urban15-Salerno.

## 5. Diagramma E-R geografico esteso

Il diagramma E-R geografico esteso rappresenta la struttura concettuale del GIS Urban15-Salerno.

Il modello comprende 21 entità (13 spaziali e 8 convenzionali) e 37 relazioni, distribuite tra tre moduli:

| Modulo | Nuove entità | Relazioni |
| --- | ---: | ---: |
| Diagramma principale | 16 | 24 |
| Isocrone reticolari | 1 | 3 |
| Localizzazione e allocazione | 4 | 10 |
| Totale | 21 | 37 |

Le entità di riferimento ripetute nei diversi moduli non vengono conteggiate più volte.

Gli ambiti tematici sono:

- Territorio e popolazione.
- Servizi urbani.
- Rete pedonale.
- Analisi e risultati di accessibilità.
- Localizzazione e allocazione dei servizi.
- Analisi di sensibilità dell'accessibilità pedonale.

Il diagramma rappresenta le relazioni convenzionali, topologiche e spaziali basate sulle coordinate, specificando le relative cardinalità, gli identificativi e le caratteristiche geometriche delle entità.

### 5.1 Diagramma principale

![Diagramma E-R geografico esteso](diagrams/modello_er_geografico.png)

![Attributi e geometrie delle entità](diagrams/modello_er_attributi.png)

### 5.2 Estensione delle isocrone reticolari

![Estensione E-R delle isocrone reticolari](diagrams/modello_er_isocrone.png)

### 5.3 Estensione della localizzazione e allocazione

Il modulo rappresenta le posizioni candidate, gli scenari di localizzazione, i nuovi servizi simulati e i risultati degli scenari per origine della popolazione.

Le relazioni distinguono il nuovo servizio più vicino raggiungibile nel grafo dal servizio al quale viene effettivamente allocata la nuova domanda.

Le strutture selezionate rappresentano localizzazioni simulate mediante il modello MCLP e non servizi realmente esistenti.

![Estensione E-R della localizzazione e allocazione](diagrams/modello_er_location_allocation.png)

### 5.4 Rappresentazione dell'analisi di sensibilità

L'analisi di sensibilità della velocità pedonale riutilizza le entità Configurazione di analisi, Valutazione dell'accessibilità e Accessibilità composita.

Le configurazioni distinguono gli scenari a 3, 4 e 5 km/h. Gli indicatori di stabilità delle priorità, incremento dello score ed esposizione potenziale al limite territoriale sono rappresentati mediante informazioni derivate.

Non vengono introdotte ulteriori entità indipendenti.

### 5.5 Modello modificabile

Il modello modificabile è disponibile nel seguente file:

[Modello E-R geografico modificabile](diagrams/modello_er_geografico.drawio)

Il file comprende le seguenti pagine operative:

- 01 - Modello E-R revisionato.
- 02 - Attributi e geometrie.
- 03 - Isocrone reticolari.
- 04 - Localizzazione e allocazione.

Le due pagine originali sono conservate a fini storici.

## 6. Risultati comparativi come viste derivate

Il confronto non introduce nuove entità indipendenti: le valutazioni e i risultati compositi sono associati per chiavi condivise tra le due configurazioni principali. La vista comparativa per categoria usa la chiave section_id, category; la vista per origine usa section_id. Il riferimento alle due configurazioni è implicito nei suffissi _euclidean e _network; in un database che conserva più confronti sarebbe necessario esplicitare la coppia di configurazioni.

| Vista materializzata | Fonte | Record |
|---|---|---:|
| accessibility_comparison.csv | Valutazioni euclidee e reticolari | 6.402 |
| comparison_scores_by_origin.csv | Risultati compositi dei due modelli | 1.067 |
| comparison_origins.gpkg | Origini con indicatori comparativi | 1.067 |
| comparison_census_areas.gpkg | Sezioni con indicatori comparativi | 1.378 |
| comparison_network_priority_origins.gpkg | Sottoinsieme prioritario reticolare | 175 |
| comparison_new_priority_origins.gpkg | Sottoinsieme di nuove priorità | 93 |

Le differenze di distanza e tempo sono definite soltanto per costi finiti; il detour_factor richiede inoltre distanza euclidea positiva. Le classi di raggiungibilità, la perdita di categorie e la priorità comparativa sono attributi derivati. La popolazione non deve essere sommata sulle sei categorie per ottenere residenti distinti. I layer tematici conservano le geometrie di origine; le statistiche aggregate sono viste o riepiloghi, non nuove entità territoriali.

La copertura territoriale euclidea (superficie), la copertura reticolare (lunghezza orientata) e la copertura demografica (residenti) sono indicatori distinti e non intercambiabili.

### 6.1 Risultati derivati della localizzazione e allocazione

La localizzazione e allocazione dei servizi è stata completata nel notebook `08_location_allocation.ipynb`.

Le posizioni candidate, gli scenari, i nuovi servizi simulati e i risultati per origine sono rappresentati dalle nuove entità del modello concettuale. Le aggregazioni statistiche e le rappresentazioni cartografiche costituiscono materializzazioni derivate.

| Dataset materializzato | Chiave logica | Record |
| --- | --- | ---: |
| `location_candidates.gpkg` | candidate_id | 5.561 |
| `location_selected_facilities.gpkg` | scenario_id, candidate_id | 24 |
| `location_scenario_origins.gpkg` | scenario_id, section_id | 12.804 |
| `location_scenario_census.gpkg` | scenario_id, section_id | 16.536 |
| `location_scenario_results.csv` | scenario_id | 12 |

Il layer censuario associa i risultati alle geometrie delle sezioni e conserva anche le sezioni non valutate.

Gli scenari sono indipendenti e i rispettivi benefici demografici non devono essere sommati. I nuovi servizi rappresentano localizzazioni simulate, non strutture realmente esistenti.

### 6.2 Risultati derivati dell'analisi di sensibilità

L'analisi di sensibilità, completata nel notebook `09_walking_speed_sensitivity.ipynb`, confronta tre configurazioni di velocità pedonale: 3, 4 e 5 km/h.

La rete, le origini demografiche, i servizi esistenti e la soglia temporale rimangono invariati.

| Dataset materializzato | Chiave logica | Record |
| --- | --- | ---: |
| `speed_accessibility.csv` | section_id, category, walking_speed_kmh | 19.206 |
| `speed_section_scores.csv` | section_id, walking_speed_kmh | 3.201 |
| `speed_origin_sensitivity.csv` | section_id | 1.067 |
| `speed_sensitivity_origins.gpkg` | section_id | 1.067 |
| `speed_sensitivity_census.gpkg` | section_id | 1.378 |
| `speed_index_summary.csv` | walking_speed_kmh | 3 |

Le variazioni del punteggio, la stabilità delle priorità e l'esposizione potenziale al limite dell'area di studio sono informazioni derivate, non nuove entità indipendenti.

I GeoPackage di sensibilità conservano una sola geometria per origine o sezione, associando alla stessa geometria gli attributi delle tre configurazioni.

La popolazione non deve essere sommata tra configurazioni differenti. L'analisi non ricalcola le localizzazioni ottime del modello MCLP.

Per ulteriori dettagli si rimanda a [11_location_allocation.md](11_location_allocation.md) e [12_walking_speed_sensitivity.md](12_walking_speed_sensitivity.md).

## 7. Map Display Form

### 7.1 Finalità e criteri di compilazione

Le Map Display Form documentano campioni degli output cartografici dell’applicazione GIS, in conformità alla metodologia illustrata nella dispensa del corso *Il ciclo di vita di un GIS*. Ogni scheda identifica l’applicazione, la finalità della carta, le entità rappresentate, la simbologia, le fonti e il formato di visualizzazione. I campioni sono gli output effettivamente prodotti, non simulazioni grafiche.

L’identificativo dell’applicazione è APP-01 (Urban15-Salerno). Tutte le elaborazioni metriche adottano EPSG:32633. Per le carte di accessibilità a 15 minuti la velocità convenzionale di riferimento è 4 km/h, mentre le carte dell'analisi di sensibilità confrontano le configurazioni a 3, 4 e 5 km/h. Le scale nominali vengono riportate soltanto se documentate; una scala grafica non determina da sola una scala nominale fissa per un’immagine ridimensionabile. I campioni sono destinati alla consultazione digitale e, per le impaginazioni QGIS, anche alla stampa nel formato indicato. L’approvazione finale delle schede è da effettuare in sede di revisione del progetto.

### 7.2 Catalogo dei campioni cartografici

| ID | Output cartografico | File |
|---|---|---|
| MDF-01 | Origini della popolazione | `population_origins.png` |
| MDF-02 | Distribuzione dei servizi urbani | `urban_services.png` |
| MDF-03 | Copertura territoriale euclidea | `euclidean_territorial_coverage.png` |
| MDF-04 | Accessibilità composita euclidea | `euclidean_accessibility_score.png` |
| MDF-05 | Aree prioritarie euclidee | `euclidean_priority_areas.png` |
| MDF-06 | Classi di accessibilità reticolare | `qgis_network_accessibility_classes.png` |
| MDF-07 | Aree prioritarie reticolari | `qgis_network_priority_areas.png` |
| MDF-08 | Isocrone reticolari | `qgis_network_isochrones.png` |
| MDF-09 | Confronto spaziale dei punteggi | `comparison_accessibility_scores.png` |
| MDF-10 | Perdita di accessibilità | `comparison_accessibility_loss.png` |
| MDF-11 | Confronto delle aree prioritarie | `comparison_priority_areas_map.png` |
| MDF-12 | Fattore di deviazione | `comparison_detour_factor_map.png` |
| MDF-13 | Densità abitativa | `qgis/population_density.png` |
| MDF-14 | Scenari di localizzazione e allocazione | `qgis_location_optimized_scenarios.png` |
| MDF-15 | Accessibilità per velocità pedonale | `qgis_speed_accessibility_classes.png` |
| MDF-16 | Sensibilità spaziale e criticità persistenti | `qgis_speed_spatial_sensitivity.png` |

### 7.3 MDF-01 — Origini della popolazione

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Localizzare la domanda potenziale: 1.067 punti rappresentano 128.107 residenti. |
| Entità e viste rappresentate | Origine della popolazione; sezione censuaria; Comune |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | Non indicata; output digitale |
| Fonti | ISTAT 2021; elaborazioni del progetto |
| Simbologia e legenda | Cerchi blu di dimensione crescente per popolazione rappresentata (50, 200, 500, 875 residenti); sezioni in grigio chiaro e confine comunale. |
| Nota interpretativa | Il punto rappresentativo non identifica la residenza effettiva dei singoli abitanti. |

**Campione dell’output cartografico**

![MDF-01 — Origini della popolazione](../outputs/maps/population_origins.png)

### 7.4 MDF-02 — Distribuzione dei servizi urbani

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Mostrare 397 destinazioni associate a 370 servizi selezionati, anche fuori dal Comune. |
| Entità e viste rappresentate | Destinazione del servizio; Categoria di servizio; Comune; Area di studio |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | Non indicata; output digitale |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Punti arancioni: supermercati; rossi: farmacie; viola: scuole; verdi: aree verdi; blu: trasporto pubblico; marroni: sport. Confine comunale continuo e area estesa tratteggiata. |
| Nota interpretativa | Più destinazioni possono appartenere allo stesso servizio. |

**Campione dell’output cartografico**

![MDF-02 — Distribuzione dei servizi urbani](../outputs/maps/urban_services.png)

### 7.5 MDF-03 — Copertura territoriale euclidea

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Confrontare la superficie comunale teoricamente coperta dai buffer di 1.000 m, in sei pannelli. |
| Entità e viste rappresentate | Copertura per categoria; Destinazione del servizio; Comune; Area di studio |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | Non indicata; output digitale multipannello |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Superfici coperte arancioni, rosse, viola, verdi, blu e marroni per le rispettive categorie; grigio per territorio non coperto; punti per destinazioni; limite esteso tratteggiato. |
| Nota interpretativa | Le percentuali sono riferite alla superficie comunale, non alla popolazione o alla rete. |

**Campione dell’output cartografico**

![MDF-03 — Copertura territoriale euclidea](../outputs/maps/euclidean_territorial_coverage.png)

### 7.6 MDF-04 — Accessibilità composita euclidea

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Rappresentare il numero di categorie raggiungibili entro 1.000 m; 89.026 residenti raggiungono tutte le sei categorie. |
| Entità e viste rappresentate | Sezione censuaria; Accessibilità composita |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | Scala grafica 0–2 km; scala nominale non indicata |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Scala cromatica discreta da rosso scuro (0) a verde scuro (6), passando per rosso, arancio, giallo e verde chiaro; grigio per sezioni disabitate, viola per sezione non localizzabile. |
| Nota interpretativa | Il punteggio del punto rappresentativo è attribuito alla sezione, non a ogni sua posizione. |

**Campione dell’output cartografico**

![MDF-04 — Accessibilità composita euclidea](../outputs/maps/euclidean_accessibility_score.png)

### 7.7 MDF-05 — Aree prioritarie euclidee

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Identificare le 82 sezioni con punteggio 0–2, rappresentative di 9.047 residenti. |
| Entità e viste rappresentate | Sezione censuaria; Origine della popolazione; Accessibilità composita |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | Scala grafica 0–2 km; scala nominale non indicata |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Rosso scuro, rosso e arancio per punteggi 0, 1, 2; altre sezioni valutate e disabitate in tonalità di grigio; viola per non localizzabile; cerchi scuri proporzionali alla popolazione (50, 200, 500 residenti). |
| Nota interpretativa | La priorità esprime carenza di categorie raggiungibili, non fattibilità di intervento. |

**Campione dell’output cartografico**

![MDF-05 — Aree prioritarie euclidee](../outputs/maps/euclidean_priority_areas.png)

### 7.8 MDF-06 — Classi di accessibilità reticolare

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Rappresentare le classi di accessibilità entro 900 secondi sulla rete aumentata. |
| Entità e viste rappresentate | Sezione censuaria; Accessibilità composita; Comune |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | A4 orizzontale, 1:80.000; scala grafica 0–4 km |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Rosso scuro: 0 (84 sezioni); arancio: 1–2 (91); giallo: 3–4 (77); verde chiaro: 5 (235); verde scuro: 6 (580); grigio: non valutate (310). Confine comunale. |
| Nota interpretativa | La sezione fittizia è esclusa dalla carta; i costi includono i connettori. |

**Campione dell’output cartografico**

![MDF-06 — Classi di accessibilità reticolare](../outputs/maps/qgis_network_accessibility_classes.png)

### 7.9 MDF-07 — Aree prioritarie reticolari

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Individuare 175 sezioni prioritarie e 21.246 residenti rappresentati. |
| Entità e viste rappresentate | Sezione censuaria; Origine della popolazione; Accessibilità composita |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | A4 orizzontale, 1:80.000; scala grafica 0–4 km |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Rosso scuro: punteggio 0; arancio: 1–2; grigio: altre sezioni; punti scuri: origini prioritarie; contorno comunale. |
| Nota interpretativa | La sezione fittizia è esclusa; la legenda non distingue tutte le classi delle altre sezioni. |

**Campione dell’output cartografico**

![MDF-07 — Aree prioritarie reticolari](../outputs/maps/qgis_network_priority_areas.png)

### 7.10 MDF-08 — Isocrone reticolari

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Mostrare la raggiungibilità verso i servizi in sei pannelli con soglie cumulative 5, 10 e 15 minuti. |
| Entità e viste rappresentate | Segmento di isocrona reticolare; Arco pedonale; Destinazione del servizio; Comune |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | A3 orizzontale, 1:130.476 per pannello; scala grafica 0–4 km |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Linee blu scuro: entro 5 minuti; blu medio: 5–10; azzurro: 10–15; grigio chiaro: rete non coperta entro 15 minuti. Punti: destinazioni; contorno: Comune. |
| Nota interpretativa | I segmenti sono orientati e lineari; le sovrapposizioni mostrano la fascia temporale più breve. Il costo include il connettore della destinazione, non quello dell’origine. |

**Campione dell’output cartografico**

![MDF-08 — Isocrone reticolari](../outputs/maps/qgis_network_isochrones.png)

### 7.11 MDF-09 — Confronto spaziale dei punteggi

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Confrontare in due pannelli il punteggio euclideo e quello reticolare con identica classificazione. |
| Entità e viste rappresentate | Sezione censuaria; Accessibilità composita; vista comparativa |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | Scala grafica 2 km in entrambi i pannelli; scala nominale non indicata |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Sette colori ordinati dal rosso scuro al verde scuro per 0–6 categorie; grigio: non abitata; viola: non localizzabile; bianco: non valutabile. |
| Nota interpretativa | Le due carte utilizzano la medesima unità territoriale e soglia temporale. |

**Campione dell’output cartografico**

![MDF-09 — Confronto spaziale dei punteggi](../outputs/maps/comparison_accessibility_scores.png)

### 7.12 MDF-10 — Perdita di accessibilità

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Individuare la perdita di categorie passando dal modello euclideo a quello reticolare: 337 sezioni e 42.134 residenti. |
| Entità e viste rappresentate | Sezione censuaria; vista comparativa dei punteggi |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | Scala grafica 2 km; scala nominale non indicata |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Blu: nessuna perdita; progressione giallo–arancio–rosso per 1–6 categorie perse; grigio: non abitata; viola: non localizzabile; bianco: non valutabile. |
| Nota interpretativa | La perdita è la differenza tra punteggio euclideo e reticolare, non una variazione temporale. |

**Campione dell’output cartografico**

![MDF-10 — Perdita di accessibilità](../outputs/maps/comparison_accessibility_loss.png)

### 7.13 MDF-11 — Confronto delle aree prioritarie

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Evidenziare 93 nuove sezioni prioritarie reticolari, con 12.199 residenti. |
| Entità e viste rappresentate | Sezione censuaria; Origine della popolazione; vista comparativa della priorità |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | Scala grafica 2 km; scala nominale non indicata |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Grigio chiaro: non prioritaria in entrambi; rosso scuro: prioritaria in entrambi; arancio: nuova prioritaria reticolare; blu: prioritaria solo euclidea (nessun caso osservato). Grigio: non abitata; viola: non localizzabile; bianco: non valutabile. Cerchi scuri proporzionali alla popolazione delle nuove priorità (50, 200, 500). |
| Nota interpretativa | Priorità definita da punteggio 0–2; le categorie di confronto distinguono i due modelli. |

**Campione dell’output cartografico**

![MDF-11 — Confronto delle aree prioritarie](../outputs/maps/comparison_priority_areas_map.png)

### 7.14 MDF-12 — Fattore di deviazione

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Rappresentare il rapporto medio per origine tra distanza minima reticolare e distanza minima euclidea. |
| Entità e viste rappresentate | Sezione censuaria; vista comparativa dei costi |
| Sistema di riferimento | EPSG:32633 |
| Scala e formato | Scala grafica 2 km; scala nominale non indicata |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del progetto |
| Simbologia e legenda | Cinque classi dal giallo chiaro al rosso scuro: 1–1,5; >1,5–2; >2–3; >3–5; >5. Grigio scuro tratteggiato: nessun fattore valido; grigio: non abitata; viola: non localizzabile; bianco: non valutabile. |
| Nota interpretativa | Sono escluse le combinazioni senza costi finiti o con distanza euclidea nulla. Le due distanze minime possono riferirsi a destinazioni differenti. |

**Campione dell’output cartografico**

![MDF-12 — Fattore di deviazione](../outputs/maps/comparison_detour_factor_map.png)

### 7.15 MDF-13 — Densità abitativa

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Rappresentare la distribuzione spaziale della densità della popolazione residente per sezione censuaria. |
| Entità e viste rappresentate | Comune; sezione censuaria; attributi `POP21`, `area_km2`, `pop_density`, `COD_TIPO_S`. |
| Sistema di riferimento | WGS 84 / UTM 33N — EPSG:32633 |
| Scala e formato | A4 orizzontale, scala nominale 1:65.000 e risoluzione PNG 300 dpi secondo `demographic_analysis.md`; scala grafica 0–2 km visibile nel campione. |
| Fonti | ISTAT — basi territoriali e dati censuari 2021; elaborazione QGIS. |
| Simbologia e legenda | Coropleta a cinque classi per quantili, scala sequenziale YlOrRd. Intervalli arrotondati visibili in legenda (ab./km²): 3–3.641; 3.641–14.101; 14.101–24.432; 24.432–37.263; 37.263–139.309. Grigio: sezioni senza residenti; viola: sezione censuaria fittizia. Entrambe escluse dalla classificazione quantitativa. |
| Nota interpretativa | Le densità maggiori si concentrano prevalentemente lungo la fascia urbana costiera. La densità è una media per sezione, non indica la posizione dei singoli residenti e non misura direttamente l'accessibilità. Gli estremi della legenda sono arrotondati; gli intervalli più precisi sono documentati in `demographic_analysis.md`. |

**Campione dell’output cartografico**

![MDF-13 — Densità abitativa](../qgis/population_density.png)

### 7.16 MDF-14 — Scenari di localizzazione e allocazione

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Confrontare l'accessibilità iniziale e gli scenari di inserimento di tre nuovi servizi, distinguendo gli obiettivi di efficienza ed equità per scuole e farmacie. |
| Entità e viste rappresentate | Comune; Sezione censuaria; Scenario di localizzazione; Nuovo servizio simulato; Risultato dello scenario per origine. |
| Sistema di riferimento | WGS 84 / UTM 33N — EPSG:32633 |
| Scala e formato | A3 orizzontale, sei pannelli cartografici; esportazioni PNG e PDF. |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del notebook 08 mediante MCLP. |
| Simbologia e legenda | Blu: già servita; verde: nuova copertura; tonalità arancio chiaro: ancora non servita; grigio: non valutata. Simboli a stella per le nuove strutture simulate. |
| Nota interpretativa | Gli scenari sono indipendenti e le localizzazioni sono ottime rispetto alle ipotesi del modello. Non rappresentano interventi urbanistici approvati o servizi esistenti. |

**Campione dell'output cartografico**

![MDF-14 — Scenari di localizzazione e allocazione](../outputs/maps/qgis_location_optimized_scenarios.png)

### 7.17 MDF-15 — Accessibilità per velocità pedonale

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Confrontare l'accessibilità composita per velocità pedonali di 3, 4 e 5 km/h, con soglia temporale costante di 15 minuti. |
| Entità e viste rappresentate | Comune; Sezione censuaria; Configurazione di analisi; Accessibilità composita; viste derivate di sensibilità. |
| Sistema di riferimento | WGS 84 / UTM 33N — EPSG:32633 |
| Scala e formato | A3 orizzontale, tre pannelli cartografici; esportazioni PNG a 300 dpi e PDF. |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del notebook 09. |
| Simbologia e legenda | Rosso: assente (0); arancio: molto bassa (1–2); giallo: parziale (3–4); verde chiaro: alta (5); verde scuro: completa (6); grigio: non valutata. |
| Nota interpretativa | Gli indici ponderati sono rispettivamente 66,44%, 78,34% e 83,87%. La rete e i servizi rimangono invariati. A 5 km/h, 154 origini possono essere esposte agli effetti del limite territoriale. |

**Campione dell'output cartografico**

![MDF-15 — Accessibilità per velocità pedonale](../outputs/maps/qgis_speed_accessibility_classes.png)

### 7.18 MDF-16 — Sensibilità spaziale e criticità persistenti

| Campo | Descrizione |
|---|---|
| Applicazione | APP-01 — Urban15-Salerno |
| Finalità | Identificare le criticità persistenti, le variazioni dello score tra 3 e 5 km/h e le origini potenzialmente esposte agli effetti del limite dell'area di studio. |
| Entità e viste rappresentate | Comune; Sezione censuaria; Origine della popolazione; Configurazione di analisi; Accessibilità composita; viste derivate di sensibilità. |
| Sistema di riferimento | WGS 84 / UTM 33N — EPSG:32633 |
| Scala e formato | A3 orizzontale, tre pannelli cartografici; esportazioni PNG a 300 dpi e PDF. |
| Fonti | ISTAT 2021; OpenStreetMap; elaborazioni del notebook 09. |
| Simbologia e legenda | Primo pannello: rosso, arancio, giallo e verde per i profili di stabilità delle priorità. Secondo pannello: scala sequenziale blu per 1–6 categorie aggiuntive, con tonalità neutra per nessuna variazione. Terzo pannello: verde per le origini interne e arancio per quelle potenzialmente esposte. Legende specifiche per le sezioni non valutate. |
| Nota interpretativa | Sono individuate 143 sezioni persistentemente prioritarie, 630 sezioni con variazione dello score e 154 origini potenzialmente esposte. L'esposizione potenziale non dimostra l'esistenza di un errore effettivo di troncamento. |

**Campione dell'output cartografico**

![MDF-16 — Sensibilità spaziale e criticità persistenti](../outputs/maps/qgis_speed_spatial_sensitivity.png)

### 7.19 Completezza delle schede cartografiche

Sono documentati sedici campioni cartografici distinti.

Per le carte di accessibilità reticolare, localizzazione e allocazione e sensibilità della velocità pedonale si adottano le impaginazioni QGIS. Le corrispondenti versioni Python rimangono output analitici alternativi.

I grafici statistici non sono inclusi nelle schede cartografiche. La carta della densità abitativa è documentata nella MDF-13.

Le differenze linguistiche e grafiche tra gli output originali sono conservate nei campioni. Le schede non attestano una verifica sul campo dei percorsi o delle condizioni di accesso ai servizi.

Le rappresentazioni censuarie dell'accessibilità descrivono i risultati associati alle origini rappresentative della popolazione e non una copertura uniforme delle superfici delle sezioni.

## 8. Table Display Form

### 8.1 Finalità e criteri di compilazione

Le Table Display Form documentano campioni degli output tabellari dell’applicazione APP-01 — Urban15-Salerno, secondo la scheda Table Display della dispensa *Il ciclo di vita di un GIS*, p. 9. I calcoli complessi sono descritti nelle documentazioni metodologiche dei notebook e sono sintetizzati nel Data Flow Diagram. Le schede adottano un formato digitale Markdown per consultazione a schermo; i dati integrali sono disponibili in CSV. Non è definito un formato di stampa fisso. L’approvazione è prevista nella revisione finale del progetto.

Il catalogo comprende 72 CSV in `outputs/tables/`: 44 delle analisi precedenti, 10 della localizzazione e allocazione e 18 della sensibilità alla velocità pedonale. Ogni scheda riporta finalità, dimensioni effettive, intestazioni originali, collegamento al file e un campione di righe reali. Per le tabelle ampie vengono selezionate colonne rappresentative; le intestazioni complete sono elencate separatamente. Le tabelle con al massimo sei righe sono riportate integralmente nelle colonne selezionate; per le altre sono mostrate le prime tre righe nell’ordine originale. I decimali dei campioni sono arrotondati a quattro cifre; il trattino indica un campo vuoto, non uno zero. I CSV non sono modificati.

**Unità e convenzioni comuni.** Le distanze in metri (`_m`), lunghezze in chilometri (`_km`), superfici in km² (`_km2`), tempi in secondi (`_s`) o minuti (`_min` per i campi temporali), percentuali (`_pct`, `%`) e differenze in punti percentuali (`_pp`, `pp`) sono distinte. `pop_density` è espresso in residenti/km²; `x_utm` e `y_utm` in metri nel CRS EPSG:32633. I conteggi di origini, categorie, segmenti e residenti sono interi; il fattore di deviazione è adimensionale. Gli identificativi sono stringhe o chiavi tecniche e non misure. I campi booleani mantengono i valori originali. I campi `p90` e `p95` indicano percentili; `weighted` indica ponderazione demografica.

La popolazione localizzabile è pari a 128.107 residenti (1.067 origini); 29 residenti non localizzabili sono esclusi dalle analisi di accessibilità. La soglia principale è 900 s, equivalente a 1.000 m a 4 km/h. Le somme per categoria non rappresentano residenti distinti. I totali non vengono applicati a percentuali, rapporti, punteggi medi o soglie cumulative. Gli stati `reachable`, `beyond_threshold`, `unreachable` e `not_evaluable` distinguono gli esiti delle valutazioni; un costo mancante non equivale a zero.

**Nota sulle scale degli indici.** Nei CSV euclidei e comparativi `accessibility_index` (o `index_euclidean` e `index_network`) è espresso come frazione 0–1; nel file `network_section_scores.csv` il campo `accessibility_index` è invece espresso su scala 0–100. I campioni conservano tale differenza; un’eventuale integrazione deve normalizzare le unità. Nei riepiloghi `indicator`/`value` o `statistic`/`value`, l’unità dipende dalla voce riportata.



Per le schede TDF-45–72 le dimensioni, le intestazioni e i campioni sono letti direttamente dai CSV esportati. Per i file con più di otto colonne si riportano le prime otto nell’ordine originale; tutte le intestazioni sono comunque elencate. La velocità di riferimento è 4 km/h; le configurazioni di sensibilità adottano 3, 4 e 5 km/h, equivalenti rispettivamente a 750, 1.000 e 1.250 m in 15 minuti. Gli scenari di localizzazione sono indipendenti; i benefici non sono additivi tra scenari o categorie. I campi di indice espressi in percentuale non devono essere confusi con le frazioni 0–1.

### 8.2 Catalogo delle schede


| ID | Gruppo | Finalità | CSV | Record |
| --- | --- | --- | --- | --- |
| TDF-01 | Riferimento demografico e valutazioni individuali | Riferimento demografico e popolazione esclusa | [network_demographic_reference.csv](../outputs/tables/network_demographic_reference.csv) | 3 |
| TDF-02 | Riferimento demografico e valutazioni individuali | Distanza minima euclidea e raggiungibilità per origine e categoria | [accessibility_euclidean.csv](../outputs/tables/accessibility_euclidean.csv) | 6402 |
| TDF-03 | Riferimento demografico e valutazioni individuali | Costo minimo sulla rete aumentata per origine e categoria | [accessibility_network.csv](../outputs/tables/accessibility_network.csv) | 6402 |
| TDF-04 | Riferimento demografico e valutazioni individuali | Valutazione reticolare alternativa con aggancio al nodo più vicino | [accessibility_nearest_node.csv](../outputs/tables/accessibility_nearest_node.csv) | 6402 |
| TDF-05 | Accessibilità euclidea | Superficie comunale coperta e non coperta per categoria | [euclidean_territorial_summary.csv](../outputs/tables/euclidean_territorial_summary.csv) | 6 |
| TDF-06 | Accessibilità euclidea | Residenti e origini serviti per categoria | [euclidean_population_summary.csv](../outputs/tables/euclidean_population_summary.csv) | 6 |
| TDF-07 | Accessibilità euclidea | Confronto fra percentuale di superficie e percentuale di residenti coperti | [euclidean_coverage_comparison.csv](../outputs/tables/euclidean_coverage_comparison.csv) | 6 |
| TDF-08 | Accessibilità euclidea | Statistiche dei costi euclidei per categoria | [euclidean_distance_statistics.csv](../outputs/tables/euclidean_distance_statistics.csv) | 6 |
| TDF-09 | Accessibilità euclidea | Distribuzione del numero di categorie raggiungibili | [euclidean_score_distribution.csv](../outputs/tables/euclidean_score_distribution.csv) | 7 |
| TDF-10 | Accessibilità euclidea | Distribuzione delle classi di accessibilità | [euclidean_class_summary.csv](../outputs/tables/euclidean_class_summary.csv) | 5 |
| TDF-11 | Accessibilità euclidea | Origini con punteggio da zero a due | [euclidean_priority_areas.csv](../outputs/tables/euclidean_priority_areas.csv) | 82 |
| TDF-12 | Accessibilità reticolare | Copertura demografica e distinzione dei motivi di mancata accessibilità | [network_category_coverage.csv](../outputs/tables/network_category_coverage.csv) | 6 |
| TDF-13 | Accessibilità reticolare | Punteggi e classi per origine | [network_section_scores.csv](../outputs/tables/network_section_scores.csv) | 1067 |
| TDF-14 | Accessibilità reticolare | Distribuzione dei punteggi reticolari | [network_score_distribution.csv](../outputs/tables/network_score_distribution.csv) | 7 |
| TDF-15 | Accessibilità reticolare | Distribuzione delle classi reticolari | [network_class_distribution.csv](../outputs/tables/network_class_distribution.csv) | 6 |
| TDF-16 | Accessibilità reticolare | Indicatori medi semplici e ponderati | [network_index_summary.csv](../outputs/tables/network_index_summary.csv) | 4 |
| TDF-17 | Accessibilità reticolare | Dimensione demografica delle priorità | [network_priority_summary.csv](../outputs/tables/network_priority_summary.csv) | 4 |
| TDF-18 | Accessibilità reticolare | Carenze per categoria nelle sezioni prioritarie | [network_priority_deficits.csv](../outputs/tables/network_priority_deficits.csv) | 6 |
| TDF-19 | Accessibilità reticolare | Copertura demografica cumulativa a 5, 10 e 15 minuti | [network_temporal_coverage.csv](../outputs/tables/network_temporal_coverage.csv) | 18 |
| TDF-20 | Accessibilità reticolare | Segmenti e lunghezze orientate raggiungibili per soglia | [network_isochrone_summary.csv](../outputs/tables/network_isochrone_summary.csv) | 18 |
| TDF-21 | Sensibilità al metodo di aggancio | Confronto dei costi e degli stati nearest-node e nearest-edge | [snapping_sensitivity_comparison.csv](../outputs/tables/snapping_sensitivity_comparison.csv) | 6402 |
| TDF-22 | Sensibilità al metodo di aggancio | Variazioni di copertura per categoria | [snapping_sensitivity_categories.csv](../outputs/tables/snapping_sensitivity_categories.csv) | 6 |
| TDF-23 | Sensibilità al metodo di aggancio | Variazione del punteggio per origine | [snapping_sensitivity_scores.csv](../outputs/tables/snapping_sensitivity_scores.csv) | 1067 |
| TDF-24 | Sensibilità al metodo di aggancio | Matrice delle transizioni di stato: righe nearest-node, colonne nearest-edge | [snapping_sensitivity_transitions.csv](../outputs/tables/snapping_sensitivity_transitions.csv) | 4 |
| TDF-25 | Confronto euclideo-reticolare | Confronto analitico dei due modelli per origine e categoria | [accessibility_comparison.csv](../outputs/tables/accessibility_comparison.csv) | 6402 |
| TDF-26 | Confronto euclideo-reticolare | Statistiche delle differenze di distanza e tempo | [comparison_distance_statistics.csv](../outputs/tables/comparison_distance_statistics.csv) | 8 |
| TDF-27 | Confronto euclideo-reticolare | Statistiche complessive del fattore di deviazione | [comparison_detour_statistics.csv](../outputs/tables/comparison_detour_statistics.csv) | 11 |
| TDF-28 | Confronto euclideo-reticolare | Fattore di deviazione per categoria | [comparison_detour_by_category.csv](../outputs/tables/comparison_detour_by_category.csv) | 6 |
| TDF-29 | Confronto euclideo-reticolare | Fattore di deviazione per origine | [comparison_detour_by_origin.csv](../outputs/tables/comparison_detour_by_origin.csv) | 1067 |
| TDF-30 | Confronto euclideo-reticolare | Distribuzione delle classi del fattore di deviazione | [comparison_detour_class_summary.csv](../outputs/tables/comparison_detour_class_summary.csv) | 5 |
| TDF-31 | Confronto euclideo-reticolare | Dieci combinazioni con maggiore fattore di deviazione | [comparison_top_detour.csv](../outputs/tables/comparison_top_detour.csv) | 10 |
| TDF-32 | Confronto euclideo-reticolare | Dieci combinazioni con maggiore differenza assoluta di distanza | [comparison_top_distance_difference.csv](../outputs/tables/comparison_top_distance_difference.csv) | 10 |
| TDF-33 | Confronto euclideo-reticolare | Combinazioni con fattore almeno pari al 95° percentile | [comparison_high_detour.csv](../outputs/tables/comparison_high_detour.csv) | 320 |
| TDF-34 | Confronto euclideo-reticolare | Concordanza di servizio e destinazione selezionati | [comparison_service_selection.csv](../outputs/tables/comparison_service_selection.csv) | 4 |
| TDF-35 | Confronto euclideo-reticolare | Distribuzione degli esiti congiunti di raggiungibilità | [comparison_reachability_summary.csv](../outputs/tables/comparison_reachability_summary.csv) | 5 |
| TDF-36 | Confronto euclideo-reticolare | Esiti congiunti per categoria | [comparison_reachability_by_category.csv](../outputs/tables/comparison_reachability_by_category.csv) | 6 |
| TDF-37 | Confronto euclideo-reticolare | Confronto della copertura demografica per categoria | [comparison_population_coverage.csv](../outputs/tables/comparison_population_coverage.csv) | 6 |
| TDF-38 | Confronto euclideo-reticolare | Confronto dei punteggi e delle priorità per origine | [comparison_scores_by_origin.csv](../outputs/tables/comparison_scores_by_origin.csv) | 1067 |
| TDF-39 | Confronto euclideo-reticolare | Distribuzione comparativa dei punteggi | [comparison_score_distribution.csv](../outputs/tables/comparison_score_distribution.csv) | 7 |
| TDF-40 | Confronto euclideo-reticolare | Indicatori compositi dei due modelli | [comparison_index_summary.csv](../outputs/tables/comparison_index_summary.csv) | 2 |
| TDF-41 | Confronto euclideo-reticolare | Distribuzione del numero di categorie perse | [comparison_score_loss.csv](../outputs/tables/comparison_score_loss.csv) | 7 |
| TDF-42 | Confronto euclideo-reticolare | Distribuzione delle transizioni di priorità | [comparison_priority_summary.csv](../outputs/tables/comparison_priority_summary.csv) | 5 |
| TDF-43 | Confronto euclideo-reticolare | Dimensione delle priorità per modello | [comparison_priority_by_model.csv](../outputs/tables/comparison_priority_by_model.csv) | 2 |
| TDF-44 | Confronto euclideo-reticolare | Origini che diventano prioritarie nel modello reticolare | [comparison_new_priority_areas.csv](../outputs/tables/comparison_new_priority_areas.csv) | 93 |
| TDF-45 | Localizzazione e allocazione | Domanda incrementale per categoria | [location_demand_summary.csv](../outputs/tables/location_demand_summary.csv) | 2 |
| TDF-46 | Localizzazione e allocazione | Copertura potenziale dei candidati | [location_coverage_summary.csv](../outputs/tables/location_coverage_summary.csv) | 2 |
| TDF-47 | Localizzazione e allocazione | Riduzione dei candidati equivalenti o inutili | [location_candidate_reduction.csv](../outputs/tables/location_candidate_reduction.csv) | 2 |
| TDF-48 | Localizzazione e allocazione | Diagnostica delle origini non copribili | [location_non_coverable_diagnostics.csv](../outputs/tables/location_non_coverable_diagnostics.csv) | 2 |
| TDF-49 | Localizzazione e allocazione | Soluzioni MCLP e stato del solutore | [location_optimization_results.csv](../outputs/tables/location_optimization_results.csv) | 12 |
| TDF-50 | Localizzazione e allocazione | Indicatori demografici e benefici marginali degli scenari | [location_scenario_results.csv](../outputs/tables/location_scenario_results.csv) | 12 |
| TDF-51 | Localizzazione e allocazione | Confronto tra efficienza ed equità | [location_scenario_tradeoffs.csv](../outputs/tables/location_scenario_tradeoffs.csv) | 6 |
| TDF-52 | Localizzazione e allocazione | Risultati e allocazione per origine e scenario | [location_origin_allocation.csv](../outputs/tables/location_origin_allocation.csv) | 12804 |
| TDF-53 | Localizzazione e allocazione | Domanda allocata a ciascun nuovo servizio simulato | [location_facility_allocation.csv](../outputs/tables/location_facility_allocation.csv) | 24 |
| TDF-54 | Localizzazione e allocazione | Distribuzione delle classi di copertura per scenario | [location_coverage_changes.csv](../outputs/tables/location_coverage_changes.csv) | 48 |
| TDF-55 | Sensibilità alla velocità pedonale | Parametri di velocità e distanza percorribile | [speed_parameters.csv](../outputs/tables/speed_parameters.csv) | 3 |
| TDF-56 | Sensibilità alla velocità pedonale | Popolazione dei gruppi territoriali | [speed_buffer_group_summary.csv](../outputs/tables/speed_buffer_group_summary.csv) | 2 |
| TDF-57 | Sensibilità alla velocità pedonale | Esposizione potenziale al limite per velocità | [speed_buffer_exposure_summary.csv](../outputs/tables/speed_buffer_exposure_summary.csv) | 3 |
| TDF-58 | Sensibilità alla velocità pedonale | Conteggi degli stati di raggiungibilità | [speed_status_summary.csv](../outputs/tables/speed_status_summary.csv) | 3 |
| TDF-59 | Sensibilità alla velocità pedonale | Valutazioni per origine, categoria e velocità | [speed_accessibility.csv](../outputs/tables/speed_accessibility.csv) | 19206 |
| TDF-60 | Sensibilità alla velocità pedonale | Copertura demografica per categoria e velocità | [speed_category_coverage.csv](../outputs/tables/speed_category_coverage.csv) | 18 |
| TDF-61 | Sensibilità alla velocità pedonale | Confronto delle coperture e differenze in punti percentuali | [speed_category_comparison.csv](../outputs/tables/speed_category_comparison.csv) | 6 |
| TDF-62 | Sensibilità alla velocità pedonale | Residenti serviti e incrementi per categoria | [speed_population_comparison.csv](../outputs/tables/speed_population_comparison.csv) | 6 |
| TDF-63 | Sensibilità alla velocità pedonale | Punteggio, indice, classe e priorità per origine e velocità | [speed_section_scores.csv](../outputs/tables/speed_section_scores.csv) | 3201 |
| TDF-64 | Sensibilità alla velocità pedonale | Indici e indicatori complessivi per velocità | [speed_index_summary.csv](../outputs/tables/speed_index_summary.csv) | 3 |
| TDF-65 | Sensibilità alla velocità pedonale | Distribuzione dei punteggi per velocità | [speed_score_distribution.csv](../outputs/tables/speed_score_distribution.csv) | 21 |
| TDF-66 | Sensibilità alla velocità pedonale | Distribuzione delle classi per velocità | [speed_class_distribution.csv](../outputs/tables/speed_class_distribution.csv) | 15 |
| TDF-67 | Sensibilità alla velocità pedonale | Profili di stabilità delle priorità | [speed_priority_stability.csv](../outputs/tables/speed_priority_stability.csv) | 4 |
| TDF-68 | Sensibilità alla velocità pedonale | Distribuzione degli incrementi di punteggio | [speed_gain_distribution.csv](../outputs/tables/speed_gain_distribution.csv) | 7 |
| TDF-69 | Sensibilità alla velocità pedonale | Indicatori di sensibilità in formato wide per origine | [speed_origin_sensitivity.csv](../outputs/tables/speed_origin_sensitivity.csv) | 1067 |
| TDF-70 | Sensibilità alla velocità pedonale | Indicatori per gruppo territoriale e velocità | [speed_robustness_index.csv](../outputs/tables/speed_robustness_index.csv) | 9 |
| TDF-71 | Sensibilità alla velocità pedonale | Copertura per gruppo territoriale, categoria e velocità | [speed_robustness_category.csv](../outputs/tables/speed_robustness_category.csv) | 54 |
| TDF-72 | Sensibilità alla velocità pedonale | Confronto degli indici dei gruppi territoriali | [speed_robustness_comparison.csv](../outputs/tables/speed_robustness_comparison.csv) | 3 |


### 8.3 Campioni tabellari

#### Riferimento demografico e valutazioni individuali

##### TDF-01 — Riferimento demografico e popolazione esclusa

**File:** [network_demographic_reference.csv](../outputs/tables/network_demographic_reference.csv) · **Record:** 3 · **Campi:** 4.

**Intestazioni originali:** `Population category`, `Census sections`, `Residents`, `Municipal population (%)`.

**Campione dell’output** (tutte le righe).

| Population category | Census sections | Residents | Municipal population (%) |
| --- | --- | --- | --- |
| Evaluated | 1067 | 128107 | 99,9774 |
| Uninhabited | 310 | 0 | 0 |
| Non-localizable | 1 | 29 | 0,0226 |

##### TDF-02 — Distanza minima euclidea e raggiungibilità per origine e categoria

**File:** [accessibility_euclidean.csv](../outputs/tables/accessibility_euclidean.csv) · **Record:** 6402 · **Campi:** 9.

**Intestazioni originali:** `section_id`, `category`, `population`, `min_distance_m`, `min_time_s`, `reachable_15min`, `evaluation_status`, `service_id`, `destination_id`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | category | population | min_distance_m | min_time_s | reachable_15min | evaluation_status |
| --- | --- | --- | --- | --- | --- | --- |
| 651160000001 | green_areas | 514 | 56,7551 | 51,0796 | True | reachable |
| 651160000001 | pharmacies | 514 | 317,3254 | 285,5929 | True | reachable |
| 651160000001 | public_transport | 514 | 108,0445 | 97,24 | True | reachable |

##### TDF-03 — Costo minimo sulla rete aumentata per origine e categoria

**File:** [accessibility_network.csv](../outputs/tables/accessibility_network.csv) · **Record:** 6402 · **Campi:** 9.

**Intestazioni originali:** `section_id`, `category`, `population`, `min_distance_m`, `min_time_s`, `reachable_15min`, `evaluation_status`, `service_id`, `destination_id`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | category | population | min_distance_m | min_time_s | reachable_15min | evaluation_status |
| --- | --- | --- | --- | --- | --- | --- |
| 651160000001 | green_areas | 514 | 70,1385 | 63,1247 | True | reachable |
| 651160000001 | pharmacies | 514 | 354,7261 | 319,2534 | True | reachable |
| 651160000001 | public_transport | 514 | 149,0416 | 134,1374 | True | reachable |

##### TDF-04 — Valutazione reticolare alternativa con aggancio al nodo più vicino

**File:** [accessibility_nearest_node.csv](../outputs/tables/accessibility_nearest_node.csv) · **Record:** 6402 · **Campi:** 9.

**Intestazioni originali:** `section_id`, `category`, `population`, `min_distance_m`, `min_time_s`, `reachable_15min`, `evaluation_status`, `service_id`, `destination_id`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | category | min_distance_m | min_time_s | reachable_15min | evaluation_status |
| --- | --- | --- | --- | --- | --- |
| 651160000001 | green_areas | — | — | False | unreachable |
| 651160000001 | pharmacies | — | — | False | unreachable |
| 651160000001 | public_transport | — | — | False | unreachable |

#### Accessibilità euclidea

##### TDF-05 — Superficie comunale coperta e non coperta per categoria

**File:** [euclidean_territorial_summary.csv](../outputs/tables/euclidean_territorial_summary.csv) · **Record:** 6 · **Campi:** 7.

**Intestazioni originali:** `category`, `service_count`, `destination_count`, `covered_area_km2`, `uncovered_area_km2`, `coverage_pct`, `uncovered_pct`.

**Campione dell’output** (tutte le righe).

| category | service_count | destination_count | covered_area_km2 | uncovered_area_km2 | coverage_pct | uncovered_pct |
| --- | --- | --- | --- | --- | --- | --- |
| sports | 113 | 113 | 39,9599 | 19,8039 | 66,863 | 33,137 |
| supermarkets | 34 | 34 | 25,4798 | 34,284 | 42,6341 | 57,3659 |
| public_transport | 94 | 94 | 24,4225 | 35,3413 | 40,8651 | 59,1349 |
| green_areas | 90 | 115 | 23,5828 | 36,1809 | 39,4601 | 60,5399 |
| schools | 20 | 22 | 19,975 | 39,7887 | 33,4233 | 66,5767 |
| pharmacies | 19 | 19 | 15,6099 | 44,1538 | 26,1194 | 73,8806 |

##### TDF-06 — Residenti e origini serviti per categoria

**File:** [euclidean_population_summary.csv](../outputs/tables/euclidean_population_summary.csv) · **Record:** 6 · **Campi:** 10.

**Intestazioni originali:** `category`, `served_origins`, `not_served_origins`, `served_population`, `not_served_population`, `non_localizable_population`, `origin_coverage_pct`, `population_coverage_pct`, `population_not_served_pct`, `served_pct_total_population`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| category | served_origins | served_population | not_served_population | population_coverage_pct |
| --- | --- | --- | --- | --- |
| sports | 1030 | 124721 | 3386 | 97,3569 |
| green_areas | 969 | 116838 | 11269 | 91,2034 |
| public_transport | 962 | 115358 | 12749 | 90,0482 |
| supermarkets | 945 | 114052 | 14055 | 89,0287 |
| pharmacies | 911 | 108376 | 19731 | 84,598 |
| schools | 843 | 98107 | 30000 | 76,5821 |

##### TDF-07 — Confronto fra percentuale di superficie e percentuale di residenti coperti

**File:** [euclidean_coverage_comparison.csv](../outputs/tables/euclidean_coverage_comparison.csv) · **Record:** 6 · **Campi:** 10.

**Intestazioni originali:** `category`, `service_count`, `destination_count`, `covered_area_km2`, `territorial_coverage_pct`, `served_origins`, `served_population`, `not_served_population`, `population_coverage_pct`, `coverage_gap_pp`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| category | territorial_coverage_pct | population_coverage_pct | coverage_gap_pp |
| --- | --- | --- | --- |
| sports | 66,863 | 97,3569 | 30,4939 |
| green_areas | 39,4601 | 91,2034 | 51,7434 |
| public_transport | 40,8651 | 90,0482 | 49,1831 |
| supermarkets | 42,6341 | 89,0287 | 46,3946 |
| pharmacies | 26,1194 | 84,598 | 58,4787 |
| schools | 33,4233 | 76,5821 | 43,1588 |

##### TDF-08 — Statistiche dei costi euclidei per categoria

**File:** [euclidean_distance_statistics.csv](../outputs/tables/euclidean_distance_statistics.csv) · **Record:** 6 · **Campi:** 13.

**Intestazioni originali:** `category`, `min_distance_m`, `max_distance_m`, `mean_distance_m`, `median_distance_m`, `std_distance_m`, `p90_distance_m`, `weighted_mean_distance_m`, `mean_time_min`, `median_time_min`, `p90_time_min`, `weighted_mean_time_min`, `weighted_underserved_time_min`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| category | mean_distance_m | median_distance_m | p90_distance_m | weighted_mean_time_min | weighted_underserved_time_min |
| --- | --- | --- | --- | --- | --- |
| sports | 358,4808 | 297,1134 | 626,1155 | 5,0166 | 19,9299 |
| green_areas | 408,8671 | 259,726 | 846,635 | 5,8977 | 25,4352 |
| public_transport | 468,7425 | 333,8948 | 963,2455 | 7,0945 | 24,9051 |
| supermarkets | 528,7442 | 329,4373 | 1162,3853 | 7,5091 | 28,7021 |
| pharmacies | 573,1612 | 361,876 | 1432,1522 | 8,9823 | 26,2557 |
| schools | 655,7477 | 461,6839 | 1414,3924 | 9,86 | 22,1504 |

##### TDF-09 — Distribuzione del numero di categorie raggiungibili

**File:** [euclidean_score_distribution.csv](../outputs/tables/euclidean_score_distribution.csv) · **Record:** 7 · **Campi:** 7.

**Intestazioni originali:** `accessibility_score`, `origin_count`, `population`, `accessibility_index`, `origin_pct`, `population_pct`, `total_population_pct`.

**Campione dell’output** (prime tre righe).

| accessibility_score | origin_count | population | accessibility_index | origin_pct | population_pct | total_population_pct |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 35 | 3251 | 0 | 3,2802 | 2,5377 | 2,5371 |
| 1 | 36 | 4292 | 0,1667 | 3,3739 | 3,3503 | 3,3496 |
| 2 | 11 | 1504 | 0,3333 | 1,0309 | 1,174 | 1,1738 |

##### TDF-10 — Distribuzione delle classi di accessibilità

**File:** [euclidean_class_summary.csv](../outputs/tables/euclidean_class_summary.csv) · **Record:** 5 · **Campi:** 5.

**Intestazioni originali:** `accessibility_class`, `origin_count`, `population`, `origin_pct`, `population_pct`.

**Campione dell’output** (tutte le righe).

| accessibility_class | origin_count | population | origin_pct | population_pct |
| --- | --- | --- | --- | --- |
| No accessibility | 35 | 3251 | 3,2802 | 2,5377 |
| Very low accessibility | 47 | 5796 | 4,4049 | 4,5243 |
| Partial accessibility | 65 | 9486 | 6,0918 | 7,4047 |
| High accessibility | 151 | 20548 | 14,1518 | 16,0397 |
| Full accessibility | 769 | 89026 | 72,0712 | 69,4935 |

##### TDF-11 — Origini con punteggio da zero a due

**File:** [euclidean_priority_areas.csv](../outputs/tables/euclidean_priority_areas.csv) · **Record:** 82 · **Campi:** 16.

**Intestazioni originali:** `section_id`, `population`, `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport`, `sports`, `accessibility_score`, `accessibility_index`, `accessibility_pct`, `accessibility_class`, `missing_categories`, `missing_service_categories`, `x_utm`, `y_utm`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | population | accessibility_score | missing_categories | missing_service_categories |
| --- | --- | --- | --- | --- |
| 651160001134 | 411 | 0 | 6 | supermarkets, pharmacies, schools, green_areas, public_transport, sports |
| 651160001024 | 270 | 0 | 6 | supermarkets, pharmacies, schools, green_areas, public_transport, sports |
| 651160001121 | 257 | 0 | 6 | supermarkets, pharmacies, schools, green_areas, public_transport, sports |

#### Accessibilità reticolare

##### TDF-12 — Copertura demografica e distinzione dei motivi di mancata accessibilità

**File:** [network_category_coverage.csv](../outputs/tables/network_category_coverage.csv) · **Record:** 6 · **Campi:** 13.

**Intestazioni originali:** `category`, `reachable_origins`, `total_origins`, `origin_coverage_pct`, `served_population`, `beyond_threshold_population`, `unreachable_population`, `underserved_population`, `not_evaluable_population`, `total_population`, `population_coverage_pct`, `underserved_population_pct`, `not_evaluable_population_pct`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| category | served_population | beyond_threshold_population | unreachable_population | not_evaluable_population | population_coverage_pct |
| --- | --- | --- | --- | --- | --- |
| supermarkets | 100980 | 26928 | 199 | 0 | 78,8247 |
| pharmacies | 95364 | 32544 | 199 | 0 | 74,4409 |
| schools | 81222 | 46686 | 199 | 0 | 63,4017 |
| green_areas | 105869 | 22048 | 190 | 0 | 82,6411 |
| public_transport | 104832 | 23076 | 199 | 0 | 81,8316 |
| sports | 113872 | 14036 | 199 | 0 | 88,8882 |

##### TDF-13 — Punteggi e classi per origine

**File:** [network_section_scores.csv](../outputs/tables/network_section_scores.csv) · **Record:** 1067 · **Campi:** 16.

**Intestazioni originali:** `section_id`, `population`, `area_km2`, `pop_density`, `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport`, `sports`, `evaluated_categories`, `accessibility_score`, `accessibility_index`, `missing_categories`, `accessibility_class`, `priority_area`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | population | evaluated_categories | accessibility_score | accessibility_index | priority_area |
| --- | --- | --- | --- | --- | --- |
| 651160000001 | 514 | 6 | 4 | 66,6667 | False |
| 651160000002 | 350 | 6 | 4 | 66,6667 | False |
| 651160000003 | 146 | 6 | 3 | 50 | False |

##### TDF-14 — Distribuzione dei punteggi reticolari

**File:** [network_score_distribution.csv](../outputs/tables/network_score_distribution.csv) · **Record:** 7 · **Campi:** 5.

**Intestazioni originali:** `accessibility_score`, `origins`, `population`, `origins_pct`, `population_pct`.

**Campione dell’output** (prime tre righe).

| accessibility_score | origins | population | origins_pct | population_pct |
| --- | --- | --- | --- | --- |
| 0 | 84 | 7607 | 7,8725 | 5,938 |
| 1 | 52 | 7687 | 4,8735 | 6,0005 |
| 2 | 39 | 5952 | 3,6551 | 4,6461 |

##### TDF-15 — Distribuzione delle classi reticolari

**File:** [network_class_distribution.csv](../outputs/tables/network_class_distribution.csv) · **Record:** 6 · **Campi:** 5.

**Intestazioni originali:** `accessibility_class`, `origins`, `population`, `origins_pct`, `population_pct`.

**Campione dell’output** (tutte le righe).

| accessibility_class | origins | population | origins_pct | population_pct |
| --- | --- | --- | --- | --- |
| No accessibility | 84 | 7607 | 7,8725 | 5,938 |
| Very low accessibility | 91 | 13639 | 8,5286 | 10,6466 |
| Partial accessibility | 77 | 13365 | 7,2165 | 10,4327 |
| High accessibility | 235 | 26349 | 22,0244 | 20,568 |
| Full accessibility | 580 | 67147 | 54,358 | 52,4148 |
| Not evaluated | 0 | 0 | 0 | 0 |

##### TDF-16 — Indicatori medi semplici e ponderati

**File:** [network_index_summary.csv](../outputs/tables/network_index_summary.csv) · **Record:** 4 · **Campi:** 2.

**Intestazioni originali:** `indicator`, `value`.

**Campione dell’output** (tutte le righe).

| indicator | value |
| --- | --- |
| Unweighted mean score | 4,7404 |
| Population-weighted mean score | 4,7003 |
| Unweighted accessibility index (%) | 79,0066 |
| Population-weighted accessibility index (%) | 78,338 |

##### TDF-17 — Dimensione demografica delle priorità

**File:** [network_priority_summary.csv](../outputs/tables/network_priority_summary.csv) · **Record:** 4 · **Campi:** 2.

**Intestazioni originali:** `indicator`, `value`.

**Campione dell’output** (tutte le righe).

| indicator | value |
| --- | --- |
| Priority census sections | 175 |
| Priority census sections (%) | 16,4011 |
| Population in priority sections | 21246 |
| Population in priority sections (%) | 16,5846 |

##### TDF-18 — Carenze per categoria nelle sezioni prioritarie

**File:** [network_priority_deficits.csv](../outputs/tables/network_priority_deficits.csv) · **Record:** 6 · **Campi:** 6.

**Intestazioni originali:** `category`, `priority_sections`, `underserved_priority_sections`, `served_priority_population`, `underserved_priority_population`, `underserved_priority_population_pct`.

**Campione dell’output** (tutte le righe).

| category | priority_sections | underserved_priority_sections | served_priority_population | underserved_priority_population | underserved_priority_population_pct |
| --- | --- | --- | --- | --- | --- |
| pharmacies | 175 | 173 | 46 | 21200 | 99,7835 |
| schools | 175 | 171 | 422 | 20824 | 98,0137 |
| supermarkets | 175 | 160 | 2402 | 18844 | 88,6943 |
| green_areas | 175 | 157 | 3018 | 18228 | 85,795 |
| public_transport | 175 | 142 | 3879 | 17367 | 81,7424 |
| sports | 175 | 117 | 9824 | 11422 | 53,7607 |

##### TDF-19 — Copertura demografica cumulativa a 5, 10 e 15 minuti

**File:** [network_temporal_coverage.csv](../outputs/tables/network_temporal_coverage.csv) · **Record:** 18 · **Campi:** 6.

**Intestazioni originali:** `category`, `threshold_min`, `threshold_s`, `reachable_origins`, `served_population`, `population_coverage_pct`.

**Campione dell’output** (prime tre righe).

| category | threshold_min | threshold_s | reachable_origins | served_population | population_coverage_pct |
| --- | --- | --- | --- | --- | --- |
| supermarkets | 5 | 300 | 291 | 32980 | 25,7441 |
| supermarkets | 10 | 600 | 682 | 82191 | 64,1581 |
| supermarkets | 15 | 900 | 837 | 100980 | 78,8247 |

##### TDF-20 — Segmenti e lunghezze orientate raggiungibili per soglia

**File:** [network_isochrone_summary.csv](../outputs/tables/network_isochrone_summary.csv) · **Record:** 18 · **Campi:** 8.

**Intestazioni originali:** `category`, `threshold_min`, `directed_segments`, `full_segments`, `partial_segments`, `directed_length_m`, `directed_length_km`, `directed_network_coverage_pct`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| category | threshold_min | directed_segments | full_segments | partial_segments | directed_length_km | directed_network_coverage_pct |
| --- | --- | --- | --- | --- | --- | --- |
| green_areas | 5 | 7455 | 6456 | 999 | 231,2462 | 15,5398 |
| green_areas | 10 | 13197 | 12518 | 679 | 517,9324 | 34,8052 |
| green_areas | 15 | 15915 | 15513 | 402 | 691,7547 | 46,4861 |

#### Sensibilità al metodo di aggancio

##### TDF-21 — Confronto dei costi e degli stati nearest-node e nearest-edge

**File:** [snapping_sensitivity_comparison.csv](../outputs/tables/snapping_sensitivity_comparison.csv) · **Record:** 6402 · **Campi:** 19.

**Intestazioni originali:** `section_id`, `category`, `population`, `min_distance_m_node`, `min_time_s_node`, `reachable_15min_node`, `evaluation_status_node`, `service_id_node`, `destination_id_node`, `min_distance_m_edge`, `min_time_s_edge`, `reachable_15min_edge`, `evaluation_status_edge`, `service_id_edge`, `destination_id_edge`, `time_difference_s`, `time_difference_min`, `status_changed`, `reachability_changed`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | category | min_time_s_node | min_time_s_edge | evaluation_status_node | evaluation_status_edge | reachability_changed |
| --- | --- | --- | --- | --- | --- | --- |
| 651160000001 | green_areas | — | 63,1247 | unreachable | reachable | True |
| 651160000001 | pharmacies | — | 319,2534 | unreachable | reachable | True |
| 651160000001 | public_transport | — | 134,1374 | unreachable | reachable | True |

##### TDF-22 — Variazioni di copertura per categoria

**File:** [snapping_sensitivity_categories.csv](../outputs/tables/snapping_sensitivity_categories.csv) · **Record:** 6 · **Campi:** 11.

**Intestazioni originali:** `Category`, `Reachable origins - Node`, `Reachable origins - Edge`, `Origins gained`, `Origins lost`, `Population - Node`, `Population - Edge`, `Population difference`, `Coverage - Node (%)`, `Coverage - Edge (%)`, `Coverage difference (pp)`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| Category | Reachable origins - Node | Reachable origins - Edge | Origins gained | Origins lost | Coverage difference (pp) |
| --- | --- | --- | --- | --- | --- |
| supermarkets | 828 | 837 | 22 | 13 | 0,082 |
| pharmacies | 821 | 835 | 19 | 5 | 2,1123 |
| schools | 651 | 677 | 31 | 5 | 1,8547 |
| green_areas | 885 | 885 | 17 | 17 | 0,7884 |
| public_transport | 887 | 899 | 15 | 3 | 1,9047 |
| sports | 917 | 925 | 23 | 15 | 1,5971 |

##### TDF-23 — Variazione del punteggio per origine

**File:** [snapping_sensitivity_scores.csv](../outputs/tables/snapping_sensitivity_scores.csv) · **Record:** 1067 · **Campi:** 5.

**Intestazioni originali:** `section_id`, `population`, `score_node`, `score_edge`, `score_difference`.

**Campione dell’output** (prime tre righe).

| section_id | population | score_node | score_edge | score_difference |
| --- | --- | --- | --- | --- |
| 651160000001 | 514 | 0 | 4 | 4 |
| 651160000002 | 350 | 1 | 4 | 3 |
| 651160000003 | 146 | 4 | 3 | -1 |

##### TDF-24 — Matrice delle transizioni di stato: righe nearest-node, colonne nearest-edge

**File:** [snapping_sensitivity_transitions.csv](../outputs/tables/snapping_sensitivity_transitions.csv) · **Record:** 4 · **Campi:** 5.

**Intestazioni originali:** `Nearest-Node`, `reachable`, `beyond_threshold`, `unreachable`, `not_evaluable`.

**Campione dell’output** (tutte le righe).

| Nearest-Node | reachable | beyond_threshold | unreachable | not_evaluable |
| --- | --- | --- | --- | --- |
| reachable | 4931 | 58 | 0 | 0 |
| beyond_threshold | 113 | 1266 | 0 | 0 |
| unreachable | 14 | 3 | 17 | 0 |
| not_evaluable | 0 | 0 | 0 | 0 |

#### Confronto euclideo-reticolare

##### TDF-25 — Confronto analitico dei due modelli per origine e categoria

**File:** [accessibility_comparison.csv](../outputs/tables/accessibility_comparison.csv) · **Record:** 6402 · **Campi:** 26.

**Intestazioni originali:** `section_id`, `category`, `population`, `min_distance_m_euclidean`, `min_time_s_euclidean`, `reachable_15min_euclidean`, `evaluation_status_euclidean`, `service_id_euclidean`, `destination_id_euclidean`, `min_distance_m_network`, `min_time_s_network`, `reachable_15min_network`, `evaluation_status_network`, `service_id_network`, `destination_id_network`, `valid_numeric_comparison`, `distance_difference_m`, `time_difference_s`, `time_difference_min`, `distance_increase_pct`, `time_increase_pct`, `detour_factor`, `high_detour`, `same_service`, `same_destination`, `reachability_comparison`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | category | min_distance_m_euclidean | min_distance_m_network | distance_difference_m | detour_factor | reachability_comparison |
| --- | --- | --- | --- | --- | --- | --- |
| 651160000001 | green_areas | 56,7551 | 70,1385 | 13,3834 | 1,2358 | both_reachable |
| 651160000001 | pharmacies | 317,3254 | 354,7261 | 37,4006 | 1,1179 | both_reachable |
| 651160000001 | public_transport | 108,0445 | 149,0416 | 40,9971 | 1,3794 | both_reachable |

##### TDF-26 — Statistiche delle differenze di distanza e tempo

**File:** [comparison_distance_statistics.csv](../outputs/tables/comparison_distance_statistics.csv) · **Record:** 8 · **Campi:** 5.

**Intestazioni originali:** `statistic`, `distance_difference_m`, `time_difference_min`, `distance_increase_pct`, `time_increase_pct`.

**Campione dell’output** (prime tre righe).

| statistic | distance_difference_m | time_difference_min | distance_increase_pct | time_increase_pct |
| --- | --- | --- | --- | --- |
| count | 6385 | 6385 | 6385 | 6385 |
| mean | 321,7989 | 4,827 | 80,7564 | 80,7564 |
| std | 449,3836 | 6,7408 | 97,4486 | 97,4486 |

##### TDF-27 — Statistiche complessive del fattore di deviazione

**File:** [comparison_detour_statistics.csv](../outputs/tables/comparison_detour_statistics.csv) · **Record:** 11 · **Campi:** 2.

**Intestazioni originali:** `statistic`, `value`.

**Campione dell’output** (prime tre righe).

| statistic | value |
| --- | --- |
| count | 6385 |
| mean | 1,8076 |
| std | 0,9745 |

##### TDF-28 — Fattore di deviazione per categoria

**File:** [comparison_detour_by_category.csv](../outputs/tables/comparison_detour_by_category.csv) · **Record:** 6 · **Campi:** 8.

**Intestazioni originali:** `category`, `valid_combinations`, `mean_detour_factor`, `median_detour_factor`, `p90_detour_factor`, `p95_detour_factor`, `max_detour_factor`, `weighted_mean_detour_factor`.

**Campione dell’output** (tutte le righe).

| category | valid_combinations | mean_detour_factor | median_detour_factor | p90_detour_factor | p95_detour_factor | max_detour_factor | weighted_mean_detour_factor |
| --- | --- | --- | --- | --- | --- | --- | --- |
| green_areas | 1065 | 2,0397 | 1,6395 | 3,229 | 4,0231 | 17,8555 | 2,118 |
| sports | 1064 | 1,9728 | 1,6482 | 2,9234 | 3,6363 | 29,6441 | 2,0429 |
| supermarkets | 1064 | 1,7034 | 1,4879 | 2,4682 | 2,8934 | 8,1914 | 1,8532 |
| public_transport | 1064 | 1,8673 | 1,5776 | 2,6945 | 3,3139 | 14,168 | 1,8099 |
| schools | 1064 | 1,7091 | 1,4495 | 2,4066 | 2,8823 | 12,8345 | 1,7306 |
| pharmacies | 1064 | 1,5529 | 1,3975 | 2,0883 | 2,5535 | 7,2047 | 1,5342 |

##### TDF-29 — Fattore di deviazione per origine

**File:** [comparison_detour_by_origin.csv](../outputs/tables/comparison_detour_by_origin.csv) · **Record:** 1067 · **Campi:** 6.

**Intestazioni originali:** `section_id`, `mean_detour_factor`, `median_detour_factor`, `max_detour_factor`, `valid_detour_categories`, `high_detour_categories`.

**Campione dell’output** (prime tre righe).

| section_id | mean_detour_factor | median_detour_factor | max_detour_factor | valid_detour_categories | high_detour_categories |
| --- | --- | --- | --- | --- | --- |
| 651160000001 | 1,2062 | 1,1753 | 1,3794 | 6 | 0 |
| 651160000002 | 1,1547 | 1,1184 | 1,3046 | 6 | 0 |
| 651160000003 | 2,4651 | 1,5268 | 6,9533 | 6 | 1 |

##### TDF-30 — Distribuzione delle classi del fattore di deviazione

**File:** [comparison_detour_class_summary.csv](../outputs/tables/comparison_detour_class_summary.csv) · **Record:** 5 · **Campi:** 4.

**Intestazioni originali:** `detour_class`, `origin_count`, `population`, `population_pct`.

**Campione dell’output** (tutte le righe).

| detour_class | origin_count | population | population_pct |
| --- | --- | --- | --- |
| 1–1,5 | 276 | 29386 | 22,9386 |
| >1,5–2 | 541 | 66571 | 51,9652 |
| >2–3 | 221 | 28547 | 22,2837 |
| >3–5 | 26 | 3068 | 2,3949 |
| >5 | 1 | 345 | 0,2693 |

##### TDF-31 — Dieci combinazioni con maggiore fattore di deviazione

**File:** [comparison_top_detour.csv](../outputs/tables/comparison_top_detour.csv) · **Record:** 10 · **Campi:** 8.

**Intestazioni originali:** `section_id`, `category`, `population`, `min_distance_m_euclidean`, `min_distance_m_network`, `distance_difference_m`, `time_difference_min`, `detour_factor`.

**Campione dell’output** (prime tre righe).

| section_id | category | population | min_distance_m_euclidean | min_distance_m_network | distance_difference_m | time_difference_min | detour_factor |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 651160001005 | sports | 345 | 50,0926 | 1484,9513 | 1434,8587 | 21,5229 | 29,6441 |
| 651160000092 | green_areas | 75 | 50,0301 | 893,3108 | 843,2807 | 12,6492 | 17,8555 |
| 651160000646 | public_transport | 117 | 41,4182 | 586,8115 | 545,3933 | 8,1809 | 14,168 |

##### TDF-32 — Dieci combinazioni con maggiore differenza assoluta di distanza

**File:** [comparison_top_distance_difference.csv](../outputs/tables/comparison_top_distance_difference.csv) · **Record:** 10 · **Campi:** 8.

**Intestazioni originali:** `section_id`, `category`, `population`, `min_distance_m_euclidean`, `min_distance_m_network`, `distance_difference_m`, `time_difference_min`, `detour_factor`.

**Campione dell’output** (prime tre righe).

| section_id | category | population | min_distance_m_euclidean | min_distance_m_network | distance_difference_m | time_difference_min | detour_factor |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 651160001190 | pharmacies | 11 | 2047,5626 | 6663,434 | 4615,8714 | 69,2381 | 3,2543 |
| 651160001190 | public_transport | 11 | 2056,7484 | 6662,7126 | 4605,9642 | 69,0895 | 3,2394 |
| 651160001190 | green_areas | 11 | 1927,9481 | 6154,7417 | 4226,7935 | 63,4019 | 3,1924 |

##### TDF-33 — Combinazioni con fattore almeno pari al 95° percentile

**File:** [comparison_high_detour.csv](../outputs/tables/comparison_high_detour.csv) · **Record:** 320 · **Campi:** 23.

**Intestazioni originali:** `section_id`, `category`, `population`, `min_distance_m_euclidean`, `min_time_s_euclidean`, `reachable_15min_euclidean`, `evaluation_status_euclidean`, `service_id_euclidean`, `destination_id_euclidean`, `min_distance_m_network`, `min_time_s_network`, `reachable_15min_network`, `evaluation_status_network`, `service_id_network`, `destination_id_network`, `valid_numeric_comparison`, `distance_difference_m`, `time_difference_s`, `time_difference_min`, `distance_increase_pct`, `time_increase_pct`, `detour_factor`, `high_detour`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | category | population | detour_factor | high_detour |
| --- | --- | --- | --- | --- |
| 651160000003 | green_areas | 146 | 6,9533 | True |
| 651160000020 | green_areas | 38 | 4,6334 | True |
| 651160000022 | pharmacies | 30 | 4,2934 | True |

##### TDF-34 — Concordanza di servizio e destinazione selezionati

**File:** [comparison_service_selection.csv](../outputs/tables/comparison_service_selection.csv) · **Record:** 4 · **Campi:** 3.

**Intestazioni originali:** `indicator`, `combinations`, `percentage`.

**Campione dell’output** (tutte le righe).

| indicator | combinations | percentage |
| --- | --- | --- |
| Stesso servizio | 4702 | 73,6413 |
| Servizio differente | 1683 | 26,3587 |
| Stessa destinazione | 4649 | 72,8113 |
| Destinazione differente | 1736 | 27,1887 |

##### TDF-35 — Distribuzione degli esiti congiunti di raggiungibilità

**File:** [comparison_reachability_summary.csv](../outputs/tables/comparison_reachability_summary.csv) · **Record:** 5 · **Campi:** 3.

**Intestazioni originali:** `reachability_comparison`, `combinations`, `percentage`.

**Campione dell’output** (tutte le righe).

| reachability_comparison | combinations | percentage |
| --- | --- | --- |
| both_reachable | 5058 | 79,0066 |
| euclidean_only | 602 | 9,4033 |
| network_only | 0 | 0 |
| neither_reachable | 742 | 11,5901 |
| not_evaluable | 0 | 0 |

##### TDF-36 — Esiti congiunti per categoria

**File:** [comparison_reachability_by_category.csv](../outputs/tables/comparison_reachability_by_category.csv) · **Record:** 6 · **Campi:** 13.

**Intestazioni originali:** `category`, `both_reachable`, `euclidean_only`, `network_only`, `neither_reachable`, `not_evaluable`, `total_origins`, `evaluable_origins`, `euclidean_reachable`, `network_reachable`, `euclidean_reachable_pct`, `network_reachable_pct`, `overestimation_pp`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| category | both_reachable | euclidean_only | network_only | neither_reachable | not_evaluable | overestimation_pp |
| --- | --- | --- | --- | --- | --- | --- |
| schools | 677 | 166 | 0 | 224 | 0 | 15,5576 |
| supermarkets | 837 | 108 | 0 | 122 | 0 | 10,1218 |
| sports | 925 | 105 | 0 | 37 | 0 | 9,8407 |
| green_areas | 885 | 84 | 0 | 98 | 0 | 7,8725 |
| pharmacies | 835 | 76 | 0 | 156 | 0 | 7,1228 |
| public_transport | 899 | 63 | 0 | 105 | 0 | 5,9044 |

##### TDF-37 — Confronto della copertura demografica per categoria

**File:** [comparison_population_coverage.csv](../outputs/tables/comparison_population_coverage.csv) · **Record:** 6 · **Campi:** 15.

**Intestazioni originali:** `category`, `both_reachable`, `euclidean_only`, `network_only`, `neither_reachable`, `not_evaluable`, `total_localizable_population`, `evaluable_population`, `non_localizable_population`, `euclidean_served_population`, `network_served_population`, `population_losing_access`, `euclidean_coverage_pct`, `network_coverage_pct`, `coverage_difference_pp`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| category | euclidean_served_population | network_served_population | population_losing_access | euclidean_coverage_pct | network_coverage_pct | coverage_difference_pp |
| --- | --- | --- | --- | --- | --- | --- |
| schools | 98107 | 81222 | 16885 | 76,5821 | 63,4017 | 13,1804 |
| supermarkets | 114052 | 100980 | 13072 | 89,0287 | 78,8247 | 10,204 |
| pharmacies | 108376 | 95364 | 13012 | 84,598 | 74,4409 | 10,1571 |
| green_areas | 116838 | 105869 | 10969 | 91,2034 | 82,6411 | 8,5624 |
| sports | 124721 | 113872 | 10849 | 97,3569 | 88,8882 | 8,4687 |
| public_transport | 115358 | 104832 | 10526 | 90,0482 | 81,8316 | 8,2166 |

##### TDF-38 — Confronto dei punteggi e delle priorità per origine

**File:** [comparison_scores_by_origin.csv](../outputs/tables/comparison_scores_by_origin.csv) · **Record:** 1067 · **Campi:** 16.

**Intestazioni originali:** `section_id`, `population`, `evaluated_categories_euclidean`, `evaluated_categories_network`, `score_euclidean`, `score_network`, `lost_categories`, `gained_categories`, `index_euclidean`, `index_network`, `score_difference`, `index_difference`, `score_decreased`, `priority_euclidean`, `priority_network`, `priority_comparison`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | population | score_euclidean | score_network | lost_categories | priority_comparison |
| --- | --- | --- | --- | --- | --- |
| 651160000001 | 514 | 4 | 4 | 0 | never_priority |
| 651160000002 | 350 | 4 | 4 | 0 | never_priority |
| 651160000003 | 146 | 5 | 3 | 2 | never_priority |

##### TDF-39 — Distribuzione comparativa dei punteggi

**File:** [comparison_score_distribution.csv](../outputs/tables/comparison_score_distribution.csv) · **Record:** 7 · **Campi:** 8.

**Intestazioni originali:** `score`, `euclidean_origins`, `network_origins`, `euclidean_population`, `network_population`, `euclidean_population_pct`, `network_population_pct`, `population_difference`.

**Campione dell’output** (prime tre righe).

| score | euclidean_origins | network_origins | euclidean_population | network_population | euclidean_population_pct | network_population_pct | population_difference |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 35 | 84 | 3251 | 7607 | 2,5377 | 5,938 | 4356 |
| 1 | 36 | 52 | 4292 | 7687 | 3,3503 | 6,0005 | 3395 |
| 2 | 11 | 39 | 1504 | 5952 | 1,174 | 4,6461 | 4448 |

##### TDF-40 — Indicatori compositi dei due modelli

**File:** [comparison_index_summary.csv](../outputs/tables/comparison_index_summary.csv) · **Record:** 2 · **Campi:** 5.

**Intestazioni originali:** `model`, `mean_score`, `weighted_mean_score`, `mean_index_pct`, `weighted_index_pct`.

**Campione dell’output** (tutte le righe).

| model | mean_score | weighted_mean_score | mean_index_pct | weighted_index_pct |
| --- | --- | --- | --- | --- |
| euclidean | 5,3046 | 5,2882 | 88,4099 | 88,1362 |
| network | 4,7404 | 4,7003 | 79,0066 | 78,338 |

##### TDF-41 — Distribuzione del numero di categorie perse

**File:** [comparison_score_loss.csv](../outputs/tables/comparison_score_loss.csv) · **Record:** 7 · **Campi:** 5.

**Intestazioni originali:** `lost_categories`, `origin_count`, `population`, `origin_pct`, `population_pct`.

**Campione dell’output** (prime tre righe).

| lost_categories | origin_count | population | origin_pct | population_pct |
| --- | --- | --- | --- | --- |
| 0 | 730 | 85973 | 68,4161 | 67,1103 |
| 1 | 207 | 22483 | 19,4002 | 17,5502 |
| 2 | 61 | 11578 | 5,717 | 9,0378 |

##### TDF-42 — Distribuzione delle transizioni di priorità

**File:** [comparison_priority_summary.csv](../outputs/tables/comparison_priority_summary.csv) · **Record:** 5 · **Campi:** 5.

**Intestazioni originali:** `priority_comparison`, `origin_count`, `population`, `origin_pct`, `population_pct`.

**Campione dell’output** (tutte le righe).

| priority_comparison | origin_count | population | origin_pct | population_pct |
| --- | --- | --- | --- | --- |
| not_evaluable | 0 | 0 | 0 | 0 |
| never_priority | 892 | 106861 | 83,5989 | 83,4154 |
| always_priority | 82 | 9047 | 7,6851 | 7,0621 |
| new_network_priority | 93 | 12199 | 8,716 | 9,5225 |
| euclidean_only_priority | 0 | 0 | 0 | 0 |

##### TDF-43 — Dimensione delle priorità per modello

**File:** [comparison_priority_by_model.csv](../outputs/tables/comparison_priority_by_model.csv) · **Record:** 2 · **Campi:** 4.

**Intestazioni originali:** `model`, `priority_origins`, `priority_population`, `priority_population_pct`.

**Campione dell’output** (tutte le righe).

| model | priority_origins | priority_population | priority_population_pct |
| --- | --- | --- | --- |
| euclidean | 82 | 9047 | 7,0621 |
| network | 175 | 21246 | 16,5846 |

##### TDF-44 — Origini che diventano prioritarie nel modello reticolare

**File:** [comparison_new_priority_areas.csv](../outputs/tables/comparison_new_priority_areas.csv) · **Record:** 93 · **Campi:** 20.

**Intestazioni originali:** `section_id`, `population`, `area_km2`, `pop_density`, `x_utm`, `y_utm`, `evaluated_categories_euclidean`, `evaluated_categories_network`, `score_euclidean`, `score_network`, `lost_categories`, `gained_categories`, `index_euclidean`, `index_network`, `score_difference`, `index_difference`, `score_decreased`, `priority_euclidean`, `priority_network`, `priority_comparison`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | population | score_euclidean | score_network | lost_categories | priority_comparison |
| --- | --- | --- | --- | --- | --- |
| 651160001045 | 257 | 4 | 0 | 4 | new_network_priority |
| 651160001061 | 196 | 4 | 0 | 4 | new_network_priority |
| 651160001184 | 182 | 5 | 0 | 5 | new_network_priority |


#### Localizzazione e allocazione

##### TDF-45 — Domanda incrementale per categoria

**File:** [location_demand_summary.csv](../outputs/tables/location_demand_summary.csv) · **Record:** 2 · **Campi:** 8.

**Intestazioni originali:** `category`, `baseline_served_population`, `unserved_origins`, `unserved_population`, `priority_unserved_origins`, `priority_unserved_population`, `beyond_threshold_origins`, `unreachable_origins`.

**Campione dell’output** (tutte le righe).

| category | baseline_served_population | unserved_origins | unserved_population | priority_unserved_origins | priority_unserved_population | beyond_threshold_origins | unreachable_origins |
| --- | --- | --- | --- | --- | --- | --- | --- |
| schools | 81222 | 390 | 46885 | 171 | 20824 | 387 | 3 |
| pharmacies | 95364 | 232 | 32743 | 173 | 21200 | 229 | 3 |

##### TDF-46 — Copertura potenziale dei candidati

**File:** [location_coverage_summary.csv](../outputs/tables/location_coverage_summary.csv) · **Record:** 2 · **Campi:** 13.

**Intestazioni originali:** `category`, `demand_origins`, `total_candidates`, `useful_candidates`, `zero_benefit_candidates`, `positive_coverage_pairs`, `coverable_origins`, `non_coverable_origins`, `coverable_population`, `non_coverable_population`, `coverable_priority_population`, `best_single_candidate_population`, `best_single_candidate_priority_population`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| category | demand_origins | total_candidates | useful_candidates | zero_benefit_candidates | positive_coverage_pairs | coverable_origins | non_coverable_origins |
| --- | --- | --- | --- | --- | --- | --- | --- |
| schools | 390 | 5561 | 4901 | 660 | 97994 | 388 | 2 |
| pharmacies | 232 | 5561 | 3589 | 1972 | 21335 | 230 | 2 |

##### TDF-47 — Riduzione dei candidati equivalenti o inutili

**File:** [location_candidate_reduction.csv](../outputs/tables/location_candidate_reduction.csv) · **Record:** 2 · **Campi:** 8.

**Intestazioni originali:** `category`, `initial_candidates`, `zero_benefit_removed`, `equivalent_removed`, `retained_candidates`, `reduction_pct`, `positive_pairs_before`, `positive_pairs_after`.

**Campione dell’output** (tutte le righe).

| category | initial_candidates | zero_benefit_removed | equivalent_removed | retained_candidates | reduction_pct | positive_pairs_before | positive_pairs_after |
| --- | --- | --- | --- | --- | --- | --- | --- |
| schools | 5561 | 660 | 3206 | 1695 | 69,5199 | 97994 | 41821 |
| pharmacies | 5561 | 1972 | 2845 | 744 | 86,6211 | 21335 | 5785 |

##### TDF-48 — Diagnostica delle origini non copribili

**File:** [location_non_coverable_diagnostics.csv](../outputs/tables/location_non_coverable_diagnostics.csv) · **Record:** 2 · **Campi:** 12.

**Intestazioni originali:** `section_id`, `population`, `routing_node_id`, `connector_time_s`, `nearest_candidate_id`, `nearest_candidate_time_s`, `nearest_candidate_time_min`, `nearest_external_node_id`, `nearest_external_time_s`, `nearest_external_time_min`, `internal_reachable_15min`, `external_reachable_15min`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| section_id | population | routing_node_id | connector_time_s | nearest_candidate_id | nearest_candidate_time_s | nearest_candidate_time_min | nearest_external_node_id |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 651160001187 | 23 | -808 | 165,8705 | 2728604027 | 906,4615 | 15,1077 | 10576936793 |
| 651160001191 | 80 | -1256 | 59,3792 | 9253879516 | 1144,5329 | 19,0755 | 12087804565 |

##### TDF-49 — Soluzioni MCLP e stato del solutore

**File:** [location_optimization_results.csv](../outputs/tables/location_optimization_results.csv) · **Record:** 12 · **Campi:** 11.

**Intestazioni originali:** `scenario_id`, `category`, `objective`, `facility_count`, `selected_candidate_ids`, `newly_covered_origins`, `newly_covered_population`, `newly_covered_priority_population`, `solver_status`, `mip_gap`, `execution_time_s`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| scenario_id | category | objective | facility_count | selected_candidate_ids | newly_covered_origins | newly_covered_population | newly_covered_priority_population |
| --- | --- | --- | --- | --- | --- | --- | --- |
| pharmacies_efficiency_p1 | pharmacies | efficiency | 1 | [12669554885] | 26 | 6872 | 3917 |
| pharmacies_efficiency_p2 | pharmacies | efficiency | 2 | [2063363994, 12669554885] | 46 | 10801 | 5844 |
| pharmacies_efficiency_p3 | pharmacies | efficiency | 3 | [2063363994, 6276907009, 12669554885] | 58 | 13757 | 5844 |

##### TDF-50 — Indicatori demografici e benefici marginali degli scenari

**File:** [location_scenario_results.csv](../outputs/tables/location_scenario_results.csv) · **Record:** 12 · **Campi:** 23.

**Intestazioni originali:** `scenario_id`, `category`, `objective`, `facility_count`, `baseline_served_population`, `scenario_served_population`, `newly_covered_population`, `newly_covered_priority_population`, `remaining_unserved_population`, `baseline_coverage_pct`, `scenario_coverage_pct`, `coverage_gain_pp`, `baseline_weighted_index_pct`, `scenario_weighted_index_pct`, `weighted_index_gain_pp`, `scenario_unweighted_index_pct`, `remaining_priority_origins`, `remaining_priority_population`, `origins_exiting_priority`, `population_exiting_priority`, `fully_accessible_population`, `marginal_population_gain`, `marginal_priority_population_gain`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| scenario_id | category | objective | facility_count | baseline_served_population | scenario_served_population | newly_covered_population | newly_covered_priority_population |
| --- | --- | --- | --- | --- | --- | --- | --- |
| pharmacies_efficiency_p1 | pharmacies | efficiency | 1 | 95364 | 102236 | 6872 | 3917 |
| pharmacies_efficiency_p2 | pharmacies | efficiency | 2 | 95364 | 106165 | 10801 | 5844 |
| pharmacies_efficiency_p3 | pharmacies | efficiency | 3 | 95364 | 109121 | 13757 | 5844 |

##### TDF-51 — Confronto tra efficienza ed equità

**File:** [location_scenario_tradeoffs.csv](../outputs/tables/location_scenario_tradeoffs.csv) · **Record:** 6 · **Campi:** 10.

**Intestazioni originali:** `category`, `facility_count`, `efficiency_total_gain`, `equity_total_gain`, `efficiency_priority_gain`, `equity_priority_gain`, `total_population_sacrifice`, `additional_priority_population`, `efficiency_remaining_priority_origins`, `equity_remaining_priority_origins`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| category | facility_count | efficiency_total_gain | equity_total_gain | efficiency_priority_gain | equity_priority_gain | total_population_sacrifice | additional_priority_population |
| --- | --- | --- | --- | --- | --- | --- | --- |
| schools | 1 | 13324 | 4412 | 3367 | 4084 | 8912 | 717 |
| schools | 2 | 17420 | 6731 | 3971 | 6403 | 10689 | 2432 |
| schools | 3 | 21363 | 9127 | 3971 | 7911 | 12236 | 3940 |
| pharmacies | 1 | 6872 | 4412 | 3917 | 4084 | 2460 | 167 |
| pharmacies | 2 | 10801 | 6731 | 5844 | 6403 | 4070 | 559 |
| pharmacies | 3 | 13757 | 10660 | 5844 | 8330 | 3097 | 2486 |

##### TDF-52 — Risultati e allocazione per origine e scenario

**File:** [location_origin_allocation.csv](../outputs/tables/location_origin_allocation.csv) · **Record:** 12804 · **Campi:** 22.

**Intestazioni originali:** `section_id`, `scenario_id`, `category`, `objective`, `facility_count`, `population`, `baseline_reachable`, `scenario_reachable`, `newly_covered`, `baseline_score`, `scenario_score`, `baseline_priority`, `scenario_priority`, `exits_priority`, `nearest_new_candidate_id`, `min_time_to_new_service_s`, `baseline_min_time_s`, `scenario_min_time_s`, `allocated_candidate_id`, `scenario_accessibility_class`, `scenario_index_pct`, `coverage_change`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | scenario_id | category | objective | facility_count | population | baseline_reachable | scenario_reachable |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 651160000001 | pharmacies_efficiency_p1 | pharmacies | efficiency | 1 | 514 | True | True |
| 651160000002 | pharmacies_efficiency_p1 | pharmacies | efficiency | 1 | 350 | True | True |
| 651160000003 | pharmacies_efficiency_p1 | pharmacies | efficiency | 1 | 146 | True | True |

##### TDF-53 — Domanda allocata a ciascun nuovo servizio simulato

**File:** [location_facility_allocation.csv](../outputs/tables/location_facility_allocation.csv) · **Record:** 24 · **Campi:** 10.

**Intestazioni originali:** `scenario_id`, `category`, `objective`, `facility_count`, `candidate_id`, `allocated_origins`, `allocated_population`, `allocated_priority_population`, `mean_travel_time_s`, `max_travel_time_s`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| scenario_id | category | objective | facility_count | candidate_id | allocated_origins | allocated_population | allocated_priority_population |
| --- | --- | --- | --- | --- | --- | --- | --- |
| pharmacies_efficiency_p1 | pharmacies | efficiency | 1 | 12669554885 | 26 | 6872 | 3917 |
| pharmacies_efficiency_p2 | pharmacies | efficiency | 2 | 2063363994 | 20 | 3929 | 1927 |
| pharmacies_efficiency_p2 | pharmacies | efficiency | 2 | 12669554885 | 26 | 6872 | 3917 |

##### TDF-54 — Distribuzione delle classi di copertura per scenario

**File:** [location_coverage_changes.csv](../outputs/tables/location_coverage_changes.csv) · **Record:** 48 · **Campi:** 7.

**Intestazioni originali:** `scenario_id`, `category`, `objective`, `facility_count`, `coverage_change`, `sections`, `population`.

**Campione dell’output** (prime tre righe).

| scenario_id | category | objective | facility_count | coverage_change | sections | population |
| --- | --- | --- | --- | --- | --- | --- |
| pharmacies_efficiency_p1 | pharmacies | efficiency | 1 | already_served | 835 | 95364 |
| pharmacies_efficiency_p1 | pharmacies | efficiency | 1 | newly_covered | 26 | 6872 |
| pharmacies_efficiency_p1 | pharmacies | efficiency | 1 | not_evaluated | 311 | 29 |

#### Sensibilità alla velocità pedonale

##### TDF-55 — Parametri di velocità e distanza percorribile

**File:** [speed_parameters.csv](../outputs/tables/speed_parameters.csv) · **Record:** 3 · **Campi:** 6.

**Intestazioni originali:** `walking_speed_kmh`, `walking_speed_ms`, `threshold_min`, `max_distance_m`, `time_scaling_factor`, `exceeds_study_buffer`.

**Campione dell’output** (tutte le righe).

| walking_speed_kmh | walking_speed_ms | threshold_min | max_distance_m | time_scaling_factor | exceeds_study_buffer |
| --- | --- | --- | --- | --- | --- |
| 3 | 0,8333 | 15 | 750 | 1,3333 | False |
| 4 | 1,1111 | 15 | 1000 | 1 | False |
| 5 | 1,3889 | 15 | 1250 | 0,8 | True |

##### TDF-56 — Popolazione dei gruppi territoriali

**File:** [speed_buffer_group_summary.csv](../outputs/tables/speed_buffer_group_summary.csv) · **Record:** 2 · **Campi:** 6.

**Intestazioni originali:** `buffer_group`, `origins`, `population`, `min_boundary_distance_m`, `max_boundary_distance_m`, `population_pct`.

**Campione dell’output** (tutte le righe).

| buffer_group | origins | population | min_boundary_distance_m | max_boundary_distance_m | population_pct |
| --- | --- | --- | --- | --- | --- |
| interior | 913 | 115224 | 1250,4461 | 3543,4534 | 89,9436 |
| potentially_exposed | 154 | 12883 | 1041,9442 | 1249,2404 | 10,0564 |

##### TDF-57 — Esposizione potenziale al limite per velocità

**File:** [speed_buffer_exposure_summary.csv](../outputs/tables/speed_buffer_exposure_summary.csv) · **Record:** 3 · **Campi:** 5.

**Intestazioni originali:** `walking_speed_kmh`, `max_distance_m`, `potentially_exposed_origins`, `potentially_exposed_population`, `potentially_exposed_population_pct`.

**Campione dell’output** (tutte le righe).

| walking_speed_kmh | max_distance_m | potentially_exposed_origins | potentially_exposed_population | potentially_exposed_population_pct |
| --- | --- | --- | --- | --- |
| 3 | 750 | 0 | 0 | 0 |
| 4 | 1000 | 0 | 0 | 0 |
| 5 | 1250 | 154 | 12883 | 10,0564 |

##### TDF-58 — Conteggi degli stati di raggiungibilità

**File:** [speed_status_summary.csv](../outputs/tables/speed_status_summary.csv) · **Record:** 3 · **Campi:** 6.

**Intestazioni originali:** `walking_speed_kmh`, `reachable`, `beyond_threshold`, `unreachable`, `not_evaluable`, `total`.

**Campione dell’output** (tutte le righe).

| walking_speed_kmh | reachable | beyond_threshold | unreachable | not_evaluable | total |
| --- | --- | --- | --- | --- | --- |
| 3 | 4349 | 2036 | 17 | 0 | 6402 |
| 4 | 5058 | 1327 | 17 | 0 | 6402 |
| 5 | 5380 | 1005 | 17 | 0 | 6402 |

##### TDF-59 — Valutazioni per origine, categoria e velocità

**File:** [speed_accessibility.csv](../outputs/tables/speed_accessibility.csv) · **Record:** 19206 · **Campi:** 20.

**Intestazioni originali:** `section_id`, `category`, `population`, `min_distance_m`, `baseline_min_time_s`, `baseline_reachable_15min`, `baseline_evaluation_status`, `service_id`, `destination_id`, `boundary_distance_m`, `safe_at_5kmh`, `buffer_group`, `walking_speed_kmh`, `walking_speed_ms`, `max_distance_m`, `min_time_s`, `min_time_min`, `reachable_15min`, `evaluation_status`, `potential_buffer_exposure`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | category | population | min_distance_m | baseline_min_time_s | baseline_reachable_15min | baseline_evaluation_status | service_id |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 651160000001 | green_areas | 514 | 70,1385 | 63,1247 | True | reachable | green_areas_way_342309824 |
| 651160000001 | pharmacies | 514 | 354,7261 | 319,2534 | True | reachable | pharmacies_node_6425993732 |
| 651160000001 | public_transport | 514 | 149,0416 | 134,1374 | True | reachable | public_transport_node_9753718118 |

##### TDF-60 — Copertura demografica per categoria e velocità

**File:** [speed_category_coverage.csv](../outputs/tables/speed_category_coverage.csv) · **Record:** 18 · **Campi:** 12.

**Intestazioni originali:** `walking_speed_kmh`, `category`, `total_origins`, `total_population`, `reachable_origins`, `covered_population`, `beyond_threshold_population`, `unreachable_population`, `not_evaluable_population`, `underserved_population`, `coverage_pct`, `reachable_origins_pct`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| walking_speed_kmh | category | total_origins | total_population | reachable_origins | covered_population | beyond_threshold_population | unreachable_population |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | green_areas | 1067 | 128107 | 792 | 92218 | 35699 | 190 |
| 3 | pharmacies | 1067 | 128107 | 737 | 80414 | 47494 | 199 |
| 3 | public_transport | 1067 | 128107 | 763 | 88801 | 39107 | 199 |

##### TDF-61 — Confronto delle coperture e differenze in punti percentuali

**File:** [speed_category_comparison.csv](../outputs/tables/speed_category_comparison.csv) · **Record:** 6 · **Campi:** 7.

**Intestazioni originali:** `category`, `coverage_3kmh_pct`, `coverage_4kmh_pct`, `coverage_5kmh_pct`, `gain_3_to_4_pp`, `gain_4_to_5_pp`, `gain_3_to_5_pp`.

**Campione dell’output** (tutte le righe).

| category | coverage_3kmh_pct | coverage_4kmh_pct | coverage_5kmh_pct | gain_3_to_4_pp | gain_4_to_5_pp | gain_3_to_5_pp |
| --- | --- | --- | --- | --- | --- | --- |
| schools | 50,9964 | 63,4017 | 72,7665 | 12,4053 | 9,3648 | 21,7701 |
| pharmacies | 62,771 | 74,4409 | 80,8676 | 11,6699 | 6,4267 | 18,0966 |
| public_transport | 69,3178 | 81,8316 | 86,0492 | 12,5138 | 4,2176 | 16,7313 |
| sports | 75,362 | 88,8882 | 91,5297 | 13,5262 | 2,6415 | 16,1677 |
| green_areas | 71,9851 | 82,6411 | 88,0826 | 10,6559 | 5,4415 | 16,0975 |
| supermarkets | 68,2133 | 78,8247 | 83,9205 | 10,6114 | 5,0957 | 15,7072 |

##### TDF-62 — Residenti serviti e incrementi per categoria

**File:** [speed_population_comparison.csv](../outputs/tables/speed_population_comparison.csv) · **Record:** 6 · **Campi:** 7.

**Intestazioni originali:** `category`, `population_3kmh`, `population_4kmh`, `population_5kmh`, `gain_3_to_4`, `gain_4_to_5`, `gain_3_to_5`.

**Campione dell’output** (tutte le righe).

| category | population_3kmh | population_4kmh | population_5kmh | gain_3_to_4 | gain_4_to_5 | gain_3_to_5 |
| --- | --- | --- | --- | --- | --- | --- |
| supermarkets | 87386 | 100980 | 107508 | 13594 | 6528 | 20122 |
| pharmacies | 80414 | 95364 | 103597 | 14950 | 8233 | 23183 |
| schools | 65330 | 81222 | 93219 | 15892 | 11997 | 27889 |
| green_areas | 92218 | 105869 | 112840 | 13651 | 6971 | 20622 |
| public_transport | 88801 | 104832 | 110235 | 16031 | 5403 | 21434 |
| sports | 96544 | 113872 | 117256 | 17328 | 3384 | 20712 |

##### TDF-63 — Punteggio, indice, classe e priorità per origine e velocità

**File:** [speed_section_scores.csv](../outputs/tables/speed_section_scores.csv) · **Record:** 3201 · **Campi:** 16.

**Intestazioni originali:** `walking_speed_kmh`, `section_id`, `population`, `evaluated_categories`, `accessibility_score`, `boundary_distance_m`, `safe_at_5kmh`, `buffer_group`, `potential_buffer_exposure`, `accessibility_index_pct`, `population_weighted_score`, `population_weighted_index`, `accessibility_class`, `is_priority`, `priority_population`, `full_access_population`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| walking_speed_kmh | section_id | population | evaluated_categories | accessibility_score | boundary_distance_m | safe_at_5kmh | buffer_group |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | 651160000001 | 514 | 6 | 3 | 2061,1039 | True | interior |
| 3 | 651160000002 | 350 | 6 | 3 | 1636,1451 | True | interior |
| 3 | 651160000003 | 146 | 6 | 3 | 1962,6738 | True | interior |

##### TDF-64 — Indici e indicatori complessivi per velocità

**File:** [speed_index_summary.csv](../outputs/tables/speed_index_summary.csv) · **Record:** 3 · **Campi:** 13.

**Intestazioni originali:** `walking_speed_kmh`, `origins`, `population`, `unweighted_mean_score`, `unweighted_index_pct`, `priority_origins`, `priority_population`, `full_access_population`, `weighted_mean_score`, `weighted_index_pct`, `priority_population_pct`, `full_access_population_pct`, `weighted_index_change_pp`.

**Campione dell’output** (tutte le righe, colonne selezionate).

| walking_speed_kmh | origins | population | unweighted_mean_score | unweighted_index_pct | priority_origins | priority_population | full_access_population |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | 1067 | 128107 | 4,0759 | 67,9319 | 223 | 29122 | 34002 |
| 4 | 1067 | 128107 | 4,7404 | 79,0066 | 175 | 21246 | 67147 |
| 5 | 1067 | 128107 | 5,0422 | 84,0362 | 143 | 15884 | 84626 |

##### TDF-65 — Distribuzione dei punteggi per velocità

**File:** [speed_score_distribution.csv](../outputs/tables/speed_score_distribution.csv) · **Record:** 21 · **Campi:** 6.

**Intestazioni originali:** `walking_speed_kmh`, `accessibility_score`, `origins`, `population`, `origins_pct`, `population_pct`.

**Campione dell’output** (prime tre righe).

| walking_speed_kmh | accessibility_score | origins | population | origins_pct | population_pct |
| --- | --- | --- | --- | --- | --- |
| 3 | 0 | 116 | 12481 | 10,8716 | 9,7426 |
| 3 | 1 | 57 | 10118 | 5,3421 | 7,8981 |
| 3 | 2 | 50 | 6523 | 4,686 | 5,0918 |

##### TDF-66 — Distribuzione delle classi per velocità

**File:** [speed_class_distribution.csv](../outputs/tables/speed_class_distribution.csv) · **Record:** 15 · **Campi:** 6.

**Intestazioni originali:** `walking_speed_kmh`, `accessibility_class`, `origins`, `population`, `origins_pct`, `population_pct`.

**Campione dell’output** (prime tre righe).

| walking_speed_kmh | accessibility_class | origins | population | origins_pct | population_pct |
| --- | --- | --- | --- | --- | --- |
| 3 | absent | 116 | 12481 | 10,8716 | 9,7426 |
| 3 | very_low | 107 | 16641 | 10,0281 | 12,9899 |
| 3 | partial | 220 | 27815 | 20,6186 | 21,7123 |

##### TDF-67 — Profili di stabilità delle priorità

**File:** [speed_priority_stability.csv](../outputs/tables/speed_priority_stability.csv) · **Record:** 4 · **Campi:** 4.

**Intestazioni originali:** `priority_stability`, `origins`, `population`, `population_pct`.

**Campione dell’output** (tutte le righe).

| priority_stability | origins | population | population_pct |
| --- | --- | --- | --- |
| always_priority | 143 | 15884 | 12,399 |
| priority_at_3_and_4 | 32 | 5362 | 4,1856 |
| priority_only_at_3 | 48 | 7876 | 6,148 |
| never_priority | 844 | 98985 | 77,2674 |

##### TDF-68 — Distribuzione degli incrementi di punteggio

**File:** [speed_gain_distribution.csv](../outputs/tables/speed_gain_distribution.csv) · **Record:** 7 · **Campi:** 4.

**Intestazioni originali:** `score_gain_3_to_5`, `origins`, `population`, `population_pct`.

**Campione dell’output** (prime tre righe).

| score_gain_3_to_5 | origins | population | population_pct |
| --- | --- | --- | --- |
| 0 | 437 | 50731 | 39,6005 |
| 1 | 365 | 43005 | 33,5696 |
| 2 | 161 | 20275 | 15,8266 |

##### TDF-69 — Indicatori di sensibilità in formato wide per origine

**File:** [speed_origin_sensitivity.csv](../outputs/tables/speed_origin_sensitivity.csv) · **Record:** 1067 · **Campi:** 19.

**Intestazioni originali:** `section_id`, `population`, `boundary_distance_m`, `safe_at_5kmh`, `buffer_group`, `score_3kmh`, `score_4kmh`, `score_5kmh`, `score_gain_3_to_4`, `score_gain_4_to_5`, `score_gain_3_to_5`, `index_3kmh_pct`, `priority_3kmh`, `index_4kmh_pct`, `priority_4kmh`, `index_5kmh_pct`, `priority_5kmh`, `index_gain_3_to_5_pp`, `priority_stability`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| section_id | population | boundary_distance_m | safe_at_5kmh | buffer_group | score_3kmh | score_4kmh | score_5kmh |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 651160000001 | 514 | 2061,1039 | True | interior | 3 | 4 | 5 |
| 651160000002 | 350 | 1636,1451 | True | interior | 3 | 4 | 4 |
| 651160000003 | 146 | 1962,6738 | True | interior | 3 | 3 | 4 |

##### TDF-70 — Indicatori per gruppo territoriale e velocità

**File:** [speed_robustness_index.csv](../outputs/tables/speed_robustness_index.csv) · **Record:** 9 · **Campi:** 11.

**Intestazioni originali:** `walking_speed_kmh`, `origins`, `population`, `unweighted_index_pct`, `priority_origins`, `priority_population`, `full_access_population`, `analysis_group`, `weighted_index_pct`, `priority_population_pct`, `full_access_population_pct`.

**Campione dell’output** (prime tre righe, colonne selezionate).

| walking_speed_kmh | origins | population | unweighted_index_pct | priority_origins | priority_population | full_access_population | analysis_group |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | 1067 | 128107 | 67,9319 | 223 | 29122 | 34002 | all_origins |
| 4 | 1067 | 128107 | 79,0066 | 175 | 21246 | 67147 | all_origins |
| 5 | 1067 | 128107 | 84,0362 | 143 | 15884 | 84626 | all_origins |

##### TDF-71 — Copertura per gruppo territoriale, categoria e velocità

**File:** [speed_robustness_category.csv](../outputs/tables/speed_robustness_category.csv) · **Record:** 54 · **Campi:** 8.

**Intestazioni originali:** `walking_speed_kmh`, `category`, `origins`, `population`, `reachable_origins`, `covered_population`, `analysis_group`, `coverage_pct`.

**Campione dell’output** (prime tre righe).

| walking_speed_kmh | category | origins | population | reachable_origins | covered_population | analysis_group | coverage_pct |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 3 | green_areas | 1067 | 128107 | 792 | 92218 | all_origins | 71,9851 |
| 3 | pharmacies | 1067 | 128107 | 737 | 80414 | all_origins | 62,771 |
| 3 | public_transport | 1067 | 128107 | 763 | 88801 | all_origins | 69,3178 |

##### TDF-72 — Confronto degli indici dei gruppi territoriali

**File:** [speed_robustness_comparison.csv](../outputs/tables/speed_robustness_comparison.csv) · **Record:** 3 · **Campi:** 7.

**Intestazioni originali:** `analysis_group`, `index_3kmh_pct`, `index_4kmh_pct`, `index_5kmh_pct`, `gain_3_to_4_pp`, `gain_4_to_5_pp`, `gain_3_to_5_pp`.

**Campione dell’output** (tutte le righe).

| analysis_group | index_3kmh_pct | index_4kmh_pct | index_5kmh_pct | gain_3_to_4_pp | gain_4_to_5_pp | gain_3_to_5_pp |
| --- | --- | --- | --- | --- | --- | --- |
| all_origins | 66,4409 | 78,338 | 83,8693 | 11,8971 | 5,5313 | 17,4284 |
| interior | 65,6436 | 77,1144 | 82,6273 | 11,4708 | 5,5129 | 16,9837 |
| potentially_exposed | 73,5724 | 89,2817 | 94,9779 | 15,7093 | 5,6961 | 21,4055 |


### 8.4 Totali di riferimento e controlli interpretativi

| Indicatore | Valore |
|---|---:|
| Residenti comunali | 128.136 |
| Residenti localizzabili | 128.107 |
| Residenti non localizzabili | 29 |
| Sezioni censuarie | 1.378 |
| Origini valutate | 1.067 |
| Valutazioni per ciascun modello principale | 6.402 |
| Valutazioni raggiungibili in entrambi i modelli | 5.058 |
| Valutazioni raggiungibili solo nel modello euclideo | 602 |
| Valutazioni raggiungibili solo nel modello reticolare | 0 |
| Valutazioni non raggiungibili in entrambi | 742 |
| Residenti in aree prioritarie euclidee | 9.047 |
| Residenti in aree prioritarie reticolari | 21.246 |

Le 6.402 combinazioni origine-categoria non sono 6.402 residenti o sezioni distinte. I riepiloghi delle coperture territoriali, demografiche e reticolari utilizzano denominatori differenti. I segmenti delle isocrone sono orientati e le soglie cumulative non sono additive. Il fattore di deviazione confronta distanze minime che possono riferirsi a destinazioni diverse; è definito solo per costi finiti e distanza euclidea positiva. Le statistiche della sensibilità all’aggancio confrontano due configurazioni reticolari, non il modello euclideo con quello reticolare.

**Controlli aggiuntivi.** I 12 scenari MCLP producono 12.804 risultati per origine e 24 record di strutture selezionate. Una stessa posizione può essere selezionata in più scenari. Le 19.206 valutazioni di sensibilità corrispondono a 1.067 origini × 6 categorie × 3 velocità; i 3.201 score a 1.067 origini × 3 velocità. Non si somma la popolazione tra configurazioni. L’esposizione potenziale al limite territoriale non dimostra un errore effettivo di troncamento.

### 8.5 Riferimenti ai processi e documentazione metodologica

Le procedure di generazione e validazione degli output sono descritte nei notebook 04–09 e nelle relative documentazioni tecniche. Il Data Flow Diagram sintetizza i flussi di acquisizione, trasformazione, calcolo dei costi, aggregazione, confronto, ottimizzazione e sensibilità. Per le ultime analisi si rimanda a [11_location_allocation.md](11_location_allocation.md) e [12_walking_speed_sensitivity.md](12_walking_speed_sensitivity.md). Il catalogo è circoscritto ai CSV in `outputs/tables/` e non include dataset intermedi conservati in altre cartelle.

## 9. Data Flow Diagram (DFD)

### 9.1 Finalità e notazione

Il diagramma documenta i flussi informativi dell'applicazione APP-01 — Urban15-Salerno, dalle fonti ai risultati di supporto alle decisioni. In accordo con la dispensa *Il ciclo di vita di un GIS* (pagine 10–11), il diagramma rappresenta le attività supportate dal GIS e i calcoli complessi necessari per produrre gli output cartografici e tabellari. Si adotta una rappresentazione funzionale con soggetti esterni, processi numerati, archivi logici e frecce etichettate con le informazioni trasferite. La simbologia cromatica costituisce una scelta grafica del progetto, non una notazione obbligatoria della dispensa.

Il DFD è articolato in due tavole: il flusso principale (P1–P8) e il modulo di ottimizzazione e sensibilità (P9–P10, D8–D9). Gli archivi e il processo P8 ripetuti nella seconda tavola identificano gli stessi elementi logici della prima.

![Data Flow Diagram di Urban15-Salerno — flusso principale](diagrams/data_flow_diagram.png)

![Data Flow Diagram — ottimizzazione e sensibilità](diagrams/data_flow_diagram_optimization_sensitivity.png)

[Diagramma modificabile](diagrams/data_flow_diagram.drawio)

I rettangoli grigi rappresentano fonti e destinatari esterni; i rettangoli azzurri arrotondati rappresentano processi; i rettangoli verdi identificano archivi logici. Tutti i dieci processi sono implementati; la seconda tavola esplicita i flussi delle due estensioni verso la produzione degli output (P8). Le frecce indicano trasferimenti di dati, non relazioni E-R né necessariamente una sequenza temporale di esecuzione. L'utente del GIS è un attore concettuale: l'implementazione attuale utilizza notebook e QGIS, non un'interfaccia applicativa interattiva dedicata.

### 9.2 Processi e trasformazioni

| ID | Processo | Elaborazione e risultato |
|---|---|---|
| P1 | Preparazione territoriale e demografica | Armonizzazione in EPSG:32633, controllo delle geometrie, buffer dell'area di studio di 1.000 m, selezione delle sezioni e generazione dei punti rappresentativi; 1.067 origini e 128.107 residenti valutabili. |
| P2 | Selezione dei servizi | Acquisizione OSM, classificazione, selezione e costruzione delle destinazioni; 370 servizi e 397 destinazioni. |
| P3 | Costruzione della rete | Acquisizione del grafo orientato, validazione e ponderazione degli archi; rete originale con 6.623 nodi e 17.894 archi. |
| P4 | Accessibilità euclidea | Buffer, Dissolve, Intersection, distanze minime per categoria e aggregazione per origine. |
| P5 | Accessibilità reticolare | Proiezione nearest-edge, suddivisione degli archi, nodi virtuali, costi dei connettori e cammini minimi; 6.402 valutazioni. |
| P6 | Valutazione reticolare e isocrone | Aggregazione demografica, punteggi, priorità e segmenti orientati entro 5, 10 e 15 minuti. |
| P7 | Confronto | Associazione delle valutazioni per sezione e categoria; differenze di distanza, tempo, punteggio e priorità. |
| P8 | Produzione degli output | Esportazione di mappe e tabelle mediante Python e QGIS; campioni documentati nelle sezioni 7 e 8. |
| P9 | Localizzazione e allocazione | Modello MCLP incrementale non capacitato su candidati della rete originale all’interno del comune; 12 scenari per scuole e farmacie, con 1, 2 o 3 strutture e obiettivi di efficienza o equità. |
| P10 | Analisi di sensibilità | Ricalcolo dei tempi a 3, 4 e 5 km/h dai costi reticolari di riferimento; indicatori demografici, stabilità delle priorità e robustezza rispetto al limite territoriale. |

### 9.3 Archivi logici

Gli archivi del DFD raggruppano dataset e tabelle in base alla funzione analitica; non implicano l'esistenza di un database centralizzato. I riferimenti seguenti sono esempi delle materializzazioni effettive.

| ID | Contenuto | Esempi di file |
|---|---|---|
| D1 | Territorio e domanda | `salerno_boundary.gpkg`, `study_area_buffer1000.gpkg`, `census_areas.gpkg`, `origins.gpkg`, `population.csv` |
| D2 | Offerta di servizi | `services.gpkg`, `destinations.gpkg`, `services_selection.csv` |
| D3 | Rete ponderata originale | `weighted_walking_network.graphml` |
| D4 | Risultati euclidei | `accessibility_euclidean.csv`, `euclidean_category_buffers.gpkg`, `euclidean_census_accessibility.gpkg` |
| D5 | Rete analitica e costi | `pedestrian_routing_network.graphml`, `pedestrian_routing_network.gpkg`, `routing_access_points.gpkg`, `accessibility_network.csv` |
| D6 | Indicatori e isocrone reticolari | `network_section_scores.csv`, `network_census_accessibility.gpkg`, `network_priority_sections.gpkg`, `network_isochrones.gpkg` |
| D7 | Confronto | `accessibility_comparison.csv`, `comparison_scores_by_origin.csv`, `comparison_census_areas.gpkg`, `comparison_new_priority_origins.gpkg` |
| D8 | Localizzazione e allocazione | `location_candidates.gpkg`, `location_selected_facilities.gpkg`, `location_scenario_origins.gpkg`, `location_scenario_census.gpkg`, `location_scenario_results.csv`, `location_origin_allocation.csv` |
| D9 | Sensibilità e robustezza | `speed_accessibility.csv`, `speed_section_scores.csv`, `speed_index_summary.csv`, `speed_robustness_index.csv`, `speed_sensitivity_origins.gpkg`, `speed_sensitivity_census.gpkg` |

### 9.4 Regole di calcolo e flussi analitici

**Accessibilità euclidea (P4).** Per ogni origine e categoria si determina la distanza minima tra l'origine e le destinazioni della categoria. Il tempo stimato in secondi è la distanza in metri divisa per la velocità convenzionale di 4 km/h espressa in m/s (4/3,6). La raggiungibilità è vera se il tempo non supera 900 secondi, equivalenti a 1.000 m. I buffer sono aggregati per categoria e intersecati con il confine comunale per stimare la superficie teoricamente coperta.

**Accessibilità reticolare (P5).** Le origini e le destinazioni vengono proiettate sulla rete, riutilizzando nodi esistenti o creando nodi virtuali. Il costo del percorso comprende il connettore dell'origine, il costo del cammino orientato minimo e il connettore della destinazione. La ricerca del minimo per categoria utilizza Dijkstra sul grafo inverso con una sorgente ausiliaria. La soglia è inclusiva (900 secondi). Le assenze di percorso sono distinte dai costi finiti oltre soglia e dalle valutazioni non eseguibili.

**Aggregazione e isocrone (P6).** Il punteggio di un'origine è il numero di categorie raggiungibili, da 0 a 6. L'indice normalizzato è il punteggio diviso per sei; la rappresentazione percentuale moltiplica tale valore per cento. La copertura demografica per categoria è il rapporto tra residenti rappresentati da origini raggiungibili e popolazione idonea (128.107). Le origini con punteggio non superiore a due sono prioritarie. Per un arco orientato con costo positivo w e tempo minimo T(v) dal nodo di arrivo verso un servizio, la frazione raggiungibile alla soglia temporale τ è max(0, min(1, (τ − T(v))/w)), se T(v) è finito; altrimenti è zero. Si estrae la porzione finale dell'arco con frazione positiva. Le isocrone includono il costo del connettore della destinazione, non quello delle origini demografiche, e misurano lunghezze orientate, non superfici.

**Confronto (P7).** Le valutazioni sono associate mediante section_id e category. Per costi finiti si calcolano la differenza reticolare meno euclidea e, quando la distanza euclidea è positiva, il rapporto tra le due distanze minime. La perdita di categorie è il punteggio euclideo meno quello reticolare. Una nuova priorità reticolare si verifica se il punteggio reticolare è al massimo due e quello euclideo è superiore a due. Le distanze minime possono riferirsi a servizi differenti.

**Localizzazione e allocazione (P9).** Gli archivi D1, D2, D3, D5 e D7 forniscono rispettivamente territorio e popolazione, destinazioni esistenti, nodi originali, grafo aumentato e costi di accesso, punteggi e priorità. Si selezionano 5.561 nodi candidati non virtuali nel comune e si costruisce la matrice di copertura entro 900 secondi. Il MCLP massimizza la nuova domanda coperta, senza ricontare chi è già servito dalla categoria. L’obiettivo di equità massimizza prima la popolazione prioritaria appena servita e poi quella complessiva appena servita. I risultati dei 12 scenari e le allocazioni alimentano D8, quindi P8.

**Sensibilità (P10).** D1 fornisce origini, sezioni e area estesa; D5 fornisce le distanze e i tempi minimi ai servizi esistenti. A rete e destinazioni invariate, il tempo a velocità v è t(v) = t(4) × 4/v per i costi finiti. La soglia rimane 900 secondi. Si confrontano punteggi, coperture e priorità a 3, 4 e 5 km/h; la verifica di robustezza usa anche il sottoinsieme comune di 913 origini distanti almeno 1.250 m dal limite dell’area di studio. Gli indicatori e i layer derivati alimentano D9, quindi P8. Non vi è dipendenza dai risultati MCLP di P9.

### 9.5 Validazione e limiti

I controlli geometrici, attributivi, demografici e metodologici sono distribuiti nei notebook delle rispettive fasi. Il DFD sintetizza tali elaborazioni, senza sostituire i dettagli algoritmici e i controlli documentati nei notebook e nelle relative relazioni tecniche. P9 e P10 sono stati completati e validati nei notebook 08 e 09. Le localizzazioni simulate non attestano la fattibilità urbanistica degli interventi. La verifica di robustezza non quantifica un eventuale errore di troncamento e l’analisi a velocità variabile non ricalcola gli scenari MCLP. Per metodologia, controlli e limiti specifici si rimanda a [11_location_allocation.md](11_location_allocation.md) e [12_walking_speed_sensitivity.md](12_walking_speed_sensitivity.md).



## 10. Modello logico del GIS

### 10.1 Criteri di traduzione e ambito

Il modello logico traduce le 21 entità del modello E-R in relazioni con attributi tipizzati, chiavi primarie (PK), chiavi esterne (FK) e vincoli di dominio. Lo schema è una formalizzazione relazionale proposta, indipendente dal DBMS; non costituisce una migrazione dei dati esistenti. L’implementazione distribuita utilizza GeoPackage, CSV, GraphML e procedure Python. Le viste tematiche replicano attributi per facilitare la consultazione e non costituiscono nuove entità indipendenti.

I tipi logici adottati sono TEXT per identificativi testuali e descrizioni, BIGINT per identificativi dei nodi e degli archi, INTEGER per conteggi, REAL per misure, BOOLEAN per indicatori, DATE per date, GEOMETRY per geometrie. Le geometrie analitiche adottano EPSG:32633. Per le misure di accessibilità, il modello distingue la configurazione reticolare di riferimento (4 km/h) dalle configurazioni di sensibilità (3 e 5 km/h); tutte utilizzano la stessa rete e gli stessi servizi esistenti. Le chiavi logiche sono obbligatorie; le FK possono essere nulle soltanto nei casi indicati. I campi derivati possono essere calcolati anziché conservati. I nomi delle relazioni sono proposti, non nomi di tabelle necessariamente esistenti.

### 10.2 Schema relazionale proposto

| Relazione | PK | FK e riferimenti | Altri attributi e tipi logici |
|---|---|---|---|
| municipality | municipality_id TEXT | — | name TEXT; area_km2 REAL; total_population INTEGER; census_year INTEGER; geometry MULTIPOLYGON |
| study_area | study_area_id TEXT | municipality_id → municipality | buffer_distance_m REAL; area_km2 REAL; geometry POLYGON/MULTIPOLYGON |
| census_section | section_id TEXT | municipality_id → municipality | section_type INTEGER; population INTEGER; area_km2 REAL; population_density REAL; census_year INTEGER; geometry MULTIPOLYGON |
| population_origin | section_id TEXT | section_id → census_section | population INTEGER; area_km2 REAL; pop_density REAL; x_utm REAL; y_utm REAL; geometry POINT |
| service_category | category_id TEXT | — | category_name TEXT; description TEXT |
| urban_service | service_id TEXT | category_id → service_category | osm_element TEXT; osm_id TEXT; name TEXT; access TEXT; selection_status TEXT; selection_reason TEXT; geometry GEOMETRY |
| service_destination | destination_id TEXT | service_id → urban_service; study_area_id → study_area | category TEXT (derivabile dal servizio); name TEXT; destination_method TEXT; original_geometry_type TEXT; entrance_id TEXT; x_utm REAL; y_utm REAL; geometry POINT |
| pedestrian_node | node_id BIGINT | — | x_utm REAL; y_utm REAL; component_id INTEGER; is_virtual BOOLEAN; geometry POINT |
| pedestrian_edge | source_node_id BIGINT, target_node_id BIGINT, edge_key BIGINT | source_node_id e target_node_id → pedestrian_node | length_m REAL; travel_time_s REAL; pedestrian_attributes TEXT strutturato; walking_speed_kmh REAL; parent_u BIGINT; parent_v BIGINT; parent_key BIGINT; is_split_segment BOOLEAN; geometry LINESTRING |
| analysis_configuration | analysis_id TEXT | — | analysis_method TEXT; walking_speed_kmh REAL; time_threshold_s INTEGER; category_weights TEXT strutturato; processing_date DATE; snapping_method TEXT |
| destination_buffer | analysis_id TEXT, destination_id TEXT | analysis_id → analysis_configuration; destination_id → service_destination | radius_m REAL; buffer_area_km2 REAL; geometry POLYGON |
| category_coverage | analysis_id TEXT, category_id TEXT, coverage_scope TEXT | analysis_id → analysis_configuration; category_id → service_category | covered_area_km2 REAL; uncovered_area_km2 REAL; coverage_pct REAL; geometry POLYGON/MULTIPOLYGON |
| accessibility_evaluation | analysis_id TEXT, section_id TEXT, category_id TEXT | analysis_id → analysis_configuration; section_id → population_origin; category_id → service_category; destination_id → service_destination (facoltativa); service_id → urban_service (facoltativa, derivabile dalla destinazione) | population INTEGER; min_distance_m REAL; min_time_s REAL; reachable_15min BOOLEAN; evaluation_status TEXT |
| composite_accessibility | analysis_id TEXT, section_id TEXT | analysis_id → analysis_configuration; section_id → population_origin | accessibility_score INTEGER; accessibility_index REAL; accessibility_pct REAL; missing_categories INTEGER; accessibility_class TEXT; missing_service_categories TEXT strutturato; priority_area BOOLEAN |
| origin_snap | analysis_id TEXT, section_id TEXT | analysis_id → analysis_configuration; section_id → population_origin; routing_node_id → pedestrian_node (facoltativa) | connector_distance_m REAL; connector_time_s REAL; routing_x REAL; routing_y REAL; is_virtual BOOLEAN; routing_component_id INTEGER; snapping_status TEXT |
| destination_snap | analysis_id TEXT, destination_id TEXT | analysis_id → analysis_configuration; destination_id → service_destination; routing_node_id → pedestrian_node (facoltativa) | connector_distance_m REAL; connector_time_s REAL; routing_x REAL; routing_y REAL; is_virtual BOOLEAN; routing_component_id INTEGER; snapping_status TEXT |
| network_isochrone_segment | analysis_id TEXT, category_id TEXT, threshold_min INTEGER, edge_u BIGINT, edge_v BIGINT, edge_key BIGINT | analysis_id → analysis_configuration; category_id → service_category; (edge_u, edge_v, edge_key) → pedestrian_edge | threshold_s INTEGER; segment_type TEXT; start_fraction REAL; reachable_fraction REAL; downstream_time_s REAL; segment_start_time_s REAL; modeled_length_m REAL; geometry_length_m REAL; geometry LINESTRING |
| candidate_location | candidate_id BIGINT | candidate_id → pedestrian_node; municipality_id → municipality | x_utm REAL; y_utm REAL; node_degree INTEGER; is_isolated BOOLEAN; connector_time_s REAL; geometry POINT |
| location_scenario | scenario_id TEXT | category_id → service_category; baseline_analysis_id → analysis_configuration | objective TEXT; facility_count INTEGER; solver_status INTEGER; mip_gap REAL; execution_time_s REAL; indicatori aggregati derivabili |
| simulated_facility | scenario_id TEXT, candidate_id BIGINT | scenario_id → location_scenario; candidate_id → candidate_location | allocated_origins INTEGER; allocated_population INTEGER; allocated_priority_population INTEGER; mean_travel_time_s REAL; max_travel_time_s REAL; geometry POINT |
| scenario_origin_result | scenario_id TEXT, section_id TEXT | scenario_id → location_scenario; section_id → population_origin; (scenario_id, nearest_new_candidate_id) e (scenario_id, allocated_candidate_id) → simulated_facility (facoltative) | population INTEGER; baseline_reachable BOOLEAN; scenario_reachable BOOLEAN; newly_covered BOOLEAN; baseline_score INTEGER; scenario_score INTEGER; baseline_priority BOOLEAN; scenario_priority BOOLEAN; exits_priority BOOLEAN; baseline_min_time_s REAL; min_time_to_new_service_s REAL; scenario_min_time_s REAL; scenario_index_pct REAL; scenario_accessibility_class TEXT |

Le FK municipality_id e study_area_id nelle relazioni dipendenti traducono le associazioni E-R anche quando non sono presenti come colonne nei file. La rete analitica di riferimento è quella aumentata; gli archi originali e quelli aumentati devono essere distinti. Per i nodi, il notebook 08 verifica che gli identificativi originali siano conservati nel grafo aumentato: candidate_id coincide con tale node_id, mai con un nodo virtuale. I campi parent_u, parent_v e parent_key rinviano agli archi originali, non sono FK verso gli archi aumentati. Una futura gestione simultanea di più versioni del grafo richiederebbe un identificativo di rete nelle chiavi e nei riferimenti. La configurazione e le categorie sono attualmente definite attraverso parametri e domini condivisi, non attraverso tabelle autonome. Le FK municipality_id e baseline_analysis_id delle nuove relazioni sono concettuali; la categoria fisica è denominata category. Per ogni scenario MCLP, la configurazione di riferimento è reticolare a 4 km/h, con soglia 900 s e sei categorie di pari peso.

Le tre configurazioni di sensibilità riutilizzano analysis_configuration, accessibility_evaluation e composite_accessibility. La configurazione è identificabile dal metodo reticolare e dal campo walking_speed_kmh nei CSV di sensibilità; la configurazione a 4 km/h coincide con il riferimento reticolare. analysis_id rimane un identificativo logico, non un nuovo campo esportato. I risultati MCLP non sono configurazioni di sensibilità.

### 10.3 Corrispondenza tra relazioni logiche e archivi

| Relazione logica | Materializzazione principale | Corrispondenza identificativi / particolarità |
|---|---|---|
| municipality | salerno_boundary.gpkg | PRO_COM_T / PRO_COM; COMUNE per name; superficie calcolabile dalla geometria; POP21 da confrontare con il riferimento demografico |
| study_area | study_area_buffer1000.gpkg | identificativo logico non esportato; istat_code, buffer_m, reference_year |
| census_section | census_areas.gpkg | SEZ21_ID → section_id; POP21 → population; COD_TIPO_S → section_type; pop_density → population_density |
| population_origin | origins.gpkg | section_id TEXT; stessa sezione censuaria dopo armonizzazione del tipo |
| service_category | classificazione nei notebook e campo category | category_id → category |
| urban_service | services.gpkg; services_selection.csv (selezione completa) | service_id; element → osm_element; id → osm_id; il layer conserva solo 370 servizi selezionati |
| service_destination | destinations.gpkg | destination_id; service_id; area di studio implicita |
| pedestrian_node | network/pedestrian_routing_network.gpkg, nodes | osmid → node_id; x, y → x_utm, y_utm; component_id non presente nel layer nodes |
| pedestrian_edge | network/pedestrian_routing_network.gpkg, edges | u, v, key; length → length_m; travel_time → travel_time_s; attributi OSM separati |
| analysis_configuration | parametri dei notebook; speed_parameters.csv | analysis_id concettuale, metodo implicito nel file; walking_speed_kmh distingue le tre velocità reticolari |
| destination_buffer | euclidean_destination_buffers.gpkg | destination_id; raggio e configurazione impliciti |
| category_coverage | euclidean_category_buffers.gpkg; euclidean_municipal_coverage.gpkg | category; ambito e configurazione impliciti nel file |
| accessibility_evaluation | accessibility_euclidean.csv; accessibility_network.csv; accessibility_nearest_node.csv; speed_accessibility.csv | section_id, category; configurazione implicita nei primi tre file; chiave fisica applicativa section_id, category, walking_speed_kmh nel CSV di sensibilità |
| composite_accessibility | euclidean_origins_accessibility.gpkg; network_section_scores.csv; speed_section_scores.csv | section_id; configurazione implicita nei primi due file; section_id, walking_speed_kmh nel CSV di sensibilità; accessibility_index_pct è in scala percentuale nel notebook 09 |
| origin_snap | network/routing_access_points.gpkg, origins_routing | section_id; routing_node_id; geometria originale dell’origine |
| destination_snap | network/routing_access_points.gpkg, destinations_routing | destination_id; routing_node_id; geometria originale della destinazione |
| network_isochrone_segment | network_isochrones.gpkg | category, threshold_min, edge_u, edge_v, edge_key; analysis_id implicito |
| candidate_location | location_candidates.gpkg | candidate_id coincide con il nodo originale non virtuale; municipality_id implicito |
| location_scenario | location_optimization_results.csv; location_scenario_results.csv | scenario_id; category → category_id; configurazione baseline implicita |
| simulated_facility | location_selected_facilities.gpkg; location_facility_allocation.csv | scenario_id, candidate_id; geometria della posizione candidata |
| scenario_origin_result | location_origin_allocation.csv; location_scenario_origins.gpkg | scenario_id, section_id; nearest_new_candidate_id e allocated_candidate_id facoltativi; location_scenario_census.gpkg è la vista censuaria |

### 10.4 Inventario fisico dei GeoPackage

L’inventario originario (23 GeoPackage, 26 layer e 506 occorrenze di colonne) è ottenuto dal file di schema JSON estratto mediante Pyogrio e PRAGMA SQLite in sola lettura. Nei layer allora esaminati, il CRS dichiarato è EPSG:32633, la PK fisica è fid di tipo INTEGER e non risultano FK mediante PRAGMA foreign_key_list, escludendo le tabelle interne di sistema GeoPackage.

L’inventario del progetto completo comprende 29 GeoPackage e 32 layer. Le sei righe aggiuntive sono rilevate direttamente dai GeoPackage in sola lettura; i conteggi comprendono la geometria e la PK fisica fid. Le chiavi applicative dei sei nuovi layer sono state controllate per unicità e assenza di NULL. Il controllo dei metadati non dimostra da solo l’unicità o la non-nullità delle chiavi applicative nei record.

| File (relativo a data/processed/) | Layer | Geometria dichiarata | Record | Colonne |
|---|---|---|---:|---:|
| `census_areas.gpkg` | `census_areas` | MultiPolygon | 1.378 | 28 |
| `comparison_affected_origins.gpkg` | `comparison_affected_origins` | Point | 337 | 28 |
| `comparison_census_areas.gpkg` | `comparison_census_areas` | MultiPolygon | 1.378 | 52 |
| `comparison_network_priority_origins.gpkg` | `comparison_network_priority_origins` | Point | 175 | 28 |
| `comparison_new_priority_origins.gpkg` | `comparison_new_priority_origins` | Point | 93 | 28 |
| `comparison_origins.gpkg` | `comparison_origins` | Point | 1.067 | 28 |
| `destinations.gpkg` | `destinations` | Point | 397 | 13 |
| `euclidean_category_buffers.gpkg` | `euclidean_category_buffers` | MultiPolygon | 6 | 6 |
| `euclidean_census_accessibility.gpkg` | `euclidean_census_accessibility` | MultiPolygon | 1.378 | 43 |
| `euclidean_destination_buffers.gpkg` | `euclidean_destination_buffers` | Polygon | 397 | 6 |
| `euclidean_municipal_coverage.gpkg` | `euclidean_municipal_coverage` | MultiPolygon | 6 | 10 |
| `euclidean_origins_accessibility.gpkg` | `euclidean_origins_accessibility` | Point | 1.067 | 21 |
| `euclidean_priority_origins.gpkg` | `euclidean_priority_origins` | Point | 82 | 21 |
| `network/pedestrian_routing_network.gpkg` | `nodes` | Point | 7.995 | 8 |
| `network/pedestrian_routing_network.gpkg` | `edges` | LineString | 20.638 | 27 |
| `network/routing_access_points.gpkg` | `origins_routing` | Point | 1.067 | 15 |
| `network/routing_access_points.gpkg` | `destinations_routing` | Point | 397 | 20 |
| `network/salerno_walk_buffer1000_utm33n.gpkg` | `nodes` | Point | 6.623 | 7 |
| `network/salerno_walk_buffer1000_utm33n.gpkg` | `edges` | LineString | 17.894 | 21 |
| `network_census_accessibility.gpkg` | `network_census_accessibility` | MultiPolygon | 1.378 | 21 |
| `network_isochrones.gpkg` | `network_isochrones` | LineString | 182.833 | 15 |
| `network_priority_sections.gpkg` | `network_priority_sections` | MultiPolygon | 175 | 21 |
| `origins.gpkg` | `origins` | Point | 1.067 | 8 |
| `salerno_boundary.gpkg` | `salerno_boundary` | MultiPolygon | 1 | 14 |
| `services.gpkg` | `services` | Unknown | 370 | 10 |
| `study_area_buffer1000.gpkg` | `study_area_buffer1000` | Polygon | 1 | 7 |
| `location_candidates.gpkg` | `location_candidates` | POINT | 5.561 | 8 |
| `location_selected_facilities.gpkg` | `location_selected_facilities` | POINT | 24 | 14 |
| `location_scenario_origins.gpkg` | `location_scenario_origins` | POINT | 12.804 | 24 |
| `location_scenario_census.gpkg` | `location_scenario_census` | MULTIPOLYGON | 16.536 | 27 |
| `speed_sensitivity_origins.gpkg` | `speed_sensitivity_origins` | POINT | 1.067 | 29 |
| `speed_sensitivity_census.gpkg` | `speed_sensitivity_census` | MULTIPOLYGON | 1.378 | 28 |

Il valore Unknown per services corrisponde alla dichiarazione generica GEOMETRY, coerente con la conservazione di geometrie eterogenee; non significa che le geometrie siano mancanti. I layer nodes ed edges sono distinti dal percorso del GeoPackage che li contiene.

### 10.5 Vincoli logici e regole di armonizzazione

- Unicità delle chiavi logiche all’interno della configurazione o del grafo di riferimento; associazioni mediante chiavi omogenee. `fid` non è una chiave di collegamento tra file.
- Gli identificativi censuari sono normalizzati come stringhe, senza trasformazioni che perdano eventuali zeri iniziali; SEZ21_ID nel layer censuario è INTEGER, section_id nelle origini è TEXT.
- I riferimenti ai nodi e agli archi richiedono interi esatti, anche negativi per nodi virtuali. I campi parent_u, parent_v, parent_key sono fisicamente REAL: eventuali conversioni richiedono verifica di integralità e precisione; non devono essere applicate automaticamente a valori mancanti.
- I flag logici possono essere serializzati in BOOLEAN, INTEGER, MEDIUMINT o TEXT secondo il layer. In particolare is_virtual è TEXT nei nodi aumentati e BOOLEAN negli agganci; priority_area è BOOLEAN nelle origini euclidee e TEXT nelle sezioni euclidee. La conversione richiede un dominio esplicito, non la semplice valutazione di una stringa come valore booleano.
- Conteggi logicamente interi possono essere fisicamente REAL nei layer derivati (ad esempio missing_categories nelle sezioni euclidee). La presenza di REAL non implica conteggi frazionari; i valori non disponibili rimangono nulli.
- Categoria appartenente al dominio di sei valori della sezione 2.4; popolazione non negativa; superficie non negativa; distanze e tempi finiti non negativi quando disponibili; geometrie valide, non vuote e nel CRS comune secondo i controlli analitici.
- Soglia inclusiva di 900 secondi; punteggi interi 0–6; indice logico normalizzato 0–1 e percentuale 0–100; priorità se punteggio completo ≤2. L’indice reticolare esportato nel CSV network_section_scores.csv usa la scala 0–100, da dividere per cento per confrontarlo con l’indice normalizzato. Non si modificano gli output originali.
- Gli stati reachable, beyond_threshold, unreachable e not_evaluable distinguono raggiungibilità, superamento della soglia, assenza di percorso e impossibilità di valutazione. I costi non disponibili non sono sostituiti con zero; la raggiungibilità è falsa per unreachable e non definita per not_evaluable.
- La chiave composta dei segmenti di isocrona include categoria, soglia e arco orientato; soglie 5, 10, 15 minuti; frazione raggiungibile in (0,1]; tipo full o partial; riferimento al grafo aumentato.

- MCLP: 12 scenari distinti, categoria schools o pharmacies, objective efficiency o equity, facility_count 1–3. Ogni scenario seleziona esattamente facility_count candidati distinti e produce 1.067 risultati per origine. I due riferimenti ai nuovi servizi, se valorizzati, appartengono allo stesso scenario; l’allocazione riguarda soltanto la nuova domanda coperta. I benefici non sono additivi tra scenari indipendenti.
- Sensibilità: tre velocità 3, 4 e 5 km/h, rete e servizi invariati; chiavi applicative (section_id, category, walking_speed_kmh) e (section_id, walking_speed_kmh). La soglia è 900 s; lo score non diminuisce all’aumentare della velocità; gli indici percentuali sono 0–100. I layer wide conservano gli indicatori mancanti delle sezioni escluse.

### 10.6 Viste e materializzazioni derivate

I layer euclidean_origins_accessibility ed euclidean_census_accessibility associano punteggi e indicatori rispettivamente alle origini e alle sezioni censuarie; euclidean_priority_origins ne materializza il sottoinsieme prioritario. I layer network_census_accessibility e network_priority_sections costituiscono le rappresentazioni reticolari per sezioni. I cinque layer comparison_* sono viste materializzate delle origini e delle sezioni e dei sottoinsiemi interessati o prioritari. Le associazioni per section_id conservano le geometrie di riferimento. Le tabelle CSV di riepilogo, catalogate nella sezione 8, non sono nuove entità E-R. La popolazione ripetuta nei record per categoria non deve essere sommata per stimare il numero di residenti distinti.

Le materializzazioni location_* e speed_* sono descritte nella sezione 6 e nel dizionario. Le viste censuarie conservano anche le sezioni escluse; la popolazione non si somma tra scenari o velocità.
### 10.7 Limiti e sviluppi

La traduzione delle associazioni E-R in PK e FK rappresenta uno schema logico proposto; i vincoli fisici rilevati sono riportati separatamente. La nullabilità dichiarata non equivale alla presenza di valori nulli. La validazione dei valori e delle relazioni richiede i controlli dei notebook o ulteriori interrogazioni dei dataset effettivi. I metadati estratti non includono indici UNIQUE, CHECK, trigger o definizioni SQL complete, pertanto non consentono conclusioni su tali vincoli. L’estensione per localizzazione e allocazione e sensibilità è documentata sulla base delle implementazioni dei notebook 08 e 09. Non è prevista una migrazione fisica o la creazione di nuove tabelle normalizzate. Le relazioni logiche e le chiavi composte sono vincoli applicativi proposti, verificati nei notebook per gli aspetti coperti dai relativi controlli; non implicano dichiarazioni SQL di PK o FK negli archivi distribuiti.



## 11. Dizionario dei dati

### 11.1 Finalità, fonti e perimetro

Il dizionario descrive gli attributi delle relazioni logiche e dei dataset implementati, con significato, unità di misura, dominio ove definito e rappresentazione fisica. È costruito a partire dallo schema estratto in sola lettura dai 29 GeoPackage (32 layer e 636 occorrenze di colonne, incluse chiavi tecniche e geometrie), dai 72 CSV di `outputs/tables/` (73.530 record complessivi, non residenti distinti) e dalla documentazione analitica delle sezioni precedenti.

I tipi dei GeoPackage sono quelli dichiarati nello schema SQLite. Per i CSV, privi di uno schema tipizzato nativo, i tipi sono dedotti dalle rappresentazioni testuali di tutti i valori non vuoti dell’archivio esaminato, con gli identificativi analitici trattati come testo. Non costituiscono tipi imposti dal formato CSV. Le occorrenze di campi omonimi sono documentate una sola volta nel glossario e associate ai rispettivi archivi nelle sezioni 11.4 e 11.5. Le definizioni di alcuni attributi ISTAT non utilizzati direttamente nell’analisi restano subordinate ai metadati ufficiali della fonte; non sono attribuiti domini non verificati.

Il dizionario non è uno schema di migrazione e non modifica i dati originali. I tipi logici sono definiti nella sezione 10.2. Gli archivi GraphML sono descritti attraverso i riferimenti di rete nella sezione 10; il censimento di colonne fisiche qui riportato riguarda esclusivamente i GeoPackage e i CSV disponibili.

### 11.2 Convenzioni, unità e domini

| Famiglia | Convenzione |
|---|---|
| Identificativi | `section_id`, `service_id`, `destination_id` come testo; nodi e archi con identificativi interi a 64 bit nel modello logico. |
| Geometrie | EPSG:32633, coordinate est/nord in metri. `geom` è la colonna fisica; `geometry` è il nome logico. |
| Distanze e superfici | Metri, chilometri quadrati; la lunghezza orientata delle isocrone non rappresenta una superficie. |
| Tempi | Secondi o minuti, secondo il suffisso; soglia principale 900 s inclusi. |
| Percentuali e rapporti | Percentuali 0–100 per quote; indici normalizzati 0–1 quando indicato; differenze percentuali in punti percentuali; rapporti di deviazione adimensionali. |
| Indicatori booleani | Rappresentazione logica True/False; la codifica fisica può essere BOOLEAN, intero o testo. |
| Dati mancanti | NULL nei dataset ove previsto; campo vuoto nei CSV esaminati. I valori vuoti non equivalgono a zero o False. |
| Chiavi | `fid` PK fisica locale; identificativi logici e riferimenti descritti nella sezione 10. |

Le righe delle statistiche aggregate possono usare le stesse colonne per riportare un conteggio, una media o un percentile: il significato della riga dipende dal campo `statistic` o `indicator`. Le percentuali di popolazione vanno interpretate rispetto al denominatore esplicitato nel relativo riepilogo. La popolazione non localizzabile è distinta da quella non raggiungibile.

### 11.3 Glossario degli attributi

Il glossario originario censisce 329 nomi distinti di attributi fisici, intestazioni CSV e attributi esclusivamente logici (inclusi alias e varianti di nome). L’integrazione in fondo alla sottosezione documenta i nuovi nomi e le precisazioni contestuali. La tabella usa i nomi originali senza modificarne l’ortografia. Il simbolo — indica assenza di unità applicabile o di una nota aggiuntiva. Per gli attributi sorgente non necessari al calcolo dell’accessibilità si rinvia, ove indicato, al dizionario della fonte.

#### A–F

| Attributo | Significato | Unità / dominio | Precisazioni |
|---|---|---|---|
| `ABI21` | Conteggio delle abitazioni nella fonte censuaria | abitazioni | Per la definizione censuaria esatta consultare i metadati ISTAT. |
| `access` | Tag OpenStreetMap relativo alle condizioni di accesso | — | La mancanza del tag non prova l’accesso pubblico. |
| `accessibility_class` | Classe di accessibilità composita | — | No accessibility (0); Very low accessibility (1–2); Partial accessibility (3–4); High accessibility (5); Full accessibility (6). |
| `accessibility_index` | Indice composito di accessibilità | rapporto o % | Normalizzato 0–1 negli output euclidei; 0–100 nel CSV network_section_scores.csv. Verificare la scala nel singolo output prima di confrontare. |
| `accessibility_pct` | Indice composito espresso in percentuale | % | 100 × punteggio / 6. |
| `accessibility_score` | Numero di categorie di servizi raggiungibili entro la soglia | categorie | Intero 0–6; valore mancante se non valutabile. |
| `analysis_id` | Identificativo logico della configurazione analitica | — | Implicito nel nome del file o nel processo; non aggiunto ai CSV. |
| `analysis_method` | Metodo di analisi dell’accessibilità | — | Euclideo, reticolare o configurazione di sensibilità. |
| `area` | Tag OSM che indica la rappresentazione areale | valore/tag OSM | Non è una superficie numerica. |
| `area_km2` | Superficie dell’unità territoriale | km² | — |
| `beyond_threshold` | Conteggio delle transizioni verso lo stato indicato nella matrice di sensibilità | combinazioni | not_evaluable compare anche nei riepiloghi di confronto, dove il conteggio riguarda origini o residenti secondo la tabella. |
| `beyond_threshold_population` | Popolazione con percorso disponibile ma costo oltre soglia | residenti | — |
| `both_reachable` | Conteggio relativo alla classe di raggiungibilità indicata nel nome del campo | origini o residenti | Origini in comparison_reachability_by_category.csv; residenti in comparison_population_coverage.csv. |
| `boundary_source` | Fonte del confine utilizzato per l’area di studio | — | — |
| `bridge` | Tag OSM relativo alla presenza di un ponte | — | — |
| `buffer_area_km2` | Superficie del buffer individuale | km² | — |
| `buffer_distance_m` | Raggio del buffer esterno del confine comunale | m | 1.000 nel progetto. |
| `buffer_m` | Raggio del buffer esterno del confine comunale | m | 1.000 nel progetto. |
| `Category` | Identificativo della categoria di servizio | — | Dominio di sei valori, sezione 2.4. |
| `category` | Identificativo della categoria di servizio | — | Dominio di sei valori, sezione 2.4. |
| `category_id` | Identificativo della categoria di servizio | — | Dominio di sei valori, sezione 2.4. |
| `category_name` | Denominazione leggibile della categoria di servizio | — | — |
| `category_weights` | Pesi delle categorie nella configurazione analitica | — | Pesi uguali per le sei categorie nella configurazione corrente. |
| `CC_UTS` | Campo di classificazione territoriale della fonte ISTAT | — | Dominio e significato puntuale non ricostruiti dallo schema estratto. |
| `Census sections` | Numero di sezioni censuarie nella classe demografica | sezioni | — |
| `census_year` | Anno di riferimento della fonte territoriale o censuaria | anno | 2021 per il riferimento ISTAT. |
| `COD_ACQUE` | Attributo territoriale/censuario originario ISTAT conservato nel dataset | — | Definizione ufficiale e codifica non deducibili dal solo schema; consultare i metadati ISTAT 2021. Non è un indicatore di accessibilità. |
| `COD_AREA_S` | Attributo territoriale/censuario originario ISTAT conservato nel dataset | — | Definizione ufficiale e codifica non deducibili dal solo schema; consultare i metadati ISTAT 2021. Non è un indicatore di accessibilità. |
| `COD_ISAM` | Attributo territoriale/censuario originario ISTAT conservato nel dataset | — | Definizione ufficiale e codifica non deducibili dal solo schema; consultare i metadati ISTAT 2021. Non è un indicatore di accessibilità. |
| `COD_ISOLE` | Attributo territoriale/censuario originario ISTAT conservato nel dataset | — | Definizione ufficiale e codifica non deducibili dal solo schema; consultare i metadati ISTAT 2021. Non è un indicatore di accessibilità. |
| `COD_MONT_D` | Attributo territoriale/censuario originario ISTAT conservato nel dataset | — | Definizione ufficiale e codifica non deducibili dal solo schema; consultare i metadati ISTAT 2021. Non è un indicatore di accessibilità. |
| `COD_REG` | Codice ISTAT della regione | — | — |
| `COD_RIP` | Codice ISTAT della ripartizione geografica | — | — |
| `COD_TIPO_S` | Codice del tipo di sezione censuaria | — | 100 identifica la sezione fittizia nel progetto; per il dominio completo utilizzare la documentazione ISTAT. |
| `COD_UTS` | Codice dell’unità territoriale sovracomunale nella fonte ISTAT | — | Dominio della fonte. |
| `COD_ZIC` | Attributo territoriale/censuario originario ISTAT conservato nel dataset | — | Definizione ufficiale e codifica non deducibili dal solo schema; consultare i metadati ISTAT 2021. Non è un indicatore di accessibilità. |
| `COM_ASC1` | Attributo territoriale/censuario originario ISTAT conservato nel dataset | — | Definizione ufficiale e codifica non deducibili dal solo schema; consultare i metadati ISTAT 2021. Non è un indicatore di accessibilità. |
| `COM_ASC2` | Attributo territoriale/censuario originario ISTAT conservato nel dataset | — | Definizione ufficiale e codifica non deducibili dal solo schema; consultare i metadati ISTAT 2021. Non è un indicatore di accessibilità. |
| `COM_ASC3` | Attributo territoriale/censuario originario ISTAT conservato nel dataset | — | Definizione ufficiale e codifica non deducibili dal solo schema; consultare i metadati ISTAT 2021. Non è un indicatore di accessibilità. |
| `combinations` | Numero di combinazioni origine-categoria nel gruppo o con misura valida | combinazioni | — |
| `component_id` | Identificativo della componente della rete | — | Attributo logico; non presente nel layer nodes esaminato. |
| `COMUNE` | Denominazione del comune | — | — |
| `COMUNE_A` | Denominazione alternativa del comune presente nella fonte ISTAT | — | Semantica e codifica complete da verificare nei metadati della fonte. |
| `connector_distance_m` | Distanza rettilinea tra punto originario e nodo di aggancio | m | Non è un percorso verificato sul campo. |
| `connector_time_s` | Tempo stimato di percorrenza del connettore | s | — |
| `Coverage - Edge (%)` | Copertura demografica con nearest-edge | % | — |
| `Coverage - Node (%)` | Copertura demografica con nearest-node | % | — |
| `Coverage difference (pp)` | Differenza di copertura demografica tra nearest-edge e nearest-node | punti percentuali | Edge − node. |
| `coverage_area_km2` | Superficie complessiva della copertura aggregata della categoria | km² | Conservata anche nel layer di intersezione comunale. |
| `coverage_difference_pp` | Differenza tra percentuali di copertura demografica euclidea e reticolare | punti percentuali | Euclidea − reticolare. |
| `coverage_gap_pp` | Differenza tra copertura demografica e copertura territoriale euclidea | punti percentuali | Demografica − territoriale; indicatori con denominatori diversi. |
| `coverage_pct` | Percentuale di copertura territoriale o demografica, secondo l'archivio | % | Nelle coperture euclidee territoriali: superficie comunale coperta / superficie comunale; nei CSV di sensibilità: residenti serviti / popolazione di riferimento del gruppo. |
| `coverage_scope` | Ambito logico della copertura geometrica | — | Copertura complessiva o limitata al Comune; implicito nei due GeoPackage. |
| `covered_area_km2` | Superficie comunale coperta dalla categoria | km² | — |
| `description` | Descrizione della categoria nel modello logico | — | — |
| `destination_count` | Numero di punti di destinazione | destinazioni | — |
| `destination_id` | Identificativo univoco logico del punto di destinazione | — | Più destinazioni possono riferirsi al medesimo servizio. |
| `destination_id_edge` | Identificativo univoco logico del punto di destinazione — modello nearest-edge | — | Più destinazioni possono riferirsi al medesimo servizio. |
| `destination_id_euclidean` | Identificativo univoco logico del punto di destinazione — modello euclideo | — | Più destinazioni possono riferirsi al medesimo servizio. |
| `destination_id_network` | Identificativo univoco logico del punto di destinazione — modello reticolare | — | Più destinazioni possono riferirsi al medesimo servizio. |
| `destination_id_node` | Identificativo univoco logico del punto di destinazione — modello nearest-node | — | Più destinazioni possono riferirsi al medesimo servizio. |
| `destination_method` | Metodo di generazione della destinazione | — | Punto originario, ingresso, punto rappresentativo o punto medio di linea. |
| `detour_class` | Classe del fattore medio di deviazione per origine | — | Intervalli 1–1,5; >1,5–2; >2–3; >3–5; >5; distinguere valori non disponibili. |
| `detour_factor` | Rapporto tra minima distanza reticolare e minima distanza euclidea | rapporto | Richiede costi finiti e distanza euclidea positiva; le destinazioni possono differire. |
| `directed_length_km` | Lunghezza modellata totale dei segmenti orientati raggiungibili | km | — |
| `directed_length_m` | Lunghezza modellata totale dei segmenti orientati raggiungibili | m | — |
| `directed_network_coverage_pct` | Quota della lunghezza orientata complessiva della rete coperta entro la soglia | % | Non è una percentuale di superficie o di popolazione; direzioni opposte distinte. |
| `directed_segments` | Numero complessivo di segmenti orientati raggiungibili | segmenti | — |
| `distance_difference_m` | Differenza tra distanza minima reticolare e minima euclidea | m | Reticolare − euclidea; nei riepiloghi assume il valore della statistica indicata. |
| `distance_increase_pct` | Incremento relativo della distanza reticolare rispetto a quella euclidea | % | Richiede denominatore positivo. |
| `downstream_time_s` | Tempo minimo dal nodo di arrivo dell’arco verso il servizio della categoria | s | Comprende il connettore della destinazione. |
| `edge_key` | Chiave per distinguere archi paralleli tra gli stessi nodi | — | Identificativo composto con sorgente e arrivo nel rispettivo grafo. |
| `edge_u` | Identificativo del nodo sorgente dell’arco orientato | — | — |
| `edge_v` | Identificativo del nodo di arrivo dell’arco orientato | — | — |
| `EDI21` | Conteggio degli edifici nella fonte censuaria | edifici | Per la definizione censuaria esatta consultare i metadati ISTAT. |
| `element` | Tipo di elemento OpenStreetMap | — | node, way o relation. |
| `eligible_for_analysis` | Indicatore di idoneità della sezione all’analisi | booleano | Sezione abitata e localizzabile. |
| `entrance_id` | Identificativo dell’ingresso associato, se disponibile | — | — |
| `euclidean_coverage_pct` | Copertura demografica — modello euclideo | % | — |
| `euclidean_only` | Conteggio relativo alla classe di raggiungibilità indicata nel nome del campo | origini o residenti | Origini in comparison_reachability_by_category.csv; residenti in comparison_population_coverage.csv. |
| `euclidean_origins` | Numero di origini nella classe di punteggio — modello euclideo | origini | — |
| `euclidean_population` | Popolazione nella classe di punteggio — modello euclideo | residenti | — |
| `euclidean_population_pct` | Quota della popolazione nella classe di punteggio — modello euclideo | % | — |
| `euclidean_reachable` | Numero di origini raggiungibili — modello euclideo | origini | — |
| `euclidean_reachable_pct` | Quota di origini raggiungibili — modello euclideo | % | — |
| `euclidean_served_population` | Popolazione servita — modello euclideo | residenti | — |
| `evaluable_origins` | Numero di origini valutabili nella categoria | origini | — |
| `evaluable_population` | Popolazione con valutazioni confrontabili per la categoria | residenti | — |
| `evaluated_categories` | Numero di categorie con valutazione disponibile | categorie | 0–6. |
| `evaluated_categories_euclidean` | Numero di categorie con valutazione disponibile — modello euclideo | categorie | 0–6. |
| `evaluated_categories_network` | Numero di categorie con valutazione disponibile — modello reticolare | categorie | 0–6. |
| `evaluation_status` | Stato della valutazione origine-categoria | — | reachable, beyond_threshold, unreachable, not_evaluable. |
| `evaluation_status_edge` | Stato della valutazione origine-categoria — modello nearest-edge | — | reachable, beyond_threshold, unreachable, not_evaluable. |
| `evaluation_status_euclidean` | Stato della valutazione origine-categoria — modello euclideo | — | reachable, beyond_threshold, unreachable, not_evaluable. |
| `evaluation_status_network` | Stato della valutazione origine-categoria — modello reticolare | — | reachable, beyond_threshold, unreachable, not_evaluable. |
| `evaluation_status_node` | Stato della valutazione origine-categoria — modello nearest-node | — | reachable, beyond_threshold, unreachable, not_evaluable. |
| `FAM21` | Numero di famiglie nella fonte censuaria | famiglie | — |
| `fid` | Identificativo tecnico del record nel singolo layer | — | PK fisica INTEGER; non riutilizzabile come chiave di associazione fra layer. |
| `full_segments` | Numero di segmenti che coprono l’intero arco | segmenti | — |

#### G–P

| Attributo | Significato | Unità / dominio | Precisazioni |
|---|---|---|---|
| `gained_categories` | Numero di categorie raggiungibili nel modello reticolare ma non in quello euclideo | categorie | — |
| `geom` | Geometria dell’oggetto spaziale | m (coordinate) | EPSG:32633; tipo geometrico indicato nello schema del layer. |
| `geometry` | Geometria dell’oggetto spaziale | m (coordinate) | EPSG:32633; tipo geometrico indicato nello schema del layer. |
| `geometry_length_m` | Lunghezza geometrica della porzione raggiungibile | m | — |
| `green_areas` | Indicatore di raggiungibilità per la categoria aree verdi | 0/1 | Nelle tabelle a colonne per categoria; 1 raggiungibile, 0 non raggiungibile, mancante se non valutato. |
| `high_detour` | Indicatore di fattore di deviazione elevato | booleano | Soglia operativa al 95° percentile dei rapporti validi. |
| `high_detour_categories` | Numero di categorie con fattore di deviazione elevato per origine | categorie | — |
| `highway` | Classificazione della viabilità o del nodo secondo OpenStreetMap | — | Tag sorgente; può essere serializzato come testo con più valori. |
| `id` | Identificativo dell’elemento OpenStreetMap associato al servizio | — | La coppia tipo/identificativo distingue gli elementi OSM; non confondere con service_id. |
| `index_difference` | Differenza tra indici normalizzati euclideo e reticolare | rapporto | Euclideo − reticolare. |
| `index_euclidean` | Indice composito normalizzato — modello euclideo | rapporto | 0–1 nel confronto principale. |
| `index_network` | Indice composito normalizzato — modello reticolare | rapporto | 0–1 nel confronto principale. |
| `indicator` | Indicatore o voce di sintesi riportata nella riga | — | — |
| `is_evaluated` | Indicatore di sezione con valutazione disponibile | booleano | — |
| `is_fictitious` | Indicatore di sezione fittizia non localizzabile | booleano | Il tipo fisico può essere MEDIUMINT, INTEGER o BOOLEAN. |
| `is_split_segment` | Indicatore di arco ottenuto per suddivisione di un arco originale | booleano | Tipo fisico TEXT nel layer edges aumentato. |
| `is_uninhabited` | Indicatore di sezione disabitata | booleano | — |
| `is_virtual` | Indicatore di nodo virtuale introdotto per l’aggancio | booleano | TEXT nel layer nodes aumentato, BOOLEAN nei layer di aggancio. |
| `istat_code` | Codice identificativo del comune ISTAT | — | PRO_COM_T e istat_code sono testuali; preservare eventuali zeri iniziali. |
| `junction` | Tag OSM relativo alla tipologia di intersezione | — | — |
| `key` | Chiave per distinguere archi paralleli tra gli stessi nodi | — | Identificativo composto con sorgente e arrivo nel rispettivo grafo. |
| `lanes` | Tag OSM relativo al numero di corsie | valore/tag OSM | Tipo fisico TEXT; può includere più valori. |
| `length` | Lunghezza modellata dell’arco | m | Nel grafo aumentato i costi degli archi suddivisi conservano la somma originale. |
| `length_m` | Lunghezza modellata dell’arco | m | Nel grafo aumentato i costi degli archi suddivisi conservano la somma originale. |
| `LOC21_ID` | Identificativo della località 2021 nella fonte ISTAT | — | — |
| `lost_categories` | Numero di categorie raggiungibili nel modello euclideo ma non in quello reticolare | categorie | — |
| `max_detour_factor` | Massimo dei fattori di deviazione validi | rapporto | — |
| `max_distance_m` | Massimo delle distanze minime nelle statistiche euclidee; distanza teoricamente percorribile entro soglia nelle tabelle di sensibilità | m | Nella sensibilità: 750, 1.000 o 1.250 m a 3, 4 o 5 km/h. |
| `maxspeed` | Tag OSM della velocità massima della strada | valore/tag OSM | Non coincide con la velocità pedonale adottata. |
| `mean_detour_factor` | Media aritmetica dei fattori di deviazione validi | rapporto | — |
| `mean_distance_m` | Media aritmetica delle distanze minime | m | — |
| `mean_index_pct` | Media aritmetica degli indici compositi espressi in percentuale | % | — |
| `mean_score` | Media aritmetica dei punteggi compositi | categorie | — |
| `mean_time_min` | Media aritmetica dei tempi minimi | min | — |
| `median_detour_factor` | Mediana dei fattori di deviazione validi | rapporto | — |
| `median_distance_m` | Mediana delle distanze minime | m | — |
| `median_time_min` | Mediana dei tempi minimi | min | — |
| `min_distance_m` | Distanza minima modellata dall’origine a una destinazione della categoria | m | Nel modello reticolare include i connettori; nei riepiloghi statistici è il minimo delle distanze individuali. |
| `min_distance_m_edge` | Distanza minima modellata dall’origine a una destinazione della categoria — modello nearest-edge | m | Nel modello reticolare include i connettori; nei riepiloghi statistici è il minimo delle distanze individuali. |
| `min_distance_m_euclidean` | Distanza minima modellata dall’origine a una destinazione della categoria — modello euclideo | m | Nel modello reticolare include i connettori; nei riepiloghi statistici è il minimo delle distanze individuali. |
| `min_distance_m_network` | Distanza minima modellata dall’origine a una destinazione della categoria — modello reticolare | m | Nel modello reticolare include i connettori; nei riepiloghi statistici è il minimo delle distanze individuali. |
| `min_distance_m_node` | Distanza minima modellata dall’origine a una destinazione della categoria — modello nearest-node | m | Nel modello reticolare include i connettori; nei riepiloghi statistici è il minimo delle distanze individuali. |
| `min_time_s` | Tempo minimo modellato dall'origine a una destinazione della categoria, alla velocità della configurazione considerata | s | Non disponibile nei casi senza costo valido; un valore mancante non equivale a zero. |
| `min_time_s_edge` | Tempo minimo modellato dall’origine a una destinazione della categoria — modello nearest-edge | s | Non disponibile nei casi senza costo valido. |
| `min_time_s_euclidean` | Tempo minimo modellato dall’origine a una destinazione della categoria — modello euclideo | s | Non disponibile nei casi senza costo valido. |
| `min_time_s_network` | Tempo minimo modellato dall’origine a una destinazione della categoria — modello reticolare | s | Non disponibile nei casi senza costo valido. |
| `min_time_s_node` | Tempo minimo modellato dall’origine a una destinazione della categoria — modello nearest-node | s | Non disponibile nei casi senza costo valido. |
| `missing_categories` | Numero di categorie non raggiungibili | categorie | 6 − punteggio, per valutazione completa. |
| `missing_service_categories` | Elenco delle categorie non raggiungibili | — | Testo strutturato; non confondere con il conteggio. |
| `model` | Modello di accessibilità cui si riferisce il riepilogo | — | — |
| `modeled_length_m` | Lunghezza modellata della porzione raggiungibile | m | — |
| `Municipal population (%)` | Quota dei residenti rispetto alla popolazione comunale totale | % | Denominatore: 128.136 residenti. |
| `municipality` | Denominazione del comune | — | — |
| `municipality_id` | Identificativo logico del comune | — | Corrispondenza con codice ISTAT; usare codifica testuale coerente. |
| `name` | Denominazione dell’oggetto (servizio, strada o comune secondo il dataset) | — | Può non essere disponibile. |
| `Nearest-Node` | Stato nel modello nearest-node nella matrice delle transizioni | — | Le colonne riportano i corrispondenti stati del modello nearest-edge. |
| `neither_reachable` | Conteggio relativo alla classe di raggiungibilità indicata nel nome del campo | origini o residenti | Origini in comparison_reachability_by_category.csv; residenti in comparison_population_coverage.csv. |
| `network_coverage_pct` | Copertura demografica — modello reticolare | % | — |
| `network_only` | Conteggio relativo alla classe di raggiungibilità indicata nel nome del campo | origini o residenti | Origini in comparison_reachability_by_category.csv; residenti in comparison_population_coverage.csv. |
| `network_origins` | Numero di origini nella classe di punteggio — modello reticolare | origini | — |
| `network_population` | Popolazione nella classe di punteggio — modello reticolare | residenti | — |
| `network_population_pct` | Quota della popolazione nella classe di punteggio — modello reticolare | % | — |
| `network_reachable` | Numero di origini raggiungibili — modello reticolare | origini | — |
| `network_reachable_pct` | Quota di origini raggiungibili — modello reticolare | % | — |
| `network_served_population` | Popolazione servita — modello reticolare | residenti | — |
| `node_id` | Identificativo logico del nodo del grafo | — | Corrisponde a osmid nei layer nodes; gli ID virtuali possono essere negativi. |
| `non_localizable_population` | Popolazione censita ma non localizzabile | residenti | 29. |
| `not_evaluable` | Conteggio delle transizioni verso lo stato indicato nella matrice di sensibilità | combinazioni | not_evaluable compare anche nei riepiloghi di confronto, dove il conteggio riguarda origini o residenti secondo la tabella. |
| `not_evaluable_population` | Popolazione associata a valutazioni non disponibili | residenti | — |
| `not_evaluable_population_pct` | Percentuale di popolazione non valutabile | % | — |
| `not_served_origins` | Numero di origini non servite dalla categoria entro la soglia | origini | — |
| `not_served_population` | Popolazione non servita dalla categoria entro la soglia | residenti | Nella rete comprende beyond_threshold e unreachable; not_evaluable distinto. |
| `oneway` | Indicatore di senso unico nella rappresentazione della rete | booleano | Interpretare secondo il grafo pedonale, non automaticamente come accesso veicolare. |
| `origin_count` | Numero di origini della popolazione nel gruppo | origini | — |
| `origin_coverage_pct` | Percentuale delle origini servite dalla categoria | % | — |
| `origin_pct` | Quota delle origini appartenenti al gruppo | % | Denominatore: origini di riferimento. |
| `original_geometry_type` | Tipo geometrico del servizio prima della generazione del punto | — | — |
| `origins` | Numero di origini della popolazione nel gruppo | origini | — |
| `Origins gained` | Numero di origini che diventano raggiungibili usando nearest-edge | origini | — |
| `Origins lost` | Numero di origini che cessano di essere raggiungibili usando nearest-edge | origini | — |
| `origins_pct` | Quota delle origini appartenenti al gruppo | % | Denominatore: origini di riferimento. |
| `osm_element` | Tipo di elemento OpenStreetMap | — | node, way o relation. |
| `osm_id` | Identificativo dell’elemento OpenStreetMap associato al servizio | — | La coppia tipo/identificativo distingue gli elementi OSM; non confondere con service_id. |
| `osmid` | Identificativo OSM o identificativo analitico del nodo; riferimento OSM dell’arco | — | Nei nodi è INTEGER, comprende ID virtuali nel grafo aumentato; negli archi è TEXT e può rappresentare più ID OSM. |
| `overestimation_pp` | Differenza tra quote di origini raggiungibili nei due modelli | punti percentuali | Euclidea − reticolare. |
| `p90_detour_factor` | 90° percentile dei fattori di deviazione validi | rapporto | — |
| `p90_distance_m` | 90° percentile delle distanze minime | m | — |
| `p90_time_min` | 90° percentile dei tempi minimi | min | — |
| `p95_detour_factor` | 95° percentile dei fattori di deviazione validi | rapporto | — |
| `parent_key` | Chiave dell’arco originale da cui deriva un segmento | — | I tre attributi parent_* sono fisicamente REAL e possono essere assenti; riferimento al grafo originale. |
| `parent_u` | Nodo sorgente dell’arco originale da cui deriva un segmento | — | — |
| `parent_v` | Nodo di arrivo dell’arco originale da cui deriva un segmento | — | — |
| `partial_segments` | Numero di segmenti che coprono soltanto una porzione dell’arco | segmenti | — |
| `pedestrian_attributes` | Insieme logico degli attributi descrittivi della rete | — | Materializzato come campi OSM separati. |
| `percentage` | Percentuale relativa alla voce del riepilogo | % | Denominatore indicato dalla tabella e dalla relativa analisi. |
| `pharmacies` | Indicatore di raggiungibilità per la categoria farmacie | 0/1 | Nelle tabelle a colonne per categoria; 1 raggiungibile, 0 non raggiungibile, mancante se non valutato. |
| `POP21` | Popolazione residente rappresentata dal record o dal gruppo | residenti | Per righe origine-categoria la stessa popolazione ricorre in più categorie. |
| `pop_density` | Densità di popolazione (popolazione/superficie) | residenti/km² | — |
| `population` | Popolazione residente rappresentata dal record o dal gruppo | residenti | Per righe origine-categoria la stessa popolazione ricorre in più categorie. |
| `Population - Edge` | Popolazione servita con nearest-edge | residenti | — |
| `Population - Node` | Popolazione servita con nearest-node | residenti | — |
| `Population category` | Classe demografica riportata nel riepilogo di riferimento | — | — |
| `Population difference` | Differenza di popolazione servita tra nearest-edge e nearest-node | residenti | Edge − node. |
| `population_coverage_pct` | Percentuale di popolazione servita dalla categoria | % | Per le analisi correnti il riferimento localizzabile è 128.107. |
| `population_density` | Densità di popolazione (popolazione/superficie) | residenti/km² | — |
| `population_difference` | Differenza di popolazione tra i due modelli per classe di punteggio | residenti | Reticolare − euclidea nella distribuzione dei punteggi. |
| `population_losing_access` | Popolazione che perde la raggiungibilità nel passaggio al modello reticolare | residenti | — |
| `population_not_served_pct` | Percentuale di popolazione non servita dalla categoria | % | — |
| `population_pct` | Quota della popolazione rappresentata dal gruppo o dalla classe | % | Denominatore: popolazione di riferimento del relativo riepilogo. |
| `priority_area` | Indicatore di priorità dell’unità territoriale | booleano | Punteggio completo ≤2; il tipo fisico può variare. |
| `priority_comparison` | Esito del confronto della priorità | — | never_priority, always_priority, new_network_priority, euclidean_only_priority, not_evaluable. |
| `priority_euclidean` | Indicatore di priorità — modello euclideo | booleano | Punteggio completo ≤2. |
| `priority_network` | Indicatore di priorità — modello reticolare | booleano | Punteggio completo ≤2. |
| `priority_origins` | Numero di origini/sezioni prioritarie | origini o sezioni | — |
| `priority_population` | Popolazione rappresentata dalle origini prioritarie | residenti | Nei riepiloghi di robustezza si riferisce al sottoinsieme considerato. |
| `priority_population_pct` | Percentuale della popolazione localizzabile in aree prioritarie | % | — |
| `priority_sections` | Numero di origini/sezioni prioritarie | origini o sezioni | — |
| `PRO_COM` | Codice identificativo del comune ISTAT | — | PRO_COM_T e istat_code sono testuali; preservare eventuali zeri iniziali. |
| `PRO_COM_T` | Codice identificativo del comune ISTAT | — | PRO_COM_T e istat_code sono testuali; preservare eventuali zeri iniziali. |
| `processing_date` | Data di elaborazione associata alla configurazione | data | Distinta dalla data di riferimento delle fonti. |
| `public_transport` | Indicatore di raggiungibilità per la categoria trasporto pubblico | 0/1 | Nelle tabelle a colonne per categoria; 1 raggiungibile, 0 non raggiungibile, mancante se non valutato. |

#### Q–Z

| Attributo | Significato | Unità / dominio | Precisazioni |
|---|---|---|---|
| `radius_m` | Raggio del buffer della destinazione | m | 1.000; parametro implicito nei file dei buffer. |
| `reachability_changed` | Indicatore di cambiamento della raggiungibilità tra nearest-node e nearest-edge | booleano | — |
| `reachability_comparison` | Esito del confronto di raggiungibilità | — | both_reachable, euclidean_only, network_only, neither_reachable, not_evaluable. |
| `reachable` | Conteggio delle transizioni verso lo stato indicato nella matrice di sensibilità | combinazioni | not_evaluable compare anche nei riepiloghi di confronto, dove il conteggio riguarda origini o residenti secondo la tabella. |
| `Reachable origins - Edge` | Numero di origini raggiungibili con nearest-edge | origini | — |
| `Reachable origins - Node` | Numero di origini raggiungibili con nearest-node | origini | — |
| `reachable_15min` | Indicatore di raggiungibilità entro 900 secondi inclusi | booleano | False per beyond_threshold e unreachable, mancante per not_evaluable. |
| `reachable_15min_edge` | Indicatore di raggiungibilità entro 900 secondi inclusi — modello nearest-edge | booleano | False per beyond_threshold e unreachable, mancante per not_evaluable. |
| `reachable_15min_euclidean` | Indicatore di raggiungibilità entro 900 secondi inclusi — modello euclideo | booleano | False per beyond_threshold e unreachable, mancante per not_evaluable. |
| `reachable_15min_network` | Indicatore di raggiungibilità entro 900 secondi inclusi — modello reticolare | booleano | False per beyond_threshold e unreachable, mancante per not_evaluable. |
| `reachable_15min_node` | Indicatore di raggiungibilità entro 900 secondi inclusi — modello nearest-node | booleano | False per beyond_threshold e unreachable, mancante per not_evaluable. |
| `reachable_fraction` | Frazione dell’arco raggiungibile entro la soglia verso il servizio | rapporto | Maggiore di zero e non superiore a 1 per segmenti esportati. |
| `reachable_origins` | Numero di origini che raggiungono il servizio entro la soglia | origini | — |
| `ref` | Riferimento o sigla della strada secondo OpenStreetMap | — | — |
| `reference_year` | Anno di riferimento della fonte territoriale o censuaria | anno | 2021 per il riferimento ISTAT. |
| `Residents` | Popolazione residente rappresentata dal record o dal gruppo | residenti | Per righe origine-categoria la stessa popolazione ricorre in più categorie. |
| `reversed` | Indicatore/attributo di inversione dell’orientamento rispetto alla rappresentazione OSM | — | Serializzato in TEXT; può contenere più valori. |
| `routing_component_id` | Identificativo della componente della rete associata al nodo di aggancio | — | — |
| `routing_node_id` | Identificativo del nodo della rete associato al punto di accesso | — | — |
| `routing_x` | Coordinata est del nodo di aggancio | m | — |
| `routing_y` | Coordinata nord del nodo di aggancio | m | — |
| `same_destination` | Indicatore di coincidenza della destinazione selezionata nei due modelli | booleano | Interpretare solo se il confronto è valido. |
| `same_service` | Indicatore di coincidenza del servizio selezionato nei due modelli | booleano | Interpretare solo se il confronto è valido. |
| `schools` | Indicatore di raggiungibilità per la categoria scuole | 0/1 | Nelle tabelle a colonne per categoria; 1 raggiungibile, 0 non raggiungibile, mancante se non valutato. |
| `score` | Numero di categorie di servizi raggiungibili entro la soglia | categorie | Intero 0–6; valore mancante se non valutabile. |
| `score_decreased` | Indicatore di riduzione del punteggio passando alla rete | booleano | — |
| `score_difference` | Differenza tra punteggi dei due metodi | categorie | Euclideo − reticolare nel confronto principale; edge − node nella sensibilità. |
| `score_edge` | Numero di categorie di servizi raggiungibili entro la soglia — modello nearest-edge | categorie | Intero 0–6; valore mancante se non valutabile. |
| `score_euclidean` | Numero di categorie di servizi raggiungibili entro la soglia — modello euclideo | categorie | Intero 0–6; valore mancante se non valutabile. |
| `score_network` | Numero di categorie di servizi raggiungibili entro la soglia — modello reticolare | categorie | Intero 0–6; valore mancante se non valutabile. |
| `score_node` | Numero di categorie di servizi raggiungibili entro la soglia — modello nearest-node | categorie | Intero 0–6; valore mancante se non valutabile. |
| `section_id` | Identificativo della sezione censuaria 2021 | — | SEZ21_ID è INTEGER nei layer di origine; section_id è TEXT nei layer analitici e va letto come testo nei CSV. |
| `section_status` | Stato della sezione rispetto all’analisi | — | Distinguere evaluated, uninhabited, non_localizable e l’eventuale not_evaluable; utilizzare i valori del singolo output. |
| `section_type` | Codice del tipo di sezione censuaria | — | 100 identifica la sezione fittizia nel progetto; per il dominio completo utilizzare la documentazione ISTAT. |
| `segment_start_time_s` | Tempo minimo verso il servizio dalla posizione iniziale del segmento | s | — |
| `segment_type` | Tipo di segmento di isocrona | — | full o partial. |
| `selection_reason` | Motivazione della decisione di selezione del servizio | — | — |
| `selection_status` | Stato di selezione del servizio | — | — |
| `served_origins` | Numero di origini che raggiungono il servizio entro la soglia | origini | — |
| `served_pct_total_population` | Percentuale di popolazione servita rispetto al totale comunale | % | Denominatore: 128.136, incluse le persone non localizzabili. |
| `served_population` | Popolazione rappresentata dalle origini raggiungibili entro la soglia | residenti | — |
| `served_priority_population` | Popolazione delle sezioni prioritarie servita dalla categoria | residenti | — |
| `service` | Tag OSM di classificazione delle strade di servizio | — | — |
| `service_count` | Numero di servizi distinti selezionati | servizi | — |
| `service_id` | Identificativo univoco logico del servizio urbano | — | Identificativo testuale definito dal progetto. |
| `service_id_edge` | Identificativo univoco logico del servizio urbano — modello nearest-edge | — | Identificativo testuale definito dal progetto. |
| `service_id_euclidean` | Identificativo univoco logico del servizio urbano — modello euclideo | — | Identificativo testuale definito dal progetto. |
| `service_id_network` | Identificativo univoco logico del servizio urbano — modello reticolare | — | Identificativo testuale definito dal progetto. |
| `service_id_node` | Identificativo univoco logico del servizio urbano — modello nearest-node | — | Identificativo testuale definito dal progetto. |
| `SEZ21` | Numero/codice della sezione censuaria del 2021 | — | 8888888 è il codice della sezione fittizia osservato nel progetto. |
| `SEZ21_ID` | Identificativo della sezione censuaria 2021 | — | SEZ21_ID è INTEGER nei layer di origine; section_id è TEXT nei layer analitici e va letto come testo nei CSV. |
| `SHAPE_AREA` | Attributo di superficie ereditato dalla fonte geografica | non verificata | Per le analisi utilizzare la superficie ricalcolata in EPSG:32633. |
| `SHAPE_Area` | Attributo di superficie ereditato dalla fonte geografica | non verificata | Per le analisi utilizzare la superficie ricalcolata in EPSG:32633. |
| `SHAPE_LEN` | Attributo di lunghezza/perimetro ereditato dalla fonte geografica | non verificata | Non assumere l’unità del campo originale dalla sola riproiezione. |
| `SHAPE_Leng` | Attributo di lunghezza/perimetro ereditato dalla fonte geografica | non verificata | Non assumere l’unità del campo originale dalla sola riproiezione. |
| `snapping_method` | Metodo di aggancio dei punti alla rete | — | Nearest-edge con nodi virtuali nel modello principale; nearest-node come sensibilità. |
| `snapping_status` | Esito logico dell’aggancio | — | Attributo proposto, non colonna esportata nei layer di aggancio. |
| `source_node_id` | Identificativo del nodo sorgente dell’arco orientato | — | — |
| `sports` | Indicatore di raggiungibilità per la categoria strutture sportive | 0/1 | Nelle tabelle a colonne per categoria; 1 raggiungibile, 0 non raggiungibile, mancante se non valutato. |
| `start_fraction` | Posizione iniziale normalizzata del segmento lungo l’arco orientato | rapporto | Da 0 a 1. |
| `statistic` | Statistica riportata nella riga | — | La misura e l’unità dipendono dalla statistica: ad esempio count è un conteggio. |
| `status_changed` | Indicatore di cambiamento dello stato di valutazione tra nearest-node e nearest-edge | booleano | — |
| `std_distance_m` | Deviazione standard delle distanze minime | m | — |
| `street_count` | Numero di strade incidenti sul nodo secondo l’attributo di rete | conteggio | Campo REAL nella materializzazione; non equivale necessariamente al grado orientato. |
| `study_area_id` | Identificativo logico dell’area di studio | — | Proposto; non materializzato nel GeoPackage. |
| `supermarkets` | Indicatore di raggiungibilità per la categoria supermercati | 0/1 | Nelle tabelle a colonne per categoria; 1 raggiungibile, 0 non raggiungibile, mancante se non valutato. |
| `target_node_id` | Identificativo del nodo di arrivo dell’arco orientato | — | — |
| `territorial_coverage_pct` | Percentuale della superficie comunale coperta | % | Denominatore: superficie del Comune. |
| `threshold_min` | Soglia temporale di raggiungibilità | min | 5, 10, 15 nelle isocrone e nelle statistiche temporali. |
| `threshold_s` | Soglia temporale di raggiungibilità | s | 900 nella valutazione principale; 300, 600, 900 nelle isocrone. |
| `time_difference_min` | Differenza tra tempi minimi dei due metodi | min | Come time_difference_s, divisa per 60; nei riepiloghi dipende dalla statistica. |
| `time_difference_s` | Differenza tra tempi minimi dei due metodi | s | Reticolare − euclideo nel confronto principale; edge − node nell’analisi di sensibilità. |
| `time_increase_pct` | Incremento relativo del tempo reticolare rispetto a quello euclideo | % | Richiede denominatore positivo. |
| `time_threshold_s` | Soglia temporale di raggiungibilità | s | 900 nella valutazione principale; 300, 600, 900 nelle isocrone. |
| `TIPO_LOC` | Codice del tipo di località abitata nella fonte ISTAT | — | Dominio della fonte. |
| `total_localizable_population` | Popolazione comunale localizzabile e rappresentata dalle origini | residenti | 128.107. |
| `total_origins` | Numero complessivo di origini di riferimento | origini | — |
| `total_population` | Popolazione complessiva di riferimento del riepilogo | residenti | Nel modello municipality: totale comunale; nei riepiloghi per categoria: popolazione valutabile pertinente; non sommare tra scenari, velocità o categorie. |
| `total_population_pct` | Percentuale di popolazione del gruppo rispetto al totale comunale | % | Denominatore: 128.136. |
| `travel_time` | Tempo di percorrenza modellato dell’arco | s | — |
| `travel_time_s` | Tempo di percorrenza modellato dell’arco | s | — |
| `tunnel` | Tag OSM relativo alla presenza di un tunnel | — | — |
| `u` | Identificativo del nodo sorgente dell’arco orientato | — | — |
| `uncovered_area_km2` | Superficie comunale non coperta dalla categoria | km² | — |
| `uncovered_pct` | Percentuale della superficie comunale non coperta | % | — |
| `underserved_population` | Popolazione non servita dalla categoria entro la soglia | residenti | Nella rete comprende beyond_threshold e unreachable; not_evaluable distinto. |
| `underserved_population_pct` | Percentuale di popolazione non servita dalla categoria | % | — |
| `underserved_priority_population` | Popolazione delle sezioni prioritarie non servita dalla categoria | residenti | — |
| `underserved_priority_population_pct` | Percentuale di popolazione prioritaria non servita dalla categoria | % | Denominatore: popolazione prioritaria del modello reticolare, 21.246. |
| `underserved_priority_sections` | Numero di sezioni prioritarie non servite dalla categoria | sezioni | — |
| `unreachable` | Conteggio delle transizioni verso lo stato indicato nella matrice di sensibilità | combinazioni | not_evaluable compare anche nei riepiloghi di confronto, dove il conteggio riguarda origini o residenti secondo la tabella. |
| `unreachable_population` | Popolazione per la quale non esiste un percorso verso la categoria nel modello | residenti | — |
| `v` | Identificativo del nodo di arrivo dell’arco orientato | — | — |
| `valid_combinations` | Numero di combinazioni origine-categoria nel gruppo o con misura valida | combinazioni | — |
| `valid_detour_categories` | Numero di categorie con fattore di deviazione valido per origine | categorie | — |
| `valid_numeric_comparison` | Indicatore di disponibilità dei costi numerici per entrambi i modelli | booleano | — |
| `value` | Valore numerico della statistica o dell’indicatore della riga | variabile | Unità definita dalla colonna statistic o indicator e dal contesto della tabella. |
| `walking_speed_kmh` | Velocità convenzionale di percorrenza pedonale | km/h | 4 nella configurazione principale. |
| `weighted_index_pct` | Media dell'indice composito ponderata per popolazione, espressa in percentuale | % | Si riferisce alla configurazione e alla popolazione di riferimento del riepilogo. |
| `weighted_mean_detour_factor` | Media ponderata sulla popolazione dei fattori di deviazione validi | rapporto | — |
| `weighted_mean_distance_m` | Media ponderata sulla popolazione delle distanze minime | m | — |
| `weighted_mean_score` | Media ponderata sulla popolazione dei punteggi compositi | categorie | — |
| `weighted_mean_time_min` | Media ponderata sulla popolazione dei tempi minimi | min | — |
| `weighted_underserved_time_min` | Tempo minimo medio ponderato sulla popolazione non servita | min | — |
| `width` | Tag OSM relativo alla larghezza | valore/tag OSM | Tipo fisico TEXT; non convertire in misura metrica senza validazione. |
| `x` | Coordinata est del punto nel sistema proiettato | m | x è il nome fisico del campo dei nodi del grafo. |
| `x_utm` | Coordinata est del punto nel sistema proiettato | m | x è il nome fisico del campo dei nodi del grafo. |
| `y` | Coordinata nord del punto nel sistema proiettato | m | y è il nome fisico del campo dei nodi del grafo. |
| `y_utm` | Coordinata nord del punto nel sistema proiettato | m | y è il nome fisico del campo dei nodi del grafo. |

#### Integrazione e precisazioni per i notebook 08 e 09

| Attributo | Significato | Unità / dominio | Precisazioni |
|---|---|---|---|
| `accessibility_index_pct` | Indice composito espresso in percentuale | % | 100 × score / 6. |
| `additional_priority_population` | Nuova popolazione prioritaria coperta in equità meno quella in efficienza | residenti | — |
| `allocated_candidate_id` | Candidato selezionato cui è attribuita la nuova domanda | ID intero | Solo origini appena coperte; altrimenti mancante. |
| `allocated_origins` | Numero di origini appena coperte attribuite alla struttura selezionata | origini | Nessun doppio conteggio tra strutture dello stesso scenario. |
| `allocated_population` | Popolazione delle origini appena coperte attribuite alla struttura selezionata | residenti | Nessun doppio conteggio tra strutture dello stesso scenario. |
| `allocated_priority_population` | Popolazione delle origini appena coperte, prioritarie nella configurazione di riferimento, attribuite alla struttura selezionata | residenti | Non coincide necessariamente con la popolazione che esce dalla priorità. |
| `analysis_group` | Sottoinsieme utilizzato per l’analisi di robustezza | testo | all_origins, interior, potentially_exposed. |
| `baseline_analysis_id` | Riferimento logico alla configurazione reticolare di base | ID logico | 4 km/h, 900 s; non necessariamente esportato. |
| `baseline_coverage_pct` | Percentuale dell’indicatore indicato nel nome del campo | % | Denominatore e configurazione dipendono dal riepilogo. |
| `baseline_evaluation_status` | Stato di valutazione reticolare a 4 km/h | testo | Conserva la distinzione tra raggiungibile, oltre soglia, irraggiungibile e non valutabile. |
| `baseline_min_time_s` | Tempo minimo verso i servizi esistenti nello scenario di riferimento | s | — |
| `baseline_priority` | Condizione di priorità nella configurazione indicata | booleano | Score ≤ 2. |
| `baseline_reachable` | Raggiungibilità della categoria nella configurazione indicata dal prefisso | booleano | Baseline o scenario; soglia inclusiva 900 s. |
| `baseline_reachable_15min` | Raggiungibilità della categoria nella configurazione indicata dal prefisso | booleano | Baseline o scenario; soglia inclusiva 900 s. |
| `baseline_score` | Numero di categorie raggiungibili nel baseline o nello scenario | categorie | 0–6; aumento massimo di una categoria per scenario MCLP. |
| `baseline_served_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `baseline_weighted_index_pct` | Percentuale dell’indicatore indicato nel nome del campo | % | Denominatore e configurazione dipendono dal riepilogo. |
| `best_single_candidate_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `best_single_candidate_priority_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `beyond_threshold_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `boundary_distance_m` | Distanza minima dell’origine dal limite dell’area di studio, o estremo del gruppo | m | Non è una distanza dal confine comunale. |
| `buffer_group` | Gruppo territoriale definito dalla distanza dal limite | testo | interior, potentially_exposed; not_evaluated nelle sezioni escluse. |
| `candidate_id` | Identificativo del nodo originale candidato | ID intero | Coincide con il node_id non virtuale; non è il fid. |
| `class_3kmh` | Classe di accessibilità alla velocità di 3 km/h | testo | absent, very_low, partial, high, full, not_evaluated. |
| `class_4kmh` | Classe di accessibilità alla velocità di 4 km/h | testo | absent, very_low, partial, high, full, not_evaluated. |
| `class_5kmh` | Classe di accessibilità alla velocità di 5 km/h | testo | absent, very_low, partial, high, full, not_evaluated. |
| `coverable_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `coverable_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `coverable_priority_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `coverage_3kmh_pct` | Copertura demografica a 3 km/h | % | — |
| `coverage_4kmh_pct` | Copertura demografica a 4 km/h | % | — |
| `coverage_5kmh_pct` | Copertura demografica a 5 km/h | % | — |
| `coverage_change` | Classe di variazione della copertura per categoria | testo | already_served, newly_covered, still_unserved, not_evaluated. |
| `coverage_gain_pp` | Differenza dell’indicatore indicato nel nome del campo | punti percentuali | Verificare il verso nella tabella e nel notebook. |
| `covered_population` | Popolazione servita entro la soglia per la categoria | residenti | — |
| `demand_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `efficiency_priority_gain` | Nuovi residenti serviti totali o prioritari secondo l’obiettivo indicato | residenti | — |
| `efficiency_remaining_priority_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `efficiency_total_gain` | Nuovi residenti serviti totali o prioritari secondo l’obiettivo indicato | residenti | — |
| `equity_priority_gain` | Nuovi residenti serviti totali o prioritari secondo l’obiettivo indicato | residenti | — |
| `equity_remaining_priority_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `equity_total_gain` | Nuovi residenti serviti totali o prioritari secondo l’obiettivo indicato | residenti | — |
| `equivalent_removed` | Conteggio dei candidati nella fase indicata dal nome del campo | candidati | Riduzione: rimozione dei candidati senza beneficio o con copertura equivalente. |
| `evaluation_group` | Gruppo di valutazione censuario | testo | evaluated, uninhabited; fictitious nel notebook 09, fictitious_section nel notebook 08. |
| `exceeds_study_buffer` | Distanza teorica superiore all’ampiezza nominale del buffer | booleano | — |
| `execution_time_s` | Tempo di esecuzione dell’ottimizzazione | s | Dipende dall’ambiente, non dal territorio. |
| `exits_priority` | Origine prioritaria nel baseline che non è più prioritaria nello scenario | booleano | — |
| `external_reachable_15min` | Raggiungibilità di un nodo interno o esterno nella diagnostica | booleano | — |
| `facility_count` | Numero di nuovi servizi selezionati | strutture | 1, 2 o 3. |
| `full_access_population` | Popolazione con tutte e sei le categorie raggiungibili | residenti | — |
| `full_access_population_pct` | Percentuale dell’indicatore indicato nel nome del campo | % | Denominatore e configurazione dipendono dal riepilogo. |
| `fully_accessible_population` | Popolazione con tutte e sei le categorie raggiungibili | residenti | — |
| `gain_3_to_4` | Incremento di residenti serviti da 3 a 4 km/h | residenti | — |
| `gain_3_to_4_pp` | Differenza di copertura o indice da 3 a 4 km/h | punti percentuali | Secondo l’indicatore della tabella. |
| `gain_3_to_5` | Incremento di residenti serviti da 3 a 5 km/h | residenti | — |
| `gain_3_to_5_pp` | Differenza di copertura o indice da 3 a 5 km/h | punti percentuali | Secondo l’indicatore della tabella. |
| `gain_4_to_5` | Incremento di residenti serviti da 4 a 5 km/h | residenti | — |
| `gain_4_to_5_pp` | Differenza di copertura o indice da 4 a 5 km/h | punti percentuali | Secondo l’indicatore della tabella. |
| `gain_class` | Versione testuale dell’incremento di score tra 3 e 5 km/h | testo | 0–6 oppure not_evaluated. |
| `index_3kmh_pct` | Indice di accessibilità alla velocità di 3 km/h | % | 0–100; individuale o aggregato secondo il dataset. |
| `index_4kmh_pct` | Indice di accessibilità alla velocità di 4 km/h | % | 0–100; individuale o aggregato secondo il dataset. |
| `index_5kmh_pct` | Indice di accessibilità alla velocità di 5 km/h | % | 0–100; individuale o aggregato secondo il dataset. |
| `index_gain_3_to_5_pp` | Incremento dell’indice tra 3 e 5 km/h | punti percentuali | — |
| `initial_candidates` | Conteggio dei candidati nella fase indicata dal nome del campo | candidati | Riduzione: rimozione dei candidati senza beneficio o con copertura equivalente. |
| `internal_reachable_15min` | Raggiungibilità di un nodo interno o esterno nella diagnostica | booleano | — |
| `is_isolated` | Indicatore di nodo isolato | booleano | — |
| `is_priority` | Condizione di priorità nella configurazione indicata | booleano | Score ≤ 2. |
| `marginal_population_gain` | Differenza del beneficio rispetto allo scenario con p precedente | residenti | Per p=1 coincide con il beneficio assoluto. Soluzioni non necessariamente annidate. |
| `marginal_priority_population_gain` | Differenza del beneficio rispetto allo scenario con p precedente | residenti | Per p=1 coincide con il beneficio assoluto. Soluzioni non necessariamente annidate. |
| `max_boundary_distance_m` | Distanza minima dell’origine dal limite dell’area di studio, o estremo del gruppo | m | Non è una distanza dal confine comunale. |
| `max_travel_time_s` | Media o massimo dei tempi delle origini allocate al nuovo servizio | s | Solo nuova domanda assegnata. |
| `mean_travel_time_s` | Media o massimo dei tempi delle origini allocate al nuovo servizio | s | Solo nuova domanda assegnata. |
| `min_boundary_distance_m` | Distanza minima dell’origine dal limite dell’area di studio, o estremo del gruppo | m | Non è una distanza dal confine comunale. |
| `min_time_min` | Misura temporale o spaziale indicata dal nome del campo | min | Valori mancanti distinti da zero. |
| `min_time_to_new_service_s` | Tempo minimo verso una struttura simulata selezionata | s | Include il connettore dell’origine; può superare 900 s. |
| `mip_gap` | Divario relativo di ottimalità riportato dal solutore | rapporto | 0 nei dodici scenari documentati. |
| `nearest_candidate_id` | Nodo candidato più vicino o nodo esterno più vicino nella diagnostica | ID intero | Distinguere candidato interno da nodo esterno. |
| `nearest_candidate_time_min` | Misura temporale o spaziale indicata dal nome del campo | min | Valori mancanti distinti da zero. |
| `nearest_candidate_time_s` | Misura temporale o spaziale indicata dal nome del campo | s | Valori mancanti distinti da zero. |
| `nearest_external_node_id` | Nodo candidato più vicino o nodo esterno più vicino nella diagnostica | ID intero | Distinguere candidato interno da nodo esterno. |
| `nearest_external_time_min` | Misura temporale o spaziale indicata dal nome del campo | min | Valori mancanti distinti da zero. |
| `nearest_external_time_s` | Misura temporale o spaziale indicata dal nome del campo | s | Valori mancanti distinti da zero. |
| `nearest_new_candidate_id` | Candidato selezionato più vicino con percorso disponibile | ID intero | Può essere oltre soglia o mancante; non equivale al candidato allocato. |
| `newly_covered` | Origine non servita nel baseline e servita nello scenario | booleano | — |
| `newly_covered_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `newly_covered_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `newly_covered_priority_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `node_degree` | Grado del nodo nel grafo originale | archi incidenti | — |
| `non_coverable_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `non_coverable_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `objective` | Obiettivo dello scenario | efficiency / equity | Equity: massimizzazione lessicografica della nuova copertura prioritaria, poi totale. |
| `origins_exiting_priority` | Numero di origini prioritarie nella configurazione di riferimento che cessano di essere prioritarie nello scenario MCLP | origini | Conteggio delle origini con exits_priority vero; distinto dal numero di origini appena servite. |
| `population_3kmh` | Residenti serviti a 3 km/h | residenti | — |
| `population_4kmh` | Residenti serviti a 4 km/h | residenti | — |
| `population_5kmh` | Residenti serviti a 5 km/h | residenti | — |
| `population_exiting_priority` | Popolazione delle origini che cessano di essere prioritarie nello scenario MCLP | residenti | Somma della popolazione delle origini con exits_priority vero; non coincide necessariamente con la nuova popolazione prioritaria coperta. |
| `population_weighted_index` | Prodotto della popolazione per l’indice percentuale | residenti × % | — |
| `population_weighted_score` | Prodotto della popolazione per lo score | residenti × categorie | — |
| `positive_coverage_pairs` | Numero di coppie origine-candidato con copertura entro soglia | coppie | Prima/dopo la riduzione, quando indicato. |
| `positive_pairs_after` | Numero di coppie origine-candidato con copertura entro soglia | coppie | Prima/dopo la riduzione, quando indicato. |
| `positive_pairs_before` | Numero di coppie origine-candidato con copertura entro soglia | coppie | Prima/dopo la riduzione, quando indicato. |
| `potential_buffer_exposure` | Possibile esposizione al limite alla velocità considerata | booleano | Non prova un errore effettivo di troncamento. |
| `potentially_exposed_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `potentially_exposed_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `potentially_exposed_population_pct` | Percentuale dell’indicatore indicato nel nome del campo | % | Denominatore e configurazione dipendono dal riepilogo. |
| `priority_3kmh` | Priorità alla velocità di 3 km/h | 0/1 | NULL se non valutata. |
| `priority_4kmh` | Priorità alla velocità di 4 km/h | 0/1 | NULL se non valutata. |
| `priority_5kmh` | Priorità alla velocità di 5 km/h | 0/1 | NULL se non valutata. |
| `priority_stability` | Profilo di stabilità della priorità nelle tre velocità | testo | always_priority, priority_at_3_and_4, priority_only_at_3, never_priority; not_evaluated nelle escluse. |
| `priority_unserved_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `priority_unserved_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `reachable_origins_pct` | Quota di origini della classe o raggiungibili nel gruppo | % | Denominatore: origini del gruppo pertinente. |
| `reduction_pct` | Riduzione percentuale del numero di candidati | % | — |
| `remaining_priority_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `remaining_priority_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `remaining_unserved_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `retained_candidates` | Conteggio dei candidati nella fase indicata dal nome del campo | candidati | Riduzione: rimozione dei candidati senza beneficio o con copertura equivalente. |
| `safe_at_5kmh` | Origine a distanza almeno 1250 m dal limite dell’area di studio | booleano/0–1 | Criterio geometrico di robustezza, non garanzia di completezza OSM. |
| `scenario_accessibility_class` | Classe di accessibilità composita nello scenario MCLP | testo | no_accessibility, very_low, partial, high, full; not_evaluated nelle sezioni escluse. |
| `scenario_coverage_pct` | Percentuale dell’indicatore indicato nel nome del campo | % | Denominatore e configurazione dipendono dal riepilogo. |
| `scenario_id` | Identificativo dello scenario MCLP | testo | Categoria, obiettivo e numero di strutture; es. schools_efficiency_p3. |
| `scenario_index_pct` | Indice composito espresso in percentuale | % | 100 × score / 6. |
| `scenario_min_time_s` | Minimo tra tempo verso i servizi esistenti e verso le nuove strutture | s | — |
| `scenario_priority` | Condizione di priorità nella configurazione indicata | booleano | Score ≤ 2. |
| `scenario_reachable` | Raggiungibilità della categoria nella configurazione indicata dal prefisso | booleano | Baseline o scenario; soglia inclusiva 900 s. |
| `scenario_score` | Numero di categorie raggiungibili nel baseline o nello scenario | categorie | 0–6; aumento massimo di una categoria per scenario MCLP. |
| `scenario_served_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `scenario_unweighted_index_pct` | Percentuale dell’indicatore indicato nel nome del campo | % | Denominatore e configurazione dipendono dal riepilogo. |
| `scenario_weighted_index_pct` | Percentuale dell’indicatore indicato nel nome del campo | % | Denominatore e configurazione dipendono dal riepilogo. |
| `score_3kmh` | Punteggio di accessibilità alla velocità di 3 km/h | categorie | 0–6; NULL se non valutata. |
| `score_4kmh` | Punteggio di accessibilità alla velocità di 4 km/h | categorie | 0–6; NULL se non valutata. |
| `score_5kmh` | Punteggio di accessibilità alla velocità di 5 km/h | categorie | 0–6; NULL se non valutata. |
| `score_gain_3_to_4` | Incremento del punteggio da 3 a 4 km/h | categorie | — |
| `score_gain_3_to_5` | Incremento del punteggio da 3 a 5 km/h | categorie | — |
| `score_gain_4_to_5` | Incremento del punteggio da 4 a 5 km/h | categorie | — |
| `sections` | Numero di sezioni censuarie appartenenti alla classe coverage_change nello scenario | sezioni | In location_coverage_changes.csv comprende anche le sezioni non valutate nella relativa classe. |
| `selected_candidate_ids` | Lista dei nodi candidati selezionati | JSON | Lista serializzata nel CSV, non chiave atomica. |
| `solver_status` | Codice di stato del solutore MILP | intero | 0 indica soluzione ottima nell’esecuzione documentata. |
| `time_scaling_factor` | Fattore di riscalamento del tempo rispetto al baseline | rapporto | 4 diviso la velocità in km/h. |
| `total` | Totale delle combinazioni origine-categoria per velocità | combinazioni | 6.402 per velocità. |
| `total_candidates` | Conteggio dei candidati nella fase indicata dal nome del campo | candidati | Riduzione: rimozione dei candidati senza beneficio o con copertura equivalente. |
| `total_population_sacrifice` | Nuova popolazione coperta in efficienza meno quella in equità | residenti | Confronto a parità di categoria e p. |
| `unreachable_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `unserved_origins` | Conteggio relativo alla condizione indicata nel nome del campo | origini | Non sommare tra scenari, velocità o categorie. |
| `unserved_population` | Conteggio relativo alla condizione indicata nel nome del campo | residenti | Non sommare tra scenari, velocità o categorie. |
| `unweighted_index_pct` | Percentuale dell’indicatore indicato nel nome del campo | % | Denominatore e configurazione dipendono dal riepilogo. |
| `unweighted_mean_score` | Media del punteggio, ponderata per popolazione o semplice secondo il campo | categorie | — |
| `useful_candidates` | Conteggio dei candidati nella fase indicata dal nome del campo | candidati | Riduzione: rimozione dei candidati senza beneficio o con copertura equivalente. |
| `walking_speed_ms` | Velocità pedonale in metri al secondo | m/s | Velocità in km/h divisa per 3,6. |
| `weighted_index_change_pp` | Differenza dell’indicatore indicato nel nome del campo | punti percentuali | Verificare il verso nella tabella e nel notebook. |
| `weighted_index_gain_pp` | Differenza dell’indicatore indicato nel nome del campo | punti percentuali | Verificare il verso nella tabella e nel notebook. |
| `zero_benefit_candidates` | Conteggio dei candidati nella fase indicata dal nome del campo | candidati | Riduzione: rimozione dei candidati senza beneficio o con copertura equivalente. |
| `zero_benefit_removed` | Conteggio dei candidati nella fase indicata dal nome del campo | candidati | Riduzione: rimozione dei candidati senza beneficio o con copertura equivalente. |

### 11.4 Schema dichiarato dei layer GeoPackage

Le colonne sono elencate per tipo dichiarato, mantenendo i nomi effettivi. Per tutti i 26 layer dell'inventario iniziale `fid` è INTEGER, PK e NOT NULL; le dichiarazioni dei sei nuovi layer sono riportate nelle rispettive schede. Le altre colonne risultano senza dichiarazione NOT NULL nella risposta PRAGMA; ciò non implica che contengano effettivamente NULL. Non risultano FK dichiarate nelle tabelle dei layer interrogate. I nomi `nodes` ed `edges` sono disambiguati dal percorso del GeoPackage.

Per ogni file il percorso è relativo a `data/processed/`. Le geometrie di tipo misto sono dichiarate `GEOMETRY` (tipo rilevato da pyogrio: Unknown), non geometrie mancanti.

#### `census_areas.gpkg`

Layer `census_areas` — 1.378 record; geometria: MultiPolygon; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `COD_REG`, `COD_UTS`, `PRO_COM`, `SEZ21`, `SEZ21_ID`, `COD_TIPO_S`, `TIPO_LOC`, `LOC21_ID`, `COD_ZIC`, `COD_ISAM`, `COD_ACQUE`, `COD_ISOLE`, `COD_MONT_D`, `COD_AREA_S`, `COM_ASC1`, `COM_ASC2`, `COM_ASC3`, `POP21`, `FAM21`, `ABI21`, `EDI21` |
| MULTIPOLYGON | `geom` |
| REAL | `SHAPE_Leng`, `SHAPE_Area`, `area_km2`, `pop_density` |
| MEDIUMINT | `is_fictitious` |

#### `comparison_affected_origins.gpkg`

Layer `comparison_affected_origins` — 337 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `evaluated_categories_euclidean`, `evaluated_categories_network`, `score_euclidean`, `score_network`, `lost_categories`, `gained_categories`, `score_difference`, `valid_detour_categories`, `high_detour_categories` |
| POINT | `geom` |
| TEXT | `section_id`, `priority_comparison`, `detour_class` |
| REAL | `area_km2`, `pop_density`, `x_utm`, `y_utm`, `index_euclidean`, `index_network`, `index_difference`, `mean_detour_factor`, `median_detour_factor`, `max_detour_factor` |
| BOOLEAN | `score_decreased`, `priority_euclidean`, `priority_network` |

#### `comparison_census_areas.gpkg`

Layer `comparison_census_areas` — 1.378 record; geometria: MultiPolygon; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `COD_REG`, `COD_UTS`, `PRO_COM`, `SEZ21`, `SEZ21_ID`, `COD_TIPO_S`, `TIPO_LOC`, `LOC21_ID`, `COD_ZIC`, `COD_ISAM`, `COD_ACQUE`, `COD_ISOLE`, `COD_MONT_D`, `COD_AREA_S`, `COM_ASC1`, `COM_ASC2`, `COM_ASC3`, `POP21`, `FAM21`, `ABI21`, `EDI21`, `evaluated_categories_euclidean`, `evaluated_categories_network`, `score_euclidean`, `score_network`, `score_difference`, `high_detour_categories` |
| MULTIPOLYGON | `geom` |
| REAL | `SHAPE_Leng`, `SHAPE_Area`, `area_km2`, `pop_density`, `lost_categories`, `gained_categories`, `index_euclidean`, `index_network`, `index_difference`, `mean_detour_factor`, `median_detour_factor`, `max_detour_factor`, `valid_detour_categories` |
| BOOLEAN | `is_fictitious`, `score_decreased`, `priority_euclidean`, `priority_network`, `is_uninhabited`, `is_evaluated` |
| TEXT | `section_id`, `priority_comparison`, `section_status`, `detour_class` |

#### `comparison_network_priority_origins.gpkg`

Layer `comparison_network_priority_origins` — 175 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `evaluated_categories_euclidean`, `evaluated_categories_network`, `score_euclidean`, `score_network`, `lost_categories`, `gained_categories`, `score_difference`, `valid_detour_categories`, `high_detour_categories` |
| POINT | `geom` |
| TEXT | `section_id`, `priority_comparison`, `detour_class` |
| REAL | `area_km2`, `pop_density`, `x_utm`, `y_utm`, `index_euclidean`, `index_network`, `index_difference`, `mean_detour_factor`, `median_detour_factor`, `max_detour_factor` |
| BOOLEAN | `score_decreased`, `priority_euclidean`, `priority_network` |

#### `comparison_new_priority_origins.gpkg`

Layer `comparison_new_priority_origins` — 93 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `evaluated_categories_euclidean`, `evaluated_categories_network`, `score_euclidean`, `score_network`, `lost_categories`, `gained_categories`, `score_difference`, `valid_detour_categories`, `high_detour_categories` |
| POINT | `geom` |
| TEXT | `section_id`, `priority_comparison`, `detour_class` |
| REAL | `area_km2`, `pop_density`, `x_utm`, `y_utm`, `index_euclidean`, `index_network`, `index_difference`, `mean_detour_factor`, `median_detour_factor`, `max_detour_factor` |
| BOOLEAN | `score_decreased`, `priority_euclidean`, `priority_network` |

#### `comparison_origins.gpkg`

Layer `comparison_origins` — 1.067 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `evaluated_categories_euclidean`, `evaluated_categories_network`, `score_euclidean`, `score_network`, `lost_categories`, `gained_categories`, `score_difference`, `valid_detour_categories`, `high_detour_categories` |
| POINT | `geom` |
| TEXT | `section_id`, `priority_comparison`, `detour_class` |
| REAL | `area_km2`, `pop_density`, `x_utm`, `y_utm`, `index_euclidean`, `index_network`, `index_difference`, `mean_detour_factor`, `median_detour_factor`, `max_detour_factor` |
| BOOLEAN | `score_decreased`, `priority_euclidean`, `priority_network` |

#### `destinations.gpkg`

Layer `destinations` — 397 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid` |
| POINT | `geom` |
| TEXT | `service_id`, `osm_element`, `osm_id`, `category`, `name`, `original_geometry_type`, `destination_id`, `destination_method`, `entrance_id` |
| REAL | `x_utm`, `y_utm` |

#### `euclidean_category_buffers.gpkg`

Layer `euclidean_category_buffers` — 6 record; geometria: MultiPolygon; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `destination_count`, `service_count` |
| MULTIPOLYGON | `geom` |
| TEXT | `category` |
| REAL | `coverage_area_km2` |

#### `euclidean_census_accessibility.gpkg`

Layer `euclidean_census_accessibility` — 1.378 record; geometria: MultiPolygon; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `COD_REG`, `COD_UTS`, `PRO_COM`, `SEZ21`, `SEZ21_ID`, `COD_TIPO_S`, `TIPO_LOC`, `LOC21_ID`, `COD_ZIC`, `COD_ISAM`, `COD_ACQUE`, `COD_ISOLE`, `COD_MONT_D`, `COD_AREA_S`, `COM_ASC1`, `COM_ASC2`, `COM_ASC3`, `POP21`, `FAM21`, `ABI21`, `EDI21`, `accessibility_score` |
| MULTIPOLYGON | `geom` |
| REAL | `SHAPE_Leng`, `SHAPE_Area`, `area_km2`, `pop_density`, `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport`, `sports`, `accessibility_index`, `accessibility_pct`, `missing_categories` |
| MEDIUMINT | `is_fictitious` |
| TEXT | `section_id`, `accessibility_class`, `missing_service_categories`, `priority_area`, `section_status` |

#### `euclidean_destination_buffers.gpkg`

Layer `euclidean_destination_buffers` — 397 record; geometria: Polygon; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid` |
| POLYGON | `geom` |
| TEXT | `destination_id`, `service_id`, `category` |
| REAL | `buffer_area_km2` |

#### `euclidean_municipal_coverage.gpkg`

Layer `euclidean_municipal_coverage` — 6 record; geometria: MultiPolygon; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `destination_count`, `service_count` |
| MULTIPOLYGON | `geom` |
| TEXT | `category` |
| REAL | `coverage_area_km2`, `covered_area_km2`, `uncovered_area_km2`, `coverage_pct`, `uncovered_pct` |

#### `euclidean_origins_accessibility.gpkg`

Layer `euclidean_origins_accessibility` — 1.067 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport`, `sports`, `accessibility_score`, `missing_categories` |
| POINT | `geom` |
| TEXT | `section_id`, `accessibility_class`, `missing_service_categories` |
| REAL | `area_km2`, `pop_density`, `x_utm`, `y_utm`, `accessibility_index`, `accessibility_pct` |
| BOOLEAN | `priority_area` |

#### `euclidean_priority_origins.gpkg`

Layer `euclidean_priority_origins` — 82 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport`, `sports`, `accessibility_score`, `missing_categories` |
| POINT | `geom` |
| TEXT | `section_id`, `accessibility_class`, `missing_service_categories` |
| REAL | `area_km2`, `pop_density`, `x_utm`, `y_utm`, `accessibility_index`, `accessibility_pct` |
| BOOLEAN | `priority_area` |

#### `network/pedestrian_routing_network.gpkg`

Layer `nodes` — 7.995 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `osmid` |
| POINT | `geom` |
| REAL | `y`, `x`, `street_count` |
| TEXT | `highway`, `is_virtual` |

Layer `edges` — 20.638 record; geometria: LineString; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `u`, `v`, `key` |
| LINESTRING | `geom` |
| TEXT | `osmid`, `highway`, `reversed`, `maxspeed`, `name`, `ref`, `lanes`, `bridge`, `is_split_segment`, `tunnel`, `service`, `access`, `junction`, `width`, `area` |
| BOOLEAN | `oneway` |
| REAL | `length`, `walking_speed_kmh`, `travel_time`, `parent_u`, `parent_v`, `parent_key` |

#### `network/routing_access_points.gpkg`

Layer `origins_routing` — 1.067 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `routing_node_id`, `routing_component_id` |
| POINT | `geom` |
| TEXT | `section_id` |
| REAL | `area_km2`, `pop_density`, `x_utm`, `y_utm`, `connector_distance_m`, `connector_time_s`, `routing_x`, `routing_y` |
| BOOLEAN | `is_virtual` |

Layer `destinations_routing` — 397 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `routing_node_id`, `routing_component_id` |
| POINT | `geom` |
| TEXT | `service_id`, `osm_element`, `osm_id`, `category`, `name`, `original_geometry_type`, `destination_id`, `destination_method`, `entrance_id` |
| REAL | `x_utm`, `y_utm`, `connector_distance_m`, `connector_time_s`, `routing_x`, `routing_y` |
| BOOLEAN | `is_virtual` |

#### `network/salerno_walk_buffer1000_utm33n.gpkg`

Layer `nodes` — 6.623 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `osmid`, `street_count` |
| POINT | `geom` |
| REAL | `y`, `x` |
| TEXT | `highway` |

Layer `edges` — 17.894 record; geometria: LineString; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `u`, `v`, `key` |
| LINESTRING | `geom` |
| TEXT | `osmid`, `highway`, `reversed`, `maxspeed`, `name`, `ref`, `lanes`, `bridge`, `tunnel`, `service`, `access`, `junction`, `width`, `area` |
| BOOLEAN | `oneway` |
| REAL | `length` |

#### `network_census_accessibility.gpkg`

Layer `network_census_accessibility` — 1.378 record; geometria: MultiPolygon; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `is_fictitious`, `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport`, `sports`, `evaluated_categories`, `accessibility_score`, `missing_categories` |
| MULTIPOLYGON | `geom` |
| TEXT | `section_id`, `accessibility_class`, `section_status` |
| REAL | `area_km2`, `pop_density`, `accessibility_index` |
| BOOLEAN | `eligible_for_analysis`, `priority_area` |

#### `network_isochrones.gpkg`

Layer `network_isochrones` — 182.833 record; geometria: LineString; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `threshold_min`, `threshold_s`, `edge_u`, `edge_v`, `edge_key` |
| LINESTRING | `geom` |
| TEXT | `category`, `segment_type` |
| REAL | `start_fraction`, `reachable_fraction`, `downstream_time_s`, `segment_start_time_s`, `modeled_length_m`, `geometry_length_m` |

#### `network_priority_sections.gpkg`

Layer `network_priority_sections` — 175 record; geometria: MultiPolygon; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `is_fictitious`, `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport`, `sports`, `evaluated_categories`, `accessibility_score`, `missing_categories` |
| MULTIPOLYGON | `geom` |
| TEXT | `section_id`, `accessibility_class`, `section_status` |
| REAL | `area_km2`, `pop_density`, `accessibility_index` |
| BOOLEAN | `eligible_for_analysis`, `priority_area` |

#### `origins.gpkg`

Layer `origins` — 1.067 record; geometria: Point; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population` |
| POINT | `geom` |
| TEXT | `section_id` |
| REAL | `area_km2`, `pop_density`, `x_utm`, `y_utm` |

#### `salerno_boundary.gpkg`

Layer `salerno_boundary` — 1 record; geometria: MultiPolygon; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `COD_RIP`, `COD_REG`, `COD_UTS`, `PRO_COM`, `CC_UTS` |
| MULTIPOLYGON | `geom` |
| TEXT(6) | `PRO_COM_T` |
| TEXT(100) | `COMUNE`, `COMUNE_A` |
| REAL | `POP21`, `FAM21`, `SHAPE_AREA`, `SHAPE_LEN` |

#### `services.gpkg`

Layer `services` — 370 record; geometria: Unknown; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid` |
| GEOMETRY | `geom` |
| TEXT | `service_id`, `element`, `id`, `category`, `name`, `access`, `selection_status`, `selection_reason` |

#### `study_area_buffer1000.gpkg`

Layer `study_area_buffer1000` — 1 record; geometria: Polygon; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `reference_year` |
| POLYGON | `geom` |
| TEXT | `municipality`, `istat_code`, `boundary_source` |
| REAL | `buffer_m` |

#### Integrazione GeoPackage — notebook 08 e 09

Schemi rilevati in SQLite in sola lettura. I 26 layer originali rimangono descritti sopra.

#### `location_candidates.gpkg`

Layer `location_candidates` — 5.561 record; geometria: POINT; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `candidate_id`, `node_degree` |
| POINT | `geom` |
| REAL | `x_utm`, `y_utm`, `connector_time_s` |
| BOOLEAN | `is_isolated` |

PK fisica: `fid`; NOT NULL dichiarato: `fid`; riferimenti FK dichiarati: 0. Chiave applicativa `candidate_id` verificata non nulla e univoca.

#### `location_selected_facilities.gpkg`

Layer `location_selected_facilities` — 24 record; geometria: POINT; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `facility_count`, `candidate_id`, `allocated_origins`, `allocated_population`, `allocated_priority_population` |
| POINT | `geom` |
| TEXT | `scenario_id`, `category`, `objective` |
| REAL | `mean_travel_time_s`, `max_travel_time_s`, `x_utm`, `y_utm` |

PK fisica: `fid`; NOT NULL dichiarato: `fid`; riferimenti FK dichiarati: 0. Chiave applicativa `scenario_id`, `candidate_id` verificata non nulla e univoca.

#### `location_scenario_origins.gpkg`

Layer `location_scenario_origins` — 12.804 record; geometria: POINT; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `facility_count`, `population`, `baseline_score`, `scenario_score`, `nearest_new_candidate_id`, `allocated_candidate_id` |
| POINT | `geom` |
| TEXT | `section_id`, `scenario_id`, `category`, `objective`, `scenario_accessibility_class`, `coverage_change` |
| BOOLEAN | `baseline_reachable`, `scenario_reachable`, `newly_covered`, `baseline_priority`, `scenario_priority`, `exits_priority` |
| REAL | `min_time_to_new_service_s`, `baseline_min_time_s`, `scenario_min_time_s`, `scenario_index_pct` |

PK fisica: `fid`; NOT NULL dichiarato: `fid`; riferimenti FK dichiarati: 0. Chiave applicativa `scenario_id`, `section_id` verificata non nulla e univoca.

#### `location_scenario_census.gpkg`

Layer `location_scenario_census` — 16.536 record; geometria: MULTIPOLYGON; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `is_fictitious`, `baseline_score`, `scenario_score`, `nearest_new_candidate_id`, `allocated_candidate_id`, `facility_count` |
| MULTIPOLYGON | `geom` |
| TEXT | `section_id`, `scenario_accessibility_class`, `scenario_id`, `category`, `objective`, `evaluation_group`, `coverage_change` |
| BOOLEAN | `baseline_reachable`, `scenario_reachable`, `newly_covered`, `baseline_priority`, `scenario_priority`, `exits_priority`, `is_evaluated` |
| REAL | `min_time_to_new_service_s`, `baseline_min_time_s`, `scenario_min_time_s`, `scenario_index_pct` |

PK fisica: `fid`; NOT NULL dichiarato: `fid`; riferimenti FK dichiarati: 0. Chiave applicativa `scenario_id`, `section_id` verificata non nulla e univoca.

#### `speed_sensitivity_origins.gpkg`

Layer `speed_sensitivity_origins` — 1.067 record; geometria: POINT; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `safe_at_5kmh`, `score_3kmh`, `score_4kmh`, `score_5kmh`, `score_gain_3_to_4`, `score_gain_4_to_5`, `score_gain_3_to_5`, `priority_3kmh`, `priority_4kmh`, `priority_5kmh` |
| POINT | `geom` |
| TEXT | `section_id`, `buffer_group`, `priority_stability`, `class_3kmh`, `class_4kmh`, `class_5kmh`, `gain_class` |
| REAL | `area_km2`, `pop_density`, `x_utm`, `y_utm`, `boundary_distance_m`, `index_3kmh_pct`, `index_4kmh_pct`, `index_5kmh_pct`, `index_gain_3_to_5_pp` |

PK fisica: `fid`; NOT NULL dichiarato: `fid`; riferimenti FK dichiarati: 0. Chiave applicativa `section_id` verificata non nulla e univoca.

#### `speed_sensitivity_census.gpkg`

Layer `speed_sensitivity_census` — 1.378 record; geometria: MULTIPOLYGON; CRS: EPSG:32633.

| Tipo fisico dichiarato | Attributi |
|---|---|
| INTEGER | `fid`, `population`, `safe_at_5kmh`, `score_3kmh`, `score_4kmh`, `score_5kmh`, `score_gain_3_to_4`, `score_gain_4_to_5`, `score_gain_3_to_5`, `priority_3kmh`, `priority_4kmh`, `priority_5kmh`, `is_fictitious`, `is_evaluated` |
| MULTIPOLYGON | `geom` |
| TEXT | `section_id`, `buffer_group`, `priority_stability`, `class_3kmh`, `class_4kmh`, `class_5kmh`, `evaluation_group`, `gain_class` |
| REAL | `boundary_distance_m`, `index_3kmh_pct`, `index_4kmh_pct`, `index_5kmh_pct`, `index_gain_3_to_5_pp` |

PK fisica: `fid`; NOT NULL dichiarato: `fid`; riferimenti FK dichiarati: 0. Chiave applicativa `section_id` verificata non nulla e univoca.


### 11.5 Schema osservato delle tabelle CSV

Le tabelle riportano tutte le intestazioni effettive e i tipi interpretati, raggruppati per tipo. La colonna dei campi vuoti riporta il numero di celle vuote osservate per ciascun attributo interessato; non viene imposta una regola NOT NULL al formato CSV. I campioni dei record sono documentati nella sezione 8. Le colonne con nomi che terminano in `_node` o `_edge` si riferiscono rispettivamente alla sensibilità nearest-node e al metodo nearest-edge; `_euclidean` e `_network` identificano i due modelli principali.

#### `accessibility_comparison.csv`

Record: 6.402; colonne: 26.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id`, `service_id_euclidean`, `destination_id_euclidean`, `service_id_network`, `destination_id_network` |
| TEXT | `category`, `evaluation_status_euclidean`, `evaluation_status_network`, `reachability_comparison` |
| INTEGER | `population` |
| REAL | `min_distance_m_euclidean`, `min_time_s_euclidean`, `min_distance_m_network`, `min_time_s_network`, `distance_difference_m`, `time_difference_s`, `time_difference_min`, `distance_increase_pct`, `time_increase_pct`, `detour_factor` |
| BOOLEAN | `reachable_15min_euclidean`, `reachable_15min_network`, `valid_numeric_comparison`, `high_detour`, `same_service`, `same_destination` |

Celle vuote osservate: `min_distance_m_network`: 17; `min_time_s_network`: 17; `service_id_network`: 17; `destination_id_network`: 17; `distance_difference_m`: 17; `time_difference_s`: 17; `time_difference_min`: 17; `distance_increase_pct`: 17; `time_increase_pct`: 17; `detour_factor`: 17; `high_detour`: 17; `same_service`: 17; `same_destination`: 17.

#### `accessibility_euclidean.csv`

Record: 6.402; colonne: 9.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id`, `service_id`, `destination_id` |
| TEXT | `category`, `evaluation_status` |
| INTEGER | `population` |
| REAL | `min_distance_m`, `min_time_s` |
| BOOLEAN | `reachable_15min` |

Celle vuote osservate: nessuna.

#### `accessibility_nearest_node.csv`

Record: 6.402; colonne: 9.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id`, `service_id`, `destination_id` |
| TEXT | `category`, `evaluation_status` |
| INTEGER | `population` |
| REAL | `min_distance_m`, `min_time_s` |
| BOOLEAN | `reachable_15min` |

Celle vuote osservate: `min_distance_m`: 34; `min_time_s`: 34; `service_id`: 34; `destination_id`: 34.

#### `accessibility_network.csv`

Record: 6.402; colonne: 9.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id`, `service_id`, `destination_id` |
| TEXT | `category`, `evaluation_status` |
| INTEGER | `population` |
| REAL | `min_distance_m`, `min_time_s` |
| BOOLEAN | `reachable_15min` |

Celle vuote osservate: `min_distance_m`: 17; `min_time_s`: 17; `service_id`: 17; `destination_id`: 17.

#### `comparison_detour_by_category.csv`

Record: 6; colonne: 8.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `valid_combinations` |
| REAL | `mean_detour_factor`, `median_detour_factor`, `p90_detour_factor`, `p95_detour_factor`, `max_detour_factor`, `weighted_mean_detour_factor` |

Celle vuote osservate: nessuna.

#### `comparison_detour_by_origin.csv`

Record: 1.067; colonne: 6.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id` |
| REAL | `mean_detour_factor`, `median_detour_factor`, `max_detour_factor` |
| INTEGER | `valid_detour_categories`, `high_detour_categories` |

Celle vuote osservate: `mean_detour_factor`: 2; `median_detour_factor`: 2; `max_detour_factor`: 2.

#### `comparison_detour_class_summary.csv`

Record: 5; colonne: 4.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `detour_class` |
| INTEGER | `origin_count`, `population` |
| REAL | `population_pct` |

Celle vuote osservate: nessuna.

#### `comparison_detour_statistics.csv`

Record: 11; colonne: 2.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `statistic` |
| REAL | `value` |

Celle vuote osservate: nessuna.

#### `comparison_distance_statistics.csv`

Record: 8; colonne: 5.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `statistic` |
| REAL | `distance_difference_m`, `time_difference_min`, `distance_increase_pct`, `time_increase_pct` |

Celle vuote osservate: nessuna.

#### `comparison_high_detour.csv`

Record: 320; colonne: 23.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id`, `service_id_euclidean`, `destination_id_euclidean`, `service_id_network`, `destination_id_network` |
| TEXT | `category`, `evaluation_status_euclidean`, `evaluation_status_network` |
| INTEGER | `population` |
| REAL | `min_distance_m_euclidean`, `min_time_s_euclidean`, `min_distance_m_network`, `min_time_s_network`, `distance_difference_m`, `time_difference_s`, `time_difference_min`, `distance_increase_pct`, `time_increase_pct`, `detour_factor` |
| BOOLEAN | `reachable_15min_euclidean`, `reachable_15min_network`, `valid_numeric_comparison`, `high_detour` |

Celle vuote osservate: nessuna.

#### `comparison_index_summary.csv`

Record: 2; colonne: 5.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `model` |
| REAL | `mean_score`, `weighted_mean_score`, `mean_index_pct`, `weighted_index_pct` |

Celle vuote osservate: nessuna.

#### `comparison_new_priority_areas.csv`

Record: 93; colonne: 20.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id` |
| INTEGER | `population`, `evaluated_categories_euclidean`, `evaluated_categories_network`, `score_euclidean`, `score_network`, `lost_categories`, `gained_categories`, `score_difference` |
| REAL | `area_km2`, `pop_density`, `x_utm`, `y_utm`, `index_euclidean`, `index_network`, `index_difference` |
| BOOLEAN | `score_decreased`, `priority_euclidean`, `priority_network` |
| TEXT | `priority_comparison` |

Celle vuote osservate: nessuna.

#### `comparison_population_coverage.csv`

Record: 6; colonne: 15.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `both_reachable`, `euclidean_only`, `network_only`, `neither_reachable`, `not_evaluable`, `total_localizable_population`, `evaluable_population`, `non_localizable_population`, `euclidean_served_population`, `network_served_population`, `population_losing_access` |
| REAL | `euclidean_coverage_pct`, `network_coverage_pct`, `coverage_difference_pp` |

Celle vuote osservate: nessuna.

#### `comparison_priority_by_model.csv`

Record: 2; colonne: 4.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `model` |
| INTEGER | `priority_origins`, `priority_population` |
| REAL | `priority_population_pct` |

Celle vuote osservate: nessuna.

#### `comparison_priority_summary.csv`

Record: 5; colonne: 5.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `priority_comparison` |
| INTEGER | `origin_count`, `population` |
| REAL | `origin_pct`, `population_pct` |

Celle vuote osservate: nessuna.

#### `comparison_reachability_by_category.csv`

Record: 6; colonne: 13.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `both_reachable`, `euclidean_only`, `network_only`, `neither_reachable`, `not_evaluable`, `total_origins`, `evaluable_origins`, `euclidean_reachable`, `network_reachable` |
| REAL | `euclidean_reachable_pct`, `network_reachable_pct`, `overestimation_pp` |

Celle vuote osservate: nessuna.

#### `comparison_reachability_summary.csv`

Record: 5; colonne: 3.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `reachability_comparison` |
| INTEGER | `combinations` |
| REAL | `percentage` |

Celle vuote osservate: nessuna.

#### `comparison_score_distribution.csv`

Record: 7; colonne: 8.

| Tipo interpretato | Attributi |
|---|---|
| INTEGER | `score`, `euclidean_origins`, `network_origins`, `euclidean_population`, `network_population`, `population_difference` |
| REAL | `euclidean_population_pct`, `network_population_pct` |

Celle vuote osservate: nessuna.

#### `comparison_score_loss.csv`

Record: 7; colonne: 5.

| Tipo interpretato | Attributi |
|---|---|
| INTEGER | `lost_categories`, `origin_count`, `population` |
| REAL | `origin_pct`, `population_pct` |

Celle vuote osservate: nessuna.

#### `comparison_scores_by_origin.csv`

Record: 1.067; colonne: 16.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id` |
| INTEGER | `population`, `evaluated_categories_euclidean`, `evaluated_categories_network`, `score_euclidean`, `score_network`, `lost_categories`, `gained_categories`, `score_difference` |
| REAL | `index_euclidean`, `index_network`, `index_difference` |
| BOOLEAN | `score_decreased`, `priority_euclidean`, `priority_network` |
| TEXT | `priority_comparison` |

Celle vuote osservate: nessuna.

#### `comparison_service_selection.csv`

Record: 4; colonne: 3.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `indicator` |
| INTEGER | `combinations` |
| REAL | `percentage` |

Celle vuote osservate: nessuna.

#### `comparison_top_detour.csv`

Record: 10; colonne: 8.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id` |
| TEXT | `category` |
| INTEGER | `population` |
| REAL | `min_distance_m_euclidean`, `min_distance_m_network`, `distance_difference_m`, `time_difference_min`, `detour_factor` |

Celle vuote osservate: nessuna.

#### `comparison_top_distance_difference.csv`

Record: 10; colonne: 8.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id` |
| TEXT | `category` |
| INTEGER | `population` |
| REAL | `min_distance_m_euclidean`, `min_distance_m_network`, `distance_difference_m`, `time_difference_min`, `detour_factor` |

Celle vuote osservate: nessuna.

#### `euclidean_class_summary.csv`

Record: 5; colonne: 5.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `accessibility_class` |
| INTEGER | `origin_count`, `population` |
| REAL | `origin_pct`, `population_pct` |

Celle vuote osservate: nessuna.

#### `euclidean_coverage_comparison.csv`

Record: 6; colonne: 10.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `service_count`, `destination_count`, `served_origins`, `served_population`, `not_served_population` |
| REAL | `covered_area_km2`, `territorial_coverage_pct`, `population_coverage_pct`, `coverage_gap_pp` |

Celle vuote osservate: nessuna.

#### `euclidean_distance_statistics.csv`

Record: 6; colonne: 13.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| REAL | `min_distance_m`, `max_distance_m`, `mean_distance_m`, `median_distance_m`, `std_distance_m`, `p90_distance_m`, `weighted_mean_distance_m`, `mean_time_min`, `median_time_min`, `p90_time_min`, `weighted_mean_time_min`, `weighted_underserved_time_min` |

Celle vuote osservate: nessuna.

#### `euclidean_population_summary.csv`

Record: 6; colonne: 10.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `served_origins`, `not_served_origins`, `served_population`, `not_served_population`, `non_localizable_population` |
| REAL | `origin_coverage_pct`, `population_coverage_pct`, `population_not_served_pct`, `served_pct_total_population` |

Celle vuote osservate: nessuna.

#### `euclidean_priority_areas.csv`

Record: 82; colonne: 16.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id` |
| INTEGER | `population`, `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport`, `sports`, `accessibility_score`, `missing_categories` |
| REAL | `accessibility_index`, `accessibility_pct`, `x_utm`, `y_utm` |
| TEXT | `accessibility_class`, `missing_service_categories` |

Celle vuote osservate: nessuna.

#### `euclidean_score_distribution.csv`

Record: 7; colonne: 7.

| Tipo interpretato | Attributi |
|---|---|
| INTEGER | `accessibility_score`, `origin_count`, `population` |
| REAL | `accessibility_index`, `origin_pct`, `population_pct`, `total_population_pct` |

Celle vuote osservate: nessuna.

#### `euclidean_territorial_summary.csv`

Record: 6; colonne: 7.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `service_count`, `destination_count` |
| REAL | `covered_area_km2`, `uncovered_area_km2`, `coverage_pct`, `uncovered_pct` |

Celle vuote osservate: nessuna.

#### `network_category_coverage.csv`

Record: 6; colonne: 13.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `reachable_origins`, `total_origins`, `served_population`, `beyond_threshold_population`, `unreachable_population`, `underserved_population`, `not_evaluable_population`, `total_population` |
| REAL | `origin_coverage_pct`, `population_coverage_pct`, `underserved_population_pct`, `not_evaluable_population_pct` |

Celle vuote osservate: nessuna.

#### `network_class_distribution.csv`

Record: 6; colonne: 5.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `accessibility_class` |
| INTEGER | `origins`, `population` |
| REAL | `origins_pct`, `population_pct` |

Celle vuote osservate: nessuna.

#### `network_demographic_reference.csv`

Record: 3; colonne: 4.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `Population category` |
| INTEGER | `Census sections`, `Residents` |
| REAL | `Municipal population (%)` |

Celle vuote osservate: nessuna.

#### `network_index_summary.csv`

Record: 4; colonne: 2.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `indicator` |
| REAL | `value` |

Celle vuote osservate: nessuna.

#### `network_isochrone_summary.csv`

Record: 18; colonne: 8.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `threshold_min`, `directed_segments`, `full_segments`, `partial_segments` |
| REAL | `directed_length_m`, `directed_length_km`, `directed_network_coverage_pct` |

Celle vuote osservate: nessuna.

#### `network_priority_deficits.csv`

Record: 6; colonne: 6.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `priority_sections`, `underserved_priority_sections`, `served_priority_population`, `underserved_priority_population` |
| REAL | `underserved_priority_population_pct` |

Celle vuote osservate: nessuna.

#### `network_priority_summary.csv`

Record: 4; colonne: 2.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `indicator` |
| REAL | `value` |

Celle vuote osservate: nessuna.

#### `network_score_distribution.csv`

Record: 7; colonne: 5.

| Tipo interpretato | Attributi |
|---|---|
| INTEGER | `accessibility_score`, `origins`, `population` |
| REAL | `origins_pct`, `population_pct` |

Celle vuote osservate: nessuna.

#### `network_section_scores.csv`

Record: 1.067; colonne: 16.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id` |
| INTEGER | `population`, `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport`, `sports`, `evaluated_categories`, `accessibility_score`, `missing_categories` |
| REAL | `area_km2`, `pop_density`, `accessibility_index` |
| TEXT | `accessibility_class` |
| BOOLEAN | `priority_area` |

Celle vuote osservate: nessuna.

#### `network_temporal_coverage.csv`

Record: 18; colonne: 6.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `threshold_min`, `threshold_s`, `reachable_origins`, `served_population` |
| REAL | `population_coverage_pct` |

Celle vuote osservate: nessuna.

#### `snapping_sensitivity_categories.csv`

Record: 6; colonne: 11.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `Category` |
| INTEGER | `Reachable origins - Node`, `Reachable origins - Edge`, `Origins gained`, `Origins lost`, `Population - Node`, `Population - Edge`, `Population difference` |
| REAL | `Coverage - Node (%)`, `Coverage - Edge (%)`, `Coverage difference (pp)` |

Celle vuote osservate: nessuna.

#### `snapping_sensitivity_comparison.csv`

Record: 6.402; colonne: 19.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id`, `service_id_node`, `destination_id_node`, `service_id_edge`, `destination_id_edge` |
| TEXT | `category`, `evaluation_status_node`, `evaluation_status_edge` |
| INTEGER | `population` |
| REAL | `min_distance_m_node`, `min_time_s_node`, `min_distance_m_edge`, `min_time_s_edge`, `time_difference_s`, `time_difference_min` |
| BOOLEAN | `reachable_15min_node`, `reachable_15min_edge`, `status_changed`, `reachability_changed` |

Celle vuote osservate: `min_distance_m_node`: 34; `min_time_s_node`: 34; `service_id_node`: 34; `destination_id_node`: 34; `min_distance_m_edge`: 17; `min_time_s_edge`: 17; `service_id_edge`: 17; `destination_id_edge`: 17; `time_difference_s`: 34; `time_difference_min`: 34.

#### `snapping_sensitivity_scores.csv`

Record: 1.067; colonne: 5.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id` |
| INTEGER | `population`, `score_node`, `score_edge`, `score_difference` |

Celle vuote osservate: nessuna.

#### `snapping_sensitivity_transitions.csv`

Record: 4; colonne: 5.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `Nearest-Node` |
| INTEGER | `reachable`, `beyond_threshold`, `unreachable`, `not_evaluable` |

Celle vuote osservate: nessuna.

#### Integrazione CSV — notebook 08 e 09

Tipi interpretati su tutti i valori non vuoti; gli identificativi testuali sono preservati.

#### `location_demand_summary.csv`

Record: 2; colonne: 8.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `baseline_served_population`, `unserved_origins`, `unserved_population`, `priority_unserved_origins`, `priority_unserved_population`, `beyond_threshold_origins`, `unreachable_origins` |

Celle vuote osservate: nessuna.

#### `location_coverage_summary.csv`

Record: 2; colonne: 13.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `demand_origins`, `total_candidates`, `useful_candidates`, `zero_benefit_candidates`, `positive_coverage_pairs`, `coverable_origins`, `non_coverable_origins`, `coverable_population`, `non_coverable_population`, `coverable_priority_population`, `best_single_candidate_population`, `best_single_candidate_priority_population` |

Celle vuote osservate: nessuna.

#### `location_candidate_reduction.csv`

Record: 2; colonne: 8.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `initial_candidates`, `zero_benefit_removed`, `equivalent_removed`, `retained_candidates`, `positive_pairs_before`, `positive_pairs_after` |
| REAL | `reduction_pct` |

Celle vuote osservate: nessuna.

#### `location_non_coverable_diagnostics.csv`

Record: 2; colonne: 12.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id` |
| INTEGER | `population`, `routing_node_id`, `nearest_candidate_id`, `nearest_external_node_id` |
| REAL | `connector_time_s`, `nearest_candidate_time_s`, `nearest_candidate_time_min`, `nearest_external_time_s`, `nearest_external_time_min` |
| BOOLEAN | `internal_reachable_15min`, `external_reachable_15min` |

Celle vuote osservate: nessuna.

#### `location_optimization_results.csv`

Record: 12; colonne: 11.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `scenario_id` |
| TEXT | `category`, `objective`, `selected_candidate_ids` |
| INTEGER | `facility_count`, `newly_covered_origins`, `newly_covered_population`, `newly_covered_priority_population`, `solver_status` |
| REAL | `mip_gap`, `execution_time_s` |

Celle vuote osservate: nessuna.

#### `location_scenario_results.csv`

Record: 12; colonne: 23.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `scenario_id` |
| TEXT | `category`, `objective` |
| INTEGER | `facility_count`, `baseline_served_population`, `scenario_served_population`, `newly_covered_population`, `newly_covered_priority_population`, `remaining_unserved_population`, `remaining_priority_origins`, `remaining_priority_population`, `origins_exiting_priority`, `population_exiting_priority`, `fully_accessible_population`, `marginal_population_gain`, `marginal_priority_population_gain` |
| REAL | `baseline_coverage_pct`, `scenario_coverage_pct`, `coverage_gain_pp`, `baseline_weighted_index_pct`, `scenario_weighted_index_pct`, `weighted_index_gain_pp`, `scenario_unweighted_index_pct` |

Celle vuote osservate: nessuna.

#### `location_scenario_tradeoffs.csv`

Record: 6; colonne: 10.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `facility_count`, `efficiency_total_gain`, `equity_total_gain`, `efficiency_priority_gain`, `equity_priority_gain`, `total_population_sacrifice`, `additional_priority_population`, `efficiency_remaining_priority_origins`, `equity_remaining_priority_origins` |

Celle vuote osservate: nessuna.

#### `location_origin_allocation.csv`

Record: 12.804; colonne: 22.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id`, `scenario_id` |
| TEXT | `category`, `objective`, `scenario_accessibility_class`, `coverage_change` |
| INTEGER | `facility_count`, `population`, `baseline_score`, `scenario_score`, `nearest_new_candidate_id`, `allocated_candidate_id` |
| BOOLEAN | `baseline_reachable`, `scenario_reachable`, `newly_covered`, `baseline_priority`, `scenario_priority`, `exits_priority` |
| REAL | `min_time_to_new_service_s`, `baseline_min_time_s`, `scenario_min_time_s`, `scenario_index_pct` |

Celle vuote osservate: `allocated_candidate_id`: 12.165; `nearest_new_candidate_id`: 36; `min_time_to_new_service_s`: 36; `baseline_min_time_s`: 36; `scenario_min_time_s`: 36.

#### `location_facility_allocation.csv`

Record: 24; colonne: 10.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `scenario_id` |
| TEXT | `category`, `objective` |
| INTEGER | `facility_count`, `candidate_id`, `allocated_origins`, `allocated_population`, `allocated_priority_population` |
| REAL | `mean_travel_time_s`, `max_travel_time_s` |

Celle vuote osservate: nessuna.

#### `location_coverage_changes.csv`

Record: 48; colonne: 7.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `scenario_id` |
| TEXT | `category`, `objective`, `coverage_change` |
| INTEGER | `facility_count`, `sections`, `population` |

Celle vuote osservate: nessuna.

#### `speed_parameters.csv`

Record: 3; colonne: 6.

| Tipo interpretato | Attributi |
|---|---|
| REAL | `walking_speed_kmh`, `walking_speed_ms`, `max_distance_m`, `time_scaling_factor` |
| INTEGER | `threshold_min` |
| BOOLEAN | `exceeds_study_buffer` |

Celle vuote osservate: nessuna.

#### `speed_buffer_group_summary.csv`

Record: 2; colonne: 6.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `buffer_group` |
| INTEGER | `origins`, `population` |
| REAL | `min_boundary_distance_m`, `max_boundary_distance_m`, `population_pct` |

Celle vuote osservate: nessuna.

#### `speed_buffer_exposure_summary.csv`

Record: 3; colonne: 5.

| Tipo interpretato | Attributi |
|---|---|
| REAL | `walking_speed_kmh`, `max_distance_m`, `potentially_exposed_population_pct` |
| INTEGER | `potentially_exposed_origins`, `potentially_exposed_population` |

Celle vuote osservate: nessuna.

#### `speed_status_summary.csv`

Record: 3; colonne: 6.

| Tipo interpretato | Attributi |
|---|---|
| REAL | `walking_speed_kmh` |
| INTEGER | `reachable`, `beyond_threshold`, `unreachable`, `not_evaluable`, `total` |

Celle vuote osservate: nessuna.

#### `speed_accessibility.csv`

Record: 19.206; colonne: 20.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id`, `service_id`, `destination_id` |
| TEXT | `category`, `baseline_evaluation_status`, `buffer_group`, `evaluation_status` |
| INTEGER | `population` |
| REAL | `min_distance_m`, `baseline_min_time_s`, `boundary_distance_m`, `walking_speed_kmh`, `walking_speed_ms`, `max_distance_m`, `min_time_s`, `min_time_min` |
| BOOLEAN | `baseline_reachable_15min`, `safe_at_5kmh`, `reachable_15min`, `potential_buffer_exposure` |

Celle vuote osservate: `min_distance_m`: 51; `baseline_min_time_s`: 51; `service_id`: 51; `destination_id`: 51; `min_time_s`: 51; `min_time_min`: 51.

#### `speed_category_coverage.csv`

Record: 18; colonne: 12.

| Tipo interpretato | Attributi |
|---|---|
| REAL | `walking_speed_kmh`, `coverage_pct`, `reachable_origins_pct` |
| TEXT | `category` |
| INTEGER | `total_origins`, `total_population`, `reachable_origins`, `covered_population`, `beyond_threshold_population`, `unreachable_population`, `not_evaluable_population`, `underserved_population` |

Celle vuote osservate: nessuna.

#### `speed_category_comparison.csv`

Record: 6; colonne: 7.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| REAL | `coverage_3kmh_pct`, `coverage_4kmh_pct`, `coverage_5kmh_pct`, `gain_3_to_4_pp`, `gain_4_to_5_pp`, `gain_3_to_5_pp` |

Celle vuote osservate: nessuna.

#### `speed_population_comparison.csv`

Record: 6; colonne: 7.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `category` |
| INTEGER | `population_3kmh`, `population_4kmh`, `population_5kmh`, `gain_3_to_4`, `gain_4_to_5`, `gain_3_to_5` |

Celle vuote osservate: nessuna.

#### `speed_section_scores.csv`

Record: 3.201; colonne: 16.

| Tipo interpretato | Attributi |
|---|---|
| REAL | `walking_speed_kmh`, `boundary_distance_m`, `accessibility_index_pct`, `population_weighted_index` |
| TEXT (identificativo) | `section_id` |
| INTEGER | `population`, `evaluated_categories`, `accessibility_score`, `population_weighted_score`, `priority_population`, `full_access_population` |
| BOOLEAN | `safe_at_5kmh`, `potential_buffer_exposure`, `is_priority` |
| TEXT | `buffer_group`, `accessibility_class` |

Celle vuote osservate: nessuna.

#### `speed_index_summary.csv`

Record: 3; colonne: 13.

| Tipo interpretato | Attributi |
|---|---|
| REAL | `walking_speed_kmh`, `unweighted_mean_score`, `unweighted_index_pct`, `weighted_mean_score`, `weighted_index_pct`, `priority_population_pct`, `full_access_population_pct`, `weighted_index_change_pp` |
| INTEGER | `origins`, `population`, `priority_origins`, `priority_population`, `full_access_population` |

Celle vuote osservate: nessuna.

#### `speed_score_distribution.csv`

Record: 21; colonne: 6.

| Tipo interpretato | Attributi |
|---|---|
| REAL | `walking_speed_kmh`, `origins_pct`, `population_pct` |
| INTEGER | `accessibility_score`, `origins`, `population` |

Celle vuote osservate: nessuna.

#### `speed_class_distribution.csv`

Record: 15; colonne: 6.

| Tipo interpretato | Attributi |
|---|---|
| REAL | `walking_speed_kmh`, `origins_pct`, `population_pct` |
| TEXT | `accessibility_class` |
| INTEGER | `origins`, `population` |

Celle vuote osservate: nessuna.

#### `speed_priority_stability.csv`

Record: 4; colonne: 4.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `priority_stability` |
| INTEGER | `origins`, `population` |
| REAL | `population_pct` |

Celle vuote osservate: nessuna.

#### `speed_gain_distribution.csv`

Record: 7; colonne: 4.

| Tipo interpretato | Attributi |
|---|---|
| INTEGER | `score_gain_3_to_5`, `origins`, `population` |
| REAL | `population_pct` |

Celle vuote osservate: nessuna.

#### `speed_origin_sensitivity.csv`

Record: 1.067; colonne: 19.

| Tipo interpretato | Attributi |
|---|---|
| TEXT (identificativo) | `section_id` |
| INTEGER | `population`, `score_3kmh`, `score_4kmh`, `score_5kmh`, `score_gain_3_to_4`, `score_gain_4_to_5`, `score_gain_3_to_5` |
| REAL | `boundary_distance_m`, `index_3kmh_pct`, `index_4kmh_pct`, `index_5kmh_pct`, `index_gain_3_to_5_pp` |
| BOOLEAN | `safe_at_5kmh`, `priority_3kmh`, `priority_4kmh`, `priority_5kmh` |
| TEXT | `buffer_group`, `priority_stability` |

Celle vuote osservate: nessuna.

#### `speed_robustness_index.csv`

Record: 9; colonne: 11.

| Tipo interpretato | Attributi |
|---|---|
| REAL | `walking_speed_kmh`, `unweighted_index_pct`, `weighted_index_pct`, `priority_population_pct`, `full_access_population_pct` |
| INTEGER | `origins`, `population`, `priority_origins`, `priority_population`, `full_access_population` |
| TEXT | `analysis_group` |

Celle vuote osservate: nessuna.

#### `speed_robustness_category.csv`

Record: 54; colonne: 8.

| Tipo interpretato | Attributi |
|---|---|
| REAL | `walking_speed_kmh`, `coverage_pct` |
| TEXT | `category`, `analysis_group` |
| INTEGER | `origins`, `population`, `reachable_origins`, `covered_population` |

Celle vuote osservate: nessuna.

#### `speed_robustness_comparison.csv`

Record: 3; colonne: 7.

| Tipo interpretato | Attributi |
|---|---|
| TEXT | `analysis_group` |
| REAL | `index_3kmh_pct`, `index_4kmh_pct`, `index_5kmh_pct`, `gain_3_to_4_pp`, `gain_4_to_5_pp`, `gain_3_to_5_pp` |

Celle vuote osservate: nessuna.


### 11.6 Armonizzazione e controlli di integrità

Lo schema degli archivi risulta coerente con una gestione distribuita delle informazioni: non si assumono chiavi esterne o domini imposti dal database in assenza delle relative dichiarazioni. Le associazioni tra archivi devono utilizzare le chiavi logiche definite nella sezione 10; in particolare, prima di associare `SEZ21_ID` e `section_id` si adotta una rappresentazione testuale coerente. Gli attributi `parent_u`, `parent_v` e `parent_key` sono REAL nel GeoPackage aumentato ma rappresentano identificativi dell’arco originale: la conversione a intero richiede verifica della presenza e dell’integralità dei valori, senza perdita di precisione. Gli attributi booleani serializzati come testo non devono essere convertiti mediante il semplice controllo di non vuotezza della stringa.

L’indice `accessibility_index` nel CSV reticolare per sezione è espresso sulla scala 0–100; quello euclideo è sulla scala 0–1. I campi `index_euclidean` e `index_network` della vista comparativa sono normalizzati sulla stessa scala 0–1. La scala di altri attributi omonimi non deve essere dedotta dal solo tipo REAL; per i GeoPackage lo schema esaminato non contiene i valori.

I domini funzionali e le regole di integrità sono quelli del modello logico: punteggi interi da 0 a 6, soglie inclusive, categorie ammesse, costi finiti e non negativi ove disponibili, priorità per punteggio completo non superiore a 2. La correttezza semantica e la validità dei contenuti geografici non derivano automaticamente dall’ispezione dello schema: sono oggetto delle procedure di validazione dell’analisi. I conteggi di celle vuote dei CSV descrivono esclusivamente la versione esaminata.

Per le ultime analisi, gli identificativi dei nodi candidati devono essere preservati come interi esatti quando disponibili; eventuali rappresentazioni decimali nei CSV non vanno confuse con misure. Gli indici del notebook 09 sono percentuali; coverage_pct nelle sue tabelle è copertura demografica, non territoriale. I gruppi di robustezza hanno denominatori propri. Le localizzazioni sono simulate. Le chiavi applicative dei sei nuovi GeoPackage e dei sette CSV principali sono state verificate in sola lettura.
### 11.7 Manutenzione ed estensioni

Il dizionario comprende le analisi completate fino al notebook 09. I metadati dei nuovi archivi sono rilevati direttamente dai file esportati; le definizioni funzionali fanno riferimento ai notebook e ai documenti [11_location_allocation.md](11_location_allocation.md) e [12_walking_speed_sensitivity.md](12_walking_speed_sensitivity.md). I conteggi non costituiscono una nuova esecuzione dei notebook né una verifica urbanistica. Gli eventuali nuovi output dovranno essere integrati nel catalogo e nei controlli di integrità.
