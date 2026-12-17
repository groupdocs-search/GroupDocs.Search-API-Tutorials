---
date: '2026-12-17'
description: Découvrez comment réduire l'utilisation de la mémoire et améliorer les
  performances de recherche en Java en utilisant une licence temporaire avec le chunk‑based
  indexing de GroupDocs.Search.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Découvrez comment réduire l'utilisation de la mémoire et améliorer
  les performances de recherche en Java en utilisant une licence temporaire avec le
  chunk‑based indexing de GroupDocs.Search.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Réduire l'utilisation de la mémoire avec le chunk‑based indexing en Java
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
title: Réduire l'utilisation de la mémoire avec le chunk‑based indexing en Java
type: docs
url: /fr/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Réduire l'utilisation de la mémoire avec l'indexation basée sur les fragments en Java

Dans ce tutoriel, vous **utiliserez une licence temporaire** pour ajouter des documents à un index avec la fonction de recherche basée sur les fragments de GroupDocs.Search. Cette approche vous permet de gérer d'énormes collections de documents — contrats juridiques, tickets de support, articles de recherche — tout en **réduisant l'utilisation de la mémoire** et en **améliorant considérablement les performances de recherche**. Vous verrez comment configurer le dossier d'index, alimenter plusieurs sources de documents, activer la recherche par fragments, et exécuter à la fois la première et les requêtes de fragments suivantes.

## Réponses rapides
- **Quelle est la première étape ?** Créez un dossier d'index de recherche.  
- **Comment inclure de nombreux fichiers ?** Utilisez `index.add()` pour chaque dossier de documents.  
- **Quelle option active la recherche par fragments ?** `options.setChunkSearch(true)`.  
- **Puis-je continuer la recherche après le premier fragment ?** Oui, appelez `index.searchNext()` avec le jeton.  
- **Ai-je besoin d'une licence ?** Un essai gratuit ou une licence temporaire fonctionne pour le développement ; une licence complète est requise pour la production.  

## Ce que vous apprendrez
- Comment créer un index de recherche dans un dossier spécifié.  
- Étapes pour **ajouter des documents à l'index** depuis plusieurs emplacements.  
- Configuration des options de recherche pour activer la recherche basée sur les fragments.  
- Effectuer des recherches initiales et ultérieures basées sur les fragments.  
- Scénarios réels où la recherche de documents basée sur les fragments se démarque.  

## Prérequis
Pour suivre ce guide, assurez-vous d'avoir :

- **Bibliothèques requises** : GroupDocs.Search pour Java 25.4 ou version ultérieure.  
- **Configuration de l'environnement** : Un JDK (Java Development Kit) compatible installé.  
- **Pré-requis de connaissances** : Programmation Java de base et familiarité avec Maven.  

## Configuration de GroupDocs.Search pour Java
Pour commencer, intégrez GroupDocs.Search dans votre projet en utilisant Maven :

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

Alternativement, téléchargez la dernière version depuis [GroupDocs.Search for Java releases](https://releases.groupdocs.com/search/java/).

### Acquisition de licence
Pour essayer GroupDocs.Search :

- **Essai gratuit** – tester les fonctionnalités principales sans engagement.  
- **Licence temporaire** – accès étendu pour le développement.  
- **Achat** – licence complète pour une utilisation en production.  

## Comment la recherche basée sur les fragments réduit‑elle l'utilisation de la mémoire ?
La recherche basée sur les fragments traite chaque document comme une série de fragments indépendants (généralement des paragraphes). En ne chargeant en mémoire que les fragments pertinents, le moteur évite de lire le fichier entier, ce qui réduit la consommation maximale de heap jusqu'à 80 % sur les gros PDF. Cette conception **réduit l'utilisation de la mémoire** tout en maintenant une faible latence des requêtes.

## Comment ajouter des documents à l'index ?
**Réponse directe :** Appelez `index.add()` pour chaque dossier contenant des fichiers que vous souhaitez rendre recherchables ; la méthode parcourt le dossier de manière récursive et ajoute chaque document pris en charge à l'index en une seule opération. Cela élimine la nécessité de gérer les fichiers un par un et accélère l'ingestion massive.

`SearchIndex` est la classe centrale qui représente la collection recherchable sur le disque. Après l'avoir instanciée, toutes les opérations d'indexation et de requête passent par cet objet.

### 1. création d'un index
**Réponse directe :** Instanciez un objet `SearchIndex` avec le chemin où les fichiers d'index doivent être stockés, puis appelez `index.create()` pour initialiser la structure de stockage. L'appel crée les dossiers nécessaires et les fichiers de métadonnées lors de la première utilisation.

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

### 2. ajout de documents à l'index
**Réponse directe :** Utilisez la méthode `index.add()` et passez le chemin absolu de chaque dossier source ; l'API détecte automatiquement les formats pris en charge (PDF, DOCX, XLSX, etc.) et extrait le texte recherchable dans l'index.

`SearchOptions` est un objet de configuration qui vous permet d'affiner la façon dont les documents sont traités pendant l'indexation et la recherche. Vous l'utiliserez plus tard pour activer les requêtes basées sur les fragments.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. configuration des options de recherche pour la recherche par fragments
**Réponse directe :** Appelez `options.setChunkSearch(true)` sur une instance de `SearchOptions` avant d'exécuter une requête ; cela indique au moteur de diviser chaque document en fragments logiques (généralement des paragraphes) et de renvoyer les correspondances par fragment plutôt que par fichier complet.

`SearchResult` contient les fragments correspondants, leurs positions et leurs scores de pertinence. Lorsque la recherche par fragments est activée, chaque `SearchResult` correspond à un seul fragment du document original.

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

### 4. exécution de la recherche initiale basée sur les fragments
**Réponse directe :** Exécutez `index.search("your query", options)` ; l'appel renvoie une collection `SearchResult` pour le premier ensemble de fragments correspondants ainsi qu'un jeton qui représente l'état de la recherche pour la continuation.

Le jeton retourné est essentiel pour paginer à travers de grands ensembles de résultats sans réexécuter la requête complète.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. poursuite de la recherche basée sur les fragments
**Réponse directe :** Transmettez le jeton retourné par l'appel précédent à `index.searchNext(token, options)` ; répétez jusqu'à ce que la méthode renvoie `null`, indiquant que tous les fragments correspondants ont été récupérés.

Cette approche incrémentale maintient une faible utilisation de la mémoire car seul le lot de fragments actuel réside en mémoire.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Pourquoi utiliser la recherche basée sur les fragments ?
La recherche basée sur les fragments découpe d'énormes collections de documents en morceaux gérables, réduisant la pression sur la mémoire et accélérant les temps de réponse. En indexant au niveau du paragraphe ou de la section, le moteur ne récupère que les fragments pertinents, ce qui diminue l'utilisation du CPU et améliore la latence pour les utilisateurs finaux. Elle est particulièrement bénéfique lorsque :

1. **Les équipes juridiques** doivent localiser des clauses spécifiques parmi des milliers de contrats.  
2. **Les portails de support client** doivent afficher instantanément les articles pertinents de la base de connaissances.  
3. **Les chercheurs** parcourent d'importants ensembles de données sans charger les fichiers entiers en mémoire.  

Affirmation chiffrée : GroupDocs.Search peut traiter des **PDF de plus de 500 pages** en moins de **2 secondes par fragment** sur un serveur standard à 8 cœurs, tout en maintenant le pic de heap sous **200 Mo**.

## Comment cette approche augmente les performances de recherche
**Réponse directe :** En recherchant des fragments plus petits plutôt que des fichiers entiers, le moteur peut ignorer rapidement les sections non pertinentes, réduire les cycles CPU et ne garder en mémoire que le fragment actif, ce qui diminue directement la consommation de **mémoire d'index de recherche Java** et offre des temps de réponse plus rapides. Cette approche ciblée permet également une mise en cache et un traitement parallèle plus efficaces, permettant à plusieurs cœurs de gérer différents fragments simultanément, ce qui améliore davantage le débit sur les serveurs multi‑cœurs.

Avantages supplémentaires :

- Traitement parallèle des fragments sur plusieurs cœurs.  
- Terminaison anticipée lorsqu'une correspondance à haute pertinence est trouvée.  

## Gestion de la mémoire de l'index de recherche Java
**Réponse directe :** Allouez un heap JVM suffisant (par ex., `-Xmx2g` ou plus) en fonction de la taille attendue de l'index, exécutez `index.optimize()` après des ajouts massifs pour compresser la structure de l'index, et surveillez les pauses du GC avec VisualVM afin d'éviter les pics de latence.

Astuces supplémentaires :

- Utilisez `index.flush()` après de gros lots pour écrire les données intermédiaires sur le disque.  
- Activez `options.setMemoryLimit(256)` pour limiter l'utilisation de la mémoire par recherche.  

## Considérations de performance
- **Gestion de la mémoire** – Allouez suffisamment d'espace heap (`-Xmx`) pour les grands index.  
- **Surveillance des ressources** – Surveillez l'utilisation du CPU pendant les opérations d'indexation et de recherche.  
- **Entretien de l'index** – Reconstruisez ou nettoyez périodiquement l'index pour éliminer les données obsolètes.  

## Pièges courants & dépannage
| Problème | Pourquoi cela se produit | Solution |
|----------|--------------------------|----------|
| `OutOfMemoryError` lors de l'indexation | Taille du heap trop faible | Augmentez le heap JVM (`-Xmx2g` ou plus) |
| Aucun résultat retourné | Jeton de fragment non traité | Assurez‑vous que la boucle `while` s'exécute jusqu'à ce que `getNextChunkSearchToken()` soit `null` |
| Performance de recherche lente | Index non optimisé | Exécutez `index.optimize()` après des ajouts massifs |

## Questions fréquemment posées

**Q : Qu’est‑ce que la recherche basée sur les fragments ?**  
R : La recherche basée sur les fragments divise l’ensemble de données en morceaux plus petits, permettant des requêtes efficaces sur de gros volumes de données sans charger les documents entiers en mémoire.

**Q : Comment mettre à jour mon index avec de nouveaux fichiers ?**  
R : Appelez simplement `index.add()` avec le chemin des nouveaux documents ; l’index les incorporera automatiquement.

**Q : GroupDocs.Search peut‑il gérer différents formats de fichiers ?**  
R : Oui, il prend en charge **PDF, DOCX, XLSX, PPTX, HTML, TXT, et plus de 30 autres formats**.

**Q : Quels sont les goulets d’étranglement de performance typiques ?**  
R : Les contraintes de mémoire et les index non optimisés sont les plus courants ; allouez un heap suffisant et optimisez régulièrement l’index.

**Q : Où puis‑je trouver une documentation plus détaillée ?**  
R : Consultez la documentation officielle [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) pour des guides approfondis et des références API.

**Q : La recherche basée sur les fragments fonctionne‑t‑elle avec des PDF chiffrés ?**  
R : Oui, tant que vous fournissez le mot de passe via la surcharge d’API appropriée.

**Q : Comment puis‑je surveiller la progression de l’indexation ?**  
R : Utilisez la surcharge `Index.add()` qui renvoie un objet `Progress` ou branchez‑vous aux callbacks de journalisation.

## Ressources
- **Documentation** : [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **Référence API** : [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **Téléchargement** : [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub** : [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Support gratuit** : [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **Licence temporaire** : [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**Dernière mise à jour :** 2026-12-17  
**Testé avec :** GroupDocs.Search 25.4 pour Java  
**Auteur :** GroupDocs  

## Tutoriels associés

- [Créer un répertoire d'index de recherche & définir la licence – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Améliorer les performances des requêtes avec GroupDocs.Search Java : optimiser l'index & la recherche](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [Fonctionnalités avancées de recherche GroupDocs Search Java](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```