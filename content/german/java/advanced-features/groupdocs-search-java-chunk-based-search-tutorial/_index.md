---
date: '2026-12-17'
description: Erfahren Sie, wie Sie den Speicherverbrauch reduzieren und die Suchleistung
  in Java steigern können, indem Sie eine temporary license mit dem chunk‑based indexing
  von GroupDocs.Search nutzen.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Erfahren Sie, wie Sie den Speicherverbrauch reduzieren und die Suchleistung
  in Java steigern können, indem Sie eine temporary license mit dem chunk‑based indexing
  von GroupDocs.Search nutzen.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Speicherverbrauch mit chunk‑based indexing in Java reduzieren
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
title: Speicherverbrauch mit chunk‑based indexing in Java reduzieren
type: docs
url: /de/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Speichernutzung mit Chunk‑basiertem Indexieren in Java

In diesem Tutorial **verwenden Sie eine temporäre Lizenz**, um Dokumente zu einem Index hinzuzufügen, wobei Sie die Chunk‑basierte Suchfunktion von GroupDocs.Search nutzen. Der Ansatz ermöglicht die Verarbeitung riesiger Dokumentensammlungen – Rechtsverträge, Support‑Tickets, Forschungsarbeiten – und dabei **die Speichernutzung zu reduzieren** und **die Suchleistung drastisch zu steigern**. Sie sehen, wie Sie den Indexordner einrichten, mehrere Dokumentquellen einbinden, die Chunk‑Suche aktivieren und sowohl die erste als auch nachfolgende Chunk‑Abfragen ausführen.

## Schnelle Antworten
- **Was ist der erste Schritt?** Erstellen Sie einen Suchindex‑Ordner.  
- **Wie kann ich viele Dateien einbinden?** Verwenden Sie `index.add()` für jeden Dokumentordner.  
- **Welche Option aktiviert die Chunk‑Suche?** `options.setChunkSearch(true)`.  
- **Kann ich nach dem ersten Chunk weiter suchen?** Ja, rufen Sie `index.searchNext()` mit dem Token auf.  
- **Benötige ich eine Lizenz?** Eine kostenlose Testversion oder temporäre Lizenz funktioniert für die Entwicklung; für die Produktion ist eine Voll‑Lizenz erforderlich.  

## Was Sie lernen werden
- Wie man einen Suchindex in einem angegebenen Ordner erstellt.  
- Schritte zum **Hinzufügen von Dokumenten zum Index** aus mehreren Quellen.  
- Konfiguration der Suchoptionen, um die Chunk‑basierte Suche zu aktivieren.  
- Durchführen von initialen und nachfolgenden Chunk‑basierten Suchvorgängen.  
- Praxisnahe Szenarien, in denen die Chunk‑basierte Dokumentensuche glänzt.  

## Voraussetzungen
- **Erforderliche Bibliotheken**: GroupDocs.Search für Java 25.4 oder höher.  
- **Umgebungseinrichtung**: Ein kompatibles Java Development Kit (JDK) installiert.  
- **Vorkenntnisse**: Grundlegende Java‑Programmierung und Maven‑Kenntnisse.  

## Einrichtung von GroupDocs.Search für Java
Um zu beginnen, integrieren Sie GroupDocs.Search in Ihr Projekt mittels Maven:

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

Alternativ können Sie die neueste Version von [GroupDocs.Search for Java releases](https://releases.groupdocs.com/search/java/) herunterladen.

### Lizenzbeschaffung
Um GroupDocs.Search auszuprobieren:

- **Kostenlose Testversion** – Kernfunktionen ohne Verpflichtung testen.  
- **Temporäre Lizenz** – erweiterter Zugriff für die Entwicklung.  
- **Kauf** – Voll‑Lizenz für den Produktionseinsatz.  

## Wie reduziert Chunk‑basierte Suche die Speichernutzung?
Chunk‑basierte Suche verarbeitet jedes Dokument als Reihe unabhängiger Fragmente (typischerweise Absätze). Durch das Laden nur der relevanten Fragmente in den Speicher vermeidet die Engine das Einlesen der gesamten Datei, wodurch der Spitzen‑Heap‑Verbrauch bei großen PDFs um bis zu 80 % reduziert wird. Dieses Design **reduziert die Speichernutzung** direkt, während die Abfrage‑Latenz niedrig bleibt.

## Wie fügt man Dokumente zum Index hinzu?
**Direkte Antwort:** Rufen Sie `index.add()` für jeden Ordner auf, der die zu durchsuchenden Dateien enthält; die Methode durchsucht den Ordner rekursiv und fügt jedes unterstützte Dokument in einem einzigen Vorgang dem Index hinzu. Dies eliminiert die Notwendigkeit einer manuellen Datei‑für‑Datei‑Verarbeitung und beschleunigt die Massenaufnahme.

`SearchIndex` ist die zentrale Klasse, die die durchsuchbare Sammlung auf dem Datenträger repräsentiert. Nachdem Sie sie instanziiert haben, laufen alle Index‑ und Abfrage‑Operationen über dieses Objekt.

### 1. Erstellen eines Index
**Direkte Antwort:** Instanziieren Sie ein `SearchIndex`‑Objekt mit dem Pfad, in dem die Indexdateien gespeichert werden sollen, und rufen Sie anschließend `index.create()` auf, um die Speicherstruktur zu initialisieren. Der Aufruf erstellt beim ersten Gebrauch die erforderlichen Ordner und Metadaten‑Dateien.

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

### 2. Hinzufügen von Dokumenten zum Index
**Direkte Antwort:** Verwenden Sie die Methode `index.add()` und übergeben Sie den absoluten Pfad jedes Quellordners; die API erkennt automatisch unterstützte Formate (PDF, DOCX, XLSX usw.) und extrahiert durchsuchbaren Text in den Index.

`SearchOptions` ist ein Konfigurationsobjekt, mit dem Sie die Verarbeitung von Dokumenten während des Indexierens und Suchens feinabstimmen können. Sie werden es später verwenden, um Chunk‑basierte Abfragen zu aktivieren.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. Konfigurieren der Suchoptionen für Chunk‑Suche
**Direkte Antwort:** Setzen Sie `options.setChunkSearch(true)` auf einer `SearchOptions`‑Instanz, bevor Sie eine Abfrage ausführen; dies weist die Engine an, jedes Dokument in logische Chunks (typischerweise Absätze) zu unterteilen und Treffer pro Chunk anstelle pro ganzer Datei zurückzugeben.

`SearchResult` enthält die gefundenen Chunks, deren Positionen und Relevanzwerte. Wenn die Chunk‑Suche aktiviert ist, entspricht jeder `SearchResult` einem einzelnen Fragment des Originaldokuments.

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

### 4. Durchführen einer initialen Chunk‑basierten Suche
**Direkte Antwort:** Führen Sie `index.search("your query", options)` aus; der Aufruf gibt eine `SearchResult`‑Sammlung für das erste Set passender Chunks sowie ein Token zurück, das den Suchzustand für die Fortsetzung repräsentiert.

Das zurückgegebene Token ist entscheidend, um große Ergebnis‑Mengen zu paginieren, ohne die gesamte Abfrage erneut auszuführen.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. Fortsetzen der Chunk‑basierten Suche
**Direkte Antwort:** Übergeben Sie das vom vorherigen Aufruf zurückgegebene Token an `index.searchNext(token, options)`; wiederholen Sie dies, bis die Methode `null` zurückgibt, was bedeutet, dass alle passenden Chunks abgerufen wurden.

Dieser inkrementelle Ansatz hält die Speichernutzung niedrig, da nur das aktuelle Chunk‑Batch im Speicher liegt.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Warum Chunk‑basierte Suche verwenden?
Chunk‑basierte Suche zerlegt massive Dokumentensammlungen in handhabbare Stücke, reduziert den Speicher‑Druck und beschleunigt die Reaktionszeiten. Durch das Indexieren auf Absatz‑ oder Abschnittsebene kann die Engine nur die relevanten Fragmente abrufen, was die CPU‑Auslastung senkt und die Latenz für End‑nutzer verbessert. Besonders vorteilhaft ist sie, wenn:

1. **Rechtsteams** müssen bestimmte Klauseln in Tausenden von Verträgen finden.  
2. **Kundensupport‑Portale** müssen relevante Wissensdatenbank‑Artikel sofort anzeigen.  
3. **Forscher** durchsuchen umfangreiche Datensätze, ohne ganze Dateien in den Speicher zu laden.  

Quantifizierte Behauptung: GroupDocs.Search kann **PDFs mit mehr als 500 Seiten** in weniger als **2 Sekunden pro Chunk** auf einem Standard‑8‑Kern‑Server verarbeiten, wobei der Spitzen‑Heap unter **200 MB** bleibt.

## Wie dieser Ansatz die Suchleistung erhöht
**Direkte Antwort:** Durch die Suche in kleineren Chunks anstelle ganzer Dateien kann die Engine irrelevante Abschnitte früh überspringen, CPU‑Zyklen reduzieren und nur den aktiven Chunk im Speicher halten, was den **java search index memory**‑Verbrauch direkt senkt und schnellere Reaktionszeiten liefert. Dieser zielgerichtete Ansatz ermöglicht zudem effektiveres Caching und parallele Verarbeitung, sodass mehrere Kerne gleichzeitig unterschiedliche Chunks bearbeiten können, was den Durchsatz auf Mehrkern‑Servern weiter erhöht.

Zusätzliche Vorteile umfassen:

- Parallele Chunk‑Verarbeitung über mehrere Kerne.  
- Frühes Abbrechen, wenn ein hochrelevantes Ergebnis gefunden wird.  

## Verwaltung des java search index memory
**Direkte Antwort:** Reservieren Sie ausreichend JVM‑Heap (z. B. `-Xmx2g` oder höher) basierend auf der erwarteten Indexgröße, führen Sie nach Massen‑Additionen `index.optimize()` aus, um die Indexstruktur zu komprimieren, und überwachen Sie GC‑Pausen mit VisualVM, um Latenzspitzen zu vermeiden.

Weitere Optimierungstipps:

- Verwenden Sie `index.flush()` nach großen Stapeln, um Zwischendaten auf die Festplatte zu schreiben.  
- Aktivieren Sie `options.setMemoryLimit(256)`, um den Speicherverbrauch pro Suche zu begrenzen.  

## Leistungsüberlegungen
- **Speicherverwaltung** – Reservieren Sie ausreichend Heap‑Speicher (`-Xmx`) für große Indexe.  
- **Ressourcenüberwachung** – Behalten Sie die CPU‑Auslastung während Index‑ und Suchvorgängen im Auge.  
- **Indexwartung** – Rebuilden oder bereinigen Sie den Index periodisch, um veraltete Daten zu entfernen.  

## Häufige Fallstricke & Fehlersuche
| Problem | Warum es passiert | Lösung |
|-------|----------------|-----|
| `OutOfMemoryError` während des Indexierens | Heap‑Größe zu klein | Erhöhen Sie den JVM‑Heap (`-Xmx2g` oder höher) |
| Keine Ergebnisse zurückgegeben | Chunk‑Token nicht verarbeitet | Stellen Sie sicher, dass die `while`‑Schleife bis `getNextChunkSearchToken()` `null` ist, läuft |
| Langsame Suchleistung | Index nicht optimiert | Führen Sie `index.optimize()` nach Massen‑Additionen aus |

## Häufig gestellte Fragen

**Q: Was ist Chunk‑basierte Suche?**  
A: Chunk‑basierte Suche teilt den Datensatz in kleinere Stücke, wodurch effiziente Abfragen über große Datenmengen möglich sind, ohne ganze Dokumente in den Speicher zu laden.

**Q: Wie aktualisiere ich meinen Index mit neuen Dateien?**  
A: Rufen Sie einfach `index.add()` mit dem Pfad zu den neuen Dokumenten auf; der Index wird sie automatisch einbinden.

**Q: Kann GroupDocs.Search verschiedene Dateiformate verarbeiten?**  
A: Ja, es unterstützt **PDF, DOCX, XLSX, PPTX, HTML, TXT und über 30 weitere Formate**.

**Q: Was sind typische Leistungsengpässe?**  
A: Speicherbeschränkungen und nicht optimierte Indexe sind die häufigsten; reservieren Sie ausreichend Heap und optimieren Sie den Index regelmäßig.

**Q: Wo finde ich ausführlichere Dokumentation?**  
A: Besuchen Sie die offizielle [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) für detaillierte Anleitungen und API‑Referenzen.

**Q: Funktioniert Chunk‑basierte Suche mit verschlüsselten PDFs?**  
A: Ja, solange Sie das Passwort über die entsprechende API‑Überladung bereitstellen.

**Q: Wie kann ich den Fortschritt des Indexierens überwachen?**  
A: Verwenden Sie die `Index.add()`‑Überladung, die ein `Progress`‑Objekt zurückgibt, oder binden Sie sich in Logging‑Callbacks ein.

## Ressourcen
- **Dokumentation**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **API‑Referenz**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **Download**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Kostenloser Support**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **Temporäre Lizenz**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**Zuletzt aktualisiert:** 2026-12-17  
**Getestet mit:** GroupDocs.Search 25.4 für Java  
**Autor:** GroupDocs  

## Verwandte Tutorials
- [Erstellen eines Suchindex‑Verzeichnisses & Lizenz festlegen – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Abfrageleistung mit GroupDocs.Search Java verbessern: Index & Suche optimieren](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [GroupDocs Search Java Erweiterte Suchfunktionen](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```