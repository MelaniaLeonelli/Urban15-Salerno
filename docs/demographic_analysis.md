# 02 – Analisi demografica

**Stato: completato**

## 1. Obiettivo

L'analisi demografica ha lo scopo di studiare la distribuzione della popolazione residente nel comune di Salerno.

La conoscenza della distribuzione territoriale della popolazione è fondamentale per individuare le aree maggiormente interessate da eventuali carenze nell'accessibilità ai servizi urbani.

L'unità spaziale di riferimento è la sezione censuaria.

## 2. Dataset utilizzato

`data/processed/census_areas.gpkg`

Fonte: ISTAT, anno 2021.

Sistema di riferimento: EPSG:32633.

## 3. Attributi derivati

Per arricchire il dataset geografico sono stati creati due nuovi attributi mediante il Calcolatore di campi di QGIS.

### 3.1 Superficie delle sezioni censuarie

Nome del campo: `area_km2`

Tipo di dato: decimale a doppia precisione.

Espressione QGIS:

`area($geometry) / 1000000`

La funzione area() consente di calcolare la superficie planare della geometria.

Poiché il sistema di riferimento del layer utilizza il metro come unità di misura, la superficie ottenuta è espressa in metri quadrati.

Il risultato viene diviso per 1.000.000 per ottenere la superficie in chilometri quadrati.

### 3.2 Densità abitativa

Nome del campo: `pop_density`

Tipo di dato: decimale a doppia precisione.

Unità di misura: abitanti/km².

La densità abitativa viene calcolata come rapporto tra la popolazione residente nella sezione censuaria e la sua superficie.

Formula:

Densità abitativa = Popolazione residente / Superficie in km²

Espressione QGIS:

```
CASE
    WHEN "area_km2" > 0
    THEN "POP21" / "area_km2"
    ELSE NULL
END
```

La condizione sulla superficie evita eventuali divisioni per zero.

Le sezioni con popolazione pari a zero e superficie positiva assumono una densità abitativa pari a zero.

## 4. Memorizzazione degli attributi

I campi sono stati creati come attributi reali, anziché virtuali.

Questa scelta permette di memorizzare i valori direttamente nel GeoPackage e di renderli disponibili anche attraverso strumenti esterni a QGIS, come GeoPandas.

## 5. Motivazione dell'analisi

Il numero assoluto di abitanti non è sufficiente per confrontare sezioni censuarie caratterizzate da superfici differenti.

La densità abitativa permette di confrontare le diverse unità territoriali mediante un indicatore normalizzato rispetto alla superficie.

Questo indicatore sarà utilizzato per interpretare la distribuzione della popolazione e supportare le successive analisi di accessibilità.

## 6. Limitazioni

La densità abitativa rappresenta un valore medio riferito all'intera sezione censuaria.

Non descrive la posizione effettiva dei singoli residenti né la loro distribuzione all'interno della sezione.

La presenza di aree non residenziali può influenzare il valore dell'indicatore.

## 7. Attività

- [x] Acquisizione delle sezioni censuarie.
- [x] Calcolo della superficie.
- [x] Calcolo della densità abitativa.
- [ ] Validazione quantitativa della popolazione.
- [ ] Controllo dei valori mancanti.
- [ ] Controllo della validità geometrica.
- [ ] Analisi statistica descrittiva.
- [ ] Realizzazione della mappa coropletica.
- [ ] Esportazione della tabella demografica.
- [ ] Interpretazione dei risultati.

## 8. Collegamenti con la teoria GIS

- Elaborazione dei dati geografici.
- Calcolo di attributi derivati.
- Analisi delle geometrie vettoriali.
- Misure di superficie.
- Normalizzazione dei dati.
- Produzione di nuova informazione geografica.

## 9. Validazione dei dati demografici e analisi statistica descrittiva

Data di elaborazione: 07/12/2026.

La validazione dei dati demografici è stata effettuata mediante il pannello Statistiche di QGIS, selezionando il layer `census_areas` e l'attributo `POP21`.

L'analisi è stata condotta sull'intero dataset, senza applicare filtri o selezioni.

### Risultati

| Indicatore | Valore |
|---|---:|
| Numero di sezioni censuarie | 1378 |
| Popolazione complessiva | 128136 |
| Popolazione media per sezione | 92.9869 |
| Mediana | 57 |
| Deviazione standard della popolazione | 118.106 |
| Deviazione standard del campione | 118.149 |
| Minimo | 0 |
| Massimo | 875 |
| Intervallo | 875 |
| Moda | 0 |
| Numero di valori distinti | 329 |
| Primo quartile | 4 |
| Terzo quartile | 125 |
| Scarto interquartile | 121 |
| Valori mancanti | 0 |

### Validazione

Il dataset contiene 1378 sezioni censuarie, con una popolazione complessiva di 128136 abitanti, coerente con il dato comunale ISTAT di riferimento.

Non sono stati rilevati valori nulli o negativi nell'attributo POP21.

### Interpretazione dei risultati

La differenza tra media e mediana suggerisce una distribuzione asimmetrica della popolazione tra le sezioni censuarie.

La deviazione standard evidenzia un'elevata variabilità demografica tra le differenti unità territoriali.

La presenza di sezioni con popolazione nulla rende necessario distinguere le sezioni abitate da quelle prive di residenti durante la generazione delle origini dell'analisi di accessibilità.

Le sezioni non abitate sono mantenute nel dataset territoriale, ma non contribuiscono direttamente alla generazione dei punti rappresentativi della popolazione.

### Conclusioni

Il campo relativo alla popolazione risulta completo e coerente con il totale comunale di riferimento.

L'univocità degli identificativi, la validità geometrica e gli attributi derivati di superficie e densità sono stati verificati nei controlli descritti nelle sezioni 10–14.

## 10. Validazione della superficie e della densità abitativa

**Data di elaborazione:** 07/12/2026.

La validazione degli attributi derivati `area_km2` e `pop_density` è stata effettuata mediante il pannello Statistiche di QGIS, considerando tutte le sezioni censuarie del comune di Salerno.

### 10.1 Statistiche relative alla superficie

| Indicatore | Valore (km²) |
|---|---:|
| Numero di sezioni | 1378 |
| Somma delle superfici | 59.7638 |
| Media | 0.0433699 |
| Mediana | 0.00508057 |
| Deviazione standard della popolazione | 0.304556 |
| Deviazione standard del campione | 0.304666 |
| Minimo | 0.000184594 |
| Massimo | 5.01969 |
| Intervallo | 5.01951 |
| Primo quartile | 0.00237599 |
| Terzo quartile | 0.0148299 |
| Scarto interquartile | 0.0124539 |
| Valori distinti | 1378 |
| Valori mancanti | 0 |

Tutte le sezioni censuarie presentano una superficie positiva e non sono stati rilevati valori mancanti.

La superficie media è sensibilmente superiore alla mediana, suggerendo una distribuzione asimmetrica delle dimensioni delle unità territoriali.

La notevole differenza tra la superficie minima e quella massima giustifica l'utilizzo di indicatori normalizzati rispetto alla superficie.

### 10.2 Statistiche relative alla densità abitativa

| Indicatore | Valore (abitanti/km²) |
|---|---:|
| Media | 17126.5 |
| Mediana | 11434.9 |
| Deviazione standard della popolazione | 19185.8 |
| Deviazione standard del campione | 19192.8 |
| Minimo | 0 |
| Massimo | 157102 |
| Intervallo | 157102 |
| Moda | 0 |
| Primo quartile | 160.963 |
| Terzo quartile | 28303.3 |
| Scarto interquartile | 28142.4 |
| Valori distinti | 1069 |
| Valori mancanti | 0 |

Non sono stati rilevati valori nulli o negativi nell'attributo relativo alla densità abitativa.

La distribuzione presenta un'elevata variabilità, evidenziando differenze significative nella concentrazione demografica tra le sezioni censuarie.

Il valore massimo richiede un controllo puntuale per verificare la coerenza tra la popolazione e la superficie della sezione corrispondente.

### 10.3 Densità abitativa complessiva

La densità complessiva dell'area censuaria è stata calcolata come rapporto tra la popolazione totale e la somma delle superfici delle sezioni:

128136 / 59.7638 ≈ 2144.04 abitanti/km².

Questo indicatore non deve essere confuso con la media aritmetica delle densità delle singole sezioni, pari a 17126.5 abitanti/km².

La densità complessiva tiene implicitamente conto della superficie delle diverse unità territoriali, mentre la media aritmetica attribuisce lo stesso peso a ciascuna sezione.

### 10.4 Validazione preliminare

I risultati confermano:

- Assenza di superfici negative o pari a zero.
- Assenza di valori mancanti nella superficie.
- Assenza di densità negative.
- Assenza di valori mancanti nella densità.
- Presenza di una significativa eterogeneità territoriale e demografica.

I controlli sulla validità geometrica, sull'univocità degli identificativi, sulla coerenza topologica e sui valori estremi sono documentati nelle sezioni 11–14.

### 10.5 Limitazioni

La densità abitativa rappresenta un valore medio riferito all'intera superficie della sezione censuaria.

Non permette di identificare la posizione effettiva dei residenti all'interno dei poligoni.

La presenza di aree non residenziali può influenzare il valore dell'indicatore. Tale limitazione dovrà essere considerata nell'interpretazione delle successive analisi di accessibilità.

## 11. Validazione degli identificativi delle sezioni censuarie

La validazione dell'attributo `SEZ21_ID` è stata effettuata mediante il pannello Statistiche di QGIS.

| Indicatore | Valore |
|---|---:|
| Numero di elementi | 1378 |
| Identificativi distinti | 1378 |
| Identificativi duplicati | 0 |
| Identificativi mancanti | 0 |

I risultati confermano l'univocità degli identificativi delle sezioni censuarie.

L'attributo `SEZ21_ID` è utilizzato come chiave di collegamento tra i dataset territoriali, demografici e di accessibilità.

Durante la generazione dei dataset condivisi, l'identificativo è conservato come stringa nell'attributo `section_id`, garantendo la corretta rappresentazione del codice.

Questa scelta permette di integrare i risultati dell'analisi euclidea con quelli della Network Analysis attraverso operazioni di join attributivo.

## 12. Validazione delle geometrie

**Data di elaborazione:** 07/12/2026.

La validità delle geometrie delle sezioni censuarie è stata verificata attraverso l'algoritmo Controlla validità (Check validity) disponibile negli strumenti di Processing di QGIS.

### Configurazione

- Layer di ingresso: `census_areas`.
- Sistema di riferimento: EPSG:32633.
- Metodo di validazione: GEOS.
- Controllo delle autointersezioni degli anelli: attivo.
- Numero di geometrie analizzate: 1378.
- Risultati generati mediante layer temporanei.

### Risultati

| Indicatore | Valore |
|---|---:|
| Geometrie analizzate | 1378 |
| Geometrie valide | 1378 |
| Geometrie non valide | 0 |
| Errori geometrici | 0 |
| Percentuale di geometrie valide | 100% |
| Tempo di esecuzione | 0.07 secondi |

### Interpretazione

Tutte le geometrie hanno superato il controllo di validità secondo il metodo GEOS.

Non è stato pertanto necessario applicare algoritmi di riparazione geometrica.

Il controllo rappresenta un passaggio preliminare importante per garantire l'affidabilità delle successive operazioni di analisi spaziale, tra cui buffer, overlay e generazione dei punti rappresentativi.

La validità delle singole geometrie non garantisce tuttavia l'assenza di sovrapposizioni o discontinuità tra poligoni adiacenti. Tali proprietà sono esaminate mediante i controlli topologici della sezione 13.

### Collegamenti con la teoria GIS

- Qualità dei dati geografici.
- Validità geometrica.
- Modello vettoriale.
- Topologia.
- Integrità dei dati spaziali.
- Preprocessing dei dati geografici.

## 13. Validazione della coerenza topologica

**Data di elaborazione:** 07/12/2026.

### 13.1 Obiettivo

Verificare la coerenza topologica delle sezioni censuarie rispetto al confine amministrativo del comune di Salerno, individuando eventuali sovrapposizioni, vuoti territoriali o porzioni esterne all'area di studio.

### 13.2 Operazione Dissolvi

È stato utilizzato l'algoritmo Dissolvi (Dissolve) degli strumenti di Processing di QGIS.

L'operazione è stata applicata alle 1378 geometrie risultate valide durante il precedente controllo GEOS.

Configurazione:

- Sistema di riferimento: EPSG:32633.
- Campi di dissolvenza: nessuno.
- Mantenimento separato degli elementi disgiunti: disattivato.
- Output: layer temporaneo.
- Tempo di esecuzione: 0.21 secondi.

L'algoritmo ha prodotto una singola entità geografica, eliminando i confini interni delle sezioni censuarie.

### 13.3 Confronto delle superfici

Le superfici sono state calcolate mediante l'espressione QGIS:

`area($geometry) / 1000000`

| Indicatore | Superficie (km²) |
|---|---:|
| Somma delle superfici delle sezioni | 59.7638 |
| Superficie delle geometrie dissolte | 59.7638 |
| Superficie del confine comunale | 59.7638 |

La coincidenza dei valori, alla precisione numerica visualizzata, indica l'assenza di sovrapposizioni di superficie significativa.

Tuttavia, la sola uguaglianza delle superfici non garantisce la coincidenza spaziale delle geometrie. È stato quindi necessario effettuare un ulteriore controllo mediante overlay.

### 13.4 Differenza simmetrica

È stato utilizzato l'algoritmo Differenza simmetrica (Symmetrical Difference).

Configurazione:

- Layer in ingresso: Dissolto.
- Layer di sovrapposizione: salerno_boundary.
- Output: layer temporaneo.
- Tempo di esecuzione: 0.28 secondi.

L'operazione restituisce le porzioni geometriche appartenenti esclusivamente a uno dei due layer.

Risultato: 0 elementi.

Non sono state rilevate porzioni territoriali appartenenti esclusivamente al confine comunale o all'unione delle sezioni censuarie.

### 13.5 Conclusioni

I risultati confermano la coerenza spaziale delle sezioni censuarie rispetto al confine amministrativo ISTAT nell'ambito dei controlli effettuati.

Non sono state rilevate sovrapposizioni significative, vuoti territoriali o porzioni esterne al confine comunale.

Non è stato necessario applicare algoritmi di riparazione geometrica.

### 13.6 Collegamenti con la teoria GIS

- Topologia dei dati vettoriali.
- Relazioni spaziali.
- Adiacenza.
- Sovrapposizione.
- Aggregazione spaziale.
- Dissolvenza delle geometrie.
- Overlay spaziale.
- Differenza simmetrica.
- Qualità e integrità dei dati geografici.

## 14. Validazione semantica e analisi dei valori estremi

**Data di elaborazione:** 07/12/2026.

### 14.1 Individuazione di valori estremi

Durante l'analisi statistica dell'attributo `pop_density` è stato individuato un valore massimo pari a circa 157101.79 abitanti/km².

Per verificare la natura di tale valore è stata effettuata un'interrogazione attributiva sulla sezione corrispondente:

`"SEZ21_ID" = 651168888888`

### 14.2 Caratteristiche della sezione

| Attributo | Valore |
|---|---:|
| SEZ21_ID | 651168888888 |
| SEZ21 | 8888888 |
| COD_TIPO_S | 100 |
| POP21 | 29 |
| FAM21 | 22 |
| ABI21 | 0 |
| EDI21 | 0 |
| Superficie (m²) | 184.59369 circa |
| Densità (abitanti/km²) | 157101.79 circa |

La sezione è classificata come sezione censuaria fittizia, associata convenzionalmente alla popolazione senza dimora.

Il valore della densità abitativa è matematicamente corretto, ma non rappresenta una reale concentrazione residenziale.

### 14.3 Identificazione delle sezioni fittizie

È stata effettuata la seguente interrogazione attributiva:

`"COD_TIPO_S" = 100`

Il controllo ha individuato una sezione appartenente a questa tipologia nel comune di Salerno.

### 14.4 Trattamento metodologico

La sezione fittizia viene mantenuta nel dataset territoriale e nelle statistiche demografiche comunali, al fine di preservare l'integrità dei dati originali.

Il trattamento adottato prevede di:

- Rappresentarla separatamente nella mappa della densità abitativa.
- Escluderla dalla generazione dei punti rappresentativi della popolazione.
- Classificare la relativa popolazione come non localizzabile ai fini dell'accessibilità spaziale.
- Non attribuire ai residenti della sezione un indice di accessibilità pari a zero.

### 14.5 Popolazione di riferimento

| Indicatore | Abitanti |
|---|---:|
| Popolazione complessiva ISTAT | 128136 |
| Popolazione della sezione fittizia | 29 |
| Popolazione delle restanti sezioni | 128107 |

La popolazione delle restanti sezioni (128107 residenti) costituisce il riferimento delle analisi di accessibilità; la generazione delle 1067 origini localizzabili è documentata in `04_population_origins.md`.

### 14.6 Considerazioni sulla qualità dei dati

Il controllo dimostra che la validità geometrica e la correttezza matematica degli attributi non garantiscono necessariamente la validità semantica dell'informazione.

La conoscenza del significato degli attributi e delle modalità di produzione dei dati è fondamentale per evitare interpretazioni errate dei risultati.

### 14.7 Collegamenti con la teoria GIS

- Qualità semantica dei dati geografici.
- Interrogazioni attributive.
- Analisi dei valori estremi.
- Metadati.
- Accuratezza tematica.
- Interpretazione critica dei dati territoriali.

## 15. Realizzazione della carta tematica della densità abitativa

**Data di completamento:** 08/12/2026.

### 15.1 Obiettivo

La carta tematica ha lo scopo di rappresentare la distribuzione spaziale della densità abitativa nel comune di Salerno, utilizzando le sezioni censuarie ISTAT 2021 come unità territoriali di riferimento.

È stata realizzata una mappa coropletica mediante la simbologia graduata di QGIS.

### 15.2 Selezione dei dati

Per la classificazione è stata utilizzata la seguente espressione:

```sql
CASE
    WHEN "COD_TIPO_S" <> 100 AND "POP21" > 0
    THEN "pop_density"
    ELSE NULL
END
```

L'espressione permette di escludere dalla classificazione quantitativa le sezioni senza residenti e la sezione censuaria fittizia.

Queste geometrie vengono comunque mantenute nel dataset e rappresentate mediante una simbologia separata.

### 15.3 Metodo di classificazione

È stato adottato il metodo dei quantili, suddividendo le sezioni abitate in cinque classi.

Il metodo dei quantili permette di ottenere classi contenenti un numero approssimativamente uguale di osservazioni, risultando utile per rappresentare distribuzioni caratterizzate da elevata variabilità e asimmetria.

| Classe | Intervallo (abitanti/km²) |
|---|---|
| Molto bassa | 2.88 – 3641.33 |
| Bassa | 3641.33 – 14101.28 |
| Media | 14101.28 – 24431.98 |
| Alta | 24431.98 – 37263.26 |
| Molto alta | 37263.26 – 139308.68 |

Gli estremi riportati sono arrotondati secondo la precisione visualizzata in QGIS.

### 15.4 Scelte cromatiche

È stata utilizzata una scala cromatica sequenziale dal giallo al rosso (YlOrRd), associando colori progressivamente più intensi alle densità maggiori.

Le sezioni senza residenti sono rappresentate in grigio, mentre la sezione censuaria fittizia è rappresentata in viola.

Sono stati utilizzati layer duplicati con filtri attributivi, evitando la duplicazione fisica dei dataset.

Filtro delle sezioni senza residenti:

```sql
"POP21" = 0 AND "COD_TIPO_S" <> 100
```

Filtro della sezione fittizia:

```sql
"COD_TIPO_S" = 100
```

Per migliorare la leggibilità delle sezioni urbane, lo spessore dei contorni del layer graduato è stato ridotto da 0.26 mm a 0.10 mm, utilizzando un colore grigio.

### 15.5 Layout cartografico

La carta tematica è stata organizzata mediante il Layout di stampa di QGIS.

Caratteristiche:

- Formato A4.
- Orientamento orizzontale.
- Scala cartografica 1:65000.
- Sistema di riferimento EPSG:32633.
- Titolo e sottotitolo.
- Legenda con unità di misura.
- Barra di scala da 0 a 2 km.
- Freccia del nord.
- Indicazione delle fonti.
- Indicazione del metodo di classificazione.
- Risoluzione di esportazione PNG: 300 dpi.

Nome del layout: `Population Density - Salerno 2021`.

### 15.6 Interpretazione dei risultati

La rappresentazione cartografica evidenzia una distribuzione territoriale eterogenea della densità abitativa.

Le concentrazioni demografiche più elevate si osservano prevalentemente lungo la fascia urbana costiera e nelle aree centrali, mentre le aree collinari e periferiche presentano generalmente densità inferiori.

La mappa costituisce una base conoscitiva per le successive analisi di accessibilità urbana.

La sola distribuzione della densità non permette tuttavia di individuare le aree sottoservite, per le quali sono state integrate la localizzazione dei servizi e la rete pedonale nelle analisi documentate in `06_euclidean_accessibility.md`, `07_network_analysis.md`, `09_accessibility_comparison.md` e `10_network_accessibility.md`.

### 15.7 Limitazioni

La classificazione per quantili produce intervalli di ampiezza differente e dipende dalla distribuzione dei dati analizzati.

La densità rappresenta un valore medio per sezione censuaria e non descrive la localizzazione effettiva dei singoli residenti.

La sezione fittizia è rappresentata separatamente per evitare interpretazioni fuorvianti.

### 15.8 File di output

- `qgis/population_density.png`
- `qgis/population_density.pdf`
- `qgis/urban15.qgz`

### 15.9 Collegamenti con la teoria GIS

- Cartografia tematica.
- Mappe coropletiche.
- Simbologia graduata.
- Classificazione per quantili.
- Visualizzazione dei dati geografici.
- Interrogazioni attributive.
- Scala cartografica.
- Sistemi di riferimento.
- Comunicazione dell'informazione geografica.