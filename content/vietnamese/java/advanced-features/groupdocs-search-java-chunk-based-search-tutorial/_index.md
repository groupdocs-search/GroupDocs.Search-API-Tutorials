---
date: '2026-12-17'
description: Tìm hiểu cách giảm việc sử dụng bộ nhớ và tăng hiệu suất tìm kiếm trong
  Java bằng cách sử dụng temporary license với chunk‑based indexing của GroupDocs.Search.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Tìm hiểu cách giảm việc sử dụng bộ nhớ và tăng hiệu suất tìm kiếm
  trong Java bằng cách sử dụng temporary license với chunk‑based indexing của GroupDocs.Search.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Giảm việc sử dụng bộ nhớ với chunk‑based indexing trong Java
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
title: Giảm việc sử dụng bộ nhớ với chunk‑based indexing trong Java
type: docs
url: /vi/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Giảm việc sử dụng bộ nhớ với chỉ mục dựa trên đoạn trong Java

Trong hướng dẫn này, bạn sẽ **sử dụng giấy phép tạm thời** để thêm tài liệu vào một chỉ mục với tính năng tìm kiếm dựa trên đoạn của GroupDocs.Search. Cách tiếp cận này cho phép bạn xử lý các bộ sưu tập tài liệu khổng lồ—hợp đồng pháp lý, phiếu hỗ trợ, bài báo nghiên cứu—trong khi **giảm việc sử dụng bộ nhớ** và **tăng hiệu suất tìm kiếm** một cách đáng kể. Bạn sẽ thấy cách thiết lập thư mục chỉ mục, cung cấp nhiều nguồn tài liệu, bật tìm kiếm dựa trên đoạn, và chạy cả truy vấn đoạn đầu tiên và các truy vấn đoạn tiếp theo.

## Câu trả lời nhanh
- **Câu hỏi: Bước đầu tiên là gì?** Tạo một thư mục chỉ mục tìm kiếm.  
- **Làm thế nào để tôi bao gồm nhiều tệp?** Sử dụng `index.add()` cho mỗi thư mục tài liệu.  
- **Tùy chọn nào bật tìm kiếm dựa trên đoạn?** `options.setChunkSearch(true)`.  
- **Tôi có thể tiếp tục tìm kiếm sau đoạn đầu tiên không?** Có, gọi `index.searchNext()` với token.  
- **Tôi có cần giấy phép không?** Bản dùng thử miễn phí hoặc giấy phép tạm thời hoạt động cho phát triển; giấy phép đầy đủ cần thiết cho môi trường sản xuất.  

## Những gì bạn sẽ học
- Cách tạo một chỉ mục tìm kiếm trong một thư mục được chỉ định.  
- Các bước để **thêm tài liệu vào chỉ mục** từ nhiều vị trí.  
- Cấu hình các tùy chọn tìm kiếm để bật tìm kiếm dựa trên đoạn.  
- Thực hiện các tìm kiếm dựa trên đoạn ban đầu và tiếp theo.  
- Các kịch bản thực tế mà tìm kiếm tài liệu dựa trên đoạn tỏa sáng.  

## Yêu cầu trước
Để làm theo hướng dẫn này, hãy chắc chắn rằng bạn có:

- **Thư viện yêu cầu**: GroupDocs.Search cho Java 25.4 hoặc mới hơn.  
- **Cài đặt môi trường**: Một Java Development Kit (JDK) tương thích đã được cài đặt.  
- **Kiến thức nền**: Lập trình Java cơ bản và quen thuộc với Maven.  

## Cài đặt GroupDocs.Search cho Java
Để bắt đầu, tích hợp GroupDocs.Search vào dự án của bạn bằng Maven:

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

Hoặc, tải phiên bản mới nhất từ [GroupDocs.Search for Java releases](https://releases.groupdocs.com/search/java/).

### Nhận giấy phép
Để thử nghiệm GroupDocs.Search:

- **Dùng thử miễn phí** – kiểm tra các tính năng cốt lõi mà không cần cam kết.  
- **Giấy phép tạm thời** – truy cập mở rộng cho phát triển.  
- **Mua** – giấy phép đầy đủ cho việc sử dụng trong môi trường sản xuất.  

## Tìm kiếm dựa trên đoạn giảm việc sử dụng bộ nhớ như thế nào?
Tìm kiếm dựa trên đoạn xử lý mỗi tài liệu như một chuỗi các đoạn độc lập (thường là các đoạn văn). Bằng cách chỉ tải các đoạn liên quan vào bộ nhớ, engine tránh việc đọc toàn bộ tệp, giúp giảm mức tiêu thụ heap tối đa lên đến 80 % trên các PDF lớn. Thiết kế này trực tiếp **giảm việc sử dụng bộ nhớ** đồng thời giữ độ trễ truy vấn thấp.

## Cách thêm tài liệu vào chỉ mục?
**Câu trả lời trực tiếp:** Gọi `index.add()` cho mỗi thư mục chứa các tệp bạn muốn tìm kiếm; phương thức sẽ quét thư mục một cách đệ quy và thêm mọi tài liệu được hỗ trợ vào chỉ mục trong một thao tác duy nhất. Điều này loại bỏ nhu cầu xử lý từng tệp một một cách thủ công và tăng tốc quá trình nhập dữ liệu hàng loạt.

`SearchIndex` là lớp trung tâm đại diện cho bộ sưu tập có thể tìm kiếm trên đĩa. Sau khi bạn khởi tạo nó, tất cả các thao tác lập chỉ mục và truy vấn sẽ đi qua đối tượng này.

### 1. Tạo chỉ mục
**Câu trả lời trực tiếp:** Tạo một đối tượng `SearchIndex` với đường dẫn nơi các tệp chỉ mục sẽ được lưu trữ, sau đó gọi `index.create()` để khởi tạo cấu trúc lưu trữ. Lệnh này sẽ tạo các thư mục và tệp metadata cần thiết khi sử dụng lần đầu.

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

### 2. Thêm tài liệu vào chỉ mục
**Câu trả lời trực tiếp:** Sử dụng phương thức `index.add()` và truyền đường dẫn tuyệt đối của mỗi thư mục nguồn; API sẽ tự động phát hiện các định dạng được hỗ trợ (PDF, DOCX, XLSX, v.v.) và trích xuất văn bản có thể tìm kiếm vào chỉ mục.

`SearchOptions` là một đối tượng cấu hình cho phép bạn tinh chỉnh cách tài liệu được xử lý trong quá trình lập chỉ mục và tìm kiếm. Bạn sẽ sử dụng nó sau này để bật các truy vấn dựa trên đoạn.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. Cấu hình tùy chọn tìm kiếm cho tìm kiếm dựa trên đoạn
**Câu trả lời trực tiếp:** Đặt `options.setChunkSearch(true)` trên một thể hiện `SearchOptions` trước khi thực hiện truy vấn; điều này thông báo cho engine chia mỗi tài liệu thành các đoạn logic (thường là các đoạn văn) và trả về các kết quả khớp theo đoạn thay vì toàn bộ tệp.

`SearchResult` chứa các đoạn khớp, vị trí của chúng và điểm liên quan. Khi tìm kiếm dựa trên đoạn được bật, mỗi `SearchResult` tương ứng với một đoạn riêng của tài liệu gốc.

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

### 4. Thực hiện tìm kiếm dựa trên đoạn ban đầu
**Câu trả lời trực tiếp:** Thực hiện `index.search("your query", options)`; lệnh này trả về một tập hợp `SearchResult` cho tập hợp các đoạn khớp đầu tiên và một token đại diện cho trạng thái tìm kiếm để tiếp tục.

Token trả về là cần thiết để phân trang qua các tập kết quả lớn mà không cần thực thi lại toàn bộ truy vấn.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. Tiếp tục tìm kiếm dựa trên đoạn
**Câu trả lời trực tiếp:** Truyền token trả về từ lời gọi trước vào `index.searchNext(token, options)`; lặp lại cho đến khi phương thức trả về `null`, cho biết đã lấy được tất cả các đoạn khớp.

Cách tiếp cận tăng dần này giữ việc sử dụng bộ nhớ ở mức thấp vì chỉ có lô đoạn hiện tại được giữ trong bộ nhớ.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Tại sao nên dùng tìm kiếm dựa trên đoạn?
Việc tìm kiếm dựa trên đoạn chia các bộ sưu tập tài liệu khổng lồ thành các phần có thể quản lý được, giảm áp lực bộ nhớ và tăng tốc thời gian phản hồi. Bằng cách lập chỉ mục ở mức đoạn hoặc phần, engine có thể chỉ truy xuất các đoạn liên quan, giảm mức tiêu thụ CPU và cải thiện độ trễ cho người dùng cuối. Điều này đặc biệt có lợi khi:

1. **Các đội ngũ pháp lý** cần tìm các điều khoản cụ thể trong hàng ngàn hợp đồng.  
2. **Cổng hỗ trợ khách hàng** phải hiển thị các bài viết kiến thức liên quan ngay lập tức.  
3. **Các nhà nghiên cứu** sàng lọc các bộ dữ liệu lớn mà không cần tải toàn bộ tệp vào bộ nhớ.  

Khẳng định định lượng: GroupDocs.Search có thể xử lý **PDF hơn 500 trang** trong thời gian dưới **2 giây mỗi đoạn** trên một máy chủ tiêu chuẩn 8‑core, đồng thời giữ mức heap tối đa dưới **200 MB**.

## Cách tiếp cận này tăng hiệu suất tìm kiếm
**Câu trả lời trực tiếp:** Bằng cách tìm kiếm các đoạn nhỏ hơn thay vì toàn bộ tệp, engine có thể bỏ qua các phần không liên quan sớm, giảm vòng CPU, và chỉ giữ đoạn đang hoạt động trong bộ nhớ, điều này trực tiếp giảm mức tiêu thụ **java search index memory** và mang lại thời gian phản hồi nhanh hơn. Cách tiếp cận có mục tiêu này cũng cho phép bộ nhớ đệm hiệu quả hơn và xử lý song song, cho phép nhiều lõi xử lý các đoạn khác nhau đồng thời, từ đó cải thiện thông lượng trên các máy chủ đa lõi.

Những lợi ích bổ sung bao gồm:
- Xử lý các đoạn song song trên nhiều lõi.  
- Dừng sớm khi tìm thấy kết quả có độ liên quan cao.  

## Quản lý bộ nhớ java search index
**Câu trả lời trực tiếp:** Phân bổ đủ heap cho JVM (ví dụ, `-Xmx2g` hoặc cao hơn) dựa trên kích thước chỉ mục dự kiến, chạy `index.optimize()` sau khi thêm hàng loạt để nén cấu trúc chỉ mục, và giám sát thời gian dừng của GC bằng VisualVM để tránh các đợt tăng độ trễ.

Những mẹo tinh chỉnh thêm:
- Sử dụng `index.flush()` sau các lô lớn để ghi dữ liệu tạm thời ra đĩa.  
- Bật `options.setMemoryLimit(256)` để giới hạn mức sử dụng bộ nhớ cho mỗi tìm kiếm.  

## Các cân nhắc về hiệu suất
- **Quản lý bộ nhớ** – Phân bổ đủ không gian heap (`-Xmx`) cho các chỉ mục lớn.  
- **Giám sát tài nguyên** – Theo dõi mức sử dụng CPU trong quá trình lập chỉ mục và tìm kiếm.  
- **Bảo trì chỉ mục** – Định kỳ xây dựng lại hoặc làm sạch chỉ mục để loại bỏ dữ liệu lỗi thời.  

## Những bẫy thường gặp & khắc phục sự cố
| Vấn đề | Tại sao xảy ra | Cách khắc phục |
|-------|----------------|----------------|
| `OutOfMemoryError` khi lập chỉ mục | Kích thước heap quá nhỏ | Tăng heap JVM (`-Xmx2g` hoặc cao hơn) |
| Không có kết quả trả về | Token đoạn không được xử lý | Đảm bảo vòng lặp `while` chạy cho đến khi `getNextChunkSearchToken()` trả về `null` |
| Hiệu suất tìm kiếm chậm | Chỉ mục chưa được tối ưu | Chạy `index.optimize()` sau khi thêm hàng loạt |

## Câu hỏi thường gặp

**Q: Tìm kiếm dựa trên đoạn là gì?**  
A: Tìm kiếm dựa trên đoạn chia bộ dữ liệu thành các phần nhỏ hơn, cho phép truy vấn hiệu quả trên khối lượng dữ liệu lớn mà không cần tải toàn bộ tài liệu vào bộ nhớ.

**Q: Làm thế nào để tôi cập nhật chỉ mục với các tệp mới?**  
A: Chỉ cần gọi `index.add()` với đường dẫn tới các tài liệu mới; chỉ mục sẽ tự động tích hợp chúng.

**Q: GroupDocs.Search có thể xử lý các định dạng tệp khác nhau không?**  
A: Có, nó hỗ trợ **PDF, DOCX, XLSX, PPTX, HTML, TXT, và hơn 30 định dạng khác**.

**Q: Các nút thắt hiệu suất điển hình là gì?**  
A: Các hạn chế về bộ nhớ và chỉ mục chưa được tối ưu là phổ biến nhất; hãy phân bổ đủ heap và thường xuyên tối ưu chỉ mục.

**Q: Tôi có thể tìm tài liệu chi tiết hơn ở đâu?**  
A: Truy cập tài liệu chính thức [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) để xem các hướng dẫn chi tiết và tham chiếu API.

**Q: Tìm kiếm dựa trên đoạn có hoạt động với PDF được mã hóa không?**  
A: Có, miễn là bạn cung cấp mật khẩu thông qua overload API phù hợp.

**Q: Làm sao tôi có thể giám sát tiến độ lập chỉ mục?**  
A: Sử dụng overload `Index.add()` trả về một đối tượng `Progress` hoặc kết nối vào các callback ghi log.

## Tài nguyên
- **Tài liệu**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **Tham chiếu API**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **Tải xuống**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Hỗ trợ miễn phí**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **Giấy phép tạm thời**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**Cập nhật lần cuối:** 2026-12-17  
**Đã kiểm tra với:** GroupDocs.Search 25.4 for Java  
**Tác giả:** GroupDocs  

---

## Các hướng dẫn liên quan

- [Tạo Thư mục Chỉ mục Tìm kiếm & Đặt Giấy phép – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Cải thiện Hiệu suất Truy vấn với GroupDocs.Search Java: Tối ưu Hóa Chỉ mục & Tìm kiếm](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [Tính năng Tìm kiếm Nâng cao của GroupDocs Search Java](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```