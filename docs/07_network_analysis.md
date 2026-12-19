# Urban15-Salerno — Analisi della rete pedonale

## 1. Panoramica

L'analisi reticolare stima l'accessibilità pedonale a sei categorie di servizi urbani entro 15 minuti, utilizzando la rete pedonale OpenStreetMap validata, le origini della popolazione ISTAT 2021 e le destinazioni dei servizi condivise. Implementa il modello di instradamento, valuta l'influenza del metodo di aggancio alla rete e fornisce dati riutilizzabili per le analisi demografiche, comparative e di localizzazione e allocazione.

Il modello principale utilizza l'aggancio all'arco più vicino (nearest-edge) con nodi virtuali. L'aggancio al nodo più vicino (nearest-node) sul grafo ponderato originale è mantenuto come riferimento per l'analisi di sensibilità. Il modello di accessibilità euclidea costituisce il riferimento comune basato sulla distanza in linea retta.

Implementazione: `notebooks/05_network_analysis.ipynb`.

## 2. Dati di ingresso e parametri condivisi

| Dato di ingresso | Funzione |
|---|---|
| `data/processed/network/salerno_walk_buffer1000_utm33n.graphml` | Rete pedonale estesa validata |
| `data/processed/origins.gpkg` | 1.067 punti rappresentativi della popolazione |
| `data/processed/destinations.gpkg` | 397 punti di destinazione associati a 370 servizi |
| `outputs/tables/accessibility_euclidean.csv` | Verifica preliminare di coerenza tra i modelli |

| Parametro | Valore |
|---|---|
| CRS proiettato | EPSG:32633 |
| Velocità pedonale | 4 km/h (4/3,6 m/s) |
| Soglia di accessibilità | 900 secondi, inclusiva |
| Soglia di distanza equivalente | 1.000 m |
| Area di studio estesa | Buffer di 1.000 m del confine comunale ISTAT |
| Categorie di servizio | 6, con uguale peso |
| Residenti rappresentati | 128.107 |
| Popolazione comunale totale ISTAT | 128.136 |

I 29 residenti non localizzabili rimangono nel riferimento demografico comunale, ma non sono assegnati a un'origine spaziale. Tutte le 1.067 origini abitate e localizzabili e tutte le 397 destinazioni sono mantenute in entrambi i modelli reticolari. Per i dataset a monte e la metodologia condivisa si rimanda a `04_population_origins.md`, `05_osm_services.md` e `06_euclidean_accessibility.md`.

## 3. Grafo pedonale ponderato

La rete originale è caricata da GraphML senza una nuova acquisizione OSM. Si tratta di un multigrafo orientato con 6.623 nodi e 17.894 archi orientati. Tutte le componenti connesse sono mantenute.

Per ogni arco, la velocità pedonale e il tempo di percorrenza sono memorizzati negli attributi `walking_speed_kmh` e `travel_time`:

`travel_time = length / walking_speed_ms`

Tutti i pesi degli archi originali sono finiti e positivi. Il tempo medio di percorrenza è pari a 74,845 s e la mediana a 33,637 s. Complessivamente, 17.772 archi hanno tempi di percorrenza inferiori o uguali a 900 s, mentre 122 superano tale soglia. Gli archi lunghi sono mantenuti perché l'accessibilità è valutata a partire dai costi cumulativi dei percorsi, non eliminando singoli archi.

Dijkstra viene inizialmente verificato su un multigrafo orientato sintetico con archi paralleli. Un successivo esperimento illustrativo sulla rete effettiva produce un cammino minimo di 25 nodi e 24 archi. La distanza euclidea è pari a 749,606 m (11,244 min), mentre la distanza reticolare è pari a 1.269,709 m (19,046 min), con un fattore di deviazione di 1,6938. L'esperimento riguarda due nodi della rete, non una stima di accessibilità tra un'origine della popolazione e un servizio.

## 4. Accesso alla rete e diagnostica dell'aggancio

Le origini della popolazione e le destinazioni dei servizi vengono inizialmente associate ai nodi più vicini della rete nel CRS proiettato. Le distanze dei connettori in linea retta e i corrispondenti tempi di percorrenza pedonale sono conservati; le geometrie dei punti originali non vengono spostate.

Vengono verificate la compatibilità dei dati di ingresso e la coerenza tra distanze e tempi di aggancio. Le soglie esplorative di 50, 100, 150, 200 e 300 m sono utilizzate a fini diagnostici, non di esclusione.

| Diagnostica nearest-node | Origini | Destinazioni |
|---|---:|---:|
| Punti | 1.067 | 397 |
| Distanza media (m) | 41,838 | 36,460 |
| Distanza mediana (m) | 30,765 | 30,303 |
| 95° percentile (m) | 107,111 | 92,570 |
| Distanza massima (m) | 507,473 | 276,848 |
| Punti oltre 100 m | 63 | 17 |

Le 63 origini oltre 100 m rappresentano 7.273 residenti. Sei origini (1.058 residenti) e tredici destinazioni sono associate a componenti secondarie. Nessuna origine o destinazione è associata a un nodo isolato.

La diagnostica nearest-edge mostra che i punti possono essere vicini a una linea della rete pur essendo lontani dai nodi esistenti, soprattutto in presenza di archi lunghi e semplificati.

| Distanza del connettore | Origini: nodo | Origini: arco | Destinazioni: nodo | Destinazioni: arco |
|---|---:|---:|---:|---:|
| Media (m) | 41,838 | 20,375 | 36,460 | 20,960 |
| Mediana (m) | 30,765 | 16,666 | 30,303 | 16,651 |
| 95° percentile (m) | 107,111 | 47,813 | 92,570 | 63,900 |
| Massima (m) | 507,473 | 206,269 | 276,848 | 132,826 |

Connettori geometrici più brevi non equivalgono a percorsi complessivi più brevi. Il modello basato sugli archi è scelto perché rappresenta posizioni di accesso intermedie, anziché imporre l'accesso in corrispondenza dei nodi terminali esistenti.

## 5. Grafo aumentato per l'instradamento

### 5.1 Riferimento lineare e corrispondenza degli archi orientati

Ogni punto è proiettato sull'arco più vicino e gli viene assegnata una posizione lineare normalizzata compresa tra 0 e 1. La geometria dell'arco è orientata coerentemente con i suoi nodi terminali. Gli archi corrispondenti nel verso opposto sono identificati mediante geometria invertita e identificativi OSM delle vie coincidenti. Per ciascuno dei 1.464 punti sono individuati esattamente due archi orientati corrispondenti (2.928 record di accesso). Nove punti sono associati ad archi ad anello (self-loop). Tre origini e tre destinazioni cambiano componente debolmente connessa rispetto all'aggancio nearest-node.

Per ogni coppia di archi fisici viene selezionato un verso canonico. Le posizioni inverse utilizzano la frazione complementare `1 - fraction`. L'implementazione è specifica per le coppie di archi orientati verificate in questo dataset; una rete diversa con archi non accoppiati o a senso unico richiederebbe un adattamento della procedura di preparazione.

### 5.2 Nodi virtuali e suddivisione degli archi

Le posizioni di accesso coincidenti con i nodi terminali esistenti riutilizzano tali nodi. Posizioni interne coincidenti sul medesimo arco fisico condividono un nodo virtuale. Ai nuovi nodi virtuali sono assegnati identificativi interi negativi.

Per ogni coppia interessata, entrambi gli archi orientati sono suddivisi in corrispondenza delle posizioni di accesso ordinate, mediante l'estrazione di sottosegmenti lineari con Shapely. La lunghezza e il tempo di percorrenza dell'arco originale sono ripartiti in base alle frazioni geometriche normalizzate, conservandone le somme. Gli attributi dei segmenti includono `parent_u`, `parent_v`, `parent_key` e `is_split_segment` per garantire la tracciabilità. Il grafo ponderato originale è conservato separatamente.

| Proprietà | Grafo ponderato | Grafo aumentato |
|---|---:|---:|
| Nodi | 6.623 | 7.995 |
| Archi orientati | 17.894 | 20.638 |
| Componenti debolmente connesse | 42 | 42 |
| Componenti fortemente connesse | 42 | 42 |
| Nodi isolati | 5 | 5 |

Sono creati complessivamente 1.372 nodi virtuali. Le 1.122 coppie di archi fisici da suddividere corrispondono a 2.244 archi orientati originali, sostituiti da 4.988 segmenti orientati. Si ottengono 1.374 associazioni a nodi virtuali e 90 associazioni a nodi originali; alcuni punti condividono nodi virtuali.

### 5.3 Validazione

Tutti i 2.244 archi originali suddivisi superano i controlli individuali di conservazione della lunghezza e del costo. Gli errori assoluti massimi di lunghezza e tempo sono rispettivamente circa 2,27e-13 m e 2,27e-13 s. Sono superati quattordici controlli di validazione del grafo di instradamento, tra cui la conservazione dei nodi e delle componenti originali, la conservazione dei nodi isolati, la positività dei pesi e la coerenza dei nodi terminali dei segmenti (errore massimo di estremità pari a 0 m).

Il cammino minimo illustrativo conserva il tempo di percorrenza originale di 1.142,738528 s dopo la suddivisione, passando da 25 a 27 nodi. Tre ulteriori confronti a sorgente singola riguardano 19.368 costi verso nodi originali; l'errore massimo è pari a circa 5,46e-12 s. Si tratta di verifiche sperimentali, non di un confronto esaustivo di tutte le coppie di nodi originali.

## 6. Algoritmo di accessibilità reticolare

Per un'origine i e una destinazione j, il tempo pedonale complessivo stimato è:

`T(i,j) = connector_time(i) + shortest_path_time(node_i,node_j) + connector_time(j)`

Per ciascuna coppia origine-categoria viene selezionato il minimo tra tutte le destinazioni della categoria, compresi gli ingressi alternativi dello stesso servizio. A velocità costante, la distanza minima si ricava come `minimum_time * walking_speed_ms`.

### 6.1 Grafo inverso e super-sorgente

Per ciascuna categoria viene creata una copia temporanea inversa del grafo orientato di instradamento. Una super-sorgente è collegata a un nodo artificiale distinto per ciascuna destinazione con costo nullo. Ogni nodo artificiale di destinazione è quindi collegato al proprio nodo di accesso alla rete con il corrispondente tempo del connettore. Una ricerca Dijkstra a sorgente singola dalla super-sorgente produce il costo minimo combinato della rete e del connettore di destinazione per ogni nodo raggiungibile. Il costo del connettore dell'origine viene aggiunto successivamente.

L'identità della destinazione è ricavata dal cammino attraverso il nodo artificiale di destinazione. Nodi artificiali distinti permettono di distinguere destinazioni che condividono un nodo della rete. Quando più destinazioni sono ugualmente ottimali, ne viene mantenuta una; la validazione accetta qualsiasi ottimo di uguale costo.

Il metodo è equivalente a Dijkstra multi-sorgente con costi iniziali specifici per destinazione e richiede sei ricerche per le sei categorie, anziché una ricerca per ogni coppia origine-destinazione. Non viene applicato un limite temporale alla ricerca, poiché è necessario mantenere i costi finiti oltre 900 s. La super-sorgente e i nodi artificiali temporanei delle destinazioni non sono esportati come parte della rete di instradamento.

### 6.2 Schema condiviso dei risultati

La tabella principale dell'accessibilità è in formato lungo, con 6.402 righe e le stesse nove colonne del riferimento euclideo:

| Attributo | Significato |
|---|---|
| `section_id` | Identificativo della sezione censuaria |
| `category` | Categoria di servizio |
| `population` | Residenti rappresentati dall'origine |
| `min_distance_m` | Lunghezza minima del percorso modellato, inclusi entrambi i connettori |
| `min_time_s` | Tempo pedonale minimo modellato, inclusi entrambi i connettori |
| `reachable_15min` | Indicatore della soglia inclusiva |
| `evaluation_status` | Stato di valutazione |
| `service_id` | Servizio selezionato |
| `destination_id` | Destinazione selezionata |

La chiave univoca di confronto è (`section_id`, `category`). La popolazione è ripetuta per sei categorie e non deve essere sommata direttamente per stimare il numero di residenti distinti.

Gli stati di valutazione sono `reachable` (tempo finito ≤ 900 s), `beyond_threshold` (tempo finito > 900 s), `unreachable` (assenza di un percorso nel modello) e `not_evaluable` (valutazione mancante o non affidabile). Nell'implementazione attuale tutte le associazioni numericamente valide sono mantenute: non si riscontrano righe `not_evaluable`. Le righe irraggiungibili presentano `False` in `reachable_15min` e valori mancanti per distanze, tempi e identificativi selezionati. Eventuali dati di ingresso mancanti o non affidabili richiederebbero una gestione esplicita aggiuntiva, senza essere automaticamente classificati come irraggiungibili.

### 6.3 Validazione indipendente dell'instradamento

L'algoritmo ottimizzato è confrontato con Dijkstra a sorgente singola nel verso originale su 35 origini, comprendenti un campione casuale riproducibile, casi con connettori lunghi, cambiamenti di componente, casi irraggiungibili ed esempi iniziali. Tutti i costi delle destinazioni vengono valutati esplicitamente nell'implementazione di riferimento.

Tutte le 210 combinazioni origine-categoria esaminate concordano nello stato di valutazione e nel costo minimo e presentano una destinazione ottimale (oppure identificativi mancanti appropriati nei casi irraggiungibili). L'errore temporale assoluto massimo è di circa 1,82e-12 s. Il campione non costituisce una validazione esaustiva delle 6.402 combinazioni.

## 7. Risultati principali dell'accessibilità

| Categoria | Raggiungibili | Oltre soglia | Irraggiungibili | Popolazione servita | Copertura demografica (%) |
|---|---:|---:|---:|---:|---:|
| supermarkets | 837 | 227 | 3 | 100.980 | 78,8247 |
| pharmacies | 835 | 229 | 3 | 95.364 | 74,4409 |
| schools | 677 | 387 | 3 | 81.222 | 63,4017 |
| green_areas | 885 | 180 | 2 | 105.869 | 82,6411 |
| public_transport | 899 | 165 | 3 | 104.832 | 81,8316 |
| sports | 925 | 139 | 3 | 113.872 | 88,8882 |
| Totale combinazioni | 5.058 | 1.327 | 17 | — | — |

La copertura demografica è calcolata sui 128.107 residenti rappresentati. Il modello principale presenta 5.058 combinazioni raggiungibili (79,0066% delle 6.402 combinazioni); questa percentuale non è riferita alla popolazione distinta. Tre origini (199 residenti) presentano almeno una categoria irraggiungibile; due di queste origini (190 residenti) non dispongono di alcun percorso verso le categorie di servizi selezionate. Si tratta di risultati di connettività del modello, non di situazioni di isolamento effettivo verificate sul campo.

## 8. Analisi di sensibilità al metodo di aggancio

Entrambi i modelli reticolari utilizzano le medesime origini, destinazioni, velocità, soglia, categorie e algoritmo di instradamento, includendo i costi dei connettori. Differiscono nel metodo di accesso alla rete e nella conseguente suddivisione degli archi.

| Stato | Nearest-node | Nearest-edge |
|---|---:|---:|
| reachable | 4.989 | 5.058 |
| beyond_threshold | 1.379 | 1.327 |
| unreachable | 34 | 17 |
| not_evaluable | 0 | 0 |

La matrice di transizione evidenzia 188 cambiamenti dello stato di valutazione. Di questi, 185 modificano la raggiungibilità rispetto alla soglia: 127 combinazioni diventano raggiungibili e 58 cessano di esserlo, con un incremento netto di 69. Delle 34 combinazioni inizialmente irraggiungibili, 14 diventano raggiungibili, tre risultano oltre soglia e 17 rimangono irraggiungibili.

| Variazione del punteggio (arco rispetto al nodo) | Origini | Residenti |
|---|---:|---:|
| Aumento | 83 | 11.214 |
| Invariato | 945 | 110.445 |
| Diminuzione | 39 | 6.448 |
| Totale | 1.067 | 128.107 |

L'indice di accessibilità ponderato per popolazione è la media, ponderata per popolazione, del numero di categorie raggiungibili diviso per sei, espressa in percentuale. È pari al 76,9482% per nearest-node e al 78,3380% per nearest-edge (differenza di circa +1,39 punti percentuali). Questi valori non esprimono la percentuale di residenti che raggiungono tutte le sei categorie.

Ad esempio, l'origine `651160000001` (514 residenti) passa da una componente secondaria priva di destinazioni alla componente principale. Il suo punteggio aumenta da zero a quattro. Ciò illustra la sensibilità del modello alla rappresentazione dell'accesso alla rete; non dimostra un miglioramento infrastrutturale effettivo.

## 9. Coerenza preliminare con il modello euclideo

Tutte le 6.402 chiavi origine-categoria coincidono con quelle della tabella euclidea condivisa, con valori di popolazione corrispondenti. Non si verifica alcuna combinazione raggiungibile esclusivamente nel modello reticolare. Tra i 6.385 risultati reticolari finiti, nessuna distanza minima reticolare è inferiore alla corrispondente distanza euclidea; la differenza minima osservata è pari a 0,844227 m.

| Indicatore | Euclideo | Modello reticolare principale |
|---|---:|---:|
| Combinazioni raggiungibili | 5.660 | 5.058 |
| Indice ponderato per popolazione | 88,1362% | 78,3380% |

Si riscontrano 602 combinazioni raggiungibili esclusivamente nel modello euclideo e una diminuzione dell'indice ponderato di circa 9,80 punti percentuali. La valutazione demografica e spaziale di dettaglio è stata completata nel notebook `06_network_accessibility_assessment.ipynb` e documentata in `10_network_accessibility.md`; il confronto sistematico tra i modelli è stato completato nel notebook `07_accessibility_comparison.ipynb` e documentato in `09_accessibility_comparison.md`.

## 10. Risultati esportati

### 10.1 Rete e dataset spaziali

Cartella: `data/processed/network/`.

| File | Contenuto |
|---|---|
| `weighted_walking_network.graphml` | Multigrafo orientato ponderato originale |
| `pedestrian_routing_network.graphml` | Multigrafo orientato aumentato |
| `pedestrian_routing_network.gpkg` | Nodi e archi orientati di instradamento (`nodes`, `edges`) |
| `routing_access_points.gpkg` | Punti originali e associazioni alla rete (`origins_routing`, `destinations_routing`) |

I layer dei punti di accesso conservano le geometrie originali e includono `routing_node_id`, `connector_distance_m`, `connector_time_s`, `routing_x`, `routing_y`, `is_virtual` e `routing_component_id`. Le coordinate del nodo di instradamento rappresentano il punto di accesso alla rete, non la posizione del punto originale. I file GraphML possono essere ricaricati per le analisi successive senza ricostruire la rete o i nodi virtuali. Gli attributi numerici e booleani personalizzati devono essere interpretati appropriatamente durante il caricamento.

### 10.2 Dataset tabellari

Cartella: `outputs/tables/`. I file CSV sono scritti in UTF-8 senza arrotondare i valori numerici in fase di esportazione.

| File | Righe | Colonne |
|---|---:|---:|
| `accessibility_network.csv` | 6.402 | 9 |
| `accessibility_nearest_node.csv` | 6.402 | 9 |
| `snapping_sensitivity_comparison.csv` | 6.402 | 19 |
| `snapping_sensitivity_categories.csv` | 6 | 11 |
| `snapping_sensitivity_transitions.csv` | 4 | 5 |
| `snapping_sensitivity_scores.csv` | 1.067 | 5 |

### 10.3 Validazione delle esportazioni

Il notebook ricarica entrambi i file GraphML (14 controlli), i quattro layer GeoPackage (11 controlli) ed entrambe le tabelle CSV di accessibilità a nove colonne (due controlli di uguaglianza delle tabelle complete entro la tolleranza numerica). I 27 controlli finali sono superati nell'esecuzione registrata. Gli altri quattro CSV dell'analisi di sensibilità sono esportati e ne vengono riportate le dimensioni tabellari e quelle dei file; non sono confrontati indipendentemente dopo il ricaricamento in questo notebook. Le verifiche delle esportazioni spaziali riguardano il numero di elementi, gli identificativi, la popolazione, la validità geometrica, il CRS e i riferimenti ai nodi di instradamento, non l'uguaglianza esaustiva degli attributi.

## 11. Limitazioni

- Entrambi i metodi di aggancio utilizzano connettori in linea retta. Non dimostrano che una persona possa accedere legalmente o fisicamente alla rete nella posizione selezionata o attraversare eventuali ostacoli interposti.
- I punti rappresentativi delle sezioni censuarie non descrivono la distribuzione della popolazione a livello di singole famiglie. Alcuni punti dei servizi sono posizioni rappresentative anziché ingressi verificati.
- La velocità pedonale costante non considera pendenze, ritardi agli attraversamenti, condizioni delle superfici e differenze di mobilità.
- La completezza della rete OpenStreetMap, i tag relativi all'accesso pedonale e la disponibilità dei servizi non sono verificati indipendentemente. Le componenti disconnesse possono riflettere restrizioni effettive oppure omissioni nei dati.
- Il buffer di 1.000 m dell'area di studio mitiga gli effetti di bordo per la soglia adottata; le distanze superiori sono condizionate dal grafo e dalle destinazioni acquisiti. Non è garantita l'identificazione del servizio più vicino su scala globale.
- I costi degli archi originali OSMnx sono ripartiti utilizzando frazioni geometriche proiettate. Ciò conserva i costi degli archi, ma presuppone che il costo di percorrenza sia proporzionale lungo ciascun arco semplificato.
- La corrispondenza tra archi è verificata per la rete attuale. Archi più vicini o destinazioni a pari costo possono avere più candidati validi; un diverso ordinamento dei dati di ingresso o una diversa versione del software possono modificare l'identità selezionata in caso di parità.
- I dati demografici ISTAT si riferiscono al 2021. L'elaborazione dei servizi e della rete OSM avviene successivamente; la data esatta dello snapshot OSM presente nella cache non è determinata indipendentemente.
- L'uguale ponderazione delle categorie e la soglia di priorità con punteggio da 0 a 2, adottata nella valutazione successiva, sono scelte metodologiche specifiche del progetto.

## 12. Riproducibilità e sviluppi successivi

L'esecuzione registrata del notebook reticolare utilizza Python 3.12.10 nell'ambiente di sviluppo originario. Nelle altre attività di sviluppo del progetto è stato utilizzato anche Python 3.14.5, con verifica delle dipendenze installate mediante `pip check`. La presenza di ambienti differenti non implica di per sé un'incompatibilità, ma la compatibilità dell'intera pipeline tra le due versioni richiede una verifica di esecuzione specifica; `pip check` non costituisce tale verifica.

I dati di ingresso devono essere disponibili nei percorsi condivisi della repository. Per ricostruire e validare gli output del notebook 05, è necessario eseguire le celle in sequenza a partire da un kernel pulito. I notebook successivi utilizzano il grafo di instradamento e i layer di accesso esportati, anziché ripetere la costruzione dei nodi virtuali.

Le elaborazioni demografiche, le classi di accessibilità e le isocrone reticolari sono state completate nel notebook `06_network_accessibility_assessment.ipynb` (documentazione: `10_network_accessibility.md`). Il confronto con il riferimento euclideo è stato completato nel notebook `07_accessibility_comparison.ipynb` (documentazione: `09_accessibility_comparison.md`). L'analisi di localizzazione e allocazione dei servizi è stata completata nel notebook `08_location_allocation.ipynb` (documentazione: [11_location_allocation.md](11_location_allocation.md)). L'analisi di sensibilità della velocità pedonale è stata completata nel notebook `09_walking_speed_sensitivity.ipynb` (documentazione: [12_walking_speed_sensitivity.md](12_walking_speed_sensitivity.md)). Tali elaborazioni sono esterne al perimetro del notebook 05.

## 13. Fonti dei dati

- ISTAT — dati demografici e territoriali del censimento 2021.
- Contributori di OpenStreetMap — rete pedonale, localizzazione dei servizi e ingressi mappati.
- Progetto Urban15-Salerno — rete validata, origini e destinazioni condivise e modelli di accessibilità derivati.

Attribuzione dei dati OpenStreetMap: © OpenStreetMap contributors.
