---
date: 2026-12-04
description: Faceted search java'yı GroupDocs.Search kullanarak nasıl uygulayacağınızı,
  arama indeksleri oluşturmayı, java boolean sorgularını çalıştırmayı, sonuçları vurgulamayı
  ve sağlam uygulamalarda OCR'yi etkinleştirmeyi öğrenin.
is_root: true
keywords:
- faceted search java
- java boolean query
- create search index java
- highlight search results java
- ocr java
lastmod: 2026-12-04
og_description: Faceted search java'yı GroupDocs.Search kullanarak nasıl uygulayacağınızı,
  indeksler oluşturmayı, java boolean sorgularını çalıştırmayı, sonuçları vurgulamayı
  ve sağlam uygulamalarda OCR'yi etkinleştirmeyi öğrenin.
og_image_alt: Developer guide showing faceted search java workflow with GroupDocs.Search
og_title: GroupDocs.Search ile faceted search java nasıl uygulanır?
schemas:
- author: GroupDocs
  dateModified: '2026-12-04'
  description: Learn how to implement faceted search java using GroupDocs.Search,
    create search indexes, run java boolean queries, highlight results, and enable
    OCR in robust applications.
  headline: How to implement faceted search java with GroupDocs.Search for Java
  type: TechArticle
- description: Learn how to implement faceted search java using GroupDocs.Search,
    create search indexes, run java boolean queries, highlight results, and enable
    OCR in robust applications.
  name: How to implement faceted search java with GroupDocs.Search for Java
  steps:
  - name: set up the project
    text: Create a Maven or Gradle project and add the GroupDocs.Search dependency.
      Place your license file (`GroupDocs.Search.lic`) in the `src/main/resources`
      folder so the SDK can load it automatically.
  - name: create an index
    text: '`Index` is the core class that represents a searchable repository on disk.
      After you instantiate the `Index`, call `add` for each document you want searchable.
      The SDK automatically detects the file type and extracts text.'
  - name: enable OCR (implement OCR java)
    text: '`OcrOptions` configures the built‑in OCR engine. Attach the `OcrOptions`
      instance to the indexing call so scanned images are converted to searchable
      text.'
  - name: perform a search query
    text: '`SearchOptions` builds the query you send to the index. You can combine
      a **java boolean query** with faceted filters, wildcards, or regex patterns
      to narrow results further.'
  - name: highlight search results java
    text: '`Highlight` is a utility class that generates a highlighted version of
      the matched document. The API returns either a modified PDF file or an HTML
      snippet where every matching term is wrapped with the chosen styling.'
  - name: review and optimize
    text: Use the built‑in statistics API to monitor index size, memory consumption,
      and query latency. Adjust `maxMemoryUsage` or enable compression (`setCompression(true)`)
      to keep the index lean when handling millions of records.
  type: HowTo
- questions:
  - answer: Yes—you can chain facet filters and fuzzy queries in the same `SearchOptions`
      builder, allowing you to narrow results while tolerating misspellings.
    question: Can I use faceted search java together with fuzzy matching?
  - answer: It works only when you supply the correct password while adding the document
      to the index; the SDK then decrypts, highlights, and re‑encrypts the output.
    question: Does highlighting work on encrypted PDFs?
  - answer: The library reliably handles multi‑gigabyte indexes; enabling compression
      and tuning `maxMemoryUsage` lets you keep query times under 200 ms even with
      10 million documents.
    question: How large can an index become before performance degrades?
  - answer: Absolutely. Use `HighlightOptions.setColor(Color.YELLOW)` or provide a
      custom CSS class for HTML output via `setCssClass`.
    question: Is there a way to customize the highlight color?
  - answer: The examples were validated with GroupDocs.Search for Java 23.9.
    question: What version of GroupDocs.Search is tested with this guide?
  type: FAQPage
tags:
- search index
- GroupDocs.Search
- Java document processing
title: GroupDocs.Search ile faceted search java nasıl uygulanır?
type: docs
url: /tr/java/
weight: 10
---

# GroupDocs.Search for Java ile faceted arama java nasıl uygulanır

Bu kapsamlı rehberde GroupDocs.Search for Java kullanarak **faceted search java** uygulamayı ve **search index java** uygulamaları oluşturmayı öğrenecek, ayrıca **highlight search results java** nasıl yapılacağını göreceksiniz, böylece kullanıcılar PDF'lerde, Office dosyalarında, HTML sayfalarda ve daha fazlasında eşleşmeleri anında görebilir. İster hafif bir masaüstü yardımcı programı ister yüksek verimli bir kurumsal arama servisi oluşturuyor olun, aşağıdaki adımlar çeşitli formatların indekslenmesinden performansın ince ayarına ve bir **java boolean query** örneğinin çalıştırılmasına kadar her şeyi kapsar.

## Hızlı bakış

GroupDocs.Search for Java, şunları yapmanızı sağlayan zengin, kullanıma hazır bir araç kutusu sunar:

- **Çeşitli belge türlerini indeksleyin** – PDF'ler, DOCX, PPTX, XLSX, HTML ve 150+ diğer format.  
- **Gelişmiş sorgular çalıştırın** – Boolean, fuzzy, wildcard, phrase, regex ve faceted aramalar.  
- **Dil işleme özelliklerinden yararlanın** – Eş anlamlılar, yazım denetimi, homofon tespiti ve özel sözlükler.  
- **OCR entegrasyonu** – Tar scanned images'den metin çıkarın ve aranabilir indekse ekleyin.  
- **Performansı optimize edin** – Bellek kullanımını, indeks boyutunu ve sorgu yanıt sürelerini kontrol edin; çok gigabayt ölçeğine ulaşan indeksler için.  
- **Sonuçları vurgulayın** – Eşleşmeleri doğrudan orijinal belgede veya özelleştirilebilir renkler ve CSS sınıflarıyla bir HTML önizlemesinde gösterin.  

Aşağıda her yeteneği adım adım anlatan özel öğreticilerin seçilmiş bir listesi bulunmaktadır.

## Hızlı cevaplar
- **“highlight search results java” ne yapar?** Orijinal belge içinde veya oluşturulan bir HTML önizlemesinde eşleşen terimleri görsel olarak işaretler, böylece kullanıcılar ilgili bölümleri anında bulabilir.  
- **Faceted search java hangi kütüphane sağlar?** GroupDocs.Search for Java, sonuçları metadata alanlarına göre gruplandıran yerleşik faceted arama desteği içerir.  
- **Aynı API ile OCR java uygulayabilir miyim?** Evet—tek bir `OcrOptions` ayarıyla OCR motorunu etkinleştirin, aynı indeksleme iş akışı görüntülerden metin çıkaracaktır.  
- **Üretim kullanımı için lisansa ihtiyacım var mı?** Deneme süresi sona erdiğinde ticari bir lisans gereklidir.  
- **API Java 17 ve sonrası ile uyumlu mu?** Java 8+ tamamen desteklenir, Java 17 üzerinde test edilmiştir ve herhangi bir JVM‑uyumlu platformda çalışır.

## Faceted search java nedir?

Faceted search java, sonuçları yazar, tarih veya dosya türü gibi önceden tanımlanmış kategorilere göre daraltmanıza olanak tanır; tek bir sorguyu bir dizi filtreye dönüştürür. GroupDocs.Search kullanarak indeks oluştururken facet tanımları oluşturur, ardından `SearchOptions` oluşturucusuyla birleştirerek son kullanıcıların anında sonuçları dilimlemesini sağlarsınız.

## “highlight search results java” nedir?

**Java’da arama sonuçlarını vurgulamak, bir kullanıcının sorgusuna eşleşen kelimelere veya ifadelere arka plan renkleri veya kalın stil gibi görsel ipuçları uygulamaktır.** Bu teknik, kullanıcıların uzun belgeleri tarama süresini kısaltır ve genel arama kullanılabilirliğini artırır.

## Neden GroupDocs.Search for Java kullanmalısınız?

GroupDocs.Search for Java, standart bir 8‑core sunucuda **2 saniyeden kısa sürede 10 000 belge** indeksler ve sorgular, **150+ dosya formatını** destekler ve **tam koleksiyonu belleğe yüklemeden çok‑gigabayt indeksleri** işleyebilir. Ayrıca kutudan çıkar çıkmaz OCR, faceted arama ve eş anlamlı yönetimi sunan akıcı, iyi belgelenmiş bir API sağlar.

## Önkoşullar
- Java 8 veya daha yeni (Java 17 önerilir)  
- Bağımlılık yönetimi için Maven veya Gradle  
- Geçerli bir GroupDocs.Search for Java lisansı (deneme sürümü mevcut)  

## Adım adım rehber

### Adım 1: projeyi kurun
Maven veya Gradle projesi oluşturun ve GroupDocs.Search bağımlılığını ekleyin. Lisans dosyanızı (`GroupDocs.Search.lic`) `src/main/resources` klasörüne yerleştirin; böylece SDK otomatik olarak yükler.

### Adım 2: bir indeks oluşturun
`Index` disk üzerinde aranabilir bir depo temsil eden temel sınıftır.  
`Index` nesnesini örnekledikten sonra, aranabilir hâle getirmek istediğiniz her belge için `add` metodunu çağırın. SDK dosya tipini otomatik olarak algılar ve metni çıkarır.

### Adım 3: OCR'yi etkinleştirin (OCR java uygulayın)
`OcrOptions` yerleşik OCR motorunu yapılandırır.  
Tar scanned images'leri aranabilir metne dönüştürmek için `OcrOptions` örneğini indeksleme çağrısına ekleyin.

### Adım 4: bir arama sorgusu gerçekleştirin
`SearchOptions` indekse gönderdiğiniz sorguyu oluşturur.  
**java boolean query**'yi faceted filtreler, joker karakterler veya regex desenleriyle birleştirerek sonuçları daha da daraltabilirsiniz.

### Adım 5: highlight search results java
`Highlight` eşleşen belgenin vurgulanmış bir sürümünü üreten yardımcı sınıftır.  
API, her eşleşen terimin seçilen stil ile sarıldığı değiştirilmiş bir PDF dosyası veya bir HTML snippet'i döndürür.

### Adım 6: gözden geçirin ve optimize edin
Yerleşik istatistik API'sını kullanarak indeks boyutunu, bellek tüketimini ve sorgu gecikmesini izleyin. `maxMemoryUsage` değerini ayarlayın veya sıkıştırmayı (`setCompression(true)`) etkinleştirin; böylece milyonlarca kayıtla çalışırken indeksinizi ince tutabilirsiniz.

## java boolean query nasıl oluşturulur

`SearchOptions` oluşturucusunu yükleyin, her koşul için `addTerm` çağırın (`addTerm` sorguya tek bir arama terimi ekler) ve bunları `and`, `or` veya `not` operatörleriyle birleştirin. Örneğin, `builder.addTerm("title:Invoice").and().addTerm("date:[2023-01-01 TO 2023-12-31]")` 2023 yılı faturalarını bulmak için bir boolean sorgu oluşturur. Bu desen herhangi bir alan için çalışır ve karmaşık mantık için iç içe geçmeyi destekler.

## Yaygın sorunlar ve çözümler
- **Vurgulamalar görünmüyor:** Desteklenen bir çıktı formatı (HTML veya PDF) ile `HighlightOptions` nesnesi gönderdiğinizi doğrulayın.  
- **OCR metni kaçırıyor:** Dil paketlerinin yüklü olduğundan ve kaynak görüntülerin en az 300 dpi önerisine uygun olduğundan emin olun.  
- **Faceted arama boş bölmeler döndürüyor:** 2. adımda `Facet` tipiyle indekslediğiniz alanların faceted filtreleme için uygun olduğundan emin olun.  

## Sıkça sorulan sorular

**S: Faceted search java'yu fuzzy eşleşme ile birlikte kullanabilir miyim?**  
C: Evet—aynı `SearchOptions` oluşturucusunda facet filtrelerini ve fuzzy sorgularını zincirleyebilir, böylece sonuçları daraltırken yazım hatalarına tolerans gösterebilirsiniz.

**S: Vurgulama şifreli PDF'lerde çalışır mı?**  
C: Yalnızca belgeyi indekslerken doğru şifreyi sağladığınızda çalışır; SDK ardından belgeyi çözer, vurgular ve çıktıyı yeniden şifreler.

**S: Performans düşmeden bir indeks ne kadar büyük olabilir?**  
C: Kütüphane çok‑gigabayt indeksleri sorunsuz yönetir; sıkıştırma etkinleştirildiğinde ve `maxMemoryUsage` ayarlandığında 10 milyon belgeyle bile sorgu süreleri 200 ms altında tutulabilir.

**S: Vurgulama rengini özelleştirmek mümkün mü?**  
C: Kesinlikle. `HighlightOptions.setColor(Color.YELLOW)` kullanın veya HTML çıktısı için `setCssClass` ile özel bir CSS sınıfı sağlayın.

**S: Bu rehberde hangi GroupDocs.Search sürümü test edilmiştir?**  
C: Örnekler GroupDocs.Search for Java 23.9 ile doğrulanmıştır.

## Keşfedebileceğiniz ilgili konular
- **[Başlarken](./getting-started/)** – Kurulum, lisanslama ve “Hello World” arama uygulamasının temelleri.  
- **[İndeksleme](./indexing/)** – İndeks oluşturma, belge kaynakları ve performans ayarlarına derinlemesine bakış.  
- **[Arama](./searching/)** – Gelişmiş sorgu oluşturma, sonuç sayfalama ve sıralama.  
- **[Vurgulama](./highlighting/)** – Vurgulama görünümünü ve çıktı formatlarını özelleştirme rehberi.  
- **[Sözlükler ve Dil İşleme](./dictionaries-language-processing/)** – Eş anlamlılar ve yazım denetimi ile arama alaka düzeyini artırma.  
- **[Belge Yönetimi](./document-management/)** – Tüm indeksi yeniden oluşturmayarak belge ekleme, güncelleme ve silme.  
- **[OCR ve Görüntü Arama](./ocr-image-search/)** – Görüntülerden metin çıkarma ve ters görüntü aramaları yapma.  
- **[Gelişmiş Özellikler](./advanced-features/)** – Faceted arama, raporlama ve metadata‑tabanlı sorgular.  
- **[Arama Ağı](./search-network/)** – Dağıtık, bölümlenmiş arama kümeleri oluşturma.  
- **[Performans Optimizasyonu](./performance-optimization/)** – İndeks boyutunu küçültme ve sorgu hızını artırma stratejileri.  
- **[İstisna Yönetimi ve Günlükleme](./exception-handling-logging/)** – Sağlam, üretim‑hazır uygulamalar için en iyi uygulamalar.  
- **[Lisanslama ve Yapılandırma](./licensing-configuration/)** – Doğru lisans aktivasyonu ve çalışma zamanı yapılandırma ipuçları.  
- **[Metin Çıkarma ve İşleme](./text-extraction-processing/)** – Özel çıkarıcılar, segmentleyiciler ve karakter değiştirme kuralları.  
- **[Dokümantasyon](https://docs.groupdocs.com/search/java/)** – Ayrıntılı API dokümantasyonu ve kullanıcı kılavuzları  
- **[API Referansı](https://reference.groupdocs.com/search/java/)** – Tam metod ve sınıf referansları  
- **[GitHub Örnekleri](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)** – Örnek projeler ve kod parçacıkları  
- **[Ücretsiz Destek Forumu](https://forum.groupdocs.com/c/search)** – Sorularınız için topluluk yardımı  
- **[Ücretsiz Deneme İndir](https://releases.groupdocs.com/search/java)** – Satın almadan önce kütüphaneyi deneyin  

---

**Son Güncelleme:** 2026-12-04  
**Test Edilen Sürüm:** GroupDocs.Search for Java 23.9  
**Yazar:** GroupDocs

```text
Index index = new Index("path/to/index/folder");
```

```text
OcrOptions ocr = new OcrOptions();
ocr.setLanguage("eng");
ocr.setDpi(300);
```

```text
SearchOptions options = new SearchOptions()
    .setQuery("invoice")
    .setBooleanOperator(BooleanOperator.AND)
    .setFuzzy(true);
```

```text
HighlightOptions highlight = new HighlightOptions()
    .setColor(Color.YELLOW)
    .setCssClass("search-highlight");
HighlightResult result = Highlight.apply(searchResult, highlight);
```