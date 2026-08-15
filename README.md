boilerpipe-android
===================

Examples
--------

Extract the main content from a web page:

```java
import de.l3s.boilerpipe.document.TextDocument;
import de.l3s.boilerpipe.extractors.ArticleExtractor;
import de.l3s.boilerpipe.sax.BoilerpipeSAXInput;

BoilerpipeSAXInput input = new BoilerpipeSAXInput();
TextDocument document = input.processURL("http://example.com/article.html")
        .processExtractor(ArticleExtractor.getInstance())
        .getDocument();

System.out.println(document.getMainText());
```

Android capable version of boilerpipe
