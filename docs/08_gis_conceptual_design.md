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
