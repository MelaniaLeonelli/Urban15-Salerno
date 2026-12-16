# Urban15-Salerno — Analisi di sensibilità della velocità pedonale

## 1. Obiettivi e ambito

Il notebook `notebooks/09_walking_speed_sensitivity.ipynb` valuta la dipendenza dell'accessibilità pedonale dalle ipotesi di velocità adottate nel modello Urban15-Salerno. Vengono confrontati tre scenari teorici (3, 4 e 5 km/h), mantenendo invariati la soglia temporale, le origini demografiche, la rete, le destinazioni esistenti, le categorie e i relativi pesi.

L'analisi integra i notebook 05, 06 e 07, distingue le criticità persistenti da quelle sensibili alla velocità e verifica la robustezza delle principali tendenze rispetto al limite geometrico dell'area di studio. Non vengono ricalcolate le localizzazioni ottime del notebook 08 né simulate variazioni individuali delle capacità motorie.

## 2. Dati di ingresso e parametri

| Dataset | Percorso relativo | Record |
|---|---|---:|
| Accessibilità reticolare di riferimento | `outputs/tables/accessibility_network.csv` | 6.402 |
| Origini demografiche | `data/processed/origins.gpkg` | 1.067 |
| Confine comunale | `data/processed/salerno_boundary.gpkg` | 1 |
| Area di studio estesa | `data/processed/study_area_buffer1000.gpkg` | 1 |
| Sezioni censuarie ISTAT 2021 | `data/processed/census_areas.gpkg` | 1.378 |

I dati spaziali utilizzano WGS 84 / UTM zone 33N (EPSG:32633). La popolazione totale ISTAT è 128.136 residenti, dei quali 128.107 associati alle 1.067 origini valutate. Si escludono dagli indicatori le 310 sezioni non abitate e la sezione fittizia `651168888888`, contenente 29 residenti non localizzabili. Il buffer nominale è di 1.000 m.

| Velocità (km/h) | Velocità (m/s) | Distanza in 15 min (m) | Fattore temporale rispetto a 4 km/h |
|---:|---:|---:|---:|
| 3 | 0,833333 | 750 | 4/3 |
| 4 | 1,111111 | 1.000 | 1 |
| 5 | 1,388889 | 1.250 | 4/5 |

La soglia è inclusiva (900 s). Le sei categorie equiponderate sono `supermarkets`, `pharmacies`, `schools`, `green_areas`, `public_transport`, `sports`. Le sezioni prioritarie hanno score ≤ 2 su 6.

## 3. Ricalcolo dei tempi e raggiungibilità

Sia $d_{ic}$ la distanza minima reticolare complessiva dall'origine $i$ alla categoria $c$, inclusi i collegamenti di accesso delle origini e delle destinazioni. Per una velocità uniforme positiva $v$ (km/h), il tempo in secondi è:

$$t_{ic}(v)=\frac{d_{ic}}{v/3.6}=t_{ic}(4)\frac{4}{v}.$$

La moltiplicazione di tutti i costi per una stessa costante positiva preserva l'ordinamento dei percorsi e l'insieme dei minimizzatori sulla rete fissa. Non occorre rieseguire Dijkstra. Gli identificativi dei servizi e delle destinazioni selezionati nello scenario originale vengono conservati; eventuali percorsi a pari costo restano equivalenti.

L'indicatore `reachable_15min` è vero per percorsi validi con tempo ≤ 900 s, falso per tempi superiori e per assenza di percorso. I casi `not_evaluable` manterrebbero un valore mancante; non sono presenti nel dataset analizzato. I 17 casi `unreachable` restano tali in tutti gli scenari, perché la velocità non modifica la connettività della rete. Le distanze oltre soglia sono relative alla rete e ai servizi disponibili, non necessariamente minimi su una rete territoriale più ampia.

| Velocità (km/h) | Reachable | Beyond threshold | Unreachable | Not evaluable | Totale |
|---:|---:|---:|---:|---:|---:|
| 3 | 4.349 | 2.036 | 17 | 0 | 6.402 |
| 4 | 5.058 | 1.327 | 17 | 0 | 6.402 |
| 5 | 5.380 | 1.005 | 17 | 0 | 6.402 |

La tabella lunga comprende 19.206 combinazioni origine-categoria-velocità, con chiave composta (`section_id`, `category`, `walking_speed_kmh`). L'incremento è di 709 combinazioni raggiungibili da 3 a 4 km/h e di 322 da 4 a 5 km/h. Questi conteggi non sono residenti distinti.

## 4. Limite territoriale e sottoinsiemi

Il notebook unisce le geometrie dell'area di studio con `union_all()`, verifica l'inclusione delle origini nel territorio comunale e nell'area di studio tramite `covered_by()` e misura la distanza euclidea minima delle origini dal limite dell'area estesa tramite `distance()`.

Indicando con $B$ l'area di studio e con $o_i$ l'origine, si calcola $b_i=d(o_i,\partial B)$. La potenziale esposizione si verifica quando $b_i < 900\,v/3.6$. Per il confronto su un campione comune, si definiscono `interior` ($b_i\geq1250$ m) e `potentially_exposed` ($b_i<1250$ m).

La distanza minima osservata è 1.041,9442 m e la massima 3.543,4534 m. Nessuna origine è esposta a 3 o 4 km/h secondo questo criterio; a 5 km/h si ottiene:

| Gruppo | Origini | Popolazione | Quota popolazione (%) |
|---|---:|---:|---:|
| `interior` | 913 | 115.224 | 89,9436 |
| `potentially_exposed` | 154 | 12.883 | 10,0564 |
| Totale | 1.067 | 128.107 | 100 |

Una distanza dal limite almeno pari al raggio teorico esclude l'esigenza geometrica di uscire dall'area per un percorso entro soglia, nel modello metrico adottato. Non garantisce la completezza dei dati OSM né degli accessi. La potenziale esposizione non dimostra l'esistenza di servizi o cammini mancanti. Il buffer non viene ampliato: l'analisi globale a 5 km/h è condizionata alla rete e ai servizi acquisiti.

## 5. Copertura demografica per categoria

Sia $r_{ic}(v)$ l'indicatore binario di raggiungibilità e $P_i$ la popolazione dell'origine. La copertura percentuale di una categoria è $C_c(v)=100\sum_i P_i r_{ic}(v)/\sum_i P_i$. La popolazione viene conteggiata una sola volta per categoria e velocità; non si sommano le popolazioni delle sei categorie per ottenere residenti distinti.

| Categoria | Residenti 3 km/h | Residenti 4 km/h | Residenti 5 km/h | Copertura 3 (%) | Copertura 4 (%) | Copertura 5 (%) | Guadagno 3–5 (pp) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Supermercati | 87.386 | 100.980 | 107.508 | 68,21 | 78,82 | 83,92 | 15,71 |
| Farmacie | 80.414 | 95.364 | 103.597 | 62,77 | 74,44 | 80,87 | 18,10 |
| Scuole | 65.330 | 81.222 | 93.219 | 51,00 | 63,40 | 72,77 | 21,77 |
| Aree verdi | 92.218 | 105.869 | 112.840 | 71,99 | 82,64 | 88,08 | 16,10 |
| Trasporto pubblico | 88.801 | 104.832 | 110.235 | 69,32 | 81,83 | 86,05 | 16,73 |
| Sport | 96.544 | 113.872 | 117.256 | 75,36 | 88,89 | 91,53 | 16,17 |

Le differenze sono punti percentuali (pp), calcolate prima dell'arrotondamento. Le scuole rimangono la categoria meno accessibile; scuole e farmacie presentano i maggiori incrementi tra gli estremi. Gli incrementi di residenti serviti per queste due categorie sono rispettivamente 27.889 e 23.183. Sono risultati di accessibilità ai servizi esistenti, non benefici di nuove strutture.

## 6. Indice composito, classi e distribuzioni

Per ogni origine si calcola lo score $S_i(v)=\sum_c r_{ic}(v)$ e l'indice percentuale $I_i(v)=100S_i(v)/6$. L'indice medio ponderato $I_w(v)=\sum_i P_i I_i(v)/\sum_i P_i$ coincide con la media delle sei coperture per categoria, dato che i pesi sono uguali e tutte le combinazioni sono valutabili. L'indice non ponderato è la media semplice degli indici per origine.

| Indicatore | 3 km/h | 4 km/h | 5 km/h |
|---|---:|---:|---:|
| Score medio non ponderato | 4,075914 | 4,740394 | 5,042174 |
| Score medio ponderato | 3,986457 | 4,700282 | 5,032161 |
| Indice non ponderato (%) | 67,931896 | 79,006560 | 84,036239 |
| Indice ponderato (%) | 66,440944 | 78,338030 | 83,869344 |
| Sezioni prioritarie | 223 | 175 | 143 |
| Popolazione prioritaria | 29.122 | 21.246 | 15.884 |
| Popolazione prioritaria (%) | 22,732560 | 16,584574 | 12,399010 |
| Popolazione con score 6 | 34.002 | 67.147 | 84.626 |
| Popolazione con score 6 (%) | 26,541875 | 52,414778 | 66,058841 |

L'indice ponderato perde 11,897086 pp a 3 km/h rispetto al riferimento e guadagna 5,531314 pp a 5 km/h. Tra i due estremi aumenta di 17,4284 pp. Il beneficio osservato non è proporzionale alla velocità e non va estrapolato oltre gli scenari considerati.

| Classe | Score | Popolazione 3 km/h | Popolazione 4 km/h | Popolazione 5 km/h |
|---|---|---:|---:|---:|
| `absent` | 0 | 12.481 | 7.607 | 6.515 |
| `very_low` | 1–2 | 16.641 | 13.639 | 9.369 |
| `partial` | 3–4 | 27.815 | 13.365 | 9.352 |
| `high` | 5 | 37.168 | 26.349 | 18.245 |
| `full` | 6 | 34.002 | 67.147 | 84.626 |

La tabella `speed_section_scores.csv` contiene 3.201 righe, una per origine e velocità. Le sezioni non valutate non ricevono score 0.

## 7. Stabilità delle priorità e sensibilità dello score

La monotonicità del modello impone $S_i(3)\leq S_i(4)\leq S_i(5)$. Di conseguenza, aumentando la velocità non si può entrare nell'insieme prioritario se non se ne faceva già parte. I quattro profili possibili sono:

| Profilo | Origini | Popolazione | Quota (%) |
|---|---:|---:|---:|
| `always_priority` | 143 | 15.884 | 12,3990 |
| `priority_at_3_and_4` | 32 | 5.362 | 4,1856 |
| `priority_only_at_3` | 48 | 7.876 | 6,1480 |
| `never_priority` | 844 | 98.985 | 77,2674 |

Le criticità persistenti sono relative alle tre velocità e al sistema di servizi e rete considerato; non implicano un'impossibilità assoluta di miglioramento. Lo score gain è la differenza $S_i(5)-S_i(3)$, non una variazione del numero di singoli servizi.

| Categorie aggiuntive | Origini | Popolazione |
|---:|---:|---:|
| 0 | 437 | 50.731 |
| 1 | 365 | 43.005 |
| 2 | 161 | 20.275 |
| 3 | 85 | 9.166 |
| 4 | 10 | 2.788 |
| 5 | 5 | 1.095 |
| 6 | 4 | 1.047 |

In totale 630 origini, rappresentative di 77.376 residenti (60,3995%), cambiano score. Uno score invariato non distingue da solo condizioni di piena accessibilità e criticità persistente: per questo si affiancano mappe di gain e stabilità.

## 8. Robustezza territoriale

Gli indicatori vengono ricalcolati su `all_origins`, `interior` e `potentially_exposed`, con gruppi fissi e denominatori specifici. Le due componenti spaziali sono disgiunte e ricostruiscono esattamente i risultati globali mediante aggregazione ponderata.

| Gruppo | Indice 3 km/h (%) | Indice 4 km/h (%) | Indice 5 km/h (%) | Guadagno 3–5 (pp) |
|---|---:|---:|---:|---:|
| Tutte le origini | 66,4409 | 78,3380 | 83,8693 | 17,4284 |
| Interne | 65,6436 | 77,1144 | 82,6273 | 16,9837 |
| Potenzialmente esposte | 73,5724 | 89,2817 | 94,9779 | 21,4055 |

| Gruppo | Residenti prioritari 3 km/h | Residenti prioritari 4 km/h | Residenti prioritari 5 km/h |
|---|---:|---:|---:|
| Interne | 27.443 | 20.623 | 15.702 |
| Potenzialmente esposte | 1.679 | 623 | 182 |

L'incremento complessivo e quello interno differiscono di circa 0,44 pp. Anche nelle origini interne le scuole (+21,37 pp) e le farmacie (+19,25 pp) sono le categorie più sensibili. Tra le 143 sezioni sempre prioritarie, 137 sono interne (15.702 residenti) e 6 potenzialmente esposte (182 residenti).

Le principali tendenze si mantengono nel sottoinsieme interno. Il confronto non costituisce una misura dell'errore effettivo dovuto al buffer: i gruppi possono differire per localizzazione e distribuzione dei servizi, indipendentemente dal troncamento. Un'eventuale quantificazione richiederebbe una nuova acquisizione su un'area più estesa e un confronto a rete e dati aggiornati.

## 9. Integrazione spaziale e modello logico

L'associazione ai dati geografici usa `section_id`, normalizzando in memoria gli attributi ISTAT `SEZ21_ID` e `POP21` in `section_id` e `population`. I dati originali non vengono riscritti dal notebook. I due GeoPackage hanno struttura wide: una geometria per sezione, con attributi per tutti gli scenari.

| Layer (stesso nome del file senza estensione) | Geometria | Record | Chiave |
|---|---|---:|---|
| `speed_sensitivity_origins` | Point | 1.067 | `section_id` |
| `speed_sensitivity_census` | Polygon/MultiPolygon | 1.378 | `section_id` |

Entrambi sono in EPSG:32633. La relazione con la sezione censuaria è 1:1 per il layer poligonale e 0:1 per le origini (solo sezioni valutate). Non vengono create nuove entità di servizio o nuovi archi. Nel modello logico si può rappresentare il risultato dettagliato come relazione derivata con chiave composta (`section_id`, `category`, `walking_speed_kmh`), mentre la relazione degli score ha chiave (`section_id`, `walking_speed_kmh`). I layer wide sono viste/dataset derivati a fini analitici e cartografici, non nuove acquisizioni.

### 9.1 Dizionario sintetico degli attributi spaziali

| Attributo | Significato / dominio |
|---|---|
| `section_id` | Identificativo ISTAT testuale, univoco nel layer |
| `population` | Residenti della sezione |
| `boundary_distance_m` | Distanza minima dell'origine dal limite dell'area di studio, in m |
| `safe_at_5kmh` | 1 se distanza ≥ 1.250 m, 0 altrimenti; NULL se non valutata |
| `buffer_group` | `interior`, `potentially_exposed`, `not_evaluated` (ultimo solo nei poligoni) |
| `score_3kmh`, `score_4kmh`, `score_5kmh` | Numero di categorie raggiungibili, intero 0–6 |
| `index_3kmh_pct`, `index_4kmh_pct`, `index_5kmh_pct` | Indici normalizzati 0–100 |
| `class_3kmh`, `class_4kmh`, `class_5kmh` | Cinque classi di accessibilità; `not_evaluated` per le escluse |
| `priority_3kmh`, `priority_4kmh`, `priority_5kmh` | Flag 0/1 della condizione score ≤ 2 |
| `score_gain_3_to_4`, `score_gain_4_to_5`, `score_gain_3_to_5` | Incremento di categorie raggiungibili, intero non negativo |
| `index_gain_3_to_5_pp` | Incremento dell'indice in punti percentuali |
| `priority_stability` | Quattro profili definiti nella sezione 7; `not_evaluated` per le escluse |
| `gain_class` | Versione testuale dello score gain 3–5, utile per simbologia categorizzata |
| `is_fictitious` | Solo censimento: 1 per la sezione fittizia, 0 altrimenti |
| `is_evaluated` | Solo censimento: 1 se esiste un risultato, 0 altrimenti |
| `evaluation_group` | Solo censimento: `evaluated`, `uninhabited`, `fictitious` |
| `geometry` | Geometria puntuale dell'origine o poligonale della sezione |

Il layer delle origini mantiene anche gli attributi originali di `origins.gpkg`. Nel censimento le 311 sezioni escluse conservano valori numerici di accessibilità NULL, non zero; le classi testuali sono `not_evaluated`. Il dataset poligonale conserva 128.136 residenti, mentre il puntuale ne rappresenta 128.107.

## 10. Output e cartografia

### 10.1 Tabelle CSV (`outputs/tables/`)

| File | Righe | Contenuto |
|---|---:|---|
| `speed_parameters.csv` | 3 | Parametri di velocità e distanza |
| `speed_buffer_group_summary.csv` | 2 | Popolazione dei gruppi territoriali |
| `speed_buffer_exposure_summary.csv` | 3 | Esposizione per velocità |
| `speed_status_summary.csv` | 3 | Conteggi degli stati di raggiungibilità |
| `speed_accessibility.csv` | 19.206 | Risultati origine-categoria-velocità |
| `speed_category_coverage.csv` | 18 | Copertura demografica e popolazione non servita |
| `speed_category_comparison.csv` | 6 | Coperture comparative e differenze in pp |
| `speed_population_comparison.csv` | 6 | Residenti serviti e incrementi per categoria |
| `speed_section_scores.csv` | 3.201 | Score, indice, classe e priorità per origine e velocità |
| `speed_index_summary.csv` | 3 | Indici e indicatori complessivi |
| `speed_score_distribution.csv` | 21 | Distribuzione dei sette score |
| `speed_class_distribution.csv` | 15 | Distribuzione delle cinque classi |
| `speed_priority_stability.csv` | 4 | Profili di stabilità |
| `speed_gain_distribution.csv` | 7 | Distribuzione degli incrementi di score |
| `speed_origin_sensitivity.csv` | 1.067 | Indicatori wide per origine |
| `speed_robustness_index.csv` | 9 | Indicatori per gruppo e velocità |
| `speed_robustness_category.csv` | 54 | Copertura per gruppo, categoria e velocità |
| `speed_robustness_comparison.csv` | 3 | Confronto degli indici dei gruppi |

### 10.2 Dataset e figure Python

I GeoPackage sono in `data/processed/`: `speed_sensitivity_origins.gpkg`, `speed_sensitivity_census.gpkg`.

I grafici in `outputs/charts/`, ciascuno in PNG e PDF, sono `speed_category_coverage`, `speed_accessibility_impact`, `speed_priority_stability`, `speed_buffer_robustness`. Le mappe in `outputs/maps/`, anch'esse in entrambi i formati, sono `speed_accessibility_classes` e `speed_spatial_sensitivity`. I PNG sono esportati a 300 dpi. Si ottengono complessivamente 32 file Python (18 CSV, 2 GeoPackage, 8 grafici, 4 mappe).

### 10.3 Progetto QGIS

Il progetto `qgis/walking_speed_sensitivity.qgz` utilizza il confine comunale e sei rappresentazioni categorizzate dello stesso layer censuario, con filtro `"is_fictitious" = 0`. Il filtro lascia 1.377 geometrie, incluse le sezioni non abitate come `Not evaluated`. Le mappe sono confrontabili per scala ed estensione previste uguali; i colori dei tematismi riprendono quelli delle figure Python.

| Layout | Attributi tematizzati | File in `outputs/maps/` (PDF e PNG) |
|---|---|---|
| `01 - Accessibility by Walking Speed` | `class_3kmh`, `class_4kmh`, `class_5kmh` | `qgis_speed_accessibility_classes` |
| `02 - Spatial Sensitivity` | `priority_stability`, `gain_class`, `buffer_group` | `qgis_speed_spatial_sensitivity` |

Entrambi i PDF sono stati verificati visivamente dopo l'esportazione: una pagina A3 orizzontale, legende leggibili, scala grafica, nord, fonti ISTAT 2021 e OpenStreetMap, CRS e note metodologiche. Le classi censuarie descrivono le origini rappresentative, non tutta la superficie dei poligoni.

## 11. Validazione e riproducibilità

| Blocco di validazione | Controlli superati |
|---|---:|
| Dati di riferimento | 28/28 |
| Scenari di velocità | 18/18 |
| Indicatori aggregati | 34/34 |
| Integrazione spaziale | 20/20 |
| Esportazioni Python | 60/60 |
| Totale | 160/160 |

I controlli verificano chiavi, completezza, popolazione, CRS, geometrie, coerenza distanza-tempo, monotonicità, riproduzione esatta dei conteggi dello scenario a 4 km/h, corrispondenza tra indici e coperture, distribuzioni, profili e ricostruzione delle statistiche globali dai gruppi. Le esportazioni vengono rilette e confrontate con i dati in memoria; sono verificati anche integrità PNG e firma PDF (quest'ultima non equivale a una verifica completa del contenuto). I controlli delle esportazioni comprendono 36 verifiche CSV, 12 GeoPackage, 6 PNG e 6 PDF.

Durante lo sviluppo è stata risolta una differenza di rappresentazione dei valori mancanti degli interi nullable (`pd.NA` rispetto a `NaN` dopo lettura GeoPackage). La correzione verifica prima l'identità delle maschere dei mancanti, poi riconverte gli attributi `Int64` e confronta i valori, senza sostituire i NULL con zero. È stata inoltre corretta la spaziatura della seconda figura cartografica Python.

Per riprodurre le elaborazioni utilizzare la repository clonata (il rilevamento della root richiede `.git`), l'ambiente `.venv` e le dipendenze condivise. Ambiente utilizzato: Python 3.12.10, NumPy 2.5.5, Pandas 3.1.2, GeoPandas 1.2.0; QGIS 3.44.15-Solothurn per le carte. Eseguire i notebook a monte o disporre dei relativi output. Chiudere QGIS prima di rieseguire il notebook per evitare blocchi sui GeoPackage. Dopo eventuali variazioni dei dati verificare anche la corrispondenza dei layout e delle esportazioni QGIS. I risultati qui documentati si riferiscono all'esecuzione validata durante lo sviluppo.

## 12. Limiti e conclusioni

Il modello assume velocità uniformi e non tiene conto di pendenza, barriere, condizioni temporanee, capacità motorie individuali, qualità dei marciapiedi, orari o capacità dei servizi. Le origini rappresentative delle sezioni sono approssimazioni spaziali della distribuzione residenziale. Anche la disponibilità e la completezza dei servizi OSM costituiscono ipotesi del modello. Lo scenario a 5 km/h risente potenzialmente dell'estensione finita dei dati acquisiti; l'analisi interna attenua questa specifica criticità metodologica, senza misurare gli eventuali dati mancanti.

L'indice ponderato aumenta da 66,44% a 83,87% tra 3 e 5 km/h; tuttavia 143 sezioni rimangono prioritarie. Le principali tendenze si mantengono nel sottoinsieme interno e confermano l'interesse per scuole e farmacie già emerso dai notebook precedenti. La sensibilità dell'accessibilità ai servizi esistenti non dimostra che le localizzazioni MCLP rimangano ottime a velocità diverse: per verificarlo occorrerebbe ricostruire la matrice di copertura e risolvere nuovamente il problema di ottimizzazione.

L'analisi completa il percorso di Urban15-Salerno, integrando prossimità, analisi reticolare, indicatori demografici, supporto alle decisioni e verifica di sensibilità. I risultati sono strumenti di approfondimento territoriale, non prescrizioni urbanistiche né misure osservate dell'accessibilità individuale.
