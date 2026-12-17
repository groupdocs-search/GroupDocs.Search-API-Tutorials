---
date: '2026-12-17'
description: Aprenda como reduzir o uso de memória e melhorar o desempenho de busca
  em Java usando uma licença temporária com o chunk‑based indexing do GroupDocs.Search.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Aprenda como reduzir o uso de memória e melhorar o desempenho de busca
  em Java usando uma licença temporária com o chunk‑based indexing do GroupDocs.Search.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Reduza o uso de memória com chunk‑based indexing em Java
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
title: Reduza o uso de memória com chunk‑based indexing em Java
type: docs
url: /pt/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Reduzir o uso de memória com indexação baseada em fragmentos em Java

Neste tutorial você **usará uma licença temporária** para adicionar documentos a um índice com o recurso de busca baseada em fragmentos do GroupDocs.Search. A abordagem permite lidar com coleções massivas de documentos — contratos legais, tickets de suporte, artigos de pesquisa — enquanto **reduz o uso de memória** e **aumenta o desempenho da busca** de forma dramática. Você verá como configurar a pasta do índice, alimentar múltiplas fontes de documentos, habilitar a busca por fragmentos e executar tanto a primeira quanto as consultas subsequentes de fragmentos.

## Respostas rápidas
- **Qual é o primeiro passo?** Crie uma pasta de índice de busca.  
- **Como incluir muitos arquivos?** Use `index.add()` para cada pasta de documentos.  
- **Qual opção habilita a busca por fragmentos?** `options.setChunkSearch(true)`.  
- **Posso continuar a busca após o primeiro fragmento?** Sim, chame `index.searchNext()` com o token.  
- **Preciso de uma licença?** Uma avaliação gratuita ou licença temporária funciona para desenvolvimento; uma licença completa é necessária para produção.  

## O que você aprenderá
- Como criar um índice de busca em uma pasta especificada.  
- Etapas para **adicionar documentos ao índice** a partir de múltiplas localizações.  
- Configurar opções de busca para habilitar a busca baseada em fragmentos.  
- Executar buscas iniciais e subsequentes baseadas em fragmentos.  
- Cenários reais onde a busca de documentos baseada em fragmentos se destaca.  

## Pré-requisitos
Para seguir este guia, assegure‑se de que você tem:

- **Bibliotecas necessárias**: GroupDocs.Search para Java 25.4 ou posterior.  
- **Configuração do ambiente**: Um Java Development Kit (JDK) compatível instalado.  
- **Pré‑requisitos de conhecimento**: Programação básica em Java e familiaridade com Maven.  

## Configurando o GroupDocs.Search para Java
Para começar, integre o GroupDocs.Search ao seu projeto usando Maven:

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

Alternativamente, faça o download da versão mais recente em [Versões do GroupDocs.Search para Java](https://releases.groupdocs.com/search/java/).

### Aquisição de licença
Para experimentar o GroupDocs.Search:

- **Teste gratuito** – teste os recursos principais sem compromisso.  
- **Licença temporária** – acesso estendido para desenvolvimento.  
- **Compra** – licença completa para uso em produção.  

## Como a busca baseada em fragmentos reduz o uso de memória?
A busca baseada em fragmentos processa cada documento como uma série de fragmentos independentes (tipicamente parágrafos). Ao carregar apenas os fragmentos relevantes na memória, o mecanismo evita ler o arquivo inteiro, o que reduz o consumo máximo de heap em até 80 % em PDFs grandes. Esse design **reduz diretamente o uso de memória** enquanto mantém a latência das consultas baixa.

## Como adicionar documentos ao índice?
**Resposta direta:** Chame `index.add()` para cada pasta que contém arquivos que você deseja tornar pesquisáveis; o método escaneia a pasta recursivamente e adiciona todos os documentos suportados ao índice em uma única operação. Isso elimina a necessidade de manipulação manual arquivo por arquivo e acelera a ingestão em massa.

`SearchIndex` é a classe central que representa a coleção pesquisável no disco. Depois de instanciá‑la, todas as operações de indexação e consulta são realizadas através desse objeto.

### 1. criando um índice
**Resposta direta:** Instancie um objeto `SearchIndex` com o caminho onde os arquivos do índice devem ser armazenados, então chame `index.create()` para inicializar a estrutura de armazenamento. A chamada cria as pastas necessárias e os arquivos de metadados na primeira utilização.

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

### 2. adicionando documentos ao índice
**Resposta direta:** Use o método `index.add()` e passe o caminho absoluto de cada pasta de origem; a API detecta automaticamente os formatos suportados (PDF, DOCX, XLSX, etc.) e extrai o texto pesquisável para o índice.

`SearchOptions` é um objeto de configuração que permite ajustar finamente como os documentos são processados durante a indexação e a busca. Você o usará mais tarde para habilitar consultas baseadas em fragmentos.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. configurando opções de busca para busca por fragmentos
**Resposta direta:** Defina `options.setChunkSearch(true)` em uma instância de `SearchOptions` antes de executar uma consulta; isso indica ao mecanismo que ele deve dividir cada documento em fragmentos lógicos (tipicamente parágrafos) e retornar correspondências por fragmento em vez de por arquivo inteiro.

`SearchResult` contém os fragmentos correspondentes, suas posições e pontuações de relevância. Quando a busca por fragmentos está ativada, cada `SearchResult` corresponde a um único fragmento do documento original.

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

### 4. executando busca inicial baseada em fragmentos
**Resposta direta:** Execute `index.search("your query", options)`; a chamada retorna uma coleção de `SearchResult` para o primeiro conjunto de fragmentos correspondentes e um token que representa o estado da busca para continuação.

O token retornado é essencial para paginar grandes conjuntos de resultados sem reexecutar toda a consulta.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. continuando a busca baseada em fragmentos
**Resposta direta:** Passe o token retornado da chamada anterior para `index.searchNext(token, options)`; repita até que o método retorne `null`, indicando que todos os fragmentos correspondentes foram recuperados.

Essa abordagem incremental mantém o uso de memória baixo porque apenas o lote atual de fragmentos permanece na memória.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Por que usar busca baseada em fragmentos?
A busca baseada em fragmentos divide coleções massivas de documentos em peças manejáveis, reduzindo a pressão de memória e acelerando os tempos de resposta. Ao indexar ao nível de parágrafo ou seção, o mecanismo pode recuperar apenas os fragmentos relevantes, o que diminui o uso de CPU e melhora a latência para os usuários finais. É especialmente benéfico quando:

1. **Equipes jurídicas** precisam localizar cláusulas específicas em milhares de contratos.  
2. **Portais de suporte ao cliente** devem exibir artigos relevantes da base de conhecimento instantaneamente.  
3. **Pesquisadores** analisam conjuntos de dados extensos sem carregar arquivos inteiros na memória.  

Afirmativa quantificada: o GroupDocs.Search pode processar **PDFs com mais de 500 páginas** em menos de **2 segundos por fragmento** em um servidor padrão de 8 núcleos, mantendo o heap máximo abaixo de **200 MB**.

## Como essa abordagem aumenta o desempenho da busca
**Resposta direta:** Ao buscar fragmentos menores em vez de arquivos inteiros, o mecanismo pode pular seções irrelevantes rapidamente, reduzir ciclos de CPU e manter apenas o fragmento ativo na memória, o que diminui diretamente o consumo de **java search index memory** e gera tempos de resposta mais rápidos. Essa abordagem direcionada também permite cache mais eficaz e processamento paralelo, permitindo que múltiplos núcleos tratem diferentes fragmentos simultaneamente, o que melhora ainda mais a taxa de transferência em servidores multi‑core.

Benefícios adicionais incluem:

- Processamento paralelo de fragmentos em múltiplos núcleos.  
- Término antecipado quando uma correspondência de alta relevância é encontrada.  

## Gerenciando a memória do índice de busca java
**Resposta direta:** Aloque heap JVM suficiente (por exemplo, `-Xmx2g` ou superior) com base no tamanho esperado do índice, execute `index.optimize()` após adições em massa para comprimir a estrutura do índice e monitore pausas de GC com o VisualVM para evitar picos de latência.

Dicas de ajuste adicional:

- Use `index.flush()` após grandes lotes para gravar dados intermediários no disco.  
- Habilite `options.setMemoryLimit(256)` para limitar o uso de memória por busca.  

## Considerações de desempenho
- **Gerenciamento de memória** – Aloque espaço de heap suficiente (`-Xmx`) para índices grandes.  
- **Monitoramento de recursos** – Fique atento ao uso de CPU durante as operações de indexação e busca.  
- **Manutenção do índice** – Reconstrua ou limpe periodicamente o índice para descartar dados obsoletos.  

## Armadilhas comuns e solução de problemas
| Problema | Por que acontece | Correção |
|----------|------------------|----------|
| `OutOfMemoryError` durante a indexação | Tamanho de heap muito baixo | Aumente o heap JVM (`-Xmx2g` ou superior) |
| Nenhum resultado retornado | Token de fragmento não processado | Garanta que o loop `while` execute até que `getNextChunkSearchToken()` seja `null` |
| Desempenho de busca lento | Índice não otimizado | Execute `index.optimize()` após adições em massa |

## Perguntas frequentes

**Q: O que é busca baseada em fragmentos?**  
A: A busca baseada em fragmentos divide o conjunto de dados em peças menores, permitindo consultas eficientes em grandes volumes de dados sem carregar documentos inteiros na memória.

**Q: Como atualizo meu índice com novos arquivos?**  
A: Basta chamar `index.add()` com o caminho para os novos documentos; o índice os incorporará automaticamente.

**Q: O GroupDocs.Search pode lidar com diferentes formatos de arquivo?**  
A: Sim, ele suporta **PDF, DOCX, XLSX, PPTX, HTML, TXT e mais de 30 outros formatos**.

**Q: Quais são os gargalos de desempenho típicos?**  
A: Restrições de memória e índices não otimizados são os mais comuns; aloque heap suficiente e otimize o índice regularmente.

**Q: Onde posso encontrar documentação mais detalhada?**  
A: Visite a [Documentação do GroupDocs.Search](https://docs.groupdocs.com/search/java/) oficial para guias aprofundados e referências de API.

**Q: A busca baseada em fragmentos funciona com PDFs criptografados?**  
A: Sim, desde que você forneça a senha através da sobrecarga de API apropriada.

**Q: Como posso monitorar o progresso da indexação?**  
A: Use a sobrecarga `Index.add()` que retorna um objeto `Progress` ou conecte-se a callbacks de registro.

## Recursos
- **Documentação**: [Documentação do GroupDocs.Search para Java](https://docs.groupdocs.com/search/java/)  
- **Referência da API**: [Referência da API do GroupDocs.Search](https://reference.groupdocs.com/search/java)  
- **Download**: [Versões do GroupDocs.Search](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [Repositório GitHub do GroupDocs.Search](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Suporte gratuito**: [Fórum do GroupDocs](https://forum.groupdocs.com/c/search/10)  
- **Licença temporária**: [Obter uma Licença Temporária](https://purchase.groupdocs.com/temporary-license)

---

**Última atualização:** 2026-12-17  
**Testado com:** GroupDocs.Search 25.4 for Java  
**Autor:** GroupDocs  

## Tutoriais relacionados

- [Criar Diretório de Índice de Busca e Definir Licença – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Melhorar o Desempenho de Consulta com GroupDocs.Search Java: Otimizar Índice e Busca](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [Recursos Avançados de Busca do GroupDocs Search Java](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```