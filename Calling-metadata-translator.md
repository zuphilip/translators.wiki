
### Translator template

```js
function scrape(doc, url) {
	var translator = Zotero.loadTranslator('web');
	// Embedded Metadata
	translator.setTranslator('951c027d-74ac-47d4-a107-9c3069ab7b48');
	//translator.setDocument(doc);
	
	translator.setHandler('itemDone', function (obj, item) {
		//TODO adjust if needed:
		item.section = "News";
		//TODO adjust if needed:
		trans.addCustomFields({
			'twitter:description': 'abstractNote'
		});
		item.complete();
	});

	translator.getTranslatorObject(function(trans) {
		trans.itemType = "newspaperArticle";
		trans.doWeb(doc, url);
	});
}
```

### Good examples of translators

https://github.com/zotero/translators/blob/master/JRC%20Publications%20Repository.js

derived from this:

https://github.com/zotero/translators/blob/master/Le%20Monde.js

https://github.com/zotero/translators/blob/master/medes.js