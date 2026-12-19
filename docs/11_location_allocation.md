# Urban15-Salerno — Localizzazione e allocazione dei servizi

## 1. Obiettivi

Il notebook `notebooks/08_location_allocation.ipynb` sviluppa un modello di supporto alle decisioni per individuare localizzazioni teoriche di nuovi servizi nel Comune di Salerno. L'obiettivo è migliorare l'accessibilità pedonale rispetto alla situazione reticolare attuale, confrontando soluzioni di efficienza ed equità.

L'analisi si concentra su scuole (`schools`) e farmacie (`pharmacies`), le due categorie con la minore copertura demografica reticolare. Per ciascuna categoria vengono simulati 1, 2 e 3 nuovi servizi secondo due criteri di ottimizzazione, per un totale di 12 scenari indipendenti.

## 2. Dati di ingresso e parametri

| Dataset | Percorso relativo alla repository |
|---|---|
| Confine comunale ISTAT | `data/processed/salerno_boundary.gpkg` |
| Rete originale pesata | `data/processed/network/weighted_walking_network.graphml` |
| Rete aumentata per il routing | `data/processed/network/pedestrian_routing_network.graphml` |
| Agganci alla rete | `data/processed/network/routing_access_points.gpkg` |
| Origini demografiche | `data/processed/origins.gpkg` |
| Destinazioni esistenti | `data/processed/destinations.gpkg` |
| Accessibilità reticolare | `outputs/tables/accessibility_network.csv` |
| Punteggi del confronto | `outputs/tables/comparison_scores_by_origin.csv` |
| Origini prioritarie | `data/processed/comparison_network_priority_origins.gpkg` |
| Sezioni censuarie con accessibilità | `data/processed/network_census_accessibility.gpkg` |

Le elaborazioni riutilizzano i risultati dei notebook 05, 06 e 07 senza acquisire nuovamente i dati OSM e ISTAT.

| Parametro | Valore |
|---|---:|
| CRS | EPSG:32633 |
| Velocità pedonale | 4 km/h |
| Soglia inclusiva | 900 s |
| Distanza teorica percorribile | 1.000 m |
| Buffer di acquisizione della rete | 1.000 m |
| Origini valutabili | 1.067 |
| Popolazione valutabile | 128.107 |
| Origini prioritarie (punteggio ≤ 2 su 6) | 175 |
| Popolazione prioritaria | 21.246 |

La popolazione complessiva ISTAT è pari a 128.136 residenti. I 29 residenti della sezione fittizia non sono localizzabili; vengono conservati nei dataset territoriali ma esclusi dagli indicatori di accessibilità. Le 310 sezioni non abitate non costituiscono domanda demografica.

## 3. Generazione dei candidati e definizione della domanda

La rete originale estesa contiene 6.623 nodi e 17.894 archi diretti. La rete aumentata contiene 7.995 nodi e 20.638 archi diretti, con 1.372 nodi virtuali introdotti durante il Nearest-Edge Snapping.

I candidati sono i nodi originali della rete coperti dal confine comunale ISTAT, selezionati con `covered_by`. Si ottengono 5.561 candidati, escludendo 1.062 nodi esterni. Nessun candidato è isolato. I nodi virtuali non sono candidati, ma rimangono utilizzabili per il routing. Il costo del connettore di un nuovo servizio è assunto nullo poiché il candidato coincide con un nodo della rete.

La domanda incrementale comprende soltanto le origini non servite dalla categoria nella situazione iniziale, includendo sia `beyond_threshold` sia `unreachable`. La classificazione prioritaria viene mantenuta fissa durante l'ottimizzazione.

| Indicatore | Scuole | Farmacie |
|---|---:|---:|
| Residenti già serviti | 81.222 | 95.364 |
| Origini non servite | 390 | 232 |
| Residenti non serviti | 46.885 | 32.743 |
| Origini prioritarie non servite | 171 | 173 |
| Residenti prioritari non serviti | 20.824 | 21.200 |

## 4. Matrice di copertura reticolare

Per ogni origine i e candidato j si calcola il tempo totale:

`t_ij = connector_time_i + d_G(r_i, j)`

Il termine `d_G` rappresenta il costo minimo sulla rete aumentata diretta, dal nodo di aggancio dell'origine al candidato. Si definisce `a_ij = 1` se `t_ij ≤ 900 s`, altrimenti `a_ij = 0`. Un percorso assente non determina copertura.

Il calcolo usa Dijkstra a sorgente singola con cutoff di 900 s; il costo del connettore dell'origine viene incluso nella verifica finale della soglia. La matrice generale è memorizzata in formato sparso CSR. Le matrici per categoria sono ottenute selezionando le righe della domanda incrementale.

| Indicatore | Valore |
|---|---:|
| Dimensione matrice generale | 1.067 × 5.561 |
| Coppie possibili | 5.933.587 |
| Coppie coperte | 468.546 |
| Densità | 7,8965% |
| Sparsità | 92,1035% |

### 4.1 Riduzione delle colonne

Per ogni categoria si eliminano le colonne senza beneficio e si raggruppano le colonne con identico insieme di origini coperte. Per ciascun gruppo equivalente viene mantenuto il candidato con identificativo minore, grazie all'ordinamento iniziale per `candidate_id`.

| Indicatore | Scuole | Farmacie |
|---|---:|---:|
| Candidati iniziali | 5.561 | 5.561 |
| Senza beneficio | 660 | 1.972 |
| Equivalenti eliminati | 3.206 | 2.845 |
| Candidati mantenuti | 1.695 | 744 |
| Riduzione | 69,52% | 86,62% |
| Coppie positive prima | 97.994 | 21.335 |
| Coppie positive dopo | 41.821 | 5.785 |
| Residenti potenzialmente copribili | 46.782 | 32.640 |

La riduzione preserva gli insiemi di copertura utili e i valori ottimi del MCLP considerato: la copertura è monotona rispetto all'aggiunta di candidati e rimangono almeno tre candidati distinti per categoria. Non preserva necessariamente tutte le localizzazioni equivalenti, né tutti i possibili tempi di percorrenza. La rete non viene modificata.

## 5. Formulazione del Maximum Covering Location Problem

Siano I le origini non servite di una categoria, J i candidati, w_i la popolazione dell'origine i, q_i l'indicatore di appartenenza alle sezioni prioritarie (0 oppure 1), e p il numero di nuovi servizi.

Le variabili decisionali binarie sono:

- x_j = 1 se il candidato j è selezionato;
- y_i = 1 se l'origine i contribuisce alla copertura ottimizzata.

Vincoli:

- somma su J di x_j = p;
- y_i ≤ somma su J di a_ij x_j, per ogni i in I;
- x_j, y_i ∈ {0, 1}.

### 5.1 Efficienza

Si massimizza la somma su I di w_i y_i, cioè la nuova popolazione complessivamente coperta.

### 5.2 Equità lessicografica

1. Si massimizza la somma su I di w_i q_i y_i, ottenendo il valore ottimo prioritario P*.
2. Si massimizza la somma su I di w_i y_i, aggiungendo il vincolo che la somma su I di w_i q_i y_i sia uguale a P*.

Non vengono introdotti pesi arbitrari per le origini prioritarie. Nel primo stadio, le origini non prioritarie hanno peso nullo, perciò la copertura effettiva viene sempre ricostruita a partire dalle colonne selezionate e non dalla sola variabile y_i.

Il modello è non capacitivo. La formulazione viene implementata mediante `scipy.optimize.milp` (HiGHS), invertendo il segno dei coefficienti per trasformare la massimizzazione in minimizzazione. Il limite temporale per stadio è 120 s e il gap relativo richiesto è zero. Il codice controlla la terminazione ottima e verifica i risultati mediante ricalcolo della copertura.

Le soluzioni con p diverso sono indipendenti: non devono necessariamente contenere le localizzazioni selezionate con un p inferiore. L'efficienza non impone un criterio secondario di equità; eventuali soluzioni ottime alternative possono avere benefici prioritari differenti.

## 6. Risultati degli scenari

Tutti i 12 scenari risultano ottimi secondo il solutore, con `solver_status = 0` e `mip_gap = 0.0` nell'esecuzione documentata.

| Categoria | Obiettivo | p | Nuovi residenti serviti | Nuovi residenti prioritari serviti | Copertura finale (%) | Indice ponderato (%) | Sezioni prioritarie residue |
|---|---|---:|---:|---:|---:|---:|---:|
| Scuole | Efficienza | 1 | 13.324 | 3.367 | 73,8024 | 80,0715 | 170 |
| Scuole | Efficienza | 2 | 17.420 | 3.971 | 76,9997 | 80,6044 | 170 |
| Scuole | Efficienza | 3 | 21.363 | 3.971 | 80,0776 | 81,1173 | 170 |
| Scuole | Equità | 1 | 4.412 | 4.084 | 66,8457 | 78,9120 | 170 |
| Scuole | Equità | 2 | 6.731 | 6.403 | 68,6559 | 79,2137 | 170 |
| Scuole | Equità | 3 | 9.127 | 7.911 | 70,5262 | 79,5254 | 168 |
| Farmacie | Efficienza | 1 | 6.872 | 3.917 | 79,8052 | 79,2321 | 170 |
| Farmacie | Efficienza | 2 | 10.801 | 5.844 | 82,8721 | 79,7432 | 165 |
| Farmacie | Efficienza | 3 | 13.757 | 5.844 | 85,1796 | 80,1278 | 165 |
| Farmacie | Equità | 1 | 4.412 | 4.084 | 77,8849 | 78,9120 | 170 |
| Farmacie | Equità | 2 | 6.731 | 6.403 | 79,6951 | 79,2137 | 170 |
| Farmacie | Equità | 3 | 10.660 | 8.330 | 82,7621 | 79,7249 | 165 |

Le percentuali sono riferite ai 128.107 residenti valutabili. La copertura iniziale è 63,4017% per le scuole e 74,4409% per le farmacie; l'indice composito ponderato iniziale è 78,338030%.

### 6.1 Confronto tra efficienza ed equità

Con tre scuole, l'equità raggiunge 3.940 residenti prioritari in più rispetto all'efficienza, rinunciando a 12.236 residenti di copertura complessiva. Con tre farmacie, raggiunge 2.486 residenti prioritari in più, rinunciando a 3.097 residenti di copertura complessiva.

Il beneficio marginale è la differenza tra scenari ottimizzati indipendentemente, non necessariamente il beneficio di una singola struttura aggiunta a un piano già esistente. Per l'efficienza si osservano benefici complessivi marginali di 13.324, 4.096 e 3.943 residenti per le scuole; 6.872, 3.929 e 2.956 per le farmacie.

### 6.2 Ricalcolo dell'accessibilità composita

Per una categoria, la copertura finale è l'unione logica della copertura esistente e di quella dei nuovi servizi. Soltanto un'origine precedentemente non servita che acquisisce la categoria incrementa il proprio punteggio di una unità. Le altre cinque categorie rimangono invariate.

L'indice ponderato è la media del punteggio diviso per sei, ponderata per la popolazione e moltiplicata per 100. L'incremento in punti percentuali equivale a `100 × nuova_popolazione_servita / (6 × 128107)`.

Un'origine beneficiaria prioritaria può rimanere prioritaria se il suo nuovo punteggio non supera 2. Per esempio, con tre farmacie nello scenario di equità, 8.330 residenti prioritari acquisiscono il servizio ma soltanto 2.899 escono dalla classificazione prioritaria. Le sezioni prioritarie passano da 175 a 165 e la relativa popolazione da 21.246 a 18.347.

## 7. Allocazione della domanda e verifiche diagnostiche

Le origini che acquisiscono accessibilità vengono assegnate al candidato selezionato con tempo minimo, includendo il connettore dell'origine. In caso di tempi identici viene scelto l'identificativo minore. L'allocazione evita il doppio conteggio all'interno di uno scenario. I tempi verso i candidati selezionati vengono calcolati con Dijkstra sul grafo inverso e riutilizzati mediante cache.

Il tempo minimo dopo l'intervento è il minimo tra il tempo verso i servizi esistenti e quello verso i nuovi servizi. L'eventuale riduzione del tempo di un'origine già servita non costituisce nuova copertura.

Si ottengono 24 record servizio-scenario, 12.804 record origine-scenario e 10 localizzazioni distinte nell'esecuzione documentata. I conteggi assegnati non costituiscono una previsione dell'utenza reale.

### 7.1 Origini non copribili

| Sezione | Residenti | Minimo verso candidati interni (min) | Minimo verso nodi originali esterni (min) |
|---|---:|---:|---:|
| 651160001187 | 23 | 15,1077 | 36,9337 |
| 651160001191 | 80 | 19,0755 | 54,7481 |

Le due origini appartengono alla componente principale della rete. Nessun candidato ammesso le copre entro 900 s. Anche ammettendo i nodi originali esterni presenti nella rete acquisita, rimarrebbero non copribili a 4 km/h. Il risultato riguarda i candidati e il modello disponibili, non tutte le possibili localizzazioni lungo la rete.

### 7.2 Localizzazione in una sezione già servita

Lo spatial join tra le tre farmacie selezionate nello scenario `pharmacies_efficiency_p3` e le sezioni censuarie mostra che il candidato `6276907009` ricade nella sezione `651160000241`, già servita. Esso è tuttavia associato a 12 origini nuove beneficiarie, per 2.956 residenti. La funzione obiettivo considera la copertura delle origini raggiungibili, non la classe del poligono che contiene il servizio.

## 8. Integrazione spaziale e cartografia

Gli identificativi `candidate_id` e `section_id` consentono l'integrazione con le geometrie della rete e delle sezioni. Tutti i nuovi GeoPackage utilizzano EPSG:32633.

| GeoPackage in `data/processed/` | Geometria | Record | Chiave logica |
|---|---|---:|---|
| `location_candidates.gpkg` | Point | 5.561 | `candidate_id` |
| `location_selected_facilities.gpkg` | Point | 24 | `scenario_id`, `candidate_id` |
| `location_scenario_origins.gpkg` | Point | 12.804 | `scenario_id`, `section_id` |
| `location_scenario_census.gpkg` | MultiPolygon | 16.536 | `scenario_id`, `section_id` |

Il nome del layer coincide con il nome del file senza estensione. Il dataset censuario mantiene tutte le 1.378 sezioni per scenario, comprese le 311 non valutate; gli indicatori mancanti rimangono nulli.

L'attributo `coverage_change` distingue `already_served`, `newly_covered`, `still_unserved` e `not_evaluated`. Il progetto `qgis/location_allocation.qgz` contiene un layout A3 Landscape denominato `01 - Location Allocation Scenarios`, con sei mappe (baseline, efficienza ed equità per entrambe le categorie). Per la baseline la classe `newly_covered` viene ricondotta a `still_unserved` mediante espressione di simbologia. Gli scenari di intervento rappresentati prevedono tre nuovi servizi. La sezione fittizia è esclusa soltanto dalla rappresentazione cartografica.

## 9. Output e integrazione con il modello logico

Le tabelle CSV in `outputs/tables/` sono:

| File | Contenuto |
|---|---|
| `location_demand_summary.csv` | Domanda incrementale per categoria |
| `location_coverage_summary.csv` | Copertura potenziale dei candidati |
| `location_candidate_reduction.csv` | Riduzione delle colonne |
| `location_non_coverable_diagnostics.csv` | Diagnostica delle origini non copribili |
| `location_optimization_results.csv` | Soluzioni e stato del solutore |
| `location_scenario_results.csv` | Indicatori demografici e benefici marginali |
| `location_scenario_tradeoffs.csv` | Confronto efficienza-equità |
| `location_origin_allocation.csv` | Risultati e tempi per origine-scenario |
| `location_facility_allocation.csv` | Aggregazioni per servizio-scenario |
| `location_coverage_changes.csv` | Distribuzione delle classi di copertura |

Il campo `scenario_id` identifica la combinazione categoria-obiettivo-numero di servizi (ad esempio `schools_efficiency_p3`). `allocated_candidate_id` è valorizzato soltanto per le nuove origini beneficiarie; `nearest_new_candidate_id` descrive invece il candidato selezionato più vicino, se raggiungibile. Le chiavi composte devono essere utilizzate quando si integrano record appartenenti a scenari differenti. Il campo `selected_candidate_ids` della tabella di ottimizzazione contiene una lista serializzata in JSON; la relazione normalizzata scenario-candidato è rappresentata nei record di allocazione per servizio.

Figure Python, ciascuna in PNG a 300 DPI e PDF:

- `outputs/charts/location_population_gain`;
- `outputs/charts/location_accessibility_impact`;
- `outputs/maps/location_optimized_scenarios`.

La carta QGIS utilizza il nome `outputs/maps/qgis_location_optimized_scenarios` per distinguersi dalla carta Python.

## 10. Validazione e riproducibilità

| Blocco | Esito dell'esecuzione documentata |
|---|---|
| Input | 30/30 |
| Agganci alla rete | 14/14 |
| Posizioni candidate | 11/11 |
| Domanda | 20/20 |
| Matrice: struttura | 8/8 |
| Matrice: colonne verificate su grafo inverso | 6/6; 6.402 confronti, zero discrepanze |
| Riduzione dei candidati | 16/16 |
| Test sintetici | 10/10 |
| Scenari con p = 1: enumerazione indipendente | 4/4 |
| Scenari completi: routing indipendente dalla matrice | 12/12; 12.804 confronti, zero discrepanze |
| Confronto degli scenari | 16/16 |
| Allocazione | 96/96 |
| Aggregazioni dell'allocazione | 10/10 |
| Integrazione spaziale | 20/20 |
| Classi di copertura | 5/5 |
| Rilettura delle esportazioni Python | 46/46 |

L'esportazione Python produce 20 file, per circa 23,879 MiB nell'esecuzione documentata. I controlli comprendono attributi, CRS e geometrie dei GeoPackage, struttura e valori dei CSV, integrità PNG e firma dei PDF. La firma PDF non equivale a una verifica completa del contenuto grafico.

L'ambiente registrato nel notebook utilizza Python 3.12.10, OSMnx 2.2.0, NetworkX 3.7, GeoPandas 1.2.0 e SciPy 1.18.1. Per rieseguire il notebook occorre utilizzare la repository clonata, l'ambiente virtuale e i dataset indicati. L'individuazione automatica della root richiede attualmente la presenza della directory `.git`. Prima della riesportazione è opportuno chiudere QGIS per evitare blocchi dei GeoPackage su Windows. I tempi di esecuzione dipendono dall'ambiente e non costituiscono indicatori territoriali.

## 11. Limiti e conclusioni

Il MCLP individua alternative ottime rispetto alla domanda, alla matrice di copertura e all'insieme dei candidati adottati. Non verifica disponibilità di terreni o edifici, costi, capacità, autorizzazioni, orari, sicurezza dei percorsi o fattibilità urbanistica. Per le scuole la popolazione residente è un indicatore generale di domanda, non il numero di studenti. I connettori euclidei delle origini non garantiscono l'esistenza di un percorso pedonale reale, e i nuovi servizi sono assunti direttamente accessibili dal nodo candidato.

Le sezioni rappresentano l'accessibilità delle origini demografiche, non la copertura uniforme delle superfici. La rete acquisita e i dati OSM/ISTAT delimitano la validità dei risultati. Le localizzazioni sono ottime per il modello, non necessariamente uniche. Gli scenari non sono cumulabili tra categorie senza un'apposita simulazione congiunta.

L'analisi dimostra che efficienza ed equità possono portare a scelte territoriali differenti. La localizzazione e allocazione costituisce pertanto una fase di supporto alle decisioni: consente di confrontare interventi sulla base degli effetti stimati e di esplicitare il compromesso tra copertura complessiva e beneficio per le aree prioritarie. L'analisi di sensibilità della velocità pedonale è stata completata nel notebook `09_walking_speed_sensitivity.ipynb` ed è documentata in [12_walking_speed_sensitivity.md](12_walking_speed_sensitivity.md). Tale analisi riguarda l'accessibilità ai servizi esistenti e non ricalcola le localizzazioni ottime del modello MCLP al variare della velocità.

## Riferimenti metodologici e fonti dei dati

- Elaborazioni condivise dei notebook 05, 06 e 07 del progetto Urban15-Salerno.
- ISTAT, dati territoriali e demografici del censimento 2021.
- © OpenStreetMap contributors — https://www.openstreetmap.org/copyright
- Dispense del corso GIS: analisi reticolare, topologia e localizzazione-allocazione.
