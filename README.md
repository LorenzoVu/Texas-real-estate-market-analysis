LINK: https://rpubs.com/Lory219/texas_dataset_alaysis

# Analisi del Dataset Immobiliare — Texas

## Obiettivi del progetto
- Identificare e interpretare i trend storici delle vendite immobiliari in Texas.  
- Valutare l’efficacia delle strategie di marketing delle inserzioni immobiliari.  
- Offrire una rappresentazione grafica dei dati che evidenzi la distribuzione dei prezzi e delle vendite tra città, mesi e anni.  

---

## Steps del progetto

### 1. Analisi delle variabili
- Identificare e descrivere il tipo di variabili statistiche presenti nel dataset.  
- Valutare come gestire le variabili che sottintendono una dimensione temporale.  
- Commentare sul tipo di analisi che può essere condotta su ciascuna variabile.  

### 2. Indici di posizione, variabilità e forma
- Calcolare indici di posizione, variabilità e forma per tutte le variabili per cui ha senso farlo.  
- Per le altre variabili, creare distribuzioni di frequenza.  
- Commentare i risultati in modo sintetico.  

### 3. Identificazione delle variabili con maggiore variabilità e asimmetria
- Determinare:  
  - La variabile con la più alta variabilità.  
  - La variabile con la distribuzione più asimmetrica.  
- Spiegare come si è giunti a queste conclusioni con considerazioni statistiche.  

### 4. Creazione di classi per una variabile quantitativa
- Selezionare una variabile quantitativa (es. `sales` o `median_price`).  
- Suddividere in classi e creare una distribuzione di frequenze.  
- Rappresentare i dati con un grafico a barre.  
- Calcolare l’indice di eterogeneità di Gini e discutere i risultati.  

### 5. Calcolo della probabilità
- Qual è la probabilità che, presa una riga a caso del dataset, essa riporti la città **Beaumont**?  
- E la probabilità che riporti il mese di **Luglio**?  
- E la probabilità che riporti il mese di **dicembre 2012**?  

### 6. Creazione di nuove variabili
- Creare una nuova colonna che calcoli il **prezzo medio degli immobili** utilizzando le variabili disponibili.  
- Creare una colonna che misuri l’**efficacia degli annunci di vendita**.  
- Commentare e discutere i risultati.  

### 7. Analisi condizionata
- Utilizzare **dplyr** o il linguaggio base di R per effettuare analisi statistiche condizionate per città, anno e mese.  
- Generare dei **summary** (media, deviazione standard).  
- Rappresentare graficamente i risultati.  

### 8. Creazione di visualizzazioni con ggplot2
- Utilizzare **ggplot2** per creare grafici personalizzati, tra cui:  
  - **Boxplot** per confrontare la distribuzione del prezzo mediano tra le città.  
  - **Grafici a barre** per confrontare il totale delle vendite per mese e città.  
  - **Line charts** per confrontare l’andamento delle vendite in periodi storici differenti.  
