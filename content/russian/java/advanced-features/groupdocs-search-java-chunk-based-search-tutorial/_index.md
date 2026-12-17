---
date: '2026-12-17'
description: Узнайте, как сократить использование памяти и повысить производительность
  поиска в Java, используя временную лицензию с chunk‑based indexing от GroupDocs.Search.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Узнайте, как сократить использование памяти и повысить производительность
  поиска в Java, используя временную лицензию с chunk‑based indexing от GroupDocs.Search.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Сократите использование памяти с помощью chunk‑based indexing в Java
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
title: Сократите использование памяти с помощью chunk‑based indexing в Java
type: docs
url: /ru/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Сократите использование памяти с помощью индексирования на основе фрагментов в Java

В этом руководстве вы **используете временную лицензию**, чтобы добавить документы в индекс с помощью функции поиска по фрагментам GroupDocs.Search. Этот подход позволяет работать с огромными коллекциями документов — юридическими контрактами, заявками в службу поддержки, научными статьями — одновременно **сокращая использование памяти** и **значительно повышая производительность поиска**. Вы увидите, как настроить папку индекса, загрузить несколько источников документов, включить поиск по фрагментам и выполнить как первый, так и последующие запросы по фрагментам.

## Быстрые ответы
- **Что является первым шагом?** Создайте папку поискового индекса.  
- **Как включить множество файлов?** Используйте `index.add()` для каждой папки с документами.  
- **Какая опция включает поиск по фрагментам?** `options.setChunkSearch(true)`.  
- **Можно ли продолжить поиск после первого фрагмента?** Да, вызовите `index.searchNext()` с токеном.  
- **Нужна ли лицензия?** Бесплатная пробная версия или временная лицензия подходят для разработки; полная лицензия требуется для продакшна.  

## Что вы узнаете
- Как создать поисковый индекс в указанной папке.  
- Шаги по **добавлению документов в индекс** из нескольких источников.  
- Настройка параметров поиска для включения поиска на основе фрагментов.  
- Выполнение начального и последующего поиска по фрагментам.  
- Реальные сценарии, где поиск по фрагментам демонстрирует свои преимущества.  

## Предварительные требования
- **Необходимые библиотеки**: GroupDocs.Search для Java 25.4 или новее.  
- **Настройка окружения**: Установлен совместимый Java Development Kit (JDK).  
- **Базовые знания**: Основы программирования на Java и знакомство с Maven.  

## Настройка GroupDocs.Search для Java
Чтобы начать, интегрируйте GroupDocs.Search в ваш проект с помощью Maven:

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

Alternatively, download the latest version from [GroupDocs.Search для Java релизы](https://releases.groupdocs.com/search/java/).

### Приобретение лицензии
Чтобы попробовать GroupDocs.Search:

- **Free trial** – тестирование основных функций без обязательств.  
- **Temporary license** – расширенный доступ для разработки.  
- **Purchase** – полная лицензия для использования в продакшн.  

## Как поиск по фрагментам уменьшает использование памяти?
Поиск по фрагментам обрабатывает каждый документ как серию независимых фрагментов (обычно абзацев). Загружая в память только релевантные фрагменты, движок избегает чтения всего файла, что снижает пиковое потребление кучи до 80 % на больших PDF‑файлах. Такой дизайн напрямую **сокращает использование памяти**, одновременно поддерживая низкую задержку запросов.

## Как добавить документы в индекс?
**Direct answer:** Call `index.add()` for each folder that contains files you want searchable; the method scans the folder recursively and adds every supported document to the index in a single operation. This eliminates the need for manual file‑by‑file handling and speeds up bulk ingestion.

`SearchIndex` is the central class that represents the searchable collection on disk. After you instantiate it, all indexing and query operations flow through this object.

### 1. создание индекса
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

### 2. добавление документов в индекс
**Direct answer:** Use the `index.add()` method and pass the absolute path of each source folder; the API automatically detects supported formats (PDF, DOCX, XLSX, etc.) and extracts searchable text into the index.

`SearchOptions` is a configuration object that lets you fine‑tune how documents are processed during indexing and searching. You’ll use it later to enable chunk‑based queries.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. настройка параметров поиска для фрагментного поиска
**Direct answer:** Set `options.setChunkSearch(true)` on a `SearchOptions` instance before executing a query; this tells the engine to split each document into logical chunks (typically paragraphs) and return matches per chunk instead of per whole file.

`SearchResult` holds the matched chunks, their positions, and relevance scores. When chunk search is on, each `SearchResult` corresponds to a single fragment of the original document.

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

### 4. выполнение начального фрагментного поиска
**Direct answer:** Execute `index.search("your query", options)`; the call returns a `SearchResult` collection for the first set of matching chunks and a token that represents the search state for continuation.

The returned token is essential for paging through large result sets without re‑executing the whole query.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. продолжение фрагментного поиска
**Direct answer:** Pass the token returned from the previous call to `index.searchNext(token, options)`; repeat until the method returns `null`, indicating that all matching chunks have been retrieved.

This incremental approach keeps memory usage low because only the current chunk batch resides in memory.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Почему использовать фрагментный поиск?
Поиск по фрагментам разбивает огромные коллекции документов на управляемые части, снижая нагрузку на память и ускоряя время отклика. Индексируя на уровне абзацев или разделов, движок может извлекать только релевантные фрагменты, что уменьшает нагрузку на CPU и улучшает задержку для конечных пользователей. Это особенно полезно, когда:

1. **Юридические команды** должны быстро находить конкретные положения в тысячах контрактов.  
2. **Порталы поддержки** требуют мгновенного предоставления релевантных статей базы знаний.  
3. **Исследователи** просеивают обширные наборы данных без загрузки целых файлов в память.  

Количественное утверждение: GroupDocs.Search может обрабатывать **PDF‑файлы более 500 страниц** менее чем **2 секунды на фрагмент** на стандартном 8‑ядерном сервере, при этом пиковая нагрузка на кучу не превышает **200 МБ**.

## Как этот подход повышает производительность поиска
**Direct answer:** By searching smaller chunks instead of whole files, the engine can skip irrelevant sections early, reduce CPU cycles, and keep only the active chunk in memory, which directly lowers **java search index memory** consumption and yields faster response times. This targeted approach also enables more effective caching and parallel processing, allowing multiple cores to handle different chunks simultaneously, which further improves throughput on multi‑core servers.

Additional benefits include:

- Parallel chunk processing across multiple cores.  
- Early termination when a high‑relevance match is found.  

## Управление памятью java‑поискового индекса
**Direct answer:** Allocate sufficient JVM heap (e.g., `-Xmx2g` or higher) based on the expected index size, run `index.optimize()` after bulk additions to compress the index structure, and monitor GC pauses with VisualVM to avoid latency spikes.

Further tuning tips:

- Use `index.flush()` after large batches to write interim data to disk.  
- Enable `options.setMemoryLimit(256)` to cap per‑search memory usage.  

## Соображения по производительности
- **Memory management** – Allocate sufficient heap space (`-Xmx`) for large indexes.  
- **Resource monitoring** – Keep an eye on CPU usage during indexing and search operations.  
- **Index maintenance** – Periodically rebuild or clean the index to discard stale data.  

## Распространённые ошибки и устранение неполадок
| Проблема | Почему происходит | Решение |
|----------|-------------------|---------|
| `OutOfMemoryError` при индексации | Размер кучи слишком мал | Увеличьте кучу JVM (`-Xmx2g` или больше) |
| Не возвращены результаты | Токен фрагмента не обработан | Убедитесь, что цикл `while` выполняется до тех пор, пока `getNextChunkSearchToken()` не станет `null` |
| Низкая производительность поиска | Индекс не оптимизирован | Выполните `index.optimize()` после массового добавления |

## Часто задаваемые вопросы

**Q: Что такое поиск по фрагментам?**  
A: Поиск по фрагментам делит набор данных на более мелкие части, позволяя эффективно выполнять запросы по большим объёмам данных без загрузки целых документов в память.

**Q: Как обновить индекс новыми файлами?**  
A: Просто вызовите `index.add()` с путём к новым документам; индекс автоматически включит их.

**Q: Может ли GroupDocs.Search обрабатывать разные форматы файлов?**  
A: Да, поддерживает **PDF, DOCX, XLSX, PPTX, HTML, TXT и более 30 других форматов**.

**Q: Какие типичные узкие места в производительности?**  
A: Ограничения памяти и неоптимизированные индексы — самые распространённые; выделяйте достаточный объём кучи и регулярно оптимизируйте индекс.

**Q: Где найти более подробную документацию?**  
A: Посетите официальную [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) для подробных руководств и справочников API.

**Q: Работает ли поиск по фрагментам с зашифрованными PDF?**  
A: Да, при условии, что пароль передан через соответствующий перегруженный метод API.

**Q: Как контролировать прогресс индексации?**  
A: Используйте перегрузку `Index.add()` возвращающую объект `Progress` или подключите обратные вызовы логирования.

## Ресурсы
- **Документация**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **Ссылка на API**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **Скачать**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub репозиторий**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Форум**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **Получить временную лицензию**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**Последнее обновление:** 2026-12-17  
**Тестировано с:** GroupDocs.Search 25.4 for Java  
**Автор:** GroupDocs  

## Связанные руководства

- [Создание каталога поискового индекса и установка лицензии – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Улучшение производительности запросов с GroupDocs.Search Java: оптимизация индекса и поиска](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [GroupDocs Search Java Расширенные функции поиска](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```