# Urban15-Salerno — Valutazione dell'accessibilità pedonale reticolare

## 1. Descrizione e obiettivi

Questa fase del progetto valuta l'accessibilità pedonale potenziale ai servizi essenziali del Comune di Salerno secondo il paradigma della città dei 15 minuti. L'analisi integra i risultati del routing sulla rete OpenStreetMap con i dati territoriali e demografici ISTAT 2021.

L'implementazione è contenuta in `notebooks/06_network_accessibility_assessment.ipynb`. Il notebook riutilizza il modello reticolare principale del notebook 05, basato sul *nearest-edge snapping* e sull'introduzione di nodi virtuali, senza ricostruire il grafo né acquisire nuovamente i dati OSM.

Gli obiettivi sono:

- quantificare la copertura demografica per categoria di servizio;
- costruire un indice composito di accessibilità per sezione censuaria;
- identificare le sezioni prioritarie e i relativi deficit di servizio;
- integrare gli indicatori con le geometrie censuarie;
- produrre isocrone reticolari cumulative a 5, 10 e 15 minuti;
- esportare dati, statistiche e carte tematiche riproducibili per il confronto e la successiva localizzazione-allocazione dei servizi.

## 2. Dataset di input e parametri condivisi

I percorsi sono relativi alla radice della repository.

| Dataset | Contenuto e funzione |
|---|---|
| `outputs/tables/accessibility_network.csv` | 6.402 risultati origine-categoria del modello reticolare principale |
| `data/processed/population.csv` | Riferimento demografico delle 1.378 sezioni censuarie |
| `data/processed/census_areas.gpkg` | Geometrie delle sezioni censuarie |
| `data/processed/network/routing_access_points.gpkg` | Layer `origins_routing` e `destinations_routing`, con geometrie originali e associazioni alla rete |
| `data/processed/network/pedestrian_routing_network.graphml` | Grafo orientato di routing con nodi virtuali |
| `data/processed/salerno_boundary.gpkg` | Confine comunale ISTAT |
| `data/processed/study_area_buffer1000.gpkg` | Area di studio estesa mediante buffer di 1.000 m |

La rete e le destinazioni sono considerate nell'area di studio estesa, per limitare gli effetti del confine amministrativo. Gli indicatori demografici riguardano invece le origini interne al Comune di Salerno.

| Parametro | Valore |
|---|---|
| Sistema di riferimento | WGS 84 / UTM zone 33N — EPSG:32633 |
| Velocità pedonale | 4 km/h = 4/3,6 m/s |
| Soglia principale | 900 s (15 minuti), inclusiva |
| Distanza equivalente alla soglia | 1.000 m |
| Soglie delle isocrone | 300, 600 e 900 s |
| Categorie di servizio | 6 |
| Peso di ciascuna categoria | 1/6 |
| Accesso alla rete | Nearest-edge snapping con nodi virtuali |
| Costo del percorso origine-destinazione | Tempo sulla rete + costi dei due connettori |

Le categorie condivise con il modello euclideo sono `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport` e `sports`. Le 397 destinazioni corrispondono a 370 servizi distinti: un servizio può possedere più punti di accesso.

Per la provenienza dei dati e la costruzione del modello di routing si rimanda a [04_population_origins.md](04_population_origins.md), [05_osm_services.md](05_osm_services.md) e [07_network_analysis.md](07_network_analysis.md).

## 3. Riferimento demografico e validazione degli input

| Stato | Sezioni censuarie | Residenti | % popolazione comunale |
|---|---:|---:|---:|
| Valutate | 1.067 | 128.107 | 99,9774 |
| Disabitate | 310 | 0 | 0,0000 |
| Non localizzabili | 1 | 29 | 0,0226 |
| Totale | 1.378 | 128.136 | 100,0000 |

Ogni sezione abitata e localizzabile è rappresentata da un punto interno associato alla sua popolazione. I 29 residenti della sezione fittizia sono mantenuti nel riferimento demografico comunale, ma esclusi dalle elaborazioni spaziali e dagli indicatori di accessibilità. Non sono classificati come popolazione non servita.

I 22 controlli iniziali verificano numerosità, identificativi, corrispondenza delle sezioni e delle origini, popolazione, categorie, combinazioni origine-categoria, CRS e validità delle geometrie. Tutti risultano superati nell'esecuzione registrata.

## 4. Accessibilità demografica per categoria

### 4.1 Stati di valutazione

Il notebook aggrega i risultati già calcolati nel notebook 05. La chiave della tabella di accessibilità è la coppia `section_id`, `category`.

| `evaluation_status` | Significato | Combinazioni |
|---|---|---:|
| `reachable` | Percorso modellato con `min_time_s` <= 900 | 5.058 |
| `beyond_threshold` | Percorso modellato con `min_time_s` > 900 | 1.327 |
| `unreachable` | Nessun percorso verso una destinazione della categoria nel grafo | 17 |
| `not_evaluable` | Informazioni insufficienti per una valutazione | 0 |
| Totale | 1.067 origini × 6 categorie | 6.402 |

I primi due stati hanno tempi e distanze finiti. Per `unreachable` il risultato booleano `reachable_15min` è falso, mentre tempi, distanze e identificativi della destinazione sono mancanti. Per `not_evaluable` il risultato di accessibilità rimane mancante, non falso.

Le 17 combinazioni irraggiungibili interessano tre origini, rappresentative di 199 residenti; due di tali origini, con 190 residenti, non hanno percorsi verso alcuna delle sei categorie. Si tratta di condizioni di connettività del modello, non di isolamento reale accertato.

### 4.2 Copertura e popolazione non servita

Per una categoria c, la popolazione servita è la somma delle popolazioni delle origini raggiungibili entro soglia. La percentuale è calcolata sui 128.107 residenti localizzabili. La popolazione non servita entro soglia comprende i residenti associati agli stati `beyond_threshold` e `unreachable`; eventuali casi non valutabili sono mantenuti separati.

| Categoria | Origini servite | Residenti serviti | Oltre soglia | Irraggiungibili | Residenti non serviti | Copertura (%) |
|---|---:|---:|---:|---:|---:|---:|
| Supermercati | 837 | 100.980 | 26.928 | 199 | 27.127 | 78,8247 |
| Farmacie | 835 | 95.364 | 32.544 | 199 | 32.743 | 74,4409 |
| Scuole | 677 | 81.222 | 46.686 | 199 | 46.885 | 63,4017 |
| Aree verdi | 885 | 105.869 | 22.048 | 190 | 22.238 | 82,6411 |
| Trasporto pubblico | 899 | 104.832 | 23.076 | 199 | 23.275 | 81,8316 |
| Sport | 925 | 113.872 | 14.036 | 199 | 14.235 | 88,8882 |

Gli impianti sportivi presentano la copertura demografica più elevata; le scuole quella più bassa. Le popolazioni delle diverse categorie non sono mutuamente esclusive: sommarle non restituisce il numero di persone distinte servite o non servite.

I 10 controlli della copertura verificano bilanci demografici, percentuali, completezza delle categorie e conservazione delle combinazioni raggiungibili. I valori sono inoltre confrontati con le aggregazioni nearest-edge del notebook 05.

## 5. Indice composito di accessibilità

### 5.1 Definizione

La tabella in formato lungo è trasformata in una matrice di 1.067 righe e 6 colonne, nella quale ogni cella vale 1 se la categoria è raggiungibile entro 15 minuti e 0 se non lo è. I valori mancanti sono mantenuti come tali. Nell'esecuzione corrente non sono presenti valori mancanti nella matrice delle origini valutate.

Indicando con A(i,c) l'indicatore binario dell'origine i per la categoria c, il punteggio S(i) e l'indice percentuale I(i) sono definiti come:

```text
S(i) = somma_c A(i,c)
I(i) = 100 × S(i) / 6
```

Il punteggio è compreso tra 0 e 6 e l'indice tra 0 e 100. Tutte le categorie hanno uguale peso. Se una categoria non è valutabile, il punteggio completo e l'indice non vengono determinati. Il numero di categorie mancanti nel senso di non raggiungibili entro soglia è memorizzato in `missing_categories` per le origini con punteggio completo.

Gli indicatori aggregati sono:

```text
Indice non ponderato = somma_i I(i) / numero di origini con indice valido
Indice ponderato = somma_i [population(i) × I(i)] / somma_i population(i)
```

Il secondo denominatore riguarda esclusivamente le origini con indice valido (128.107 residenti nell'esecuzione corrente).

| Indicatore | Valore |
|---|---:|
| Punteggio medio non ponderato | 4,740394 |
| Punteggio medio ponderato per la popolazione | 4,700282 |
| Indice non ponderato (%) | 79,006560 |
| Indice ponderato (%) | 78,338030 |

L'indice ponderato esprime la quota media delle sei categorie accessibili, pesata per popolazione: non rappresenta la percentuale di abitanti con accessibilità completa.

### 5.2 Distribuzione dei punteggi

| Punteggio | Origini | Residenti | % popolazione valutabile |
|---:|---:|---:|---:|
| 0 | 84 | 7.607 | 5,9380 |
| 1 | 52 | 7.687 | 6,0005 |
| 2 | 39 | 5.952 | 4,6461 |
| 3 | 35 | 5.539 | 4,3237 |
| 4 | 42 | 7.826 | 6,1090 |
| 5 | 235 | 26.349 | 20,5680 |
| 6 | 580 | 67.147 | 52,4148 |
| Totale | 1.067 | 128.107 | 100,0000 |

Lo score 0 significa che nessuna categoria è raggiungibile entro 15 minuti, non necessariamente che non esistano percorsi verso i servizi. Lo score 6 indica accessibilità completa rispetto alle sei categorie selezionate, non rispetto a ogni singolo servizio o a tutti i bisogni individuali.

### 5.3 Classificazione condivisa

| `accessibility_class` | Score | Origini | Residenti | Colore |
|---|---|---:|---:|---|
| No accessibility | 0 | 84 | 7.607 | `#A50026` |
| Very low accessibility | 1–2 | 91 | 13.639 | `#ED7547` |
| Partial accessibility | 3–4 | 77 | 13.365 | `#DFBA47` |
| High accessibility | 5 | 235 | 26.349 | `#91BD65` |
| Full accessibility | 6 | 580 | 67.147 | `#238443` |
| Not evaluated | NA | 0 tra le origini valutate | 0 | `#D9D9D9` |

Le 310 sezioni disabitate e la sezione fittizia sono classificate `Not evaluated` nel dataset censuario completo, senza assegnazione di uno score. Le classi sono definite a priori e condivise con il modello euclideo, non ricavate mediante quantili o intervalli statistici automatici.

I 10 controlli dell'indice composito verificano, tra l'altro, conservazione della popolazione e delle combinazioni raggiungibili, intervallo dei valori, normalizzazione e coerenza degli indici aggregati.

## 6. Sezioni prioritarie e deficit di servizio

Sono definite prioritarie le sezioni con score completo compreso tra 0 e 2, cioè con al massimo due delle sei categorie raggiungibili entro 15 minuti. L'attributo `priority_area` identifica tale condizione. Le sezioni non valutate non ricevono una classificazione di priorità.

| Indicatore | Risultato |
|---|---:|
| Sezioni prioritarie | 175 |
| Percentuale delle 1.067 sezioni valutate | 16,4011% |
| Residenti nelle sezioni prioritarie | 21.246 |
| Percentuale dei 128.107 residenti valutabili | 16,5846% |

I deficit nelle sezioni prioritarie sono calcolati per categoria, utilizzando come denominatore i 21.246 residenti di tali sezioni.

| Categoria | Sezioni prioritarie non servite | Residenti non serviti | % popolazione prioritaria |
|---|---:|---:|---:|
| Farmacie | 173 | 21.200 | 99,7835 |
| Scuole | 171 | 20.824 | 98,0137 |
| Supermercati | 160 | 18.844 | 88,6943 |
| Aree verdi | 157 | 18.228 | 85,7950 |
| Trasporto pubblico | 142 | 17.367 | 81,7424 |
| Sport | 117 | 11.422 | 53,7607 |

Nelle sezioni prioritarie, le carenze più diffuse riguardano farmacie e scuole. Questo risultato orienta la successiva definizione di scenari di intervento, ma non determina ancora la localizzazione ottimale dei servizi, né giustifica da solo l'apertura di nuove strutture. Le popolazioni non servite dalle diverse categorie possono sovrapporsi.

## 7. Integrazione spaziale degli indicatori

Gli indicatori sono associati ai poligoni censuari attraverso un *left attribute join* su `section_id`, con cardinalità uno-a-uno. Sono conservate tutte le 1.378 sezioni, utilizzando `population.csv` come riferimento per gli attributi demografici. Non è necessario uno spatial join, poiché l'associazione è già determinata dall'identificativo condiviso.

Il dataset `network_census_accessibility.gpkg` conserva le geometrie originali, il CRS EPSG:32633 e gli attributi demografici. Contiene inoltre le sei variabili di accessibilità, `evaluated_categories`, `accessibility_score`, `accessibility_index`, `missing_categories`, `accessibility_class`, `priority_area` e `section_status`.

`section_status` distingue `evaluated`, `uninhabited`, `non_localizable` e `not_evaluable`. I valori mancanti delle sezioni escluse non sono convertiti in zero. La sezione fittizia è mantenuta nel dataset per completezza demografica, ma esclusa dalle carte.

Il dataset `network_priority_sections.gpkg` contiene il sottoinsieme delle 175 sezioni prioritarie. I 14 controlli di integrazione spaziale verificano anche l'uguaglianza esatta delle geometrie prima e dopo il join.

L'osservazione delle carte evidenzia generalmente condizioni di maggiore accessibilità lungo la fascia urbana costiera e condizioni meno favorevoli nelle aree interne e periferiche. La dimensione dei poligoni non è proporzionale alla popolazione; il colore attribuito a una sezione rappresenta l'accessibilità della sua origine demografica, non quella di ogni posizione del poligono.

## 8. Isocrone pedonali reticolari

### 8.1 Grafo di routing e campi temporali

Il grafo caricato da GraphML è un `MultiDiGraph` con 7.995 nodi e 20.638 archi orientati, comprendente i 1.372 nodi virtuali introdotti nel notebook 05. Conserva 42 componenti debolmente connesse, 42 componenti fortemente connesse e 5 nodi isolati. I 10 controlli della rete ricaricata risultano superati.

Per ogni categoria c e per ogni nodo v, il tempo minimo T_c(v) verso un servizio è definito come:

```text
T_c(v) = min_j [ d_G(v, v_j) + connector_time_s(j) ]
```

Dove j identifica una destinazione della categoria c, v_j è il suo nodo di accesso e d_G è il costo minimo orientato di percorrenza del grafo.

Si utilizza una copia invertita del grafo, collegando una super-sorgente temporanea ai nodi di accesso delle destinazioni mediante archi pesati con il rispettivo tempo di connessione. Se più destinazioni della stessa categoria condividono un nodo, è sufficiente il minimo costo di connessione. Si applica quindi `nx.single_source_dijkstra_path_length`, senza memorizzare i percorsi o selezionare un identificativo di destinazione.

Questo procedimento calcola l'accessibilità **verso** i servizi, non la raggiungibilità a partire da essi. Il grafo originale non è modificato. Il connettore delle origini è escluso dai campi temporali sulla rete e viene aggiunto soltanto quando si valutano le origini demografiche.

La verifica rispetto a `accessibility_network.csv` comprende tutte le 6.402 combinazioni: 6.385 tempi finiti coincidono con errore massimo registrato di 0 s, le 17 combinazioni irraggiungibili coincidono e tutte le classificazioni a 15 minuti corrispondono.

### 8.2 Copertura demografica a soglie multiple

La copertura a 5, 10 e 15 minuti è ricavata dai tempi completi origine-destinazione, comprensivi di entrambi i connettori.

| Categoria | Residenti entro 5 min | % | Residenti entro 10 min | % | Residenti entro 15 min | % |
|---|---:|---:|---:|---:|---:|---:|
| Supermercati | 32.980 | 25,7441 | 82.191 | 64,1581 | 100.980 | 78,8247 |
| Farmacie | 31.989 | 24,9705 | 73.953 | 57,7275 | 95.364 | 74,4409 |
| Scuole | 14.923 | 11,6489 | 58.698 | 45,8195 | 81.222 | 63,4017 |
| Aree verdi | 36.564 | 28,5418 | 86.202 | 67,2891 | 105.869 | 82,6411 |
| Trasporto pubblico | 27.721 | 21,6389 | 79.643 | 62,1691 | 104.832 | 81,8316 |
| Sport | 33.972 | 26,5185 | 89.023 | 69,4911 | 113.872 | 88,8882 |

Le soglie sono cumulative. La copertura demografica non diminuisce all'aumentare del tempo e i risultati a 15 minuti coincidono con quelli della sezione 4. Le scuole presentano la copertura minore a tutte e tre le soglie.

### 8.3 Costruzione geometrica delle porzioni di arco

Per un arco orientato (u,v,key) con tempo di percorrenza w positivo e soglia temporale tau, la frazione raggiungibile lungo quella direzione è:

```text
r = max(0, min(1, (tau - T_c(v)) / w))
```

Se T_c(v) non è finito o il tempo residuo non è positivo, non viene esportato alcun segmento di lunghezza positiva. Il solo nodo finale può comunque soddisfare la soglia inclusiva. Se r = 1, l'arco è interamente utilizzabile in quella direzione entro la soglia; se 0 < r < 1, se ne estrae la porzione finale.

Le geometrie sono orientate da u verso v, verificando la corrispondenza degli estremi con i nodi del grafo. L'errore massimo degli estremi registrato è 0 m. Per i 52 archi ad anello, la coincidenza degli estremi non consente di verificare l'orientamento con questo criterio; si conserva l'ordine delle coordinate memorizzato.

Le porzioni lineari sono estratte mediante `shapely.ops.substring` con `normalized=True`, dall'ascissa relativa `1 - r` a 1. Il costo è ripartito proporzionalmente alla lunghezza geometrica lungo il segmento, mantenendo distinti la lunghezza geometrica proiettata e il valore `length` del modello di routing. Entrambe le direzioni di un arco bidirezionale sono trattate separatamente.

I cinque test sintetici verificano arco completo, arco parziale, soglia esatta sul nodo finale, costo oltre soglia e nodo irraggiungibile. Nel caso parziale di prova, con w = 500 s, T_c(v) = 700 s e tau = 900 s, viene estratto il 40% finale dell'arco, pari a 200 m su una linea di 500 m.

### 8.4 Dataset delle isocrone

Il dataset `network_isochrones.gpkg` contiene 18 combinazioni categoria-soglia, rappresentate da 182.833 record lineari complessivi. La chiave logica è composta da `category`, `threshold_min`, `edge_u`, `edge_v`, `edge_key`.

| Attributo | Significato |
|---|---|
| `category` | Categoria di destinazione |
| `threshold_min`, `threshold_s` | Soglia temporale cumulativa |
| `edge_u`, `edge_v`, `edge_key` | Identificativo dell'arco orientato del grafo di routing |
| `segment_type` | `full` oppure `partial` |
| `start_fraction`, `reachable_fraction` | Posizione iniziale normalizzata e frazione raggiungibile |
| `downstream_time_s` | Tempo minimo dal nodo finale verso un servizio |
| `segment_start_time_s` | Costo verso il servizio seguendo la direzione dell'arco, dalla posizione iniziale del segmento estratto |
| `modeled_length_m` | Lunghezza proporzionale secondo il costo metrico del modello |
| `geometry_length_m` | Lunghezza della geometria estratta nel CRS proiettato |
| `geometry` | LineString orientata |

`segment_start_time_s` rappresenta il costo attraverso la direzione considerata, non necessariamente il minimo tra tutte le direzioni disponibili in quella posizione. La geometria descrive le posizioni della rete dalle quali è possibile raggiungere un servizio rispettando la soglia, non una superficie continua accessibile.

| Categoria | Segmenti a 5 min | Segmenti a 10 min | Segmenti a 15 min | Totale |
|---|---:|---:|---:|---:|
| Supermercati | 4.354 | 10.141 | 13.799 | 28.294 |
| Farmacie | 4.927 | 10.764 | 13.643 | 29.334 |
| Scuole | 2.176 | 6.600 | 10.289 | 19.065 |
| Aree verdi | 7.455 | 13.197 | 15.915 | 36.567 |
| Trasporto pubblico | 5.728 | 12.580 | 15.872 | 34.180 |
| Sport | 5.481 | 13.026 | 16.886 | 35.393 |
| Totale | 30.121 | 66.308 | 86.404 | 182.833 |

I 16 controlli geometrici e temporali verificano, tra l'altro, unicità degli identificativi, completezza delle combinazioni, validità delle LineString, proporzionalità delle lunghezze, rispetto delle soglie e inclusione cumulativa delle porzioni di ogni arco orientato.

### 8.5 Copertura della rete orientata

La lunghezza totale modellata degli archi orientati della rete estesa è 1.488,0909 km. La percentuale di copertura reticolare è il rapporto tra la somma delle lunghezze modellate dei segmenti di una specifica categoria-soglia e tale lunghezza totale.

| Categoria | Copertura rete a 5 min (%) | 10 min (%) | 15 min (%) |
|---|---:|---:|---:|
| Supermercati | 9,5520 | 26,1532 | 39,0542 |
| Farmacie | 9,7223 | 25,3380 | 36,1609 |
| Scuole | 4,7583 | 16,8472 | 27,8080 |
| Aree verdi | 15,5398 | 34,8052 | 46,4861 |
| Trasporto pubblico | 13,0046 | 33,3261 | 47,5585 |
| Sport | 13,6713 | 36,7651 | 52,9269 |

La rete orientata può includere due volte la stessa strada fisica. Inoltre, gli stessi segmenti possono ricorrere in categorie e soglie differenti. La copertura reticolare non equivale a una percentuale di superficie comunale o di popolazione. Anche il conteggio dei nodi raggiungibili non costituisce un indicatore equivalente alla copertura demografica.

Non vengono generati poligoni di isocrona tramite buffer o interpolazione: questi richiederebbero ulteriori ipotesi sulla percorribilità delle superfici circostanti e potrebbero includere ostacoli o aree non accessibili.

## 9. Produzione cartografica in QGIS

Il progetto `qgis/network_accessibility.qgz` utilizza EPSG:32633 e percorsi relativi alla repository. I risultati Python sono riutilizzati senza ricalcolare gli indicatori. Le tre impaginazioni (*Print Layout*) utilizzano una simbologia coerente con le figure esplorative del notebook.

| Layout | Formato | Contenuto |
|---|---|---|
| `01 - Network Accessibility Classes` | A4 orizzontale | Classi di accessibilità delle 1.377 sezioni non fittizie, incluse le sezioni disabitate in grigio |
| `02 - Priority Areas` | A4 orizzontale | 175 sezioni prioritarie e relative origini demografiche, su sfondo censuario grigio |
| `03 - Pedestrian Network Isochrones` | A3 orizzontale | Sei pannelli, uno per categoria, con soglie a 5, 10 e 15 minuti, destinazioni e rete estesa |

### 9.1 Classi e aree prioritarie

Nel primo layout la simbologia categorizzata utilizza `accessibility_class` e la palette della sezione 5. Il filtro del layer censuario esclude la sezione fittizia (`"is_fictitious" = 0`). Nel secondo layout sono evidenziati gli score 0 e 1–2, utilizzando i dati già presenti in `network_priority_sections.gpkg`.

I punti delle sezioni prioritarie sono rappresentati a partire da `origins.gpkg`, mediante una regola QGIS che verifica la corrispondenza di `section_id` con il layer `Priority census sections`:

```sql
attribute(
    get_feature('Priority census sections', 'section_id', "section_id"),
    'section_id'
) IS NOT NULL
```

La regola individua 175 punti senza modificare il dataset originale delle 1.067 origini. Le prime due carte utilizzano la scala nominale 1:80.000.

### 9.2 Isocrone

La rete di sfondo deriva dal layer `edges` di `pedestrian_routing_network.gpkg`. Le destinazioni provengono da `destinations.gpkg` e sono filtrate per categoria, come le isocrone. Ogni pannello utilizza i layer della propria categoria e mantiene la stessa estensione, scala nominale 1:130.476 e rotazione 0°.

| Elemento | Colore | Ordine di disegno delle isocrone |
|---|---|---:|
| Entro 5 minuti | `#08519C` | 2 (ultimo) |
| Oltre 5 e fino a 10 minuti | `#4292C6` | 1 |
| Oltre 10 e fino a 15 minuti | `#9ECAE1` | 0 (primo) |
| Rete di sfondo | `#D9D9D9` | — |
| Destinazioni | `#202020` | — |

Le soglie sono cumulative nel dataset. I `Symbol levels` garantiscono che le soglie minori siano disegnate sopra quelle maggiori. Nelle sovrapposizioni geometriche di archi orientati, la carta mostra quindi la fascia più favorevole; il GeoPackage conserva distintamente le direzioni. Le linee grigie rappresentano le porzioni di rete non coperte entro 15 minuti nella rappresentazione cartografica.

I simboli dei punti rappresentano le posizioni originali delle destinazioni, non necessariamente i nodi di accesso virtuali. Le proprietà `Lock layers` e `Lock styles for layers` dei riquadri permettono di mantenere le configurazioni cartografiche specifiche. Ogni impaginazione include legenda, scala grafica, nord del reticolo UTM, fonti e nota metodologica. La risoluzione di esportazione prevista è 300 dpi.

## 10. Output

### 10.1 Dataset spaziali

Directory: `data/processed/`. I nomi dei layer corrispondono ai nomi dei file senza estensione.

| File | Record | Geometria | Dimensione registrata (MiB) |
|---|---:|---|---:|
| `network_census_accessibility.gpkg` | 1.378 | Poligonale | 1,102 |
| `network_priority_sections.gpkg` | 175 | Poligonale | 0,414 |
| `network_isochrones.gpkg` | 182.833 | LineString | 44,664 |

### 10.2 Tabelle statistiche

Directory: `outputs/tables/`. I CSV sono esportati in UTF-8 senza arrotondare i valori numerici prima del salvataggio.

| File | Righe | Colonne |
|---|---:|---:|
| `network_demographic_reference.csv` | 3 | 4 |
| `network_category_coverage.csv` | 6 | 13 |
| `network_section_scores.csv` | 1.067 | 16 |
| `network_score_distribution.csv` | 7 | 5 |
| `network_index_summary.csv` | 4 | 2 |
| `network_class_distribution.csv` | 6 | 5 |
| `network_priority_summary.csv` | 4 | 2 |
| `network_priority_deficits.csv` | 6 | 6 |
| `network_temporal_coverage.csv` | 18 | 6 |
| `network_isochrone_summary.csv` | 18 | 8 |

`accessibility_network.csv` resta il risultato origine-categoria prodotto nel notebook 05 e non viene sovrascritto dal notebook 06. Il file `network_section_scores.csv` fornisce invece gli indicatori aggregati per sezione, utilizzabili attraverso `section_id`.

### 10.3 Figure Python

Ogni nome base è esportato in `.png` e `.pdf`.

| Directory | Nome base |
|---|---|
| `outputs/charts/` | `network_demographic_coverage` |
| `outputs/charts/` | `network_score_distribution` |
| `outputs/charts/` | `network_temporal_coverage` |
| `outputs/maps/` | `network_accessibility_classes` |
| `outputs/maps/` | `network_priority_areas` |
| `outputs/maps/` | `network_isochrones` |

I 25 output Python (3 GeoPackage, 10 CSV, 6 PNG e 6 PDF) occupano complessivamente 61,097 MiB nell'esecuzione registrata. Le dimensioni possono variare tra esecuzioni e versioni delle librerie.

### 10.4 Elaborati QGIS

Il progetto QGIS e le esportazioni manuali sono separati dagli output generati automaticamente dal notebook. I nomi base delle carte impaginate, nella directory `outputs/maps/`, sono:

- `qgis_network_accessibility_classes`;
- `qgis_network_priority_areas`;
- `qgis_network_isochrones`.

I PDF sono gli elaborati per stampa e consultazione vettoriale; i corrispondenti PNG sono destinati a relazione e presentazione. Il prefisso `qgis_` evita sovrascritture durante la riesecuzione del notebook.

## 11. Validazione e riproducibilità

| Blocco di validazione | Esito registrato |
|---|---|
| Input demografici, spaziali e di accessibilità | 22/22 |
| Copertura demografica | 10/10 |
| Indice composito | 10/10 |
| Integrazione spaziale | 14/14 |
| Grafo ricaricato per le isocrone | 10/10 |
| Consistenza dei tempi e delle classificazioni con il notebook 05 | 6.402/6.402 combinazioni |
| Test sintetici di estrazione segmenti | 5/5 |
| Controlli geometrici e temporali delle isocrone | 16/16 |
| Rilettura GeoPackage | 21/21 |
| Rilettura CSV | 10/10 |

Sono stati inoltre superati i controlli sulla matrice di accessibilità, sulle sezioni prioritarie, sui deficit, sulla copertura temporale e sul riepilogo delle isocrone. I 31 controlli finali di esportazione comprendono l'uguaglianza delle geometrie e degli attributi dei GeoPackage e il confronto completo delle tabelle CSV. Per le figure il notebook verifica esistenza e dimensione non nulla; il controllo della resa cartografica è effettuato separatamente.

Per riprodurre le elaborazioni, utilizzare l'ambiente Python del progetto, verificare la disponibilità degli input ai percorsi condivisi ed eseguire il notebook 06 dall'inizio con un kernel pulito. Il notebook non richiede una nuova acquisizione OSM né la ricostruzione dei nodi virtuali. Su Windows è opportuno chiudere QGIS prima della riesecuzione, per evitare conflitti di accesso ai GeoPackage. Le impaginazioni e le esportazioni QGIS non sono rigenerate automaticamente dal notebook.

## 12. Limiti metodologici e sviluppi successivi

I risultati descrivono l'accessibilità potenziale nel modello adottato. In particolare:

- la velocità è costante e non considera pendenza, condizioni fisiche individuali, tempi di attesa o qualità degli attraversamenti;
- ogni origine è un punto rappresentativo della sezione, non la posizione di tutte le abitazioni;
- i connettori sono approssimazioni rettilinee, non percorsi pedonali verificati sul campo; possono attraversare ostacoli o aree non accessibili;
- qualità, completezza, connettività e attributi della rete OSM condizionano i percorsi; l'assenza di un percorso nel modello non dimostra l'impossibilità di raggiungere il servizio nella realtà;
- la selezione delle categorie e delle destinazioni non garantisce orari di apertura, accesso pubblico, disponibilità o capacità sufficiente dei servizi;
- il buffer di 1.000 m attenua gli effetti di bordo, ma i tempi oltre soglia sono riferiti alla rete e alle destinazioni disponibili, non necessariamente ai minimi globali;
- l'uguale peso delle sei categorie e la soglia di priorità 0–2 sono scelte metodologiche condivise, non misure universali dei bisogni della popolazione;
- le isocrone lineari non misurano la superficie accessibile; le statistiche di lunghezza riguardano archi orientati e non strade fisiche univoche;
- i 29 residenti non localizzabili sono esclusi dagli indicatori spaziali e mantenuti nel riferimento demografico comunale.

Il confronto sistematico tra accessibilità euclidea e reticolare è stato completato nel notebook `07_accessibility_comparison.ipynb`, utilizzando i due CSV origine-categoria e gli indicatori per sezione già esportati.

La fase di localizzazione e allocazione, completata nel notebook `08_location_allocation.ipynb`, utilizza il quadro dei deficit e delle priorità per valutare scenari di intervento mediante il modello MCLP.

L'analisi di sensibilità della velocità pedonale, completata nel notebook `09_walking_speed_sensitivity.ipynb`, approfondisce la stabilità delle criticità territoriali e la robustezza dei risultati rispetto al limite dell'area di studio.

L'identificazione delle aree prioritarie, considerata isolatamente, non costituisce una soluzione ottimizzata.

## 13. Fonti e documentazione collegata

- ISTAT, basi territoriali e popolazione censuaria 2021, come documentato nei dataset demografici e territoriali del progetto.
- © OpenStreetMap contributors — <https://www.openstreetmap.org/copyright>.
- [04_population_origins.md](04_population_origins.md): origini e riferimento demografico.
- [05_osm_services.md](05_osm_services.md): acquisizione, selezione e rappresentazione dei servizi.
- [06_euclidean_accessibility.md](06_euclidean_accessibility.md): modello euclideo e criteri condivisi.
- [07_network_analysis.md](07_network_analysis.md): grafo, nearest-edge snapping, Dijkstra e validazione del routing.
