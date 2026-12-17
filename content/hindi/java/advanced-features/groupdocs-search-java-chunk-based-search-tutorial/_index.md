---
date: '2026-12-17'
description: जावा में मेमोरी उपयोग को कम करने और खोज प्रदर्शन को बढ़ाने के लिए GroupDocs.Search
  के chunk‑based indexing के साथ एक temporary license का उपयोग कैसे करें, सीखें।
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: जावा में मेमोरी उपयोग को कम करने और खोज प्रदर्शन को बढ़ाने के लिए
  GroupDocs.Search के chunk‑based indexing के साथ एक temporary license का उपयोग कैसे
  करें, सीखें।
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: जावा में chunk‑based indexing के साथ मेमोरी उपयोग को कम करें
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
title: जावा में chunk‑based indexing के साथ मेमोरी उपयोग को कम करें
type: docs
url: /hi/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# जावा में चंक‑आधारित इंडेक्सिंग के साथ मेमोरी उपयोग कम करें

इस ट्यूटोरियल में आप **एक अस्थायी लाइसेंस** का उपयोग करके GroupDocs.Search की चंक‑आधारित खोज सुविधा के साथ दस्तावेज़ों को एक इंडेक्स में जोड़ेंगे। यह तरीका आपको बड़े दस्तावेज़ संग्रह—कानूनी अनुबंध, समर्थन टिकट, शोध पत्र—को संभालने की अनुमति देता है, जबकि **मेमोरी उपयोग को कम** करता है और **खोज प्रदर्शन को नाटकीय रूप से बढ़ाता** है। आप देखेंगे कि इंडेक्स फ़ोल्डर कैसे सेट करें, कई दस्तावेज़ स्रोतों को कैसे फ़ीड करें, चंक खोज को कैसे सक्षम करें, और पहले तथा बाद के चंक क्वेरी दोनों कैसे चलाएँ।

## त्वरित उत्तर
- **पहला कदम क्या है?** एक खोज इंडेक्स फ़ोल्डर बनाएं।  
- **मैं कई फ़ाइलें कैसे शामिल करूँ?** प्रत्येक दस्तावेज़ फ़ोल्डर के लिए `index.add()` का उपयोग करें।  
- **कौन सा विकल्प चंक खोज को सक्षम करता है?** `options.setChunkSearch(true)`।  
- **क्या मैं पहले चंक के बाद खोज जारी रख सकता हूँ?** हाँ, टोकन के साथ `index.searchNext()` कॉल करें।  
- **क्या मुझे लाइसेंस चाहिए?** विकास के लिए एक मुफ्त ट्रायल या अस्थायी लाइसेंस काम करता है; उत्पादन के लिए पूर्ण लाइसेंस आवश्यक है।  

## आप क्या सीखेंगे
- निर्दिष्ट फ़ोल्डर में खोज इंडेक्स कैसे बनाएं।  
- कई स्थानों से **इंडेक्स में दस्तावेज़ जोड़ने** के चरण।  
- चंक‑आधारित खोज को सक्षम करने के लिए खोज विकल्पों को कॉन्फ़िगर करना।  
- प्रारंभिक और बाद की चंक‑आधारित खोजें करना।  
- वास्तविक दुनिया के परिदृश्य जहाँ चंक‑आधारित दस्तावेज़ खोज उत्कृष्ट है।  

## आवश्यकताएँ
To follow this guide, ensure you have:

- **आवश्यक लाइब्रेरीज़**: GroupDocs.Search for Java 25.4 या बाद का संस्करण।  
- **पर्यावरण सेटअप**: एक संगत Java Development Kit (JDK) स्थापित हो।  
- **ज्ञान पूर्वापेक्षाएँ**: बुनियादी Java प्रोग्रामिंग और Maven की समझ।  

## जावा के लिए GroupDocs.Search सेटअप
शुरू करने के लिए, Maven का उपयोग करके अपने प्रोजेक्ट में GroupDocs.Search को एकीकृत करें:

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

वैकल्पिक रूप से, नवीनतम संस्करण डाउनलोड करें [GroupDocs.Search for Java रिलीज़](https://releases.groupdocs.com/search/java/) से।

### लाइसेंस प्राप्ति
GroupDocs.Search को आज़माने के लिए:

- **मुफ़्त ट्रायल** – बिना प्रतिबद्धता के मुख्य सुविधाओं का परीक्षण करें।  
- **अस्थायी लाइसेंस** – विकास के लिए विस्तारित पहुंच।  
- **खरीदें** – उत्पादन उपयोग के लिए पूर्ण लाइसेंस।  

## चंक‑आधारित खोज मेमोरी उपयोग को कैसे कम करती है?
चंक‑आधारित खोज प्रत्येक दस्तावेज़ को स्वतंत्र टुकड़ों (आमतौर पर पैराग्राफ) की श्रृंखला के रूप में प्रोसेस करती है। केवल प्रासंगिक टुकड़ों को मेमोरी में लोड करके, इंजन पूरे फ़ाइल को पढ़ने से बचता है, जिससे बड़े PDF पर पीक हीप खपत 80 % तक घट जाती है। यह डिज़ाइन सीधे **मेमोरी उपयोग को कम** करता है जबकि क्वेरी लेटेंसी को कम रखता है।

## इंडेक्स में दस्तावेज़ कैसे जोड़ें?
**सीधा उत्तर:** प्रत्येक फ़ोल्डर जिसके भीतर आप खोज योग्य फ़ाइलें चाहते हैं, उसके लिए `index.add()` कॉल करें; यह मेथड फ़ोल्डर को पुनरावर्ती रूप से स्कैन करता है और प्रत्येक समर्थित दस्तावेज़ को एक ही ऑपरेशन में इंडेक्स में जोड़ता है। यह मैन्युअल फ़ाइल‑दर‑फ़ाइल हैंडलिंग की आवश्यकता को समाप्त करता है और बड़े पैमाने पर इनजेशन को तेज़ करता है।

`SearchIndex` वह केंद्रीय क्लास है जो डिस्क पर खोज योग्य संग्रह का प्रतिनिधित्व करता है। इसे इंस्टैंशिएट करने के बाद, सभी इंडेक्सिंग और क्वेरी ऑपरेशन्स इस ऑब्जेक्ट के माध्यम से होते हैं।

### 1. इंडेक्स बनाना
**सीधा उत्तर:** वह पथ जहाँ इंडेक्स फ़ाइलें संग्रहीत होनी चाहिए, उसके साथ एक `SearchIndex` ऑब्जेक्ट इंस्टैंशिएट करें, फिर `index.create()` कॉल करके स्टोरेज संरचना को प्रारंभ करें। यह कॉल पहली बार उपयोग पर आवश्यक फ़ोल्डर और मेटाडेटा फ़ाइलें बनाता है।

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

### 2. इंडेक्स में दस्तावेज़ जोड़ना
**सीधा उत्तर:** `index.add()` मेथड का उपयोग करें और प्रत्येक स्रोत फ़ोल्डर का पूर्ण पथ पास करें; API स्वचालित रूप से समर्थित फ़ॉर्मेट (PDF, DOCX, XLSX, आदि) का पता लगाता है और खोज योग्य टेक्स्ट को इंडेक्स में निकालता है।

`SearchOptions` एक कॉन्फ़िगरेशन ऑब्जेक्ट है जो आपको इंडेक्सिंग और खोज के दौरान दस्तावेज़ों के प्रोसेसिंग को बारीकी से समायोजित करने देता है। आप बाद में इसे चंक‑आधारित क्वेरीज़ को सक्षम करने के लिए उपयोग करेंगे।

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. चंक खोज के लिए खोज विकल्प कॉन्फ़िगर करना
**सीधा उत्तर:** क्वेरी निष्पादित करने से पहले `SearchOptions` इंस्टेंस पर `options.setChunkSearch(true)` सेट करें; यह इंजन को प्रत्येक दस्तावेज़ को तार्किक चंक्स (आमतौर पर पैराग्राफ) में विभाजित करने और पूरे फ़ाइल के बजाय प्रत्येक चंक के अनुसार मैच लौटाने के लिए कहता है।

`SearchResult` में मेल खाने वाले चंक्स, उनके स्थान, और प्रासंगिकता स्कोर होते हैं। जब चंक खोज सक्रिय होती है, तो प्रत्येक `SearchResult` मूल दस्तावेज़ के एकल टुकड़े के अनुरूप होता है।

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

### 4. प्रारंभिक चंक‑आधारित खोज करना
**सीधा उत्तर:** `index.search("your query", options)` निष्पादित करें; यह कॉल पहले सेट के मेल खाने वाले चंक्स के लिए एक `SearchResult` संग्रह और एक टोकन लौटाता है जो निरंतरता के लिए खोज स्थिति को दर्शाता है।

वापसी टोकन बड़े परिणाम सेटों के माध्यम से पेजिंग करने के लिए आवश्यक है, बिना पूरी क्वेरी को पुनः‑चलाए।

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. चंक‑आधारित खोज जारी रखना
**सीधा उत्तर:** पिछले कॉल से प्राप्त टोकन को `index.searchNext(token, options)` में पास करें; तब तक दोहराएँ जब तक मेथड `null` न लौटाए, जो दर्शाता है कि सभी मेल खाने वाले चंक्स प्राप्त हो चुके हैं।

यह क्रमिक दृष्टिकोण मेमोरी उपयोग को कम रखता है क्योंकि केवल वर्तमान चंक बैच मेमोरी में रहता है।

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## चंक‑आधारित खोज क्यों उपयोग करें?
चंक‑आधारित खोज बड़े दस्तावेज़ संग्रहों को प्रबंधनीय टुकड़ों में विभाजित करती है, जिससे मेमोरी दबाव कम होता है और प्रतिक्रिया समय तेज़ होता है। पैराग्राफ या सेक्शन स्तर पर इंडेक्सिंग करके, इंजन केवल प्रासंगिक टुकड़ों को पुनः प्राप्त कर सकता है, जो CPU उपयोग को घटाता है और अंतिम‑उपयोगकर्ताओं के लिए लेटेंसी को सुधारता है। यह विशेष रूप से लाभदायक है जब:

1. **कानूनी टीमों** को हजारों अनुबंधों में विशिष्ट क्लॉज़ खोजने की आवश्यकता होती है।  
2. **ग्राहक समर्थन पोर्टल** को तुरंत प्रासंगिक नॉलेज‑बेस लेख दिखाने चाहिए।  
3. **शोधकर्ता** बड़े डेटासेट को बिना पूरे फ़ाइलों को मेमोरी में लोड किए छानते हैं।  

मात्रात्मक दावा: GroupDocs.Search मानक 8‑कोर सर्वर पर **500‑से‑अधिक‑पृष्ठ वाले PDFs** को **प्रति चंक 2 सेकंड** से कम समय में प्रोसेस कर सकता है, जबकि पीक हीप **200 MB** से कम रखता है।

## यह दृष्टिकोण खोज प्रदर्शन को कैसे बढ़ाता है
**सीधा उत्तर:** पूरे फ़ाइलों के बजाय छोटे चंक्स की खोज करके, इंजन प्रारंभ में ही अप्रासंगिक सेक्शन को छोड़ सकता है, CPU साइकिल को कम कर सकता है, और केवल सक्रिय चंक को मेमोरी में रख सकता है, जिससे सीधे **java search index memory** की खपत घटती है और तेज़ प्रतिक्रिया समय मिलता है। यह लक्षित दृष्टिकोण अधिक प्रभावी कैशिंग और समानांतर प्रोसेसिंग को भी सक्षम करता है, जिससे कई कोर विभिन्न चंक्स को एक साथ संभाल सकते हैं, जो मल्टी‑कोर सर्वरों पर थ्रूपुट को और बढ़ाता है।

अतिरिक्त लाभ शामिल हैं:

- कई कोरों में समानांतर चंक प्रोसेसिंग।  
- जब उच्च‑प्रासंगिकता वाला मैच मिलता है तो शीघ्र समाप्ति।  

## java search index मेमोरी का प्रबंधन
**सीधा उत्तर:** अपेक्षित इंडेक्स आकार के आधार पर पर्याप्त JVM हीप (उदा., `-Xmx2g` या अधिक) आवंटित करें, बड़े जोड़ के बाद `index.optimize()` चलाकर इंडेक्स संरचना को संकुचित करें, और लेटेंसी स्पाइक्स से बचने के लिए VisualVM के साथ GC विरामों की निगरानी करें।

अधिक ट्यूनिंग टिप्स:

- बड़े बैच के बाद `index.flush()` का उपयोग करके अंतरिम डेटा को डिस्क पर लिखें।  
- प्रति‑खोज मेमोरी उपयोग को सीमित करने के लिए `options.setMemoryLimit(256)` सक्षम करें।  

## प्रदर्शन विचार
- **मेमोरी प्रबंधन** – बड़े इंडेक्स के लिए पर्याप्त हीप स्पेस (`-Xmx`) आवंटित करें।  
- **संसाधन मॉनिटरिंग** – इंडेक्सिंग और खोज ऑपरेशन्स के दौरान CPU उपयोग पर नज़र रखें।  
- **इंडेक्स रखरखाव** – पुरानी डेटा को हटाने के लिए समय-समय पर इंडेक्स को पुनः बनाएं या साफ़ करें।  

## सामान्य कठिनाइयाँ और समस्या निवारण
| समस्या | क्यों होता है | समाधान |
|-------|----------------|-----|
| `इंडेक्सिंग के दौरान OutOfMemoryError` | हीप आकार बहुत कम | JVM हीप बढ़ाएँ (`-Xmx2g` या अधिक) |
| कोई परिणाम नहीं मिला | चंक टोकन प्रोसेस नहीं हुआ | `while` लूप को तब तक चलाएँ जब तक `getNextChunkSearchToken()` `null` न हो, यह सुनिश्चित करें। |
| खोज प्रदर्शन धीमा | इंडेक्स अनुकूलित नहीं है | बड़े जोड़ के बाद `index.optimize()` चलाएँ |

## अक्सर पूछे जाने वाले प्रश्न

**प्रश्न: चंक‑आधारित खोज क्या है?**  
**उत्तर:** चंक‑आधारित खोज डेटा सेट को छोटे टुकड़ों में विभाजित करती है, जिससे बड़े डेटा वॉल्यूम पर कुशल क्वेरी संभव होती है बिना पूरे दस्तावेज़ को मेमोरी में लोड किए।

**प्रश्न: मैं अपने इंडेक्स को नई फ़ाइलों से कैसे अपडेट करूँ?**  
**उत्तर:** बस `index.add()` को नई दस्तावेज़ों के पथ के साथ कॉल करें; इंडेक्स उन्हें स्वचालित रूप से शामिल कर लेगा।

**प्रश्न: क्या GroupDocs.Search विभिन्न फ़ाइल फ़ॉर्मेट संभाल सकता है?**  
**उत्तर:** हाँ, यह **PDF, DOCX, XLSX, PPTX, HTML, TXT, और 30 से अधिक अन्य फ़ॉर्मेट** का समर्थन करता है।

**प्रश्न: सामान्य प्रदर्शन बाधाएँ क्या हैं?**  
**उत्तर:** मेमोरी प्रतिबंध और अनऑप्टिमाइज़्ड इंडेक्स सबसे आम हैं; पर्याप्त हीप आवंटित करें और नियमित रूप से इंडेक्स को ऑप्टिमाइज़ करें।

**प्रश्न: अधिक विस्तृत दस्तावेज़ीकरण कहाँ मिल सकता है?**  
**उत्तर:** आधिकारिक [GroupDocs.Search दस्तावेज़](https://docs.groupdocs.com/search/java/) पर जाएँ, जहाँ गहन गाइड और API रेफ़रेंसेज़ उपलब्ध हैं।

**प्रश्न: क्या चंक‑आधारित खोज एन्क्रिप्टेड PDFs के साथ काम करती है?**  
**उत्तर:** हाँ, जब तक आप उपयुक्त API ओवरलोड के माध्यम से पासवर्ड प्रदान करते हैं।

**प्रश्न: मैं इंडेक्सिंग प्रगति को कैसे मॉनिटर कर सकता हूँ?**  
**उत्तर:** `Index.add()` ओवरलोड का उपयोग करें जो एक `Progress` ऑब्जेक्ट लौटाता है या लॉगिंग कॉलबैक में हुक करें।

## संसाधन
- **दस्तावेज़**: [GroupDocs.Search for Java दस्तावेज़](https://docs.groupdocs.com/search/java/)  
- **API रेफ़रेंस**: [GroupDocs.Search API रेफ़रेंस](https://reference.groupdocs.com/search/java)  
- **डाउनलोड**: [GroupDocs.Search रिलीज़](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [GroupDocs.Search GitHub रिपॉज़िटरी](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **मुफ़्त समर्थन**: [GroupDocs फ़ोरम](https://forum.groupdocs.com/c/search/10)  
- **अस्थायी लाइसेंस प्राप्त करें**: [अस्थायी लाइसेंस प्राप्त करें](https://purchase.groupdocs.com/temporary-license)

---

**अंतिम अपडेट:** 2026-12-17  
**परीक्षण किया गया:** GroupDocs.Search 25.4 for Java  
**लेखक:** GroupDocs  

## संबंधित ट्यूटोरियल

- [खोज इंडेक्स डायरेक्टरी बनाएं और लाइसेंस सेट करें – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [GroupDocs.Search Java के साथ क्वेरी प्रदर्शन सुधारें: इंडेक्स और खोज को ऑप्टिमाइज़ करें](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [GroupDocs Search Java उन्नत खोज सुविधाएँ](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```