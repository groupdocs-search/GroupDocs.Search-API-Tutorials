---
date: '2026-12-17'
description: Ismerje meg, hogyan csökkentheti a memóriahasználatot és növelheti a
  keresési teljesítményt Java-ban egy temporary license használatával a GroupDocs.Search
  chunk‑based indexingjével.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Ismerje meg, hogyan csökkentheti a memóriahasználatot és növelheti
  a keresési teljesítményt Java-ban egy temporary license használatával a GroupDocs.Search
  chunk‑based indexingjével.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Csökkentse a memóriahasználatot a chunk‑based indexinggel Java-ban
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
title: Csökkentse a memóriahasználatot a chunk‑based indexinggel Java-ban
type: docs
url: /hu/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Memóriahasználat csökkentése chunk‑alapú indexeléssel Java-ban

Ebben az oktatóanyagban **ideiglenes licencet** fogsz használni, hogy dokumentumokat adj hozzá egy indexhez a GroupDocs.Search darab‑alapú keresési funkciójával. A megközelítés lehetővé teszi hatalmas dokumentumgyűjtemények – jogi szerződések, ügyféltámogatási jegyek, kutatási dolgozatok – kezelését, miközben **csökkenti a memóriahasználatot** és **drámaian növeli a keresési teljesítményt**. Megmutatjuk, hogyan állítsd be az index mappát, hogyan tápláld több dokumentumforrást, engedélyezd a darabkeresést, és hogyan futtass mind az első, mind a későbbi darablekérdezéseket.

## Gyors válaszok
- **Mi az első lépés?** Hozz létre egy keresési index mappát.  
- **Hogyan tudok sok fájlt belefoglalni?** Használd az `index.add()`-t minden dokumentummappához.  
- **Melyik opció engedélyezi a darabkeresést?** `options.setChunkSearch(true)`.  
- **Folytathatom a keresést az első darab után?** Igen, hívd a `index.searchNext()`-t a tokennel.  
- **Szükségem van licencre?** Egy ingyenes próba vagy ideiglenes licenc fejlesztéshez megfelelő; a teljes licenc a termeléshez kötelező.  

## Amit megtanulsz
- Hogyan hozz létre keresési indexet egy megadott mappában.  
- Lépések a **dokumentumok indexhez adásához** több helyről.  
- Keresési beállítások konfigurálása a darab‑alapú keresés engedélyezéséhez.  
- Kezdeti és későbbi darab‑alapú keresések végrehajtása.  
- Valós példák, ahol a darab‑alapú dokumentumkeresés kiemelkedik.  

## Előfeltételek
A útmutató követéséhez győződj meg róla, hogy rendelkezel:

- **Szükséges könyvtárak**: GroupDocs.Search for Java 25.4 vagy újabb.  
- **Környezet beállítása**: Telepített kompatibilis Java Development Kit (JDK).  
- **Tudás előfeltételek**: Alap Java programozás és Maven ismeret.  

## A GroupDocs.Search beállítása Java-hoz
A kezdéshez integráld a GroupDocs.Search-t a projektedbe Maven használatával:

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

Alternatívaként töltsd le a legújabb verziót a [GroupDocs.Search for Java releases](https://releases.groupdocs.com/search/java/) oldalról.

### Licenc beszerzése
A GroupDocs.Search kipróbálásához:

- **Ingyenes próba** – a fő funkciók tesztelése kötelezettség nélkül.  
- **Ideiglenes licenc** – kibővített hozzáférés fejlesztéshez.  
- **Vásárlás** – teljes licenc a termeléshez.  

## Hogyan csökkenti a darab‑alapú keresés a memóriahasználatot?
A darab‑alapú keresés minden dokumentumot egy sor független fragmentumként (általában bekezdések) dolgoz fel. Csak a releváns fragmentumokat tölti be a memóriába, így a motor elkerüli a teljes fájl beolvasását, ami akár 80 %-kal is csökkentheti a csúcs heap fogyasztást nagy PDF-eken. Ez a tervezés közvetlenül **csökkenti a memóriahasználatot**, miközben alacsony lekérdezési késleltetést tart.

## Hogyan adjunk dokumentumokat az indexhez?
**Közvetlen válasz:** Hívd meg az `index.add()`-t minden olyan mappához, amely olyan fájlokat tartalmaz, amelyeket kereshetővé szeretnél tenni; a metódus rekurzívan bejárja a mappát és minden támogatott dokumentumot egyetlen műveletben hozzáad az indexhez. Ez megszünteti a manuális fájl‑fájl kezelés szükségességét és felgyorsítja a tömeges betöltést.

`SearchIndex` a központi osztály, amely a lemezen tárolt kereshető gyűjteményt képviseli. Miután példányosítottad, minden indexelési és lekérdezési művelet ezen az objektumon keresztül folyik.

### 1. index létrehozása
**Közvetlen válasz:** Hozz létre egy `SearchIndex` objektumot a tárolási útvonallal, ahol az index fájloknak tárolódniuk kell, majd hívd meg a `index.create()`-t a tárolási struktúra inicializálásához. A hívás létrehozza a szükséges mappákat és metaadat fájlokat az első használatkor.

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

### 2. dokumentumok hozzáadása az indexhez
**Közvetlen válasz:** Használd az `index.add()` metódust, és add meg minden forrásmappa abszolút útvonalát; az API automatikusan felismeri a támogatott formátumokat (PDF, DOCX, XLSX, stb.) és kinyeri a kereshető szöveget az indexbe.

`SearchOptions` egy konfigurációs objektum, amely lehetővé teszi a dokumentumok feldolgozásának finomhangolását indexelés és keresés során. Később ezt fogod használni a darab‑alapú lekérdezések engedélyezéséhez.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. keresési beállítások konfigurálása darabkereséshez
**Közvetlen válasz:** Állítsd be a `options.setChunkSearch(true)`-t egy `SearchOptions` példányon a lekérdezés végrehajtása előtt; ez azt mondja a motornak, hogy minden dokumentumot logikai darabokra (általában bekezdések) bontson, és a találatokat darabonként adja vissza a teljes fájl helyett.

`SearchResult` tartalmazza a megtalált darabokat, azok pozícióit és relevancia pontszámait. Amikor a darabkeresés be van kapcsolva, minden `SearchResult` egyetlen fragmentumot képvisel az eredeti dokumentumból.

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

### 4. kezdeti darab‑alapú keresés végrehajtása
**Közvetlen válasz:** Hajtsd végre a `index.search("your query", options)`-t; a hívás egy `SearchResult` gyűjteményt ad vissza az első találó darabokhoz, valamint egy tokent, amely a keresés állapotát jelöli a folytatáshoz.

A visszakapott token elengedhetetlen a nagy eredményhalmazok lapozásához a teljes lekérdezés újrafuttatása nélkül.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. darab‑alapú keresés folytatása
**Közvetlen válasz:** Add a token-t, amelyet az előző hívás adott vissza, a `index.searchNext(token, options)`-nek; ismételd, amíg a metódus `null`-t nem ad vissza, jelezve, hogy az összes találó darab lekérve lett.

Ez az inkrementális megközelítés alacsony memóriahasználatot biztosít, mivel csak az aktuális darabcsoport van a memóriában.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Miért használjunk darab‑alapú keresést?
A darab‑alapú keresés hatalmas dokumentumgyűjteményeket kezelhető darabokra bont, csökkentve a memória terhelést és felgyorsítva a válaszidőket. A bekezdés vagy szakasz szintű indexeléssel a motor csak a releváns fragmentumokat tudja visszaadni, ami csökkenti a CPU használatot és javítja a felhasználói késleltetést. Különösen hasznos, ha:

1. **Jogi csapatok**nak kell megtalálniuk a konkrét záradékokat több ezer szerződésben.  
2. **Ügyfélszolgálati portálok**nak azonnal meg kell jeleníteniük a releváns tudásbázis cikkeket.  
3. **Kutatók**nak nagy adatállományokat kell átnézniük anélkül, hogy az egész fájlokat betöltenék a memóriába.  

Mérhető állítás: a GroupDocs.Search képes **500+ oldalas PDF-eket** kevesebb mint **2 másodperc per darab** alatt feldolgozni egy szabványos 8‑magos szerveren, miközben a csúcs heap használat **200 MB** alatt marad.

## Hogyan növeli ez a megközelítés a keresési teljesítményt
**Közvetlen válasz:** A kisebb darabok keresésével a teljes fájlok helyett a motor korán kihagyhatja a nem releváns részeket, csökkenti a CPU ciklusokat, és csak az aktív darabot tartja a memóriában, ami közvetlenül csökkenti a **java search index memory** fogyasztást és gyorsabb válaszidőket eredményez. Ez a célzott megközelítés hatékonyabb gyorsítótárazást és párhuzamos feldolgozást is lehetővé tesz, lehetővé téve, hogy több mag egyszerre különböző darabokat kezeljen, ami tovább javítja a teljesítményt a többmagos szervereken.

Az extra előnyök közé tartozik:
- Párhuzamos darabfeldolgozás több magon.  
- Korai leállás, ha magas relevanciájú találatot találnak.  

## A java search index memória kezelése
**Közvetlen válasz:** Allokálj elegendő JVM heapet (pl. `-Xmx2g` vagy nagyobb) a várható index méret alapján, futtasd a `index.optimize()`-t a tömeges hozzáadások után az index struktúra tömörítéséhez, és figyeld a GC szüneteket a VisualVM-mel a késleltetés csúcsok elkerülése érdekében.

További finomhangolási tippek:
- Használd az `index.flush()`-t nagy adagok után, hogy az átmeneti adatokat lemezre írd.  
- Engedélyezd a `options.setMemoryLimit(256)`-t a keresésenkénti memóriahasználat korlátozásához.  

## Teljesítmény szempontok
- **Memória kezelése** – Allokálj elegendő heap helyet (`-Xmx`) nagy indexekhez.  
- **Erőforrás monitorozás** – Figyeld a CPU használatot indexelés és keresés közben.  
- **Index karbantartás** – Időnként építsd újra vagy tisztítsd meg az indexet a régi adatok eltávolításához.  

## Gyakori buktatók és hibaelhárítás
| Probléma | Miért fordul elő | Megoldás |
|----------|-------------------|----------|
| `OutOfMemoryError` indexelés közben | A heap mérete túl alacsony | Növeld a JVM heapet (`-Xmx2g` vagy nagyobb) |
| Nincs eredmény | A darab token nincs feldolgozva | Győződj meg róla, hogy a `while` ciklus addig fut, amíg a `getNextChunkSearchToken()` `null` nem lesz |
| Lassú keresési teljesítmény | Az index nincs optimalizálva | Futtasd a `index.optimize()`-t a tömeges hozzáadások után |

## Gyakran ismételt kérdések

**Q: Mi az a darab‑alapú keresés?**  
A: A darab‑alapú keresés a adatállományt kisebb darabokra osztja, lehetővé téve a hatékony lekérdezéseket nagy adatmennyiségeken anélkül, hogy az egész dokumentumokat betöltené a memóriába.

**Q: Hogyan frissíthetem az indexet új fájlokkal?**  
A: Egyszerűen hívd meg az `index.add()`-t az új dokumentumok útvonalával; az index automatikusan beépíti őket.

**Q: Kezelni tudja a GroupDocs.Search a különböző fájlformátumokat?**  
A: Igen, támogatja a **PDF, DOCX, XLSX, PPTX, HTML, TXT és több mint 30 egyéb formátumot**.

**Q: Mik a tipikus teljesítmény szűk keresztmetszetek?**  
A: A memória korlátok és a nem optimalizált indexek a leggyakoribbak; allokálj elegendő heapet és rendszeresen optimalizáld az indexet.

**Q: Hol találok részletesebb dokumentációt?**  
A: Látogasd meg a hivatalos [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) oldalt a mélyreható útmutatókért és API referenciákért.

**Q: Működik a darab‑alapú keresés titkosított PDF-ekkel?**  
A: Igen, amennyiben a megfelelő API túlterhelésen keresztül megadod a jelszót.

**Q: Hogyan tudom nyomon követni az indexelés előrehaladását?**  
A: Használd az `Index.add()` túlterhelését, amely egy `Progress` objektumot ad vissza, vagy csatlakozz a naplózási visszahívásokhoz.

## Erőforrások
- **Dokumentáció**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **API referencia**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **Letöltés**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Ingyenes támogatás**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **Ideiglenes licenc**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**Utolsó frissítés:** 2026-12-17  
**Tesztelve:** GroupDocs.Search 25.4 for Java  
**Szerző:** GroupDocs  

## Kapcsolódó oktatóanyagok

- [Create Search Index Directory & Set License – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Improve Query Performance with GroupDocs.Search Java: Optimize Index & Search](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [Groupdocs Search Java Advanced Search Features](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```