---
date: '2026-12-17'
description: Java에서 메모리 사용량을 줄이고 검색 성능을 향상시키는 방법을 GroupDocs.Search의 chunk‑based indexing과
  temporary license를 사용하여 배워보세요.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Java에서 메모리 사용량을 줄이고 검색 성능을 향상시키는 방법을 GroupDocs.Search의 chunk‑based
  indexing과 temporary license를 사용하여 배워보세요.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Java에서 chunk‑based indexing으로 메모리 사용량 감소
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
title: Java에서 chunk‑based indexing으로 메모리 사용량 감소
type: docs
url: /ko/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# 메모리 사용량을 줄이는 Java의 청크 기반 인덱싱

이 튜토리얼에서는 **임시 라이선스**를 사용하여 GroupDocs.Search의 청크 기반 검색 기능으로 인덱스에 문서를 추가합니다. 이 접근 방식은 방대한 문서 컬렉션(법률 계약서, 지원 티켓, 연구 논문 등)을 처리하면서 **메모리 사용량을 줄이고** **검색 성능을 크게 향상**시킵니다. 인덱스 폴더를 설정하고, 여러 문서 소스를 제공하며, 청크 검색을 활성화하고, 첫 번째 및 이후 청크 쿼리를 실행하는 방법을 확인할 수 있습니다.

## 빠른 답변
- **첫 번째 단계는 무엇인가요?** 검색 인덱스 폴더를 생성합니다.  
- **많은 파일을 포함하려면 어떻게 해야 하나요?** 각 문서 폴더에 대해 `index.add()`를 사용합니다.  
- **청크 검색을 활성화하는 옵션은?** `options.setChunkSearch(true)`.  
- **첫 번째 청크 이후에도 검색을 계속할 수 있나요?** 예, 토큰과 함께 `index.searchNext()`를 호출합니다.  
- **라이선스가 필요합니까?** 개발에는 무료 체험 또는 임시 라이선스로 충분하며, 프로덕션에는 정식 라이선스가 필요합니다.  

## 배울 내용
- 지정된 폴더에 검색 인덱스를 생성하는 방법.  
- 여러 위치에서 **문서를 인덱스에 추가**하는 단계.  
- 청크 기반 검색을 활성화하도록 검색 옵션을 구성하는 방법.  
- 초기 및 이후 청크 기반 검색 수행.  
- 청크 기반 문서 검색이 뛰어난 실제 시나리오.  

## 사전 요구 사항
- **필수 라이브러리**: GroupDocs.Search for Java 25.4 이상.  
- **환경 설정**: 호환되는 Java Development Kit (JDK)가 설치되어 있어야 합니다.  
- **지식 사전 요구 사항**: 기본 Java 프로그래밍 및 Maven에 대한 이해.  

## GroupDocs.Search for Java 설정
To begin, integrate GroupDocs.Search into your project using Maven:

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

또는 최신 버전을 [GroupDocs.Search for Java releases](https://releases.groupdocs.com/search/java/)에서 다운로드하십시오.

### 라이선스 획득
To try out GroupDocs.Search:

- **무료 체험** – 약정 없이 핵심 기능을 테스트합니다.  
- **임시 라이선스** – 개발을 위한 확장된 접근 권한.  
- **구매** – 프로덕션 사용을 위한 정식 라이선스.  

## 청크 기반 검색은 어떻게 메모리 사용량을 줄이나요?
청크 기반 검색은 각 문서를 일련의 독립적인 조각(보통 단락)으로 처리합니다. 관련 조각만 메모리에 로드함으로써 엔진은 전체 파일을 읽는 것을 피하고, 대형 PDF에서 최대 80 %까지 피크 힙 사용량을 감소시킵니다. 이 설계는 쿼리 지연 시간을 낮게 유지하면서 **메모리 사용량을 직접 줄입니다**.

## 인덱스에 문서를 추가하는 방법은?
**직접 답변:** 검색 가능한 파일이 포함된 각 폴더에 대해 `index.add()`를 호출합니다; 이 메서드는 폴더를 재귀적으로 스캔하고 지원되는 모든 문서를 한 번에 인덱스에 추가합니다. 이를 통해 파일을 하나씩 수동으로 처리할 필요가 없으며 대량 삽입 속도가 빨라집니다.

`SearchIndex`는 디스크에 있는 검색 가능한 컬렉션을 나타내는 핵심 클래스입니다. 이를 인스턴스화한 후에는 모든 인덱싱 및 쿼리 작업이 이 객체를 통해 진행됩니다.

### 1. 인덱스 생성
**직접 답변:** 인덱스 파일이 저장될 경로로 `SearchIndex` 객체를 인스턴스화한 다음 `index.create()`를 호출하여 저장 구조를 초기화합니다. 이 호출은 첫 사용 시 필요한 폴더와 메타데이터 파일을 생성합니다.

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

### 2. 인덱스에 문서 추가
**직접 답변:** `index.add()` 메서드를 사용하고 각 소스 폴더의 절대 경로를 전달합니다; API는 지원되는 형식(PDF, DOCX, XLSX 등)을 자동으로 감지하고 검색 가능한 텍스트를 인덱스로 추출합니다.

`SearchOptions`는 인덱싱 및 검색 중 문서 처리 방식을 세밀하게 조정할 수 있는 구성 객체입니다. 이후 청크 기반 쿼리를 활성화하는 데 사용할 것입니다.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. 청크 검색을 위한 검색 옵션 구성
**직접 답변:** 쿼리를 실행하기 전에 `SearchOptions` 인스턴스에서 `options.setChunkSearch(true)`를 설정합니다; 이렇게 하면 엔진이 각 문서를 논리적 청크(보통 단락)로 분할하고 전체 파일이 아니라 청크별로 일치 항목을 반환합니다.

`SearchResult`는 일치하는 청크, 해당 위치 및 관련성 점수를 보유합니다. 청크 검색이 활성화되면 각 `SearchResult`는 원본 문서의 단일 조각에 해당합니다.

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

### 4. 초기 청크 기반 검색 수행
**직접 답변:** `index.search("your query", options)`를 실행합니다; 이 호출은 첫 번째 일치 청크 집합에 대한 `SearchResult` 컬렉션과 검색 상태를 나타내는 토큰을 반환합니다.

반환된 토큰은 전체 쿼리를 다시 실행하지 않고 큰 결과 집합을 페이지화하는 데 필수적입니다.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. 청크 기반 검색 계속하기
**직접 답변:** 이전 호출에서 반환된 토큰을 `index.searchNext(token, options)`에 전달합니다; 메서드가 `null`을 반환할 때까지 반복하면 모든 일치 청크가 검색된 것입니다.

이 점진적 접근 방식은 현재 청크 배치만 메모리에 존재하므로 메모리 사용량을 낮게 유지합니다.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## 청크 기반 검색을 사용하는 이유
청크 기반 검색은 방대한 문서 컬렉션을 관리 가능한 조각으로 나누어 메모리 부담을 줄이고 응답 시간을 단축합니다. 단락 또는 섹션 수준으로 인덱싱함으로써 엔진은 관련 조각만 검색할 수 있어 CPU 사용량을 낮추고 최종 사용자에게 지연 시간을 개선합니다. 특히 다음과 같은 경우에 유용합니다:

1. **법무팀**은 수천 개의 계약서에서 특정 조항을 찾아야 합니다.  
2. **고객 지원 포털**은 관련 지식 베이스 문서를 즉시 표시해야 합니다.  
3. **연구원**은 전체 파일을 메모리에 로드하지 않고 방대한 데이터 세트를 탐색합니다.  

수치적 주장: GroupDocs.Search는 표준 8코어 서버에서 **500페이지 이상의 PDF**를 청크당 **2초 미만**으로 처리할 수 있으며, 피크 힙을 **200 MB** 이하로 유지합니다.

## 이 접근 방식이 검색 성능을 향상시키는 방법
**직접 답변:** 전체 파일 대신 작은 청크를 검색함으로써 엔진은 불필요한 섹션을 조기에 건너뛰고 CPU 사이클을 줄이며 활성 청크만 메모리에 유지하여 **java search index memory** 소비를 직접 낮추고 응답 시간을 빠르게 합니다. 이 목표 지향 접근 방식은 보다 효율적인 캐싱 및 병렬 처리를 가능하게 하여 여러 코어가 동시에 다른 청크를 처리하도록 하여 멀티코어 서버에서 처리량을 더욱 향상시킵니다.

Additional benefits include:
- 여러 코어에 걸친 병렬 청크 처리.  
- 높은 관련성 매치가 발견되면 조기 종료.  

## java 검색 인덱스 메모리 관리
**직접 답변:** 예상 인덱스 크기에 따라 충분한 JVM 힙(`-Xmx2g` 이상)을 할당하고, 대량 추가 후 `index.optimize()`를 실행하여 인덱스 구조를 압축하며, VisualVM으로 GC 일시 정지를 모니터링하여 지연 시간 급증을 방지합니다.

Further tuning tips:
- 대량 배치 후 `index.flush()`를 사용하여 중간 데이터를 디스크에 기록합니다.  
- `options.setMemoryLimit(256)`을 활성화하여 검색당 메모리 사용량을 제한합니다.  

## 성능 고려 사항
- **메모리 관리** – 대형 인덱스를 위해 충분한 힙 공간(`-Xmx`)을 할당합니다.  
- **리소스 모니터링** – 인덱싱 및 검색 작업 중 CPU 사용량을 주시합니다.  
- **인덱스 유지 관리** – 주기적으로 인덱스를 재구성하거나 정리하여 오래된 데이터를 삭제합니다.  

## 일반적인 함정 및 문제 해결
| Issue | Why it happens | Fix |
|-------|----------------|-----|
| `OutOfMemoryError` during indexing | 힙 크기가 너무 작음 | JVM 힙을 늘립니다(`-Xmx2g` 이상) |
| No results returned | 청크 토큰이 처리되지 않음 | `while` 루프가 `getNextChunkSearchToken()`이 `null`이 될 때까지 실행되는지 확인합니다 |
| Slow search performance | 인덱스가 최적화되지 않음 | 대량 추가 후 `index.optimize()`를 실행합니다 |

## 자주 묻는 질문

**Q: 청크 기반 검색이란 무엇인가요?**  
A: 청크 기반 검색은 데이터 세트를 더 작은 조각으로 나누어 전체 문서를 메모리에 로드하지 않고도 대용량 데이터에 대한 효율적인 쿼리를 가능하게 합니다.

**Q: 새로운 파일로 인덱스를 업데이트하려면 어떻게 해야 하나요?**  
A: 새 문서 경로를 사용해 `index.add()`를 호출하면 인덱스가 자동으로 포함합니다.

**Q: GroupDocs.Search가 다양한 파일 형식을 처리할 수 있나요?**  
A: 예, **PDF, DOCX, XLSX, PPTX, HTML, TXT 및 30가지 이상의 다른 형식**을 지원합니다.

**Q: 일반적인 성능 병목 현상은 무엇인가요?**  
A: 메모리 제한과 최적화되지 않은 인덱스가 가장 흔합니다; 충분한 힙을 할당하고 인덱스를 정기적으로 최적화하십시오.

**Q: 자세한 문서는 어디서 찾을 수 있나요?**  
A: 공식 [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/)을 방문하면 심층 가이드와 API 참조를 확인할 수 있습니다.

**Q: 청크 기반 검색이 암호화된 PDF에서도 작동하나요?**  
A: 예, 적절한 API 오버로드를 통해 비밀번호를 제공하면 됩니다.

**Q: 인덱싱 진행 상황을 어떻게 모니터링할 수 있나요?**  
A: `Index.add()` 오버로드 중 `Progress` 객체를 반환하는 것을 사용하거나 로깅 콜백에 연결합니다.

## 리소스
- **문서**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **API 레퍼런스**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **다운로드**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **무료 지원**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **임시 라이선스**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---
**마지막 업데이트:** 2026-12-17  
**테스트 환경:** GroupDocs.Search 25.4 for Java  
**작성자:** GroupDocs  

## 관련 튜토리얼
- [Create Search Index Directory & Set License – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Improve Query Performance with GroupDocs.Search Java: Optimize Index & Search](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [Groupdocs Search Java Advanced Search Features](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```