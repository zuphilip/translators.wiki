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

## cleanAuthor and strToISO

**example:**
```javascript
if (data.authors) {
	for (var i=0; i<data.authors.length; i++) {
		item.creators.push(ZU.cleanAuthor(data.authors[i].lt, "author"));
	}
}
```

**example:**
```javascript
item.date = ZU.strToISO(data.date);
```

## Parse JSON, XML, or HTML

This functions are needed for example after requesting another website (`doGet`, `doPost`)
which will result normally just with the text. If it is not enough to tackle this
result only with text methods, then one needs to parse the text into JSON, XML, or HTML.

**example:**
```javascript
var data = JSON.parse(text);
```

**example:**
```javascript
var parser = new DOMParser();
var xml = parser.parseFromString(text, "text/html");// or "text/xml"
```

## Monitor DOM Changes

If a site uses AJAX calls, we may need to handle such asynchronous calls with `Z.monitorDOMChanges`, e.g. https://github.com/zotero/translators/commit/2b5ffc72d5136767b79f1b1131eaa976e98f441a

> When called from translators from detectWeb, it takes two arguments: the DOM node to monitor, and a MutationObserverInit object, which defaults to { childList: true, subtree: true }. Everything that applies to mutation observers, applies to monitorDOMchanges. Any time the mutation observer would be called, Zotero will cancel monitoring all nodes for changes and re-run detection on the page (so you have to restart monitoring for DOM changes)

https://forums.zotero.org/discussion/47406/the-event-zoteroitemupdated-appears-to-work-only-for-firefox

**examples:** Newest example and quite advanced: https://github.com/zotero/translators/blob/master/Microsoft%20Academic.js, other examples

```
$ grep monitorDOMChanges *.js
Bundesgesetzblatt.js:           Z.monitorDOMChanges(contentDiv, {childList: true});
ESpacenet.js:   Z.monitorDOMChanges(doc.getElementById("pagebody"), {childList: true});
Factiva.js:             Z.monitorDOMChanges(doc.body, {attributes: true, attributeFilter: ['class']});
Factiva.js:     if (splitter) Z.monitorDOMChanges(splitter, { attributes: true, attributeFilter: ['style'] });
Google Play.js:         Z.monitorDOMChanges(bodyContent, {childList: true});
IEEE Xplore.js: Z.monitorDOMChanges(search, {childList: true});
Scholars Portal Journals.js:            Zotero.monitorDOMChanges(myArticles.parentElement, {attributes: true, attributeFilter: ["style"]});
Summon 2.js:                    //Zotero.monitorDOMChanges(ul, {childList: true});
Summon 2.js:            Zotero.monitorDOMChanges(detailPage, {attributes: true, attributeFiler: ['class']});
Twitter.js:             Z.monitorDOMChanges(doc.getElementById('page-container'), {childList: true});
Wiley Online Library.js:                Zotero.monitorDOMChanges(doc.getElementById('searchResultOuter'));
```