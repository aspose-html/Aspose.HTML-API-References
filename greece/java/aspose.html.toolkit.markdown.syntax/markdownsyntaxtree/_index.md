---
title: "Κατηγορία MarkdownSyntaxTree"
second_title: "Αναφορά API του Aspose.HTML για Java"
description: "κλάση com.aspose.html.toolkit.markdown.syntax.MarkdownSyntaxTree. Αντιπροσωπεύει το Δέντρο Σύνταξης Markdown"
type: docs

url: /el/java/com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/
---
## MarkdownSyntaxTree class

Αναπαριστά το Markdown Syntax Tree.

```java
public class MarkdownSyntaxTree : MarkdownSyntaxNode
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [MarkdownSyntaxTree](markdownsyntaxtree/#constructor)() | Δημιουργήθηκε το MarkdownSyntaxTree. |
| [MarkdownSyntaxTree](markdownsyntaxtree/#constructor_1)(Configuration) | Δημιουργεί το MarkdownSyntaxTree |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [getFirstChild](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/firstchild/) Αποκτά το πρώτο παιδί. |
| [getLastChild](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/lastchild/) Αποκτά το τελευταίο παιδί. |
| [getNextSibling](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/nextsibling/) Λάβετε τον επόμενο αδελφό. |
| [getParent](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/parent/) Λάβετε τον γονικό κόμβο. |
| [getPreviousSibling](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/previoussibling/) Λάβετε τον προηγούμενο αδελφό. |
| [getSyntaxFactory](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/syntaxfactory/) Λάβετε το SyntaxFactory. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [accept](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/accept/)(MarkdownSyntaxVisitor) | Ορίζει τη διεπαφή για την επίσκεψη κόμβων του δέντρου σύνταξης. |
| [appendChild](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/appendchild/)(MarkdownSyntaxNode) | Προσθέστε το παιδικό κόμβο. |
| [childNodes](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/childnodes/)() | Λάβετε τη συλλογή των παιδικών κόμβων. |
| [createNodeIterator](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/createnodeiterator/#createnodeiterator)(MarkdownSyntaxNode) | Ορίζει τη διεπαφή για τη δημιουργία του επαναλήπτη κόμβων. |
| [createNodeIterator](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/createnodeiterator/#createnodeiterator_2)(MarkdownSyntaxNodeFilter) | Ορίζει τη διεπαφή για τη δημιουργία του επαναλήπτη κόμβων. |
| [createNodeIterator](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/createnodeiterator/#createnodeiterator_1)(MarkdownSyntaxNode, MarkdownSyntaxNodeFilter) | Ορίζει τη διεπαφή για τη δημιουργία του επαναλήπτη κόμβων. |
| [createTreeWalker](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/createtreewalker/#createtreewalker)(MarkdownSyntaxNode) | Ορίζει τη διεπαφή για τη δημιουργία του περιηγητή δέντρου. |
| [createTreeWalker](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/createtreewalker/#createtreewalker_2)(MarkdownSyntaxNodeFilter) | Ορίζει τη διεπαφή για τη δημιουργία του περιηγητή δέντρου. |
| [createTreeWalker](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/createtreewalker/#createtreewalker_1)(MarkdownSyntaxNode, MarkdownSyntaxNodeFilter) | Ορίζει τη διεπαφή για τη δημιουργία του περιηγητή δέντρου. |
| [getLeadingTrivia](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/getleadingtrivia/)() | Λάβετε τα αρχικά στοιχεία. |
| [getSyntaxTree](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/getsyntaxtree/)() | Λάβετε το δέντρο σύνταξης. |
| [getTrailingTrivia](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/gettrailingtrivia/)() | Λάβετε τα τελικά στοιχεία. |
| [insertBefore](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/insertbefore/)(MarkdownSyntaxNode, MarkdownSyntaxNode) | Εισάγετε πριν από τον κόμβο. |
| [removeChild](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/removechild/)(MarkdownSyntaxNode) | Αφαιρέστε το παιδί. |
| [replaceChild](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/replacechild/)(MarkdownSyntaxNode, MarkdownSyntaxNode) | Αντικαταστήστε το παιδικό κόμβο. |
| [save](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/save/#save)(Stream) | Αποθηκεύει το δέντρο σύνταξης στο καθορισμένο ρεύμα. |
| [save](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/save/#save_2)(String) | Αποθηκεύει το δέντρο σύνταξης στη καθορισμένη διαδρομή. |
| [save](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxtree/save/#save_1)(TextWriter) | Αποθηκεύει το δέντρο σύνταξης στον καθορισμένο writer. |
| [toString](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/toString/)() | Αντικαταστήστε τη μέθοδο ToString. |
| [writeTo](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/writeto/)(MarkdownTextWriter) | Γράψτε στο MarkdownTextWriter. |
| [writeTo](../../com.aspose.html.toolkit.markdown.syntax/markdownsyntaxnode/writeto/)(TextWriter) | Γράψτε κόμβους στον κειμενογράφο. |

### Δείτε επίσης

* class [MarkdownSyntaxNode](../markdownsyntaxnode/)
* package [com.aspose.html.toolkit.markdown.syntax](../../com.aspose.html.toolkit.markdown.syntax/)
* package [Aspose.HTML](../../)
