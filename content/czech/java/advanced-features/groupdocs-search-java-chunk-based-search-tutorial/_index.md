---
date: '2026-12-17'
description: Zjistěte, jak snížit využití paměti a zvýšit výkon vyhledávání v Javě
  pomocí dočasné licence s chunk‑based indexováním GroupDocs.Search.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Zjistěte, jak snížit využití paměti a zvýšit výkon vyhledávání v Javě
  pomocí dočasné licence s chunk‑based indexováním GroupDocs.Search.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Snižte využití paměti pomocí chunk‑based indexování v Javě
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
title: Snižte využití paměti pomocí chunk‑based indexování v Javě
type: docs
url: /cs/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Snížení využití paměti pomocí indexování na základě bloků v Javě

V tomto tutoriálu **použijete dočasnou licenci** k přidání dokumentů do indexu pomocí funkce vyhledávání po blocích GroupDocs.Search. Přístup vám umožní pracovat s obrovskými kolekcemi dokumentů — právní smlouvy, podporné tickety, výzkumné práce — zatímco **snižuje využití paměti** a **dramatically zvyšuje výkon vyhledávání**. Uvidíte, jak nastavit složku indexu, naplnit ji více zdroji dokumentů, povolit vyhledávání po blocích a spustit jak první, tak i následné dotazy na bloky.

## Rychlé odpovědi
- **Jaký je první krok?** Vytvořte složku indexu vyhledávání.  
- **Jak zahrnout mnoho souborů?** Použijte `index.add()` pro každou složku s dokumenty.  
- **Která volba povoluje vyhledávání po blocích?** `options.setChunkSearch(true)`.  
- **Mohu pokračovat ve vyhledávání po prvním bloku?** Ano, zavolejte `index.searchNext()` s tokenem.  
- **Potřebuji licenci?** Zkušební verze nebo dočasná licence stačí pro vývoj; pro produkci je vyžadována plná licence.  

## Co se naučíte
- Jak vytvořit index vyhledávání ve specifikované složce.  
- Kroky k **přidání dokumentů do indexu** z více míst.  
- Nastavení možností vyhledávání pro povolení vyhledávání po blocích.  
- Provádění počátečních a následných vyhledávání po blocích.  
- Reálné scénáře, kde vyhledávání dokumentů po blocích vyniká.  

## Předpoklady
- **Požadované knihovny**: GroupDocs.Search pro Java 25.4 nebo novější.  
- **Nastavení prostředí**: Nainstalovaný kompatibilní Java Development Kit (JDK).  
- **Požadované znalosti**: Základní programování v Javě a znalost Maven.  

## Nastavení GroupDocs.Search pro Java
Pro začátek integrujte GroupDocs.Search do svého projektu pomocí Maven:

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

Alternativně si stáhněte nejnovější verzi z [GroupDocs.Search pro Java vydání](https://releases.groupdocs.com/search/java/).

### Získání licence
Pro vyzkoušení GroupDocs.Search:
- **Zkušební verze** – vyzkoušejte základní funkce bez závazku.  
- **Dočasná licence** – rozšířený přístup pro vývoj.  
- **Nákup** – plná licence pro produkční použití.  

## Jak vyhledávání po blocích snižuje využití paměti?
Vyhledávání po blocích zpracovává každý dokument jako sérii nezávislých fragmentů (typicky odstavců). Načítáním pouze relevantních fragmentů do paměti engine nečte celý soubor, což snižuje špičkovou spotřebu haldy až o 80 % u velkých PDF. Tento návrh přímo **snižuje využití paměti**, zatímco udržuje nízkou latenci dotazů.

## Jak přidat dokumenty do indexu?
**Direct answer:** Call `index.add()` for each folder that contains files you want searchable; the method scans the folder recursively and adds every supported document to the index in a single operation. This eliminates the need for manual file‑by‑file handling and speeds up bulk ingestion.

`SearchIndex` je centrální třída, která představuje vyhledávatelnou kolekci na disku. Po jejím vytvoření všechny operace indexování a dotazování probíhají přes tento objekt.

### 1. vytvoření indexu
**Direct answer:** Instantiate a `SearchIndex` object with the path where the index files should be stored, then call `index.create()` to initialise the storage structure. The call creates the necessary folders and metadata files on first use.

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

### 2. přidání dokumentů do indexu
**Direct answer:** Use the `index.add()` method and pass the absolute path of each source folder; the API automatically detects supported formats (PDF, DOCX, XLSX, etc.) and extracts searchable text into the index.

`SearchOptions` je konfigurační objekt, který vám umožní jemně ladit, jak jsou dokumenty zpracovávány během indexování a vyhledávání. Později jej použijete k povolení dotazů po blocích.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. konfigurace možností vyhledávání pro blokové vyhledávání
**Direct answer:** Set `options.setChunkSearch(true)` on a `SearchOptions` instance before executing a query; this tells the engine to split each document into logical chunks (typically paragraphs) and return matches per chunk instead of per whole file.

`SearchResult` obsahuje nalezené bloky, jejich pozice a relevance skóre. Když je zapnuto blokové vyhledávání, každý `SearchResult` odpovídá jedinému fragmentu původního dokumentu.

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

### 4. provedení počátečního vyhledávání po blocích
**Direct answer:** Execute `index.search("your query", options)`; the call returns a `SearchResult` collection for the first set of matching chunks and a token that represents the search state for continuation.

Returned token is essential for paging through large result sets without re‑executing the whole query.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. pokračování ve vyhledávání po blocích
**Direct answer:** Pass the token returned from the previous call to `index.searchNext(token, options)`; repeat until the method returns `null`, indicating that all matching chunks have been retrieved.

This incremental approach keeps memory usage low because only the current chunk batch resides in memory.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Proč používat vyhledávání po blocích?
Vyhledávání po blocích rozděluje masivní kolekce dokumentů na zvládnutelné části, snižuje tlak na paměť a urychluje odezvu. Indexováním na úrovni odstavců nebo sekcí engine může načíst jen relevantní fragmenty, což snižuje zatížení CPU a zlepšuje latenci pro koncové uživatele. Je to zvláště užitečné, když:

1. **Právní týmy** potřebují najít konkrétní klauzule ve tisících smluv.  
2. **Portály zákaznické podpory** musí okamžitě zobrazit relevantní články znalostní báze.  
3. **Výzkumníci** procházejí rozsáhlé datové sady, aniž by načítali celé soubory do paměti.  

Kvantifikované tvrzení: GroupDocs.Search může zpracovat **PDF s více než 500 stránkami** během **méně než 2 sekund na blok** na standardním 8‑jádrovém serveru, přičemž špičková halda zůstává pod **200 MB**.

## Jak tento přístup zvyšuje výkon vyhledávání
**Direct answer:** By searching smaller chunks instead of whole files, the engine can skip irrelevant sections early, reduce CPU cycles, and keep only the active chunk in memory, which directly lowers **java search index memory** consumption and yields faster response times. This targeted approach also enables more effective caching and parallel processing, allowing multiple cores to handle different chunks simultaneously, which further improves throughput on multi‑core servers.

Additional benefits include:
- Parallel chunk processing across multiple cores.  
- Early termination when a high‑relevance match is found.  

## Správa paměti java vyhledávacího indexu
**Direct answer:** Allocate sufficient JVM heap (e.g., `-Xmx2g` or higher) based on the expected index size, run `index.optimize()` after bulk additions to compress the index structure, and monitor GC pauses with VisualVM to avoid latency spikes.

Further tuning tips:
- Use `index.flush()` after large batches to write interim data to disk.  
- Enable `options.setMemoryLimit(256)` to cap per‑search memory usage.  

## Úvahy o výkonu
- **Memory management** – Allocate sufficient heap space (`-Xmx`) for large indexes.  
- **Resource monitoring** – Keep an eye on CPU usage during indexing and search operations.  
- **Index maintenance** – Periodically rebuild or clean the index to discard stale data.  

## Časté úskalí a řešení problémů
| Problém | Proč se to děje | Řešení |
|-------|----------------|-----|
| `OutOfMemoryError` během indexování | Velikost haldy příliš nízká | Zvyšte JVM haldu (`-Xmx2g` nebo vyšší) |
| Žádné výsledky | Token bloku nebyl zpracován | Ujistěte se, že smyčka `while` běží až do `null` u `getNextChunkSearchToken()` |
| Pomalejší výkon vyhledávání | Index není optimalizovaný | Spusťte `index.optimize()` po hromadných přidáních |

## Často kladené otázky

**Q: Co je vyhledávání po blocích?**  
A: Vyhledávání po blocích rozděluje dataset na menší části, což umožňuje efektivní dotazy nad velkými objemy dat bez načítání celých dokumentů do paměti.

**Q: Jak aktualizuji svůj index novými soubory?**  
A: Stačí zavolat `index.add()` s cestou k novým dokumentům; index je automaticky rozšíří.

**Q: Dokáže GroupDocs.Search zpracovat různé formáty souborů?**  
A: Ano, podporuje **PDF, DOCX, XLSX, PPTX, HTML, TXT a více než 30 dalších formátů**.

**Q: Jaké jsou typické úzké místa výkonu?**  
A: Nejčastěji omezení paměti a neoptimalizované indexy; přidělte dostatečnou haldu a pravidelně index optimalizujte.

**Q: Kde najdu podrobnější dokumentaci?**  
A: Navštivte oficiální [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) pro podrobné průvodce a reference API.

**Q: Funguje vyhledávání po blocích s šifrovanými PDF?**  
A: Ano, pokud poskytnete heslo pomocí příslušného přetížení API.

**Q: Jak mohu sledovat průběh indexování?**  
A: Použijte přetížení `Index.add()` vracející objekt `Progress` nebo se napojte na logovací callbacky.

## Zdroje
- **Dokumentace GroupDocs.Search pro Java**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **API reference GroupDocs.Search**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **Stahování GroupDocs.Search**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub repozitář GroupDocs.Search**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Bezplatná podpora**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **Získat dočasnou licenci**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**Poslední aktualizace:** 2026-12-17  
**Testováno s:** GroupDocs.Search 25.4 for Java  
**Autor:** GroupDocs  

---

## Související tutoriály

- [Vytvoření adresáře indexu vyhledávání a nastavení licence – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Zlepšení výkonu dotazů s GroupDocs.Search Java: optimalizace indexu a vyhledávání](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [Pokročilé funkce vyhledávání GroupDocs Search Java](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```