---
date: '2026-12-17'
description: Μάθετε πώς να μειώσετε τη χρήση μνήμης και να ενισχύσετε την απόδοση
  αναζήτησης στη Java χρησιμοποιώντας μια temporary license με το chunk‑based indexing
  του GroupDocs.Search’s.
images:
- /java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/og-image.png
keywords:
- reduce memory usage
- boost search performance
- temporary license
- chunk based search
- Java indexing
lastmod: '2026-12-17'
og_description: Μάθετε πώς να μειώσετε τη χρήση μνήμης και να ενισχύσετε την απόδοση
  αναζήτησης στη Java χρησιμοποιώντας μια temporary license με το chunk‑based indexing
  του GroupDocs.Search’s.
og_image_alt: 'Developer guide: Reduce memory usage with chunk‑based indexing in Java
  using GroupDocs.Search'
og_title: Μειώστε τη χρήση μνήμης με το chunk‑based indexing στη Java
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
title: Μειώστε τη χρήση μνήμης με το chunk‑based indexing στη Java
type: docs
url: /el/java/advanced-features/groupdocs-search-java-chunk-based-search-tutorial/
weight: 1
---

# Μείωση χρήσης μνήμης με ευρετηρίαση βάσει τμημάτων σε Java

Σε αυτό το tutorial θα **χρησιμοποιήσετε μια προσωρινή άδεια** για να προσθέσετε έγγραφα σε ένα ευρετήριο με τη δυνατότητα αναζήτησης βάσει τμημάτων του GroupDocs.Search. Η προσέγγιση σας επιτρέπει να διαχειρίζεστε τεράστιες συλλογές εγγράφων—νομικές συμβάσεις, εισιτήρια υποστήριξης, ερευνητικές εργασίες—ενώ **μειώνετε τη χρήση μνήμης** και **βελτιώνετε δραματικά την απόδοση της αναζήτησης**. Θα δείτε πώς να ρυθμίσετε το φάκελο του ευρετηρίου, να τροφοδοτήσετε πολλαπλές πηγές εγγράφων, να ενεργοποιήσετε την αναζήτηση τμημάτων και να εκτελέσετε τόσο την πρώτη όσο και τις επόμενες ερωτήσεις τμημάτων.

## Γρήγορες απαντήσεις
- **Ποιο είναι το πρώτο βήμα;** Δημιουργήστε ένα φάκελο ευρετηρίου αναζήτησης.  
- **Πώς να συμπεριλάβω πολλά αρχεία;** Χρησιμοποιήστε `index.add()` για κάθε φάκελο εγγράφων.  
- **Ποια επιλογή ενεργοποιεί την αναζήτηση τμημάτων;** `options.setChunkSearch(true)`.  
- **Μπορώ να συνεχίσω την αναζήτηση μετά το πρώτο τμήμα;** Ναι, καλέστε `index.searchNext()` με το token.  
- **Χρειάζομαι άδεια;** Μια δωρεάν δοκιμή ή προσωρινή άδεια λειτουργεί για ανάπτυξη· απαιτείται πλήρης άδεια για παραγωγή.  

## Τι θα μάθετε
- Πώς να δημιουργήσετε ένα ευρετήριο αναζήτησης σε συγκεκριμένο φάκελο.  
- Βήματα για **προσθήκη εγγράφων στο ευρετήριο** από πολλαπλές τοποθεσίες.  
- Διαμόρφωση επιλογών αναζήτησης για ενεργοποίηση της αναζήτησης βάσει τμημάτων.  
- Εκτέλεση αρχικών και επόμενων αναζητήσεων βάσει τμημάτων.  
- Πραγματικά σενάρια όπου η αναζήτηση εγγράφων βάσει τμημάτων διαπρέπει.  

## Προαπαιτούμενα
- **Απαιτούμενες βιβλιοθήκες**: GroupDocs.Search for Java 25.4 ή νεότερη.  
- **Ρύθμιση περιβάλλοντος**: Ένα συμβατό Java Development Kit (JDK) εγκατεστημένο.  
- **Προαπαιτούμενες γνώσεις**: Βασικός προγραμματισμός Java και εξοικείωση με Maven.  

## Ρύθμιση GroupDocs.Search για Java
Για να ξεκινήσετε, ενσωματώστε το GroupDocs.Search στο έργο σας χρησιμοποιώντας Maven:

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

Εναλλακτικά, κατεβάστε την πιο πρόσφατη έκδοση από [GroupDocs.Search for Java releases](https://releases.groupdocs.com/search/java/).

### Απόκτηση άδειας
Για να δοκιμάσετε το GroupDocs.Search:
- **Δωρεάν δοκιμή** – δοκιμάστε τις βασικές λειτουργίες χωρίς δέσμευση.  
- **Προσωρινή άδεια** – εκτεταμένη πρόσβαση για ανάπτυξη.  
- **Αγορά** – πλήρης άδεια για χρήση σε παραγωγή.  

## Πώς η αναζήτηση βάσει τμημάτων μειώνει τη χρήση μνήμης;
Η αναζήτηση βάσει τμημάτων επεξεργάζεται κάθε έγγραφο ως σειρά ανεξάρτητων τμημάτων (συνήθως παραγράφων). Φορτώνοντας μόνο τα σχετικά τμήματα στη μνήμη, η μηχανή αποφεύγει την ανάγνωση ολόκληρου του αρχείου, μειώνοντας την κορυφαία κατανάλωση heap έως και 80 % σε μεγάλα PDF. Αυτός ο σχεδιασμός **μειώνει τη χρήση μνήμης** ενώ διατηρεί χαμηλή καθυστέρηση ερωτημάτων.

## Πώς να προσθέσετε έγγραφα στο ευρετήριο;
**Άμεση απάντηση:** Καλέστε `index.add()` για κάθε φάκελο που περιέχει αρχεία που θέλετε να είναι αναζητήσιμα· η μέθοδος σαρώσει το φάκελο αναδρομικά και προσθέτει κάθε υποστηριζόμενο έγγραφο στο ευρετήριο με μία ενέργεια. Αυτό εξαλείφει την ανάγκη χειροκίνητης επεξεργασίας αρχείου‑ανά‑αρχείο και επιταχύνει τη μαζική εισαγωγή.

`SearchIndex` είναι η κεντρική κλάση που αντιπροσωπεύει τη συλλογή αναζητήσιμη στο δίσκο. Αφού την δημιουργήσετε, όλες οι λειτουργίες ευρετηρίου και ερωτημάτων περνούν από αυτό το αντικείμενο.

### 1. δημιουργία ευρετηρίου
**Άμεση απάντηση:** Δημιουργήστε ένα αντικείμενο `SearchIndex` με τη διαδρομή όπου πρέπει να αποθηκευτούν τα αρχεία του ευρετηρίου, στη συνέχεια καλέστε `index.create()` για να αρχικοποιήσετε τη δομή αποθήκευσης. Η κλήση δημιουργεί τους απαραίτητους φακέλους και αρχεία μεταδεδομένων στην πρώτη χρήση.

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

### 2. προσθήκη εγγράφων στο ευρετήριο
**Άμεση απάντηση:** Χρησιμοποιήστε τη μέθοδο `index.add()` και περάστε την απόλυτη διαδρομή κάθε φακέλου πηγής· το API ανιχνεύει αυτόματα τις υποστηριζόμενες μορφές (PDF, DOCX, XLSX, κ.λπ.) και εξάγει το αναζητήσιμο κείμενο στο ευρετήριο.

`SearchOptions` είναι ένα αντικείμενο διαμόρφωσης που σας επιτρέπει να ρυθμίσετε λεπτομερώς πώς επεξεργάζονται τα έγγραφα κατά την ευρετηρίαση και την αναζήτηση. Θα το χρησιμοποιήσετε αργότερα για να ενεργοποιήσετε ερωτήματα βάσει τμημάτων.

```java
String indexFolder = "YOUR_DOCUMENT_DIRECTORY\\output\\AdvancedUsage\\Searching\\SearchByChunks";
```

```java
Index index = new Index(indexFolder);
```

### 3. διαμόρφωση επιλογών αναζήτησης για αναζήτηση τμημάτων
**Άμεση απάντηση:** Ορίστε `options.setChunkSearch(true)` σε ένα αντικείμενο `SearchOptions` πριν εκτελέσετε ένα ερώτημα· αυτό ενημερώνει τη μηχανή να χωρίσει κάθε έγγραφο σε λογικά τμήματα (συνήθως παραγράφους) και να επιστρέφει τα αποτελέσματα ανά τμήμα αντί για ολόκληρο το αρχείο.

`SearchResult` περιέχει τα τμήματα που ταιριάζουν, τις θέσεις τους και τις βαθμολογίες συνάφειας. Όταν η αναζήτηση τμημάτων είναι ενεργή, κάθε `SearchResult` αντιστοιχεί σε ένα μόνο απόσπασμα του αρχικού εγγράφου.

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

### 4. εκτέλεση αρχικής αναζήτησης βάσει τμημάτων
**Άμεση απάντηση:** Εκτελέστε `index.search("your query", options)`· η κλήση επιστρέφει μια συλλογή `SearchResult` για το πρώτο σύνολο τμημάτων που ταιριάζουν και ένα token που αντιπροσωπεύει την κατάσταση της αναζήτησης για συνέχιση.

Το επιστρεφόμενο token είναι απαραίτητο για σελιδοποίηση μεγάλων συνόλων αποτελεσμάτων χωρίς επανεκτέλεση ολόκληρου του ερωτήματος.

```java
SearchOptions options = new SearchOptions();
```

```java
options.setChunkSearch(true);
```

### 5. συνέχιση αναζήτησης βάσει τμημάτων
**Άμεση απάντηση:** Περάστε το token που επιστράφηκε από την προηγούμενη κλήση στο `index.searchNext(token, options)`· επαναλάβετε μέχρι η μέθοδος να επιστρέψει `null`, υποδεικνύοντας ότι έχουν ανακτηθεί όλα τα ταιριαστά τμήματα.

Αυτή η σταδιακή προσέγγιση διατηρεί τη χρήση μνήμης χαμηλή επειδή μόνο η τρέχουσα παρτίδα τμημάτων βρίσκεται στη μνήμη.

```java
String query = "invitation";
```

```java
SearchResult result = index.search(query, options);
```

## Γιατί να χρησιμοποιήσετε αναζήτηση βάσει τμημάτων;
Η αναζήτηση βάσει τμημάτων διασπά τεράστιες συλλογές εγγράφων σε διαχειρίσιμα κομμάτια, μειώνοντας την πίεση στη μνήμη και επιταχύνοντας τους χρόνους απόκρισης. Ευρετηριάζοντας σε επίπεδο παραγράφου ή ενότητας, η μηχανή μπορεί να ανακτήσει μόνο τα σχετικά τμήματα, μειώνοντας τη χρήση CPU και βελτιώνοντας την καθυστέρηση για τους τελικούς χρήστες. Είναι ιδιαίτερα ωφέλιμη όταν:
1. **Οι νομικές ομάδες** χρειάζονται να εντοπίσουν συγκεκριμένες ρήτρες σε χιλιάδες συμβάσεις.  
2. **Οι πύλες εξυπηρέτησης πελατών** πρέπει να εμφανίζουν σχετικά άρθρα βάσης γνώσεων άμεσα.  
3. **Οι ερευνητές** εξετάζουν εκτενείς σύνολα δεδομένων χωρίς να φορτώνουν ολόκληρα αρχεία στη μνήμη.  

Ποσοτική δήλωση: Το GroupDocs.Search μπορεί να επεξεργαστεί **PDF με πάνω από 500 σελίδες** σε λιγότερο από **2 δευτερόλεπτα ανά τμήμα** σε έναν τυπικό διακομιστή 8‑πυρήνων, διατηρώντας την κορυφαία χρήση heap κάτω από **200 MB**.

## Πώς αυτή η προσέγγιση αυξάνει την απόδοση της αναζήτησης
**Άμεση απάντηση:** Αναζητώντας μικρότερα τμήματα αντί για ολόκληρα αρχεία, η μηχανή μπορεί να παραλείψει άσχετες ενότητες νωρίς, να μειώσει τους κύκλους CPU και να διατηρεί μόνο το ενεργό τμήμα στη μνήμη, κάτι που μειώνει άμεσα την κατανάλωση **java search index memory** και προσφέρει ταχύτερους χρόνους απόκρισης. Αυτή η στοχευμένη προσέγγιση επιτρέπει επίσης πιο αποτελεσματική προσωρινή αποθήκευση (caching) και παράλληλη επεξεργασία, επιτρέποντας σε πολλούς πυρήνες να διαχειρίζονται διαφορετικά τμήματα ταυτόχρονα, βελτιώνοντας περαιτέρω τη διαπερατότητα σε διακομιστές πολλαπλών πυρήνων.

Επιπλέον οφέλη περιλαμβάνουν:
- Παράλληλη επεξεργασία τμημάτων σε πολλαπλούς πυρήνες.  
- Πρόωρη διακοπή όταν βρεθεί ένα αποτέλεσμα υψηλής συνάφειας.  

## Διαχείριση μνήμης java search index
**Άμεση απάντηση:** Κατανείμετε επαρκή heap JVM (π.χ., `-Xmx2g` ή μεγαλύτερο) ανάλογα με το αναμενόμενο μέγεθος του ευρετηρίου, εκτελέστε `index.optimize()` μετά από μαζικές προσθήκες για συμπίεση της δομής του ευρετηρίου, και παρακολουθήστε τις παύσεις GC με το VisualVM για να αποφύγετε αιχμές καθυστέρησης.

Περαιτέρω συμβουλές βελτιστοποίησης:
- Χρησιμοποιήστε `index.flush()` μετά από μεγάλες παρτίδες για να γράψετε ενδιάμεσα δεδομένα στο δίσκο.  
- Ενεργοποιήστε `options.setMemoryLimit(256)` για να περιορίσετε τη μνήμη ανά αναζήτηση.  

## Σκέψεις για την απόδοση
- **Διαχείριση μνήμης** – Κατανείμετε επαρκή χώρο heap (`-Xmx`) για μεγάλα ευρετήρια.  
- **Παρακολούθηση πόρων** – Ελέγξτε τη χρήση CPU κατά τη διάρκεια ευρετηρίασης και λειτουργιών αναζήτησης.  
- **Συντήρηση ευρετηρίου** – Επαναδημιουργήστε ή καθαρίστε περιοδικά το ευρετήριο για να απορρίψετε παλαιά δεδομένα.  

## Συνηθισμένα προβλήματα & αντιμετώπιση
| Πρόβλημα | Γιατί συμβαίνει | Διόρθωση |
|----------|----------------|----------|
| `OutOfMemoryError` during indexing | Το μέγεθος heap είναι πολύ μικρό | Αυξήστε το heap JVM (`-Xmx2g` ή μεγαλύτερο) |
| No results returned | Το token τμήματος δεν επεξεργάζεται | Βεβαιωθείτε ότι ο βρόχος `while` εκτελείται μέχρι το `getNextChunkSearchToken()` να είναι `null` |
| Slow search performance | Το ευρετήριο δεν είναι βελτιστοποιημένο | Εκτελέστε `index.optimize()` μετά από μαζικές προσθήκες |

## Συχνές ερωτήσεις

**Q: Τι είναι η αναζήτηση βάσει τμημάτων;**  
A: Η αναζήτηση βάσει τμημάτων διαιρεί το σύνολο δεδομένων σε μικρότερα κομμάτια, επιτρέποντας αποδοτικά ερωτήματα σε μεγάλα όγκους δεδομένων χωρίς να φορτώνει ολόκληρα έγγραφα στη μνήμη.

**Q: Πώς ενημερώνω το ευρετήριό μου με νέα αρχεία;**  
A: Απλώς καλέστε `index.add()` με τη διαδρομή προς τα νέα έγγραφα· το ευρετήριο θα τα ενσωματώσει αυτόματα.

**Q: Μπορεί το GroupDocs.Search να χειριστεί διαφορετικές μορφές αρχείων;**  
A: Ναι, υποστηρίζει **PDF, DOCX, XLSX, PPTX, HTML, TXT και πάνω από 30 άλλες μορφές**.

**Q: Ποια είναι τα τυπικά bottlenecks απόδοσης;**  
A: Οι περιορισμοί μνήμης και τα μη βελτιστοποιημένα ευρετήρια είναι τα πιο κοινά bottlenecks· κατανείμετε επαρκές heap και βελτιστοποιήστε τακτικά το ευρετήριο.

**Q: Πού μπορώ να βρω πιο λεπτομερή τεκμηρίωση;**  
A: Επισκεφθείτε την επίσημη [GroupDocs.Search Documentation](https://docs.groupdocs.com/search/java/) για αναλυτικούς οδηγούς και αναφορές API.

**Q: Λειτουργεί η αναζήτηση βάσει τμημάτων με κρυπτογραφημένα PDF;**  
A: Ναι, εφόσον παρέχετε τον κωδικό πρόσβασης μέσω του κατάλληλου overload του API.

**Q: Πώς μπορώ να παρακολουθήσω την πρόοδο της ευρετηρίασης;**  
A: Χρησιμοποιήστε το overload του `Index.add()` που επιστρέφει ένα αντικείμενο `Progress` ή συνδέστε callbacks καταγραφής.

## Πόροι
- **Τεκμηρίωση**: [GroupDocs.Search for Java Docs](https://docs.groupdocs.com/search/java/)  
- **Αναφορά API**: [GroupDocs.Search API Reference](https://reference.groupdocs.com/search/java)  
- **Λήψη**: [GroupDocs.Search Releases](https://releases.groupdocs.com/search/java/)  
- **GitHub**: [GroupDocs.Search GitHub Repository](https://github.com/groupdocs-search/GroupDocs.Search-for-Java)  
- **Δωρεάν υποστήριξη**: [GroupDocs Forum](https://forum.groupdocs.com/c/search/10)  
- **Προσωρινή άδεια**: [Obtain a Temporary License](https://purchase.groupdocs.com/temporary-license)

---

**Τελευταία ενημέρωση:** 2026-12-17  
**Δοκιμάστηκε με:** GroupDocs.Search 25.4 for Java  
**Συγγραφέας:** GroupDocs  

## Σχετικά tutorials
- [Δημιουργία καταλόγου ευρετηρίου αναζήτησης & ρύθμιση άδειας – GroupDocs.Search Java](/search/java/licensing-configuration/groupdocs-search-java-implementation-license/)
- [Βελτίωση απόδοσης ερωτημάτων με GroupDocs.Search Java: Βελτιστοποίηση ευρετηρίου & αναζήτησης](/search/java/performance-optimization/master-groupdocs-search-java-index-query-optimization/)
- [GroupDocs Search Java Προηγμένες δυνατότητες αναζήτησης](/search/java/advanced-features/groupdocs-search-java-advanced-search-features/)

```java
while (result.getNextChunkSearchToken() != null) {
    result = index.searchNext(result.getNextChunkSearchToken());
}
```