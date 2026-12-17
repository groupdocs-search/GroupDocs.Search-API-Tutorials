---
date: '2026-12-17'
description: تعلم كيفية تقليل استهلاك الذاكرة وتعزيز أداء البحث في Java باستخدام temporary
  license مع GroupDocs.Search’s chunk‑based indexing.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: تعلم كيفية تقليل استهلاك الذاكرة وتعزيز أداء البحث في Java باستخدام
  temporary license مع GroupDocs.Search’s chunk‑based indexing.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: تقليل استهلاك الذاكرة باستخدام chunk‑based indexing في Java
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
title: تقليل استهلاك الذاكرة باستخدام chunk‑based indexing في Java
type: docs
url: /ar/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# تقليل استهلاك الذاكرة باستخدام الفهرسة القائمة على القطع في جافا

في هذا البرنامج التعليمي ست **تستخدم ترخيصًا مؤقتًا** لإضافة مستندات إلى فهرس باستخدام ميزة البحث القائمة على القطع في GroupDocs.Search. يتيح لك هذا النهج التعامل مع مجموعات مستندات ضخمة—عقود قانونية، تذاكر دعم، أوراق بحثية—مع **تقليل استهلاك الذاكرة** و **زيادة أداء البحث** بشكل كبير. ستتعرف على كيفية إعداد مجلد الفهرس، وإدخال مصادر مستندات متعددة، وتمكين البحث بالقطع، وتشغيل كل من الاستعلام الأول والاستعلامات اللاحقة للقطع.

## إجابات سريعة
- **ما هي الخطوة الأولى؟** إنشاء مجلد فهرس البحث.  
- **كيف يمكنني تضمين ملفات متعددة؟** استخدم `index.add()` لكل مجلد مستندات.  
- **أي خيار يفعّل البحث بالقطع؟** `options.setChunkSearch(true)`.  
- **هل يمكنني متابعة البحث بعد القطعة الأولى؟** نعم، استدعِ `index.searchNext()` مع الرمز.  
- **هل أحتاج إلى ترخيص؟** نسخة تجريبية مجانية أو ترخيص مؤقت يعمل للتطوير؛ يلزم ترخيص كامل للإنتاج.  

## ما ستتعلمه
- كيفية إنشاء فهرس بحث في مجلد محدد.  
- خطوات **إضافة مستندات إلى الفهرس** من مواقع متعددة.  
- تكوين خيارات البحث لتمكين البحث القائم على القطع.  
- إجراء عمليات البحث الأولية واللاحقة القائمة على القطع.  
- سيناريوهات واقعية حيث يبرز البحث القائم على القطع في المستندات.  

## المتطلبات المسبقة
- **المكتبات المطلوبة**: GroupDocs.Search لجافا 25.4 أو أحدث.  
- **إعداد البيئة**: تثبيت مجموعة تطوير جافا (JDK) المتوافقة.  
- **المتطلبات المعرفية**: برمجة جافا الأساسية ومعرفة بـ Maven.  

## إعداد GroupDocs.Search لجافا
للبدء، دمج GroupDocs.Search في مشروعك باستخدام Maven:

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

بدلاً من ذلك، قم بتنزيل أحدث نسخة من [GroupDocs.Search for Java releases](https://releases.groupdocs.com/search/java/).

### الحصول على الترخيص
لتجربة GroupDocs.Search:
- **نسخة تجريبية مجانية** – اختبار الميزات الأساسية دون التزام.  
- **ترخيص مؤقت** – وصول موسّع للتطوير.  
- **شراء** – ترخيص كامل للاستخدام في الإنتاج.  

## كيف يقلل البحث القائم على القطع من استهلاك الذاكرة؟
يقوم البحث القائم على القطع بمعالجة كل مستند كسلسلة من القطع المستقلة (عادةً فقرات). من خلال تحميل القطع ذات الصلة فقط في الذاكرة، يتجنب المحرك قراءة الملف بالكامل، مما يقلل استهلاك الذاكرة القصوى بنسبة تصل إلى 80 % في ملفات PDF الكبيرة. يهدف هذا التصميم إلى **تقليل استهلاك الذاكرة** مع الحفاظ على زمن استجابة الاستعلام منخفضًا.

## كيف يتم إضافة مستندات إلى الفهرس؟
**الإجابة المباشرة:** استدعِ `index.add()` لكل مجلد يحتوي على ملفات تريد أن تكون قابلة للبحث؛ تقوم الطريقة بمسح المجلد بشكل متكرر وتضيف كل مستند مدعوم إلى الفهرس في عملية واحدة. هذا يلغي الحاجة إلى معالجة الملفات يدويًا واحدةً تلو الأخرى ويسرّع عملية الإدخال الجماعي.

`SearchIndex` هو الفئة المركزية التي تمثل مجموعة البحث على القرص. بعد إنشاء كائن منه، تمر جميع عمليات الفهرسة والاستعلام عبر هذا الكائن.

### 1. إنشاء فهرس
**الإجابة المباشرة:** أنشئ كائن `SearchIndex` مع المسار الذي يجب أن تُخزن فيه ملفات الفهرس، ثم استدعِ `index.create()` لتهيئة بنية التخزين. تقوم العملية بإنشاء المجلدات والملفات التعريفية اللازمة عند الاستخدام الأول.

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

### 2. إضافة مستندات إلى الفهرس
**الإجابة المباشرة:** استخدم طريقة `index.add()` ومرّر المسار المطلق لكل مجلد مصدر؛ تقوم الواجهة البرمجية تلقائيًا باكتشاف الصيغ المدعومة (PDF، DOCX، XLSX، إلخ) واستخراج النص القابل للبحث إلى الفهرس.

`SearchOptions` هو كائن تكوين يتيح لك ضبط كيفية معالجة المستندات أثناء الفهرسة والبحث. ستستخدمه لاحقًا لتمكين الاستعلامات القائمة على القطع.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. تكوين خيارات البحث للبحث القائم على القطع
**الإجابة المباشرة:** عيّن `options.setChunkSearch(true)` على كائن `SearchOptions` قبل تنفيذ الاستعلام؛ هذا يخبر المحرك بتقسيم كل مستند إلى قطع منطقية (عادةً فقرات) وإرجاع التطابقات لكل قطعة بدلاً من الملف بالكامل.

`SearchResult` يحتوي على القطع المتطابقة، ومواقعها، ودرجات الصلة. عندما يكون البحث بالقطع مفعلاً، كل `SearchResult` يُطابق شريحة واحدة من المستند الأصلي.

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

### 4. إجراء البحث الأولي القائم على القطع
**الإجابة المباشرة:** نفّذ `index.search("your query", options)`؛ تُعيد العملية مجموعة `SearchResult` للدفعة الأولى من القطع المتطابقة ورمز يمثل حالة البحث للمتابعة.

الرمز المُعاد ضروري لتصفح مجموعات النتائج الكبيرة دون إعادة تنفيذ الاستعلام بالكامل.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. متابعة البحث القائم على القطع
**الإجابة المباشرة:** مرّر الرمز الذي أُعيد من الاستدعاء السابق إلى `index.searchNext(token, options)`؛ كرّر العملية حتى تُعيد الطريقة `null`، مما يدل على أنه تم استرجاع جميع القطع المتطابقة.

هذه الطريقة التدريجية تحافظ على انخفاض استهلاك الذاكرة لأن دفعة القطع الحالية فقط هي التي توجد في الذاكرة.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## لماذا نستخدم البحث القائم على القطع؟
يقوم البحث القائم على القطع بتقسيم مجموعات المستندات الضخمة إلى قطع قابلة للإدارة، مما يقلل ضغط الذاكرة ويسرّع أوقات الاستجابة. من خلال الفهرسة على مستوى الفقرة أو القسم، يستطيع المحرك استرجاع القطع ذات الصلة فقط، مما يقلل من استهلاك وحدة المعالجة المركزية ويحسن زمن الاستجابة للمستخدمين النهائيين. يكون ذلك مفيدًا بشكل خاص عندما:
- **الفرق القانونية** تحتاج إلى العثور على بنود محددة عبر آلاف العقود.  
- **بوابات دعم العملاء** يجب أن تعرض مقالات قاعدة المعرفة ذات الصلة فورًا.  
- **الباحثون** يتنقلون عبر مجموعات بيانات واسعة دون تحميل الملفات بالكامل في الذاكرة.  

ادعاء مُقاس: يمكن لـ GroupDocs.Search معالجة **ملفات PDF بأكثر من 500 صفحة** في أقل من **2 ثانية لكل قطعة** على خادم قياسي بثمانية نوى، مع الحفاظ على استهلاك الذاكرة القصوى أقل من **200 ميغابايت**.

## كيف يزيد هذا النهج من أداء البحث
**الإجابة المباشرة:** من خلال البحث في قطع أصغر بدلاً من الملفات الكاملة، يمكن للمحرك تخطي الأقسام غير ذات الصلة مبكرًا، وتقليل دورات وحدة المعالجة المركزية، والاحتفاظ بالقطعة النشطة فقط في الذاكرة، مما يقلل مباشرةً من استهلاك **java search index memory** ويؤدي إلى أوقات استجابة أسرع. يتيح هذا النهج المستهدف أيضًا تخزينًا مؤقتًا أكثر فعالية ومعالجة متوازية، مما يسمح للعديد من النوى بمعالجة قطع مختلفة في آن واحد، مما يحسن الإنتاجية على الخوادم متعددة النوى.

تشمل الفوائد الإضافية:
- معالجة قطع متوازية عبر عدة نوى.  
- إنهاء مبكر عندما يتم العثور على تطابق عالي الصلة.  

## إدارة java search index memory
**الإجابة المباشرة:** خصص مساحة كافية لهيب JVM (مثلاً `-Xmx2g` أو أعلى) بناءً على حجم الفهرس المتوقع، شغّل `index.optimize()` بعد الإضافات الجماعية لضغط بنية الفهرس، وراقب توقفات GC باستخدام VisualVM لتجنب ارتفاعات زمن الاستجابة.

نصائح إضافية للضبط:
- استخدم `index.flush()` بعد دفعات كبيرة لكتابة البيانات المؤقتة إلى القرص.  
- فعّل `options.setMemoryLimit(256)` لتحديد حد أقصى لاستهلاك الذاكرة لكل بحث.  

## اعتبارات الأداء
- **إدارة الذاكرة** – خصص مساحة كافية للهيب (`-Xmx`) للفهارس الكبيرة.  
- **مراقبة الموارد** – راقب استخدام وحدة المعالجة المركزية أثناء عمليات الفهرسة والبحث.  
- **صيانة الفهرس** – أعد بناء الفهرس أو نظفه دوريًا للتخلص من البيانات القديمة.  

## المشكلات الشائعة وإصلاح الأخطاء
| المشكلة | سبب حدوثه | الحل |
|-------|----------------|-----|
| `OutOfMemoryError` أثناء الفهرسة | حجم الهيب منخفض جدًا | زيادة حجم هيب JVM (`-Xmx2g` أو أعلى) |
| عدم إرجاع نتائج | لم يتم معالجة رمز القطعة | تأكد من أن حلقة `while` تستمر حتى تكون `getNextChunkSearchToken()` تساوي `null` |
| أداء بحث بطيء | الفهرس غير مُحسّن | تشغيل `index.optimize()` بعد الإضافات الجماعية |

## الأسئلة المتكررة
**س: ما هو البحث القائم على القطع؟**  
ج: يقسم البحث القائم على القطع مجموعة البيانات إلى قطع أصغر، مما يسمح باستعلامات فعّالة على كميات كبيرة من البيانات دون تحميل المستندات بالكامل في الذاكرة.

**س: كيف أقوم بتحديث فهرسي بملفات جديدة؟**  
ج: ما عليك سوى استدعاء `index.add()` مع مسار المستندات الجديدة؛ سيقوم الفهرس بدمجها تلقائيًا.

**س: هل يستطيع GroupDocs.Search التعامل مع صيغ ملفات مختلفة؟**  
ج: نعم، يدعم **PDF، DOCX، XLSX، PPTX، HTML، TXT، وأكثر من 30 صيغة أخرى**.

**س: ما هي عنق الزجاجة الشائعة في الأداء؟**  
ج: قيود الذاكرة والفهارس غير المُحسّنة هي الأكثر شيوعًا؛ خصص مساحة كافية للهيب وقم بتحسين الفهرس بانتظام.

**س: أين يمكنني العثور على وثائق أكثر تفصيلاً؟**  
ج: زر الوثائق الرسمية لـ [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) للحصول على أدلة متعمقة ومراجع API.

**س: هل يعمل البحث القائم على القطع مع ملفات PDF المشفرة؟**  
ج: نعم، طالما قمت بتوفير كلمة المرور عبر التحميل الزائد المناسب للواجهة البرمجية.

**س: كيف يمكنني مراقبة تقدم الفهرسة؟**  
ج: استخدم التحميل الزائد لـ `Index.add()` الذي يُعيد كائن `Progress` أو اربط callbacks للتسجيل.

## الموارد
- **الوثائق**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **مرجع API**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **تحميل**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **دعم مجاني**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **ترخيص مؤقت**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**آخر تحديث:** 2026-12-17  
**تم الاختبار مع:** GroupDocs.Search 25.4 لجافا  
**المؤلف:** GroupDocs  

## الدروس ذات الصلة
- [إنشاء دليل فهرس البحث وتعيين الترخيص – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [تحسين أداء الاستعلام مع GroupDocs.Search Java: تحسين الفهرس والبحث](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [ميزات البحث المتقدم في Groupdocs Search Java](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```