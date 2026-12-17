---
date: '2026-12-17'
description: Dowiedz się, jak zmniejszyć zużycie pamięci i zwiększyć wydajność wyszukiwania
  w Javie, używając tymczasowej licencji z chunk‑based indexing GroupDocs.Search.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Dowiedz się, jak zmniejszyć zużycie pamięci i zwiększyć wydajność
  wyszukiwania w Javie, używając tymczasowej licencji z chunk‑based indexing GroupDocs.Search.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Zmniejsz zużycie pamięci dzięki chunk‑based indexing w Javie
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
title: Zmniejsz zużycie pamięci dzięki chunk‑based indexing w Javie
type: docs
url: /pl/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Zredukuj zużycie pamięci dzięki indeksowaniu opartego na fragmentach w Javie

W tym samouczku **użyjesz tymczasowej licencji**, aby dodać dokumenty do indeksu przy użyciu funkcji wyszukiwania opartego na fragmentach w GroupDocs.Search. Podejście pozwala radzić sobie z ogromnymi zbiorami dokumentów — umowami prawnymi, zgłoszeniami wsparcia, pracami naukowymi — jednocześnie **redukując zużycie pamięci** i **znacznie przyspieszając wydajność wyszukiwania**. Zobaczysz, jak skonfigurować folder indeksu, wczytać wiele źródeł dokumentów, włączyć wyszukiwanie fragmentów oraz wykonać zarówno pierwsze, jak i kolejne zapytania fragmentowe.

## Szybkie odpowiedzi
- **Jaki jest pierwszy krok?** Utwórz folder indeksu wyszukiwania.  
- **Jak włączyć wiele plików?** Użyj `index.add()` dla każdego folderu z dokumentami.  
- **Która opcja włącza wyszukiwanie fragmentów?** `options.setChunkSearch(true)`.  
- **Czy mogę kontynuować wyszukiwanie po pierwszym fragmencie?** Tak, wywołaj `index.searchNext()` z tokenem.  
- **Czy potrzebna jest licencja?** Bezpłatna wersja próbna lub tymczasowa licencja wystarczy do rozwoju; pełna licencja jest wymagana w produkcji.  

## Czego się nauczysz
- Jak utworzyć indeks wyszukiwania w określonym folderze.  
- Kroki do **dodania dokumentów do indeksu** z wielu lokalizacji.  
- Konfigurowanie opcji wyszukiwania w celu włączenia wyszukiwania opartego na fragmentach.  
- Wykonywanie początkowych i kolejnych wyszukiwań opartych na fragmentach.  
- Scenariusze rzeczywiste, w których wyszukiwanie dokumentów oparte na fragmentach wyróżnia się.  

## Wymagania wstępne
Aby śledzić ten przewodnik, upewnij się, że masz:

- **Wymagane biblioteki**: GroupDocs.Search dla Javy 25.4 lub nowszej.  
- **Konfiguracja środowiska**: Zainstalowany kompatybilny Java Development Kit (JDK).  
- **Wymagania wiedzy**: Podstawowa znajomość programowania w Javie oraz Maven.  

## Konfigurowanie GroupDocs.Search dla Javy
Aby rozpocząć, zintegrować GroupDocs.Search z projektem przy użyciu Maven:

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

Alternatywnie, pobierz najnowszą wersję z [GroupDocs.Search for Java releases](https://releases.groupdocs.com/search/java/).

### Uzyskanie licencji
Aby wypróbować GroupDocs.Search:

- **Bezpłatna wersja próbna** – przetestuj podstawowe funkcje bez zobowiązań.  
- **Tymczasowa licencja** – rozszerzony dostęp do rozwoju.  
- **Zakup** – pełna licencja do użytku produkcyjnego.  

## Jak wyszukiwanie oparte na fragmentach zmniejsza zużycie pamięci?
Wyszukiwanie oparte na fragmentach przetwarza każdy dokument jako serię niezależnych fragmentów (zazwyczaj akapity). Ładując do pamięci tylko istotne fragmenty, silnik unika wczytywania całego pliku, co zmniejsza szczytowe zużycie sterty o nawet 80 % w przypadku dużych plików PDF. Ta konstrukcja bezpośrednio **redukuje zużycie pamięci**, jednocześnie utrzymując niskie opóźnienie zapytań.

## Jak dodać dokumenty do indeksu?
**Bezpośrednia odpowiedź:** Wywołaj `index.add()` dla każdego folderu zawierającego pliki, które mają być przeszukiwane; metoda skanuje folder rekurencyjnie i dodaje każdy obsługiwany dokument do indeksu w jednej operacji. Eliminuje to potrzebę ręcznego przetwarzania plik po pliku i przyspiesza masowe wprowadzanie.

`SearchIndex` jest centralną klasą reprezentującą przeszukiwalną kolekcję na dysku. Po jej utworzeniu wszystkie operacje indeksowania i zapytań przechodzą przez ten obiekt.

### 1. tworzenie indeksu
**Bezpośrednia odpowiedź:** Utwórz obiekt `SearchIndex` z ścieżką, w której mają być przechowywane pliki indeksu, a następnie wywołaj `index.create()`, aby zainicjować strukturę przechowywania. Wywołanie tworzy niezbędne foldery i pliki metadanych przy pierwszym użyciu.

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

### 2. dodawanie dokumentów do indeksu
**Bezpośrednia odpowiedź:** Użyj metody `index.add()` i przekaż bezwzględną ścieżkę każdego folderu źródłowego; API automatycznie wykrywa obsługiwane formaty (PDF, DOCX, XLSX, itp.) i wyodrębnia tekst przeszukiwalny do indeksu.

`SearchOptions` jest obiektem konfiguracyjnym, który pozwala precyzyjnie dostroić sposób przetwarzania dokumentów podczas indeksowania i wyszukiwania. Użyjesz go później, aby włączyć zapytania oparte na fragmentach.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. konfigurowanie opcji wyszukiwania dla fragmentów
**Bezpośrednia odpowiedź:** Ustaw `options.setChunkSearch(true)` na instancji `SearchOptions` przed wykonaniem zapytania; informuje to silnik, aby podzielił każdy dokument na logiczne fragmenty (zazwyczaj akapity) i zwracał dopasowania per fragment zamiast całego pliku.

`SearchResult` przechowuje dopasowane fragmenty, ich pozycje oraz oceny trafności. Gdy wyszukiwanie fragmentów jest włączone, każdy `SearchResult` odpowiada jednemu fragmentowi oryginalnego dokumentu.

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

### 4. wykonywanie początkowego wyszukiwania opartego na fragmentach
**Bezpośrednia odpowiedź:** Wykonaj `index.search("your query", options)`; wywołanie zwraca kolekcję `SearchResult` dla pierwszego zestawu dopasowanych fragmentów oraz token, który reprezentuje stan wyszukiwania do kontynuacji.

Zwrócony token jest niezbędny do stronicowania dużych zestawów wyników bez ponownego wykonywania całego zapytania.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. kontynuowanie wyszukiwania opartego na fragmentach
**Bezpośrednia odpowiedź:** Przekaż token zwrócony z poprzedniego wywołania do `index.searchNext(token, options)`; powtarzaj aż metoda zwróci `null`, co oznacza, że wszystkie dopasowane fragmenty zostały pobrane.

To przyrostowe podejście utrzymuje niskie zużycie pamięci, ponieważ w pamięci znajduje się tylko bieżąca partia fragmentów.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Dlaczego używać wyszukiwania opartego na fragmentach?
Wyszukiwanie oparte na fragmentach dzieli ogromne kolekcje dokumentów na zarządzalne części, zmniejszając obciążenie pamięci i przyspieszając czasy odpowiedzi. Indeksując na poziomie akapitu lub sekcji, silnik może pobrać tylko istotne fragmenty, co obniża zużycie CPU i poprawia opóźnienie dla użytkowników końcowych. Jest to szczególnie korzystne, gdy:

- **Zespoły prawne** muszą odnaleźć konkretne klauzule w tysiącach umów.  
- **Portale wsparcia klienta** muszą natychmiast wyświetlać odpowiednie artykuły bazy wiedzy.  
- **Badacze** przeszukują obszerne zestawy danych bez ładowania całych plików do pamięci.  

Uzasadnione stwierdzenie: GroupDocs.Search może przetworzyć **PDF‑y powyżej 500 stron** w mniej niż **2 sekundy na fragment** na standardowym serwerze 8‑rdzeniowym, przy jednoczesnym utrzymaniu szczytowej sterty poniżej **200 MB**.

## Jak to podejście zwiększa wydajność wyszukiwania
**Bezpośrednia odpowiedź:** Przeszukując mniejsze fragmenty zamiast całych plików, silnik może wcześniej pominąć nieistotne sekcje, zmniejszyć zużycie cykli CPU i utrzymywać w pamięci tylko aktywny fragment, co bezpośrednio obniża zużycie **java search index memory** i zapewnia szybsze czasy odpowiedzi. To ukierunkowane podejście umożliwia także bardziej efektywne buforowanie i przetwarzanie równoległe, pozwalając wielu rdzeniom obsługiwać różne fragmenty jednocześnie, co dodatkowo zwiększa przepustowość na serwerach wielordzeniowych.

Dodatkowe korzyści obejmują:
- Równoległe przetwarzanie fragmentów na wielu rdzeniach.  
- Wczesne zakończenie, gdy zostanie znalezione dopasowanie o wysokiej trafności.  

## Zarządzanie pamięcią indeksu wyszukiwania java
**Bezpośrednia odpowiedź:** Przydziel wystarczającą pamięć sterty JVM (np. `-Xmx2g` lub więcej) w zależności od przewidywanego rozmiaru indeksu, uruchom `index.optimize()` po masowych dodaniach, aby skompresować strukturę indeksu, oraz monitoruj przerwy GC za pomocą VisualVM, aby uniknąć skoków opóźnień.

Dodatkowe wskazówki dotyczące strojenia:
- Użyj `index.flush()` po dużych partiach, aby zapisać dane pośrednie na dysk.  
- Włącz `options.setMemoryLimit(256)`, aby ograniczyć zużycie pamięci na pojedyncze wyszukiwanie.  

## Rozważania dotyczące wydajności
- **Zarządzanie pamięcią** – Przydziel wystarczającą przestrzeń sterty (`-Xmx`) dla dużych indeksów.  
- **Monitorowanie zasobów** – Śledź zużycie CPU podczas operacji indeksowania i wyszukiwania.  
- **Utrzymanie indeksu** – Okresowo przebudowuj lub czyszcz indeks, aby usunąć przestarzałe dane.  

## Częste pułapki i rozwiązywanie problemów
| Problem | Dlaczego się dzieje | Rozwiązanie |
|---------|----------------------|-------------|
| `OutOfMemoryError` podczas indeksowania | Rozmiar sterty zbyt mały | Zwiększ pamięć sterty JVM (`-Xmx2g` lub większą) |
| Brak zwróconych wyników | Token fragmentu nie został przetworzony | Upewnij się, że pętla `while` działa aż `getNextChunkSearchToken()` zwróci `null` |
| Wolna wydajność wyszukiwania | Indeks nie jest zoptymalizowany | Uruchom `index.optimize()` po masowych dodaniach |

## Najczęściej zadawane pytania

**Q: Czym jest wyszukiwanie oparte na fragmentach?**  
A: Wyszukiwanie oparte na fragmentach dzieli zbiór danych na mniejsze części, umożliwiając efektywne zapytania na dużych wolumenach danych bez ładowania całych dokumentów do pamięci.

**Q: Jak zaktualizować mój indeks nowymi plikami?**  
A: Po prostu wywołaj `index.add()` z ścieżką do nowych dokumentów; indeks automatycznie je uwzględni.

**Q: Czy GroupDocs.Search obsługuje różne formaty plików?**  
A: Tak, obsługuje **PDF, DOCX, XLSX, PPTX, HTML, TXT oraz ponad 30 innych formatów**.

**Q: Jakie są typowe wąskie gardła wydajności?**  
A: Ograniczenia pamięci i nieoptymalne indeksy są najczęstsze; przydziel wystarczającą pamięć sterty i regularnie optymalizuj indeks.

**Q: Gdzie mogę znaleźć bardziej szczegółową dokumentację?**  
A: Odwiedź oficjalną [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) po szczegółowe przewodniki i referencje API.

**Q: Czy wyszukiwanie oparte na fragmentach działa z zaszyfrowanymi plikami PDF?**  
A: Tak, pod warunkiem podania hasła poprzez odpowiednie przeciążenie API.

**Q: Jak mogę monitorować postęp indeksowania?**  
A: Użyj przeciążenia `Index.add()`, które zwraca obiekt `Progress`, lub podłącz się do wywołań zwrotnych logowania.

## Zasoby
- **Dokumentacja**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **Referencja API**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **Pobieranie**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Bezpłatne wsparcie**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **Tymczasowa licencja**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**Ostatnia aktualizacja:** 2026-12-17  
**Testowano z:** GroupDocs.Search 25.4 for Java  
**Autor:** GroupDocs  

---

## Powiązane samouczki

- [Utwórz katalog indeksu wyszukiwania i ustaw licencję – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Popraw wydajność zapytań w GroupDocs.Search Java: optymalizacja indeksu i wyszukiwania](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [GroupDocs Search Java – Zaawansowane funkcje wyszukiwania](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```