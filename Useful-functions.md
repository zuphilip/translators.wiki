## DOMParser

```javascript
var parser = new DOMParser();
var xml = parser.parseFromString(text, "text/html");// or "text/xml"
```

## ZU.xpathText

**syntax:** ZU.xpathText(<i>document</i>, <i>xpath</i>);

**output:** 
 * if there is only one node matching the xpath, then its text value is returned
 * if there are several nodes matching the xpath, then all text which is covered by the xpath (concatenated by .. if several nodes are matching the xpath)
 * if none node is matching the xpath , then `null` is returned

**test:** if (ZU.xpathText(..)) {

**example:**
```
ZU.xpathText(doc, '//div[contains(@class,"textoptionsFulltext")]//a[contains(@class,"pdf")]/@href');
```

## getElementsByClassName

**test:** if (doc.getElementsByClassName > 0) {


