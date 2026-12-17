---
date: '2026-12-17'
description: เรียนรู้วิธีลดการใช้หน่วยความจำและเพิ่มประสิทธิภาพการค้นหาใน Java ด้วยการใช้
  temporary license พร้อมการทำดัชนีแบบ chunk‑based ของ GroupDocs.Search
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: เรียนรู้วิธีลดการใช้หน่วยความจำและเพิ่มประสิทธิภาพการค้นหาใน Java
  ด้วยการใช้ temporary license พร้อมการทำดัชนีแบบ chunk‑based ของ GroupDocs.Search
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: ลดการใช้หน่วยความจำด้วยการทำดัชนีแบบ chunk‑based ใน Java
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
title: ลดการใช้หน่วยความจำด้วยการทำดัชนีแบบ chunk‑based ใน Java
type: docs
url: /th/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# ลดการใช้หน่วยความจำด้วยการทำดัชนีแบบแบ่งส่วนใน Java

ในบทแนะนำนี้คุณจะ **ใช้ใบอนุญาตชั่วคราว** เพื่อเพิ่มเอกสารลงในดัชนีด้วยคุณลักษณะการค้นหาแบบแบ่งส่วนของ GroupDocs.Search วิธีการนี้ช่วยให้คุณจัดการกับคอลเลกชันเอกสารขนาดใหญ่—สัญญากฎหมาย, ตั๋วสนับสนุน, งานวิจัย—พร้อมกับ **ลดการใช้หน่วยความจำ** และ **เพิ่มประสิทธิภาพการค้นหา** อย่างมาก คุณจะได้เห็นวิธีตั้งค่าโฟลเดอร์ดัชนี, ป้อนแหล่งเอกสารหลายแหล่ง, เปิดใช้งานการค้นหาแบบแบ่งส่วน, และเรียกใช้การค้นหาแบบแบ่งส่วนครั้งแรกและต่อเนื่อง

## คำตอบอย่างรวดเร็ว
- **ขั้นตอนแรกคืออะไร?** สร้างโฟลเดอร์ดัชนีการค้นหา.  
- **ฉันจะรวมไฟล์หลายไฟล์ได้อย่างไร?** ใช้ `index.add()` สำหรับแต่ละโฟลเดอร์เอกสาร.  
- **ตัวเลือกใดที่เปิดใช้งานการค้นหาแบบแบ่งส่วน?** `options.setChunkSearch(true)`.  
- **ฉันสามารถค้นหาต่อหลังจากส่วนแรกได้หรือไม่?** ได้, เรียก `index.searchNext()` พร้อมกับโทเคน.  
- **ฉันต้องการใบอนุญาตหรือไม่?** การทดลองใช้ฟรีหรือใบอนุญาตชั่วคราวทำงานสำหรับการพัฒนา; จำเป็นต้องมีใบอนุญาตเต็มสำหรับการใช้งานจริง.  

## สิ่งที่คุณจะได้เรียนรู้
- วิธีสร้างดัชนีการค้นหาในโฟลเดอร์ที่ระบุ.  
- ขั้นตอนในการ **เพิ่มเอกสารลงในดัชนี** จากหลายตำแหน่ง.  
- การกำหนดค่าตัวเลือกการค้นหาเพื่อเปิดใช้งานการค้นหาแบบแบ่งส่วน.  
- การทำการค้นหาแบบแบ่งส่วนครั้งแรกและต่อเนื่อง.  
- สถานการณ์ในโลกจริงที่การค้นหาเอกสารแบบแบ่งส่วนโดดเด่น.  

## ข้อกำหนดเบื้องต้น
- **ไลบรารีที่จำเป็น**: GroupDocs.Search for Java 25.4 or later.  
- **การตั้งค่าสภาพแวดล้อม**: A compatible Java Development Kit (JDK) installed.  
- **ความรู้เบื้องต้นที่จำเป็น**: Basic Java programming and Maven familiarity.  

## การตั้งค่า GroupDocs.Search สำหรับ Java
เพื่อเริ่มต้น, ผสานรวม GroupDocs.Search เข้าในโครงการของคุณโดยใช้ Maven:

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

หรือดาวน์โหลดเวอร์ชันล่าสุดจาก [การปล่อย GroupDocs.Search สำหรับ Java](https://releases.groupdocs.com/search/java/).

### การรับใบอนุญาต
- **ทดลองใช้ฟรี** – ทดสอบคุณสมบัติหลักโดยไม่มีข้อผูกมัด.  
- **ใบอนุญาตชั่วคราว** – การเข้าถึงต่อเนื่องสำหรับการพัฒนา.  
- **ซื้อ** – ใบอนุญาตเต็มสำหรับการใช้งานในสภาพแวดล้อมการผลิต.  

## การค้นหาแบบแบ่งส่วนช่วยลดการใช้หน่วยความจำอย่างไร?
การค้นหาแบบแบ่งส่วนจะประมวลผลแต่ละเอกสารเป็นชุดของส่วนย่อยอิสระ (โดยทั่วไปคือย่อหน้า) โดยโหลดเฉพาะส่วนที่เกี่ยวข้องเข้าสู่หน่วยความจำเท่านั้น, ทำให้เครื่องยนต์หลีกเลี่ยงการอ่านไฟล์ทั้งหมด, ซึ่งลดการใช้ heap สูงสุดได้ถึง 80 % สำหรับ PDF ขนาดใหญ่ การออกแบบนี้จึง **ลดการใช้หน่วยความจำ** ขณะยังคงรักษาความหน่วงของการค้นหาให้ต่ำ

## วิธีเพิ่มเอกสารลงในดัชนี?
**คำตอบโดยตรง:** เรียก `index.add()` สำหรับแต่ละโฟลเดอร์ที่มีไฟล์ที่ต้องการให้ค้นหา; เมธอดจะสแกนโฟลเดอร์แบบเรียกซ้ำและเพิ่มเอกสารที่รองรับทุกประเภทลงในดัชนีในหนึ่งการดำเนินการ ซึ่งทำให้ไม่ต้องจัดการไฟล์ทีละไฟล์และเร่งความเร็วการนำเข้าจำนวนมาก

`SearchIndex` เป็นคลาสศูนย์กลางที่แสดงคอลเลกชันที่สามารถค้นหาได้บนดิสก์ หลังจากคุณสร้างอินสแตนซ์แล้ว การทำดัชนีและการค้นหาทั้งหมดจะไหลผ่านอ็อบเจ็กต์นี้

### 1. การสร้างดัชนี
**คำตอบโดยตรง:** สร้างอ็อบเจ็กต์ `SearchIndex` ด้วยเส้นทางที่ต้องการเก็บไฟล์ดัชนี, จากนั้นเรียก `index.create()` เพื่อเริ่มต้นโครงสร้างการจัดเก็บ การเรียกนี้จะสร้างโฟลเดอร์และไฟล์เมตาดาต้าที่จำเป็นในการใช้งานครั้งแรก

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

### 2. การเพิ่มเอกสารลงในดัชนี
**คำตอบโดยตรง:** ใช้เมธอด `index.add()` และส่งพาธเต็มของแต่ละโฟลเดอร์ต้นทาง; API จะตรวจจับรูปแบบที่รองรับโดยอัตโนมัติ (PDF, DOCX, XLSX, ฯลฯ) และสกัดข้อความที่ค้นหาได้เข้าสู่ดัชนี

`SearchOptions` เป็นอ็อบเจ็กต์การกำหนดค่าที่ให้คุณปรับแต่งวิธีการประมวลผลเอกสารระหว่างการทำดัชนีและการค้นหา คุณจะใช้มันต่อไปเพื่อเปิดใช้งานการค้นหาแบบแบ่งส่วน

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. การกำหนดค่าตัวเลือกการค้นหาสำหรับการค้นหาแบบแบ่งส่วน
**คำตอบโดยตรง:** ตั้งค่า `options.setChunkSearch(true)` บนอินสแตนซ์ `SearchOptions` ก่อนทำการค้นหา; นี้บอกเครื่องยนต์ให้แยกแต่ละเอกสารเป็นส่วนตรรกะ (โดยทั่วไปคือย่อหน้า) และคืนผลการจับคู่ต่อส่วนแทนที่จะเป็นไฟล์ทั้งหมด

`SearchResult` เก็บส่วนที่ตรงกัน, ตำแหน่ง, และคะแนนความเกี่ยวข้อง เมื่อเปิดใช้งานการค้นหาแบบแบ่งส่วน, แต่ละ `SearchResult` จะสอดคล้องกับส่วนเดียวของเอกสารต้นฉบับ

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

### 4. การดำเนินการค้นหาแบบแบ่งส่วนครั้งแรก
**คำตอบโดยตรง:** เรียก `index.search("your query", options)`; การเรียกนี้จะคืนคอลเลกชัน `SearchResult` สำหรับชุดแรกของส่วนที่ตรงกันและโทเคนที่แทนสถานะการค้นหาเพื่อดำเนินการต่อ

โทเคนที่คืนมานี้สำคัญสำหรับการแบ่งหน้าในชุดผลลัพธ์ขนาดใหญ่โดยไม่ต้องเรียกค้นทั้งหมดใหม่

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. การดำเนินการค้นหาแบบแบ่งส่วนต่อเนื่อง
**คำตอบโดยตรง:** ส่งโทเคนที่ได้จากการเรียกก่อนหน้าให้กับ `index.searchNext(token, options)`; ทำซ้ำจนกว่าเมธอดจะคืนค่า `null`, แสดงว่ารวบรวมส่วนที่ตรงทั้งหมดแล้ว

วิธีการเพิ่มส่วนนี้ช่วยให้การใช้หน่วยความจำต่ำ เพราะมีเพียงชุดส่วนปัจจุบันที่อยู่ในหน่วยความจำ

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## ทำไมต้องใช้การค้นหาแบบแบ่งส่วน?
การค้นหาแบบแบ่งส่วนจะแบ่งคอลเลกชันเอกสารขนาดมหาศาลเป็นชิ้นส่วนที่จัดการได้, ลดแรงกดดันของหน่วยความจำและเร่งเวลาตอบสนอง ด้วยการทำดัชนีระดับย่อหน้า หรือส่วน, เครื่องยนต์สามารถดึงเฉพาะส่วนที่เกี่ยวข้อง, ซึ่งลดการใช้ CPU และปรับปรุงความหน่วงสำหรับผู้ใช้ปลายสุด ประโยชน์นี้โดดเด่นเมื่อ:

1. ทีมกฎหมายต้องค้นหาข้อกำหนดเฉพาะในสัญญานับพัน.  
2. พอร์ทัลสนับสนุนลูกค้าต้องแสดงบทความฐานความรู้ที่เกี่ยวข้องทันที.  
3. นักวิจัยต้องคัดกรองชุดข้อมูลขนาดใหญ่โดยไม่ต้องโหลดไฟล์ทั้งหมดเข้าสู่หน่วยความจำ.  

ข้ออ้างอิงเชิงปริมาณ: GroupDocs.Search สามารถประมวลผล **PDF มากกว่า 500 หน้า** ในเวลาน้อยกว่า **2 วินาทีต่อส่วน** บนเซิร์ฟเวอร์ 8‑core มาตรฐาน, พร้อมกับรักษา peak heap ต่ำกว่า **200 MB**.

## วิธีที่แนวทางนี้เพิ่มประสิทธิภาพการค้นหา
**คำตอบโดยตรง:** ด้วยการค้นหาส่วนเล็ก ๆ แทนไฟล์ทั้งหมด, เครื่องยนต์สามารถข้ามส่วนที่ไม่เกี่ยวข้องได้เร็วขึ้น, ลดวงจร CPU, และเก็บเฉพาะส่วนที่กำลังทำงานในหน่วยความจำ, ซึ่งโดยตรงลดการใช้ **java search index memory** และให้เวลาตอบสนองที่เร็วขึ้น วิธีการที่มุ่งเป้าเช่นนี้ยังช่วยให้การแคชและการประมวลผลแบบขนานมีประสิทธิภาพมากขึ้น, ทำให้หลายคอร์สามารถจัดการส่วนต่าง ๆ พร้อมกัน, เพิ่มอัตราการทำงานบนเซิร์ฟเวอร์หลายคอร์

ประโยชน์เพิ่มเติมรวมถึง:

- การประมวลผลส่วนแบบขนานบนหลายคอร์.  
- การหยุดก่อนเมื่อตรงกับความเกี่ยวข้องสูงพบ.  

## การจัดการหน่วยความจำของดัชนีการค้นหา java
**คำตอบโดยตรง:** จัดสรร heap ของ JVM ให้เพียงพอ (เช่น `-Xmx2g` หรือสูงกว่า) ตามขนาดดัชนีที่คาดหวัง, รัน `index.optimize()` หลังจากการเพิ่มจำนวนมากเพื่อบีบอัดโครงสร้างดัชนี, และตรวจสอบการหยุดทำงานของ GC ด้วย VisualVM เพื่อหลีกเลี่ยงการกระตุกของความหน่วง

เคล็ดลับการปรับแต่งเพิ่มเติม:

- ใช้ `index.flush()` หลังจากแบตช์ขนาดใหญ่เพื่อเขียนข้อมูลชั่วคราวลงดิสก์.  
- เปิดใช้งาน `options.setMemoryLimit(256)` เพื่อจำกัดการใช้หน่วยความจำต่อการค้นหา.  

## พิจารณาด้านประสิทธิภาพ
- **การจัดการหน่วยความจำ** – Allocate sufficient heap space (`-Xmx`) for large indexes.  
- **การตรวจสอบทรัพยากร** – Keep an eye on CPU usage during indexing and search operations.  
- **การบำรุงรักษาดัชนี** – Periodically rebuild or clean the index to discard stale data.  

## ข้อผิดพลาดทั่วไปและการแก้ไขปัญหา
| ปัญหา | สาเหตุ | วิธีแก้ |
|-------|--------|--------|
| `OutOfMemoryError` ระหว่างการทำดัชนี | ขนาด heap ต่ำเกินไป | เพิ่ม heap ของ JVM (`-Xmx2g` หรือสูงกว่า) |
| ไม่มีผลลัพธ์ที่ส่งคืน | โทเคนส่วนไม่ได้รับการประมวลผล | ตรวจสอบให้แน่ใจว่า loop `while` ทำงานจนกว่า `getNextChunkSearchToken()` จะเป็น `null` |
| ประสิทธิภาพการค้นหาช้า | ดัชนีไม่ได้รับการปรับให้เหมาะสม | เรียก `index.optimize()` หลังจากการเพิ่มจำนวนมาก |

## คำถามที่พบบ่อย

**Q: การค้นหาแบบแบ่งส่วนคืออะไร?**  
A: การค้นหาแบบแบ่งส่วนจะแบ่งชุดข้อมูลเป็นชิ้นส่วนเล็ก ๆ, ทำให้สามารถสอบถามข้อมูลจำนวนมากได้อย่างมีประสิทธิภาพโดยไม่ต้องโหลดเอกสารทั้งหมดเข้าสู่หน่วยความจำ.

**Q: ฉันจะอัปเดตดัชนีด้วยไฟล์ใหม่ได้อย่างไร?**  
A: เพียงเรียก `index.add()` พร้อมพาธไปยังเอกสารใหม่; ดัชนีจะรวมไฟล์เหล่านั้นโดยอัตโนมัติ.

**Q: GroupDocs.Search รองรับรูปแบบไฟล์ต่าง ๆ หรือไม่?**  
A: ใช่, รองรับ **PDF, DOCX, XLSX, PPTX, HTML, TXT, และรูปแบบอื่น ๆ มากกว่า 30**.

**Q: จุดคอขวดด้านประสิทธิภาพทั่วไปคืออะไร?**  
A: ข้อจำกัดของหน่วยความจำและดัชนีที่ไม่ได้ปรับให้เหมาะสมเป็นสาเหตุหลัก; จัดสรร heap เพียงพอและปรับดัชนีเป็นประจำ.

**Q: ฉันสามารถหาเอกสารอ้างอิงเพิ่มเติมได้ที่ไหน?**  
A: เยี่ยมชม [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) สำหรับคู่มือเชิงลึกและอ้างอิง API.

**Q: การค้นหาแบบแบ่งส่วนทำงานกับ PDF ที่เข้ารหัสหรือไม่?**  
A: ใช่, ตราบใดที่คุณให้รหัสผ่านผ่านการโอเวอร์โหลด API ที่เหมาะสม.

**Q: ฉันจะตรวจสอบความคืบหน้าของการทำดัชนีได้อย่างไร?**  
A: ใช้โอเวอร์โหลด `Index.add()` ที่คืนค่าอ็อบเจ็กต์ `Progress` หรือเชื่อมต่อกับคอลแบ็กการบันทึก.

## แหล่งข้อมูล
- **เอกสาร**: [เอกสาร GroupDocs.Search สำหรับ Java](https://docs.groupdocs.com/search/java/)  
- **อ้างอิง API**: [อ้างอิง API ของ GroupDocs.Search](https://reference.groupdocs.com/search/java)  
- **ดาวน์โหลด**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [ที่เก็บ GitHub ของ GroupDocs.Search](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **การสนับสนุนฟรี**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **ใบอนุญาตชั่วคราว**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**อัปเดตล่าสุด:** 2026-12-17  
**ทดสอบกับ:** GroupDocs.Search 25.4 for Java  
**ผู้เขียน:** GroupDocs  

## บทแนะนำที่เกี่ยวข้อง

- [สร้างไดเรกทอรีดัชนีการค้นหาและตั้งค่าใบอนุญาต – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [ปรับปรุงประสิทธิภาพการสืบค้นด้วย GroupDocs.Search Java: ปรับดัชนีและการค้นหา](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [Groupdocs Search Java Advanced Search Features](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```