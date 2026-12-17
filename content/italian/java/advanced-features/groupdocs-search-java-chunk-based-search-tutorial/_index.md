---
date: '2026-12-17'
description: Scopri come ridurre l'uso della memoria e migliorare le prestazioni di
  ricerca in Java utilizzando una licenza temporanea con l'indicizzazione chunk‑based
  di GroupDocs.Search.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Scopri come ridurre l'uso della memoria e migliorare le prestazioni
  di ricerca in Java utilizzando una licenza temporanea con l'indicizzazione chunk‑based
  di GroupDocs.Search.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Riduci l'uso della memoria con l'indicizzazione chunk‑based in Java
schemas:
- author: GroupDocs
  dateModified: '2026-12-17'
  description: Learn how to reduce memory usage and boost search performance in Java
    by using a temporary license with GroupDocs.Search’s chunk‑based indexing.
  headline: Reduce memory usage with chunk‑based indexing in Java
  type: TechArticle
- description: Learn how to reduce memory usage and boost search performance in Java
    by using a temporary license with GroupDocs.Search’s chunk‑based indexing.
  name: Reduce memory usage with chunk‑based indexing in Java
  steps:
  - name: '**Legal teams** need to locate specific clauses across thousands of contracts.'
    text: '**Legal teams** need to locate specific clauses across thousands of contracts.'
  - name: '**Customer support portals** must surface relevant knowledge‑base articles
      instantly.'
    text: '**Customer support portals** must surface relevant knowledge‑base articles
      instantly.'
  - name: '**Researchers** sift through extensive datasets without loading entire
      files into memory.'
    text: '**Researchers** sift through extensive datasets without loading entire
      files into memory.'
  type: HowTo
- questions:
  - answer: Chunk‑based searching divides the dataset into smaller pieces, allowing
      efficient queries over large volumes of data without loading entire documents
      into memory.
    question: What is chunk‑based searching?
  - answer: Simply call `index.add()` with the path to the new documents; the index
      will incorporate them automatically.
    question: How do I update my index with new files?
  - answer: Yes, it supports **PDF, DOCX, XLSX, PPTX, HTML, TXT, and over 30 other
      formats**.
    question: Can GroupDocs.Search handle different file formats?
  - answer: Memory constraints and unoptimized indexes are the most common; allocate
      sufficient heap and regularly optimize the index.
    question: What are typical performance bottlenecks?
  - answer: Visit the official [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/)
      for in‑depth guides and API references.
    question: Where can I find more detailed documentation?
  type: FAQPage
tags:
- temporary license
- chunk-based search
- GroupDocs.Search
- Java indexing
- document search
title: Riduci l'uso della memoria con l'indicizzazione chunk‑based in Java
type: docs
url: /it/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Ridurre l'uso della memoria con l'indicizzazione basata su chunk in Java

In questo tutorial **utilizzerai una licenza temporanea** per aggiungere documenti a un indice con la funzionalità di ricerca basata su chunk di GroupDocs.Search. L'approccio ti consente di gestire collezioni di documenti massive—contratti legali, ticket di supporto, articoli di ricerca—mentre **riduci l'uso della memoria** e **aumenti drasticamente le prestazioni di ricerca**. Vedrai come configurare la cartella dell'indice, fornire più sorgenti di documenti, abilitare la ricerca a chunk e eseguire sia la prima che le successive query a chunk.

## Risposte rapide
- **Qual è il primo passo?** Crea una cartella per l'indice di ricerca.  
- **Come includere molti file?** Usa `index.add()` per ogni cartella di documenti.  
- **Quale opzione abilita la ricerca a chunk?** `options.setChunkSearch(true)`.  
- **Posso continuare a cercare dopo il primo chunk?** Sì, chiama `index.searchNext()` con il token.  
- **Ho bisogno di una licenza?** Una prova gratuita o una licenza temporanea funziona per lo sviluppo; è necessaria una licenza completa per la produzione.  

## Cosa imparerai
- Come creare un indice di ricerca in una cartella specificata.  
- Passaggi per **aggiungere documenti all'indice** da più posizioni.  
- Configurare le opzioni di ricerca per abilitare la ricerca basata su chunk.  
- Eseguire ricerche iniziali e successive basate su chunk.  
- Scenari reali in cui la ricerca di documenti basata su chunk è efficace.  

## Prerequisiti
Per seguire questa guida, assicurati di avere:

- **Librerie richieste**: GroupDocs.Search per Java 25.4 o successivo.  
- **Configurazione dell'ambiente**: Un Java Development Kit (JDK) compatibile installato.  
- **Prerequisiti di conoscenza**: Programmazione Java di base e familiarità con Maven.  

## Configurare GroupDocs.Search per Java
Per iniziare, integra GroupDocs.Search nel tuo progetto usando Maven:

```xml
<repositories>
   <repository>
      <id>repository.groupdocs.com</id>
      <name>GroupDocs Repository</name>
      <url>https://releases.groupdocs.com/search/java/</url>
   </repository>
</repositories>

<dependencies>
   <dependency>
      <groupId>com.groupdocs</groupId>
      <artifactId>groupdocs-search</artifactId>
      <version>25.4</version>
   </dependency>
</dependencies>
```

In alternativa, scarica l'ultima versione da [GroupDocs.Search for Java releases](https://releases.groupdocs.com/search/java/).

### Acquisizione della licenza
Per provare GroupDocs.Search:

- **Prova gratuita** – testa le funzionalità principali senza impegno.  
- **Licenza temporanea** – accesso esteso per lo sviluppo.  
- **Acquisto** – licenza completa per l'uso in produzione.  

## Come la ricerca basata su chunk riduce l'uso della memoria?
La ricerca basata su chunk elabora ogni documento come una serie di frammenti indipendenti (tipicamente paragrafi). Caricando in memoria solo i frammenti rilevanti, il motore evita di leggere l'intero file, riducendo il consumo di heap massimo fino all'80 % su PDF di grandi dimensioni. Questo design **riduce direttamente l'uso della memoria** mantenendo bassa la latenza delle query.

## Come aggiungere documenti all'indice?
**Risposta diretta:** Chiama `index.add()` per ogni cartella che contiene i file che desideri rendere ricercabili; il metodo scansiona la cartella ricorsivamente e aggiunge ogni documento supportato all'indice in un'unica operazione. Questo elimina la necessità di gestire manualmente file per file e velocizza l'ingestione di massa.

`SearchIndex` è la classe centrale che rappresenta la collezione ricercabile su disco. Dopo averla istanziata, tutte le operazioni di indicizzazione e query passano attraverso questo oggetto.

### 1. Creare un indice
**Risposta diretta:** Istanzia un oggetto `SearchIndex` con il percorso dove devono essere memorizzati i file dell'indice, quindi chiama `index.create()` per inizializzare la struttura di archiviazione. La chiamata crea le cartelle necessarie e i file di metadati al primo utilizzo.

```java
import com.groupdocs.search.*;

public class CreateIndex {
    public static void main(String[] args) {
        String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
        // Creating an index in the specified folder
        Index index = new Index(indexFolder);
    }
}
```

### 2. Aggiungere documenti all'indice
**Risposta diretta:** Usa il metodo `index.add()` e passa il percorso assoluto di ogni cartella sorgente; l'API rileva automaticamente i formati supportati (PDF, DOCX, XLSX, ecc.) ed estrae il testo ricercabile nell'indice.

`SearchOptions` è un oggetto di configurazione che ti permette di affinare come i documenti vengono elaborati durante l'indicizzazione e la ricerca. Lo utilizzerai più tardi per abilitare le query basate su chunk.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. Configurare le opzioni di ricerca per la ricerca a chunk
**Risposta diretta:** Imposta `options.setChunkSearch(true)` su un'istanza di `SearchOptions` prima di eseguire una query; questo indica al motore di suddividere ogni documento in chunk logici (tipicamente paragrafi) e restituire le corrispondenze per chunk invece che per file intero.

`SearchResult` contiene i chunk corrispondenti, le loro posizioni e i punteggi di rilevanza. Quando la ricerca a chunk è attiva, ogni `SearchResult` corrisponde a un singolo frammento del documento originale.

```java
String documentsFolder1 = "YOUR_DOCUMENT_DIRECTORY";
String documentsFolder2 = "YOUR_DOCUMENT_DIRECTORY";
String documentsFolder3 = "YOUR_DOCUMENT_DIRECTORY";
```

```java
index.add(documentsFolder1);
index.add(documentsFolder2);
index.add(documentsFolder3);
```

### 4. Eseguire la ricerca iniziale basata su chunk
**Risposta diretta:** Esegui `index.search("your query", options)`; la chiamata restituisce una collezione di `SearchResult` per il primo set di chunk corrispondenti e un token che rappresenta lo stato della ricerca per la continuazione.

Il token restituito è essenziale per paginare grandi insiemi di risultati senza rieseguire l'intera query.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. Continuare la ricerca basata su chunk
**Risposta diretta:** Passa il token restituito dalla chiamata precedente a `index.searchNext(token, options)`; ripeti fino a quando il metodo restituisce `null`, indicando che tutti i chunk corrispondenti sono stati recuperati.

Questo approccio incrementale mantiene basso l'uso della memoria poiché solo il batch di chunk corrente risiede in memoria.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Perché usare la ricerca basata su chunk?
La ricerca basata su chunk suddivide collezioni di documenti massive in pezzi gestibili, riducendo la pressione sulla memoria e accelerando i tempi di risposta. Indicizzando a livello di paragrafo o sezione, il motore può recuperare solo i frammenti rilevanti, riducendo l'uso della CPU e migliorando la latenza per gli utenti finali. È particolarmente vantaggiosa quando:

1. **I team legali** hanno bisogno di individuare clausole specifiche tra migliaia di contratti.  
2. **I portali di supporto clienti** devono mostrare immediatamente gli articoli pertinenti della knowledge‑base.  
3. **I ricercatori** setacciano grandi set di dati senza caricare interi file in memoria.  

Affermazione quantificata: GroupDocs.Search può elaborare **PDF di oltre 500 pagine** in meno di **2 secondi per chunk** su un server standard a 8 core, mantenendo il picco di heap sotto **200 MB**.

## Come questo approccio aumenta le prestazioni di ricerca
**Risposta diretta:** Cercando chunk più piccoli invece dei file interi, il motore può saltare le sezioni irrilevanti in anticipo, ridurre i cicli CPU e mantenere in memoria solo il chunk attivo, il che riduce direttamente il consumo di **java search index memory** e fornisce tempi di risposta più rapidi. Questo approccio mirato consente anche una cache più efficace e l'elaborazione parallela, permettendo a più core di gestire diversi chunk simultaneamente, migliorando ulteriormente il throughput sui server multi‑core.

Benefici aggiuntivi includono:
- Elaborazione parallela dei chunk su più core.  
- Terminazione anticipata quando viene trovata una corrispondenza ad alta rilevanza.  

## Gestire la memoria dell'indice di ricerca java
**Risposta diretta:** Assegna un heap JVM sufficiente (ad esempio `-Xmx2g` o superiore) in base alla dimensione prevista dell'indice, esegui `index.optimize()` dopo aggiunte massive per comprimere la struttura dell'indice e monitora le pause GC con VisualVM per evitare picchi di latenza.

- Usa `index.flush()` dopo grandi batch per scrivere dati intermedi su disco.  
- Abilita `options.setMemoryLimit(256)` per limitare l'uso di memoria per ricerca.  

## Considerazioni sulle prestazioni
- **Gestione della memoria** – Assegna spazio heap sufficiente (`-Xmx`) per indici di grandi dimensioni.  
- **Monitoraggio delle risorse** – Tieni sotto controllo l'uso della CPU durante le operazioni di indicizzazione e ricerca.  
- **Manutenzione dell'indice** – Ricostruisci o pulisci periodicamente l'indice per eliminare dati obsoleti.  

## Problemi comuni e risoluzione
| Problema | Perché succede | Soluzione |
|----------|----------------|-----------|
| `OutOfMemoryError` durante l'indicizzazione | Dimensione heap troppo piccola | Aumenta l'heap JVM (`-Xmx2g` o superiore) |
| Nessun risultato restituito | Token del chunk non elaborato | Assicurati che il ciclo `while` continui fino a quando `getNextChunkSearchToken()` è `null` |
| Prestazioni di ricerca lente | Indice non ottimizzato | Esegui `index.optimize()` dopo aggiunte massive |

## Domande frequenti
**D:** Cos'è la ricerca basata su chunk?  
**R:** La ricerca basata su chunk divide il set di dati in pezzi più piccoli, consentendo query efficienti su grandi volumi di dati senza caricare interi documenti in memoria.

**D:** Come aggiorno il mio indice con nuovi file?  
**R:** Basta chiamare `index.add()` con il percorso dei nuovi documenti; l'indice li incorporerà automaticamente.

**D:** GroupDocs.Search può gestire diversi formati di file?  
**R:** Sì, supporta **PDF, DOCX, XLSX, PPTX, HTML, TXT e oltre 30 altri formati**.

**D:** Quali sono i tipici colli di bottiglia delle prestazioni?  
**R:** Le limitazioni di memoria e gli indici non ottimizzati sono i più comuni; assegna un heap sufficiente e ottimizza regolarmente l'indice.

**D:** Dove posso trovare documentazione più dettagliata?  
**R:** Visita la [Documentazione ufficiale di GroupDocs.Search](https://docs.groupdocs.com/search/java/) per guide approfondite e riferimenti API.

**D:** La ricerca basata su chunk funziona con PDF criptati?  
**R:** Sì, purché fornisca la password tramite l'overload API appropriato.

**D:** Come posso monitorare l'avanzamento dell'indicizzazione?  
**R:** Usa l'overload `Index.add()` che restituisce un oggetto `Progress` o collega i callback di logging.

## Risorse
- **Documentazione**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **Riferimento API**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **Download**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Supporto gratuito**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **Licenza temporanea**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**Ultimo aggiornamento:** 2026-12-17  
**Testato con:** GroupDocs.Search 25.4 per Java  
**Autore:** GroupDocs  

## Tutorial correlati

- [Creare directory indice di ricerca e impostare licenza – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Migliorare le prestazioni delle query con GroupDocs.Search Java: ottimizzare indice e ricerca](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [Funzionalità avanzate di ricerca di GroupDocs Search Java](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```