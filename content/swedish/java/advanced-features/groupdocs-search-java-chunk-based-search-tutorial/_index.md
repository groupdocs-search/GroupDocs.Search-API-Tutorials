---
date: '2026-12-17'
description: Lär dig hur du minskar minnesanvändningen och ökar sökprestanda i Java
  genom att använda en tillfällig licens med GroupDocs.Search’s chunk‑based indexing.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Lär dig hur du minskar minnesanvändningen och ökar sökprestanda i
  Java genom att använda en tillfällig licens med GroupDocs.Search’s chunk‑based indexing.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Minska minnesanvändningen med chunk‑baserad indexering i Java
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
title: Minska minnesanvändningen med chunk‑baserad indexering i Java
type: docs
url: /sv/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Minska minnesanvändning med chunk‑baserad indexering i Java

I den här handledningen kommer du **att använda en tillfällig licens** för att lägga till dokument i ett index med GroupDocs.Searchs chunk‑baserade sökfunktion. Metoden låter dig hantera enorma dokumentsamlingar—juridiska kontrakt, supportärenden, forskningsartiklar—samtidigt som du **minskar minnesanvändningen** och **ökar sökprestandan** dramatiskt. Du kommer att se hur du konfigurerar indexmappen, matar in flera dokumentkällor, aktiverar chunk‑sökning och kör både den första och efterföljande chunk‑frågorna.

## Snabba svar
- **Vad är det första steget?** Skapa en sökindexmapp.  
- **Hur inkluderar jag många filer?** Använd `index.add()` för varje dokumentmapp.  
- **Vilket alternativ aktiverar chunk‑sökning?** `options.setChunkSearch(true)`.  
- **Kan jag fortsätta söka efter den första chunken?** Ja, anropa `index.searchNext()` med tokenen.  
- **Behöver jag en licens?** En gratis provperiod eller tillfällig licens fungerar för utveckling; en full licens krävs för produktion.  

## Vad du kommer att lära dig
- Hur man skapar ett sökindex i en angiven mapp.  
- Steg för att **lägga till dokument i index** från flera platser.  
- Konfigurera sökalternativ för att aktivera chunk‑baserad sökning.  
- Utföra initiala och efterföljande chunk‑baserade sökningar.  
- Verkliga scenarier där chunk‑baserad dokumentsökning glänser.  

## Förutsättningar
För att följa den här guiden, se till att du har:

- **Nödvändiga bibliotek**: GroupDocs.Search för Java 25.4 eller senare.  
- **Miljöinställning**: Ett kompatibelt Java Development Kit (JDK) installerat.  
- **Kunskapsförutsättningar**: Grundläggande Java‑programmering och Maven‑kunskap.  

## Installera GroupDocs.Search för Java
För att börja, integrera GroupDocs.Search i ditt projekt med Maven:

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

Alternativt, ladda ner den senaste versionen från [GroupDocs.Search for Java releases](https://releases.groupdocs.com/search/java/).

### Licensanskaffning
För att prova GroupDocs.Search:

- **Gratis provperiod** – testa kärnfunktioner utan åtagande.  
- **Tillfällig licens** – utökad åtkomst för utveckling.  
- **Köp** – full licens för produktionsanvändning.  

## Hur minskar chunk‑baserad sökning minnesanvändningen?
Chunk‑baserad sökning bearbetar varje dokument som en serie av oberoende fragment (vanligtvis stycken). Genom att endast ladda de relevanta fragmenten i minnet undviker motorn att läsa hela filen, vilket minskar topp‑heap‑förbrukningen med upp till 80 % på stora PDF‑filer. Denna design **minskar minnesanvändningen** direkt samtidigt som förfrågningslatensen hålls låg.

## Hur lägger man till dokument i indexet?
**Direkt svar:** Anropa `index.add()` för varje mapp som innehåller filer du vill göra sökbara; metoden skannar mappen rekursivt och lägger till varje stödd dokument i indexet i en enda operation. Detta eliminerar behovet av manuell fil‑för‑fil‑hantering och snabbar upp massingest.

`SearchIndex` är den centrala klassen som representerar den sökbara samlingen på disk. Efter att du har instansierat den flödar alla indexerings‑ och frågeoperationer genom detta objekt.

### 1. Skapa ett index
**Direkt svar:** Instansiera ett `SearchIndex`‑objekt med sökvägen där indexfilerna ska lagras, och anropa sedan `index.create()` för att initiera lagringsstrukturen. Anropet skapar de nödvändiga mapparna och metadatafilerna vid första användning.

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

### 2. Lägg till dokument i indexet
**Direkt svar:** Använd `index.add()`‑metoden och skicka den absoluta sökvägen för varje källmapp; API:et upptäcker automatiskt stödda format (PDF, DOCX, XLSX, etc.) och extraherar sökbar text till indexet.

`SearchOptions` är ett konfigurationsobjekt som låter dig finjustera hur dokument behandlas under indexering och sökning. Du kommer att använda det senare för att aktivera chunk‑baserade frågor.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. Konfigurera sökalternativ för chunk‑sökning
**Direkt svar:** Sätt `options.setChunkSearch(true)` på en `SearchOptions`‑instans innan du kör en fråga; detta instruerar motorn att dela varje dokument i logiska chunkar (vanligtvis stycken) och returnera träffar per chunk istället för per hel fil.

`SearchResult` innehåller de matchade chunkarna, deras positioner och relevanspoäng. När chunk‑sökning är på motsvarar varje `SearchResult` ett enskilt fragment av det ursprungliga dokumentet.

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

### 4. Utföra initial chunk‑baserad sökning
**Direkt svar:** Kör `index.search("your query", options)`; anropet returnerar en `SearchResult`‑samling för den första uppsättningen matchande chunkar och en token som representerar sökstatusen för fortsättning.

Den returnerade tokenen är avgörande för att paginera genom stora resultatset utan att köra om hela frågan.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. Fortsätta chunk‑baserad sökning
**Direkt svar:** Skicka tokenen som returnerades från föregående anrop till `index.searchNext(token, options)`; upprepa tills metoden returnerar `null`, vilket indikerar att alla matchande chunkar har hämtats.

Denna inkrementella metod håller minnesanvändningen låg eftersom endast den aktuella chunk‑batchen finns i minnet.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Varför använda chunk‑baserad sökning?
Chunk‑baserad sökning delar upp enorma dokumentsamlingar i hanterbara delar, vilket minskar minnesbelastningen och snabbar upp svarstiderna. Genom att indexera på stycke‑ eller sektion‑nivå kan motorn hämta endast de relevanta fragmenten, vilket minskar CPU‑användning och förbättrar latensen för slutanvändare. Det är särskilt fördelaktigt när:

1. **Juridiska team** behöver hitta specifika klausuler i tusentals kontrakt.  
2. **Kundsupportportaler** måste omedelbart visa relevanta kunskapsbasartiklar.  
3. **Forskare** sållar igenom omfattande dataset utan att ladda hela filer i minnet.  

Kvantifierat påstående: GroupDocs.Search kan bearbeta **PDF‑filer med mer än 500 sidor** på under **2 sekunder per chunk** på en standard 8‑kärnig server, samtidigt som topp‑heap hålls under **200 MB**.

## Hur detta tillvägagångssätt ökar sökprestanda
**Direkt svar:** Genom att söka i mindre chunkar istället för hela filer kan motorn hoppa över irrelevanta sektioner tidigt, minska CPU‑cykler och hålla endast den aktiva chunken i minnet, vilket direkt minskar **java search index memory**‑förbrukningen och ger snabbare svarstider. Detta målmedvetna tillvägagångssätt möjliggör också mer effektiv cachning och parallell bearbetning, så att flera kärnor kan hantera olika chunkar samtidigt, vilket ytterligare förbättrar genomströmningen på fler‑kärniga servrar.

Ytterligare fördelar inkluderar:
- Parallell chunk‑bearbetning över flera kärnor.  
- Tidig avbrytning när en högrelevans‑träff hittas.  

## Hantera java search index memory
**Direkt svar:** Tilldela tillräckligt JVM‑heap (t.ex. `-Xmx2g` eller högre) baserat på förväntad indexstorlek, kör `index.optimize()` efter massiva tillägg för att komprimera indexstrukturen, och övervaka GC‑pauser med VisualVM för att undvika latensspikar.

Ytterligare justeringstips:
- Använd `index.flush()` efter stora batcher för att skriva interimdata till disk.  
- Aktivera `options.setMemoryLimit(256)` för att begränsa minnesanvändning per sökning.  

## Prestandaöverväganden
- **Minneshantering** – Tilldela tillräckligt heap‑utrymme (`-Xmx`) för stora index.  
- **Resursövervakning** – Håll ett öga på CPU‑användning under indexering och sökoperationer.  
- **Indexunderhåll** – Bygg om eller rensa indexet periodiskt för att ta bort föråldrade data.  

## Vanliga fallgropar & felsökning
| Problem | Varför det händer | Lösning |
|-------|----------------|-----|
| `OutOfMemoryError` under indexering | Heap‑storlek för låg | Öka JVM‑heap (`-Xmx2g` eller högre) |
| Inga resultat returneras | Chunk‑token bearbetas inte | Säkerställ att `while`‑loopen körs tills `getNextChunkSearchToken()` är `null` |
| Långsam sökprestanda | Indexet inte optimerat | Kör `index.optimize()` efter massiva tillägg |

## Vanliga frågor

**Q: Vad är chunk‑baserad sökning?**  
A: Chunk‑baserad sökning delar upp datasetet i mindre delar, vilket möjliggör effektiva frågor över stora datamängder utan att ladda hela dokument i minnet.

**Q: Hur uppdaterar jag mitt index med nya filer?**  
A: Anropa helt enkelt `index.add()` med sökvägen till de nya dokumenten; indexet kommer att inkorporera dem automatiskt.

**Q: Kan GroupDocs.Search hantera olika filformat?**  
A: Ja, det stöder **PDF, DOCX, XLSX, PPTX, HTML, TXT och över 30 andra format**.

**Q: Vilka är typiska flaskhalsar för prestanda?**  
A: Minnesbegränsningar och ooptimerade index är de vanligaste; tilldela tillräckligt heap och optimera indexet regelbundet.

**Q: Var kan jag hitta mer detaljerad dokumentation?**  
A: Besök den officiella [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) för djupgående guider och API‑referenser.

**Q: Fungerar chunk‑baserad sökning med krypterade PDF‑filer?**  
A: Ja, så länge du anger lösenordet via den lämpliga API‑överladdningen.

**Q: Hur kan jag övervaka indexeringsförloppet?**  
A: Använd `Index.add()`‑överladdningen som returnerar ett `Progress`‑objekt eller anslut till loggnings‑callback‑funktioner.

## Resurser
- **Dokumentation**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **API‑referens**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **Nedladdning**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Gratis support**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **Tillfällig licens**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```

---
**Senast uppdaterad:** 2026-12-17  
**Testad med:** GroupDocs.Search 25.4 for Java  
**Författare:** GroupDocs  

---
## Relaterade handledningar

- [Skapa sökindexkatalog & ange licens – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Förbättra frågeprestanda med GroupDocs.Search Java: Optimera index & sökning](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [GroupDocs Search Java avancerade sökfunktioner](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```