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
- Simulazione della localizzazione di nuovi servizi.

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
- Scenari proposti per la localizzazione di nuovi servizi.

### 1.8 Caratteristiche operative

| Caratteristica | Descrizione |
|---|---|
| Esecuzione dell'applicazione | Elaborazione analitica su richiesta |
| Scala geografica principale | Livello comunale e delle sezioni censuarie |
| Chiave principale di interrogazione spaziale | Identificativo della sezione censuaria |
| Chiavi secondarie di interrogazione | Categoria e identificativo del servizio |
| Elaborazione dei dati | Elaborazione in blocco (Batch Processing) |
| Frequenza di aggiornamento dei dati | Dipendente dalla disponibilità delle fonti |
| Requisiti relativi ai tempi di risposta | Nessun requisito di risposta in tempo reale definito |
| Utilizzo previsto | Valutazione dell'accessibilità e supporto alle decisioni |

### 1.9 Stato del progetto

L'analisi dell'accessibilità euclidea è stata implementata e validata.

L’analisi reticolare, la valutazione demografica e le isocrone sono state implementate e validate nei notebook 05 e 06.

L’analisi comparativa è stata completata e validata nel notebook 07. La localizzazione e allocazione dei servizi è in fase di progettazione.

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

### 2.3 Entità convenzionali

| Entità | Attributi | Oggetto spaziale |
|---|---|---|
| Categoria di servizio | category_id, category_name, description | Nessuno |
| Configurazione di analisi | analysis_id, analysis_method, walking_speed_kmh, time_threshold_s, category_weights, processing_date, snapping_method | Nessuno |
| Valutazione dell'accessibilità | analysis_id, section_id, category, population, min_distance_m, min_time_s, reachable_15min, evaluation_status, service_id, destination_id | Nessuno |
| Accessibilità composita | analysis_id, section_id, accessibility_score, accessibility_index, accessibility_pct, missing_categories, accessibility_class, missing_service_categories, priority_area | Nessuno |
| Aggancio dell'origine | analysis_id, section_id, routing_node_id, connector_distance_m, connector_time_s, routing_x, routing_y, is_virtual, routing_component_id, snapping_status | Nessuno |
| Aggancio della destinazione | analysis_id, destination_id, routing_node_id, connector_distance_m, connector_time_s, routing_x, routing_y, is_virtual, routing_component_id, snapping_status | Nessuno |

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

### 2.9 Stato dell'implementazione

I dataset territoriali, demografici, relativi ai servizi e all'accessibilità euclidea sono stati implementati e validati.

Anche il dataset della rete pedonale è stato costruito e validato.

L’aggancio, la valutazione reticolare, le isocrone e il confronto tra modelli sono implementati e validati.

I nomi concettuali sono armonizzati con i dati esportati: node_id corrisponde all’identificativo del nodo del grafo, source_node_id, target_node_id, edge_key a u, v, key; category_id a category. I costi length_m e travel_time_s corrispondono a length e travel_time del grafo. snapping_method e snapping_status sono attributi concettuali, non colonne esportate. Le chiavi degli archi valgono nel rispettivo grafo: il modello rappresenta il grafo aumentato come rete analitica principale, mentre il grafo originale è conservato separatamente come fonte e riferimento di sensibilità. I riferimenti parent_u, parent_v, parent_key riguardano il grafo originale, non necessariamente archi ancora presenti nel grafo aumentato.

L'entità Configurazione di analisi introduce un identificativo concettuale dell'analisi per distinguere i differenti metodi analitici e le eventuali configurazioni future.

Tale identificativo non costituisce una colonna aggiuntiva nello schema a nove colonne attualmente concordato per i file CSV di accessibilità.

La Master Data List verrà estesa nelle successive fasi del progetto per includere gli scenari di localizzazione e allocazione dei servizi e le potenziali posizioni di intervento.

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

### 3.11 Considerazioni sull'implementazione

Le relazioni concettuali proposte descrivono l'organizzazione logica delle informazioni all'interno del GIS.

L'implementazione attuale utilizza dataset in formato GeoPackage, tabelle CSV e notebook di analisi, anziché un unico database relazionale centralizzato.

Di conseguenza, diverse relazioni e diversi vincoli di integrità vengono garantiti attraverso procedure di validazione implementate in Python, anziché mediante vincoli di chiave esterna definiti a livello di database.

Alcuni identificativi e alcune relazioni concettuali sono stati proposti per consentire future estensioni del sistema e non sono materializzati come tabelle indipendenti del database.

Il modello integra l’analisi reticolare e comparativa; sarà ulteriormente esteso dopo la definizione degli scenari di localizzazione e allocazione.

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

Ogni origine della popolazione deve trovarsi all'interno della propria sezione censuaria e del territorio comunale.

Le destinazioni dei servizi devono essere comprese nell'area di studio estesa.

L'estensione dell'area di studio consente di considerare anche servizi situati al di fuori del confine amministrativo comunale.

Questi vincoli vengono verificati mediante operazioni spaziali di contenimento e copertura geometrica.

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

La distinzione tra relazioni implementate, componenti da completare e possibili estensioni consente di mantenere il modello concettuale coerente con lo stato effettivo del progetto.

### 4.10 Riferimenti metodologici

- Materiale didattico del corso: "Il ciclo di vita di un GIS".
- Modello geografico dei dati.
- Modello entità-relazione esteso.
- Relazioni spaziali definite mediante topologia e coordinate.
- Documentazione metodologica del progetto Urban15-Salerno.

## 5. Diagramma E-R geografico esteso

Il diagramma E-R geografico esteso rappresenta la struttura concettuale del GIS Urban15-Salerno.

Il modello comprende 17 entità (11 spaziali e 6 convenzionali) e 27 relazioni, distribuite tra il diagramma principale (16 entità e 24 relazioni) e il modulo delle isocrone (una nuova entità e tre relazioni). Le entità di riferimento ripetute nel modulo non vengono conteggiate due volte. Gli ambiti tematici sono:

- Territorio e popolazione.
- Servizi urbani.
- Rete pedonale.
- Analisi e risultati di accessibilità.

Il diagramma rappresenta le relazioni convenzionali, topologiche e spaziali basate sulle coordinate, specificando le relative cardinalità, gli identificativi e le caratteristiche geometriche delle entità.

![Diagramma E-R geografico esteso](diagrams/modello_er_geografico.png)

![Attributi e geometrie delle entità](diagrams/modello_er_attributi.png)

![Estensione E-R delle isocrone reticolari](diagrams/modello_er_isocrone.png)

Il modello modificabile, comprensivo delle schede degli attributi e delle geometrie, è disponibile nel seguente file:

[Modello E-R geografico modificabile](diagrams/modello_er_geografico.drawio)

La pagina 03 del file modificabile rappresenta il modulo delle isocrone. Le pagine originali sono conservate a fini storici. Il modello sarà esteso dopo la definizione della localizzazione e allocazione dei servizi.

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

L’analisi di localizzazione e allocazione dei servizi è attualmente in fase di progettazione. Le relative entità, gli attributi e le relazioni saranno integrati nel modello concettuale dopo la definizione della metodologia di ottimizzazione.

## 7. Map Display Form

### 7.1 Finalità e criteri di compilazione

Le Map Display Form documentano campioni degli output cartografici dell’applicazione GIS, in conformità alla metodologia illustrata nella dispensa del corso *Il ciclo di vita di un GIS*. Ogni scheda identifica l’applicazione, la finalità della carta, le entità rappresentate, la simbologia, le fonti e il formato di visualizzazione. I campioni sono gli output effettivamente prodotti, non simulazioni grafiche.

L’identificativo dell’applicazione è APP-01 (Urban15-Salerno). Tutte le elaborazioni metriche adottano EPSG:32633. Per le carte di accessibilità a 15 minuti la velocità convenzionale è 4 km/h. Le scale nominali vengono riportate soltanto se documentate; una scala grafica non determina da sola una scala nominale fissa per un’immagine ridimensionabile. I campioni sono destinati alla consultazione digitale e, per le impaginazioni QGIS, anche alla stampa nel formato indicato. L’approvazione finale delle schede è da effettuare in sede di revisione del progetto.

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

### 7.16 Completezza e sviluppi successivi

Sono documentati tredici campioni distinti. Per le tre carte reticolari si adottano le impaginazioni QGIS; le corrispondenti versioni Python rimangono output analitici alternativi. I cinque grafici statistici presenti nella cartella delle mappe non sono inclusi nelle schede cartografiche. La carta della densità abitativa è documentata nella MDF-13. Una carta autonoma della rete pedonale potrà essere documentata dopo la disponibilità del relativo campione. Gli output della localizzazione e allocazione saranno integrati dopo l’implementazione dell’analisi.

Le differenze linguistiche e grafiche tra gli output originali sono conservate nei campioni; l’uniformazione della cartografia destinata alla presentazione costituisce un’attività di revisione finale. Le schede non attestano una verifica sul campo dei percorsi o delle condizioni di accesso ai servizi.

## 8. Table Display Form

### 8.1 Finalità e criteri di compilazione

Le Table Display Form documentano campioni degli output tabellari dell’applicazione APP-01 — Urban15-Salerno, secondo la scheda Table Display della dispensa *Il ciclo di vita di un GIS*, p. 9. I calcoli complessi sono descritti nelle documentazioni metodologiche dei notebook e saranno sintetizzati nel Data Flow Diagram. Le schede adottano un formato digitale Markdown per consultazione a schermo; i dati integrali sono disponibili in CSV. Non è definito un formato di stampa fisso. L’approvazione è prevista nella revisione finale del progetto.

Il catalogo comprende i 44 CSV presenti in `outputs/tables/` nell’archivio esaminato. Ogni scheda riporta finalità, dimensioni effettive, intestazioni originali, collegamento al file e un campione di righe reali. Per le tabelle ampie vengono selezionate colonne rappresentative; le intestazioni complete sono elencate separatamente. Le tabelle con al massimo sei righe sono riportate integralmente nelle colonne selezionate; per le altre sono mostrate le prime tre righe nell’ordine originale. I decimali dei campioni sono arrotondati a quattro cifre; il trattino indica un campo vuoto, non uno zero. I CSV non sono modificati.

**Unità e convenzioni comuni.** Le distanze in metri (`_m`), lunghezze in chilometri (`_km`), superfici in km² (`_km2`), tempi in secondi (`_s`) o minuti (`_min` per i campi temporali), percentuali (`_pct`, `%`) e differenze in punti percentuali (`_pp`, `pp`) sono distinte. `pop_density` è espresso in residenti/km²; `x_utm` e `y_utm` in metri nel CRS EPSG:32633. I conteggi di origini, categorie, segmenti e residenti sono interi; il fattore di deviazione è adimensionale. Gli identificativi sono stringhe o chiavi tecniche e non misure. I campi booleani mantengono i valori originali. I campi `p90` e `p95` indicano percentili; `weighted` indica ponderazione demografica.

La popolazione localizzabile è pari a 128.107 residenti (1.067 origini); 29 residenti non localizzabili sono esclusi dalle analisi di accessibilità. La soglia principale è 900 s, equivalente a 1.000 m a 4 km/h. Le somme per categoria non rappresentano residenti distinti. I totali non vengono applicati a percentuali, rapporti, punteggi medi o soglie cumulative. Gli stati `reachable`, `beyond_threshold`, `unreachable` e `not_evaluable` distinguono gli esiti delle valutazioni; un costo mancante non equivale a zero.

**Nota sulle scale degli indici.** Nei CSV euclidei e comparativi `accessibility_index` (o `index_euclidean` e `index_network`) è espresso come frazione 0–1; nel file `network_section_scores.csv` il campo `accessibility_index` è invece espresso su scala 0–100. I campioni conservano tale differenza; un’eventuale integrazione deve normalizzare le unità. Nei riepiloghi `indicator`/`value` o `statistic`/`value`, l’unità dipende dalla voce riportata.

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

### 8.5 Riferimenti ai processi e sviluppi successivi

Le procedure di generazione e validazione degli output sono descritte nei notebook 04, 05, 06 e 07 e nelle relative documentazioni tecniche. Il Data Flow Diagram rappresenterà i flussi di acquisizione, trasformazione, calcolo dei costi, aggregazione e confronto che producono le tabelle. Le tabelle di localizzazione e allocazione saranno documentate dopo l’implementazione. Il catalogo è circoscritto ai CSV esaminati e non include dataset intermedi conservati in altre cartelle.

## 9. Data Flow Diagram (DFD)

### 9.1 Finalità e notazione

Il diagramma documenta i flussi informativi dell'applicazione APP-01 — Urban15-Salerno, dalle fonti ai risultati di supporto alle decisioni. In accordo con la dispensa *Il ciclo di vita di un GIS* (pagine 10–11), il diagramma rappresenta le attività supportate dal GIS e i calcoli complessi necessari per produrre gli output cartografici e tabellari. Si adotta una rappresentazione funzionale con soggetti esterni, processi numerati, archivi logici e frecce etichettate con le informazioni trasferite. La simbologia cromatica costituisce una scelta grafica del progetto, non una notazione obbligatoria della dispensa.

![Data Flow Diagram di Urban15-Salerno](diagrams/data_flow_diagram.png)

[Diagramma modificabile](diagrams/data_flow_diagram.drawio)

I rettangoli grigi rappresentano fonti e destinatari esterni; i rettangoli azzurri arrotondati rappresentano processi; i rettangoli verdi identificano archivi logici. Il processo giallo tratteggiato e i relativi flussi rappresentano uno sviluppo previsto. Le frecce indicano trasferimenti di dati, non relazioni E-R né necessariamente una sequenza temporale di esecuzione. L'utente del GIS è un attore concettuale: l'implementazione attuale utilizza notebook e QGIS, non un'interfaccia applicativa interattiva dedicata.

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
| P9 | Localizzazione e allocazione | Processo previsto; utilizzo dei deficit e della rete per valutare scenari di nuovi servizi. Metodologia e output da definire. |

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

### 9.4 Regole di calcolo e flussi analitici

**Accessibilità euclidea (P4).** Per ogni origine e categoria si determina la distanza minima tra l'origine e le destinazioni della categoria. Il tempo stimato in secondi è la distanza in metri divisa per la velocità convenzionale di 4 km/h espressa in m/s (4/3,6). La raggiungibilità è vera se il tempo non supera 900 secondi, equivalenti a 1.000 m. I buffer sono aggregati per categoria e intersecati con il confine comunale per stimare la superficie teoricamente coperta.

**Accessibilità reticolare (P5).** Le origini e le destinazioni vengono proiettate sulla rete, riutilizzando nodi esistenti o creando nodi virtuali. Il costo del percorso comprende il connettore dell'origine, il costo del cammino orientato minimo e il connettore della destinazione. La ricerca del minimo per categoria utilizza Dijkstra sul grafo inverso con una sorgente ausiliaria. La soglia è inclusiva (900 secondi). Le assenze di percorso sono distinte dai costi finiti oltre soglia e dalle valutazioni non eseguibili.

**Aggregazione e isocrone (P6).** Il punteggio di un'origine è il numero di categorie raggiungibili, da 0 a 6. L'indice normalizzato è il punteggio diviso per sei; la rappresentazione percentuale moltiplica tale valore per cento. La copertura demografica per categoria è il rapporto tra residenti rappresentati da origini raggiungibili e popolazione idonea (128.107). Le origini con punteggio non superiore a due sono prioritarie. Per un arco orientato con costo positivo w e tempo minimo T(v) dal nodo di arrivo verso un servizio, la frazione raggiungibile alla soglia temporale τ è max(0, min(1, (τ − T(v))/w)), se T(v) è finito; altrimenti è zero. Si estrae la porzione finale dell'arco con frazione positiva. Le isocrone includono il costo del connettore della destinazione, non quello delle origini demografiche, e misurano lunghezze orientate, non superfici.

**Confronto (P7).** Le valutazioni sono associate mediante section_id e category. Per costi finiti si calcolano la differenza reticolare meno euclidea e, quando la distanza euclidea è positiva, il rapporto tra le due distanze minime. La perdita di categorie è il punteggio euclideo meno quello reticolare. Una nuova priorità reticolare si verifica se il punteggio reticolare è al massimo due e quello euclideo è superiore a due. Le distanze minime possono riferirsi a servizi differenti.

### 9.5 Validazione e limiti

I controlli geometrici, attributivi, demografici e metodologici sono distribuiti nei notebook delle rispettive fasi. Il DFD sintetizza tali elaborazioni, senza sostituire i dettagli algoritmici e i controlli documentati nei notebook e nelle relative relazioni tecniche. Il processo P9 è rappresentato esclusivamente come estensione prevista: non attesta l'esistenza di candidati validati, risultati di ottimizzazione o interventi urbanisticamente realizzabili.

## 10. Modello logico del GIS

### 10.1 Criteri di traduzione e ambito

Il modello logico traduce le 17 entità del modello E-R in relazioni con attributi tipizzati, chiavi primarie (PK), chiavi esterne (FK) e vincoli di dominio. Lo schema è una formalizzazione relazionale proposta, indipendente dal DBMS; non costituisce una migrazione dei dati esistenti. L’implementazione distribuita utilizza GeoPackage, CSV, GraphML e procedure Python. Le viste tematiche replicano attributi per facilitare la consultazione e non costituiscono nuove entità indipendenti.

I tipi logici adottati sono TEXT per identificativi testuali e descrizioni, BIGINT per identificativi dei nodi e degli archi, INTEGER per conteggi, REAL per misure, BOOLEAN per indicatori, DATE per date, GEOMETRY per geometrie. Le geometrie analitiche adottano EPSG:32633. Le chiavi logiche sono obbligatorie; le FK possono essere nulle soltanto nei casi indicati. I campi derivati possono essere calcolati anziché conservati. I nomi delle relazioni sono proposti, non nomi di tabelle necessariamente esistenti.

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

Le FK municipality_id e study_area_id nelle relazioni dipendenti traducono le associazioni E-R anche quando non sono presenti come colonne nei file. La rete analitica di riferimento è quella aumentata; gli identificativi della rete originale appartengono a uno spazio di chiavi separato. I campi parent_u, parent_v e parent_key rinviano agli archi originali, non sono FK verso gli archi aumentati. Una futura gestione simultanea di più versioni del grafo richiederebbe un identificativo di rete nelle chiavi e nei riferimenti. La configurazione e le categorie sono attualmente definite attraverso parametri e domini condivisi, non attraverso tabelle autonome.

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
| analysis_configuration | parametri dei notebook | analysis_id concettuale, metodo implicito nel file |
| destination_buffer | euclidean_destination_buffers.gpkg | destination_id; raggio e configurazione impliciti |
| category_coverage | euclidean_category_buffers.gpkg; euclidean_municipal_coverage.gpkg | category; ambito e configurazione impliciti nel file |
| accessibility_evaluation | accessibility_euclidean.csv; accessibility_network.csv; accessibility_nearest_node.csv | section_id, category; configurazione implicita nel file |
| composite_accessibility | euclidean_origins_accessibility.gpkg; network_section_scores.csv | section_id; configurazione implicita; indice reticolare in scala percentuale nel CSV |
| origin_snap | network/routing_access_points.gpkg, origins_routing | section_id; routing_node_id; geometria originale dell’origine |
| destination_snap | network/routing_access_points.gpkg, destinations_routing | destination_id; routing_node_id; geometria originale della destinazione |
| network_isochrone_segment | network_isochrones.gpkg | category, threshold_min, edge_u, edge_v, edge_key; analysis_id implicito |

### 10.4 Inventario fisico dei GeoPackage

L’inventario è ottenuto dal file di schema JSON estratto mediante Pyogrio e PRAGMA SQLite in sola lettura. Sono presenti 23 GeoPackage, 26 layer e 506 occorrenze di colonne, incluse le ripetizioni tra layer. Tutti i layer dichiarano EPSG:32633 e una PK fisica fid di tipo INTEGER. Le tabelle esaminate non dichiarano FK mediante PRAGMA foreign_key_list; ciò non riguarda le tabelle interne di sistema GeoPackage. Il controllo riguarda i metadati dello schema e non dimostra da solo l’unicità o la non-nullità delle chiavi applicative nei record.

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

### 10.6 Viste e materializzazioni derivate

I layer euclidean_origins_accessibility ed euclidean_census_accessibility associano punteggi e indicatori rispettivamente alle origini e alle sezioni censuarie; euclidean_priority_origins ne materializza il sottoinsieme prioritario. I layer network_census_accessibility e network_priority_sections costituiscono le rappresentazioni reticolari per sezioni. I cinque layer comparison_* sono viste materializzate delle origini e delle sezioni e dei sottoinsiemi interessati o prioritari. Le associazioni per section_id conservano le geometrie di riferimento. Le tabelle CSV di riepilogo, catalogate nella sezione 8, non sono nuove entità E-R. La popolazione ripetuta nei record per categoria non deve essere sommata per stimare il numero di residenti distinti.

### 10.7 Limiti e sviluppi

La traduzione delle associazioni E-R in PK e FK rappresenta uno schema logico proposto; i vincoli fisici rilevati sono riportati separatamente. La nullabilità dichiarata non equivale alla presenza di valori nulli. La validazione dei valori e delle relazioni richiede i controlli dei notebook o ulteriori interrogazioni dei dataset effettivi. I metadati estratti non includono indici UNIQUE, CHECK, trigger o definizioni SQL complete, pertanto non consentono conclusioni su tali vincoli. L’estensione alla localizzazione e allocazione dei servizi sarà definita sulla base dell’implementazione definitiva.

## 11. Dizionario dei dati

### 11.1 Finalità, fonti e perimetro

Il dizionario descrive gli attributi delle relazioni logiche e dei dataset implementati, con significato, unità di misura, dominio ove definito e rappresentazione fisica. È costruito a partire dallo schema estratto in sola lettura dai 23 GeoPackage (26 layer e 506 occorrenze di colonne, incluse chiavi tecniche e geometrie), dai 44 CSV di `outputs/tables/` (36.985 record complessivi, non residenti distinti) e dalla documentazione analitica delle sezioni precedenti.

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

Sono censiti 329 nomi distinti di attributi fisici, intestazioni CSV e attributi esclusivamente logici (inclusi alias e varianti di nome). La tabella usa i nomi originali senza modificarne l’ortografia. Il simbolo — indica assenza di unità applicabile o di una nota aggiuntiva. Per gli attributi sorgente non necessari al calcolo dell’accessibilità si rinvia, ove indicato, al dizionario della fonte.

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
| `coverage_pct` | Percentuale della superficie comunale coperta | % | Denominatore: superficie del Comune. |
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
| `max_distance_m` | Massimo delle distanze minime | m | — |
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
| `min_time_s` | Tempo minimo modellato dall’origine a una destinazione della categoria | s | Non disponibile nei casi senza costo valido. |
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
| `population_pct` | Quota della popolazione rappresentata dal gruppo | % | Denominatore: popolazione di riferimento del riepilogo. |
| `priority_area` | Indicatore di priorità dell’unità territoriale | booleano | Punteggio completo ≤2; il tipo fisico può variare. |
| `priority_comparison` | Esito del confronto della priorità | — | never_priority, always_priority, new_network_priority, euclidean_only_priority, not_evaluable. |
| `priority_euclidean` | Indicatore di priorità — modello euclideo | booleano | Punteggio completo ≤2. |
| `priority_network` | Indicatore di priorità — modello reticolare | booleano | Punteggio completo ≤2. |
| `priority_origins` | Numero di origini/sezioni prioritarie | origini o sezioni | — |
| `priority_population` | Popolazione rappresentata dalle origini prioritarie | residenti | — |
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
| `total_population` | Popolazione complessiva di riferimento del riepilogo | residenti | Nel riepilogo reticolare per categoria: popolazione localizzabile; nel modello municipality: totale comunale. |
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
| `weighted_index_pct` | Indice composito medio ponderato sulla popolazione espresso in percentuale | % | — |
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

### 11.4 Schema dichiarato dei layer GeoPackage

Le colonne sono elencate per tipo dichiarato, mantenendo i nomi effettivi. Per tutti i 26 layer esaminati `fid` è INTEGER, PK e NOT NULL. Le altre colonne risultano senza dichiarazione NOT NULL nella risposta PRAGMA; ciò non implica che contengano effettivamente NULL. Non risultano FK dichiarate nelle tabelle dei layer interrogate. I nomi `nodes` ed `edges` sono disambiguati dal percorso del GeoPackage.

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

### 11.6 Armonizzazione e controlli di integrità

Lo schema degli archivi risulta coerente con una gestione distribuita delle informazioni: non si assumono chiavi esterne o domini imposti dal database in assenza delle relative dichiarazioni. Le associazioni tra archivi devono utilizzare le chiavi logiche definite nella sezione 10; in particolare, prima di associare `SEZ21_ID` e `section_id` si adotta una rappresentazione testuale coerente. Gli attributi `parent_u`, `parent_v` e `parent_key` sono REAL nel GeoPackage aumentato ma rappresentano identificativi dell’arco originale: la conversione a intero richiede verifica della presenza e dell’integralità dei valori, senza perdita di precisione. Gli attributi booleani serializzati come testo non devono essere convertiti mediante il semplice controllo di non vuotezza della stringa.

L’indice `accessibility_index` nel CSV reticolare per sezione è espresso sulla scala 0–100; quello euclideo è sulla scala 0–1. I campi `index_euclidean` e `index_network` della vista comparativa sono normalizzati sulla stessa scala 0–1. La scala di altri attributi omonimi non deve essere dedotta dal solo tipo REAL; per i GeoPackage lo schema esaminato non contiene i valori.

I domini funzionali e le regole di integrità sono quelli del modello logico: punteggi interi da 0 a 6, soglie inclusive, categorie ammesse, costi finiti e non negativi ove disponibili, priorità per punteggio completo non superiore a 2. La correttezza semantica e la validità dei contenuti geografici non derivano automaticamente dall’ispezione dello schema: sono oggetto delle procedure di validazione dell’analisi. I conteggi di celle vuote dei CSV descrivono esclusivamente la versione esaminata.

### 11.7 Manutenzione ed estensioni

Il dizionario è riferito alla versione del progetto precedente alla localizzazione e allocazione dei servizi. Sarà aggiornato quando saranno definiti e materializzati gli attributi delle posizioni candidate, degli scenari, delle soluzioni e dei risultati di copertura. Gli eventuali nuovi output saranno integrati nel catalogo e nei controlli di integrità.
