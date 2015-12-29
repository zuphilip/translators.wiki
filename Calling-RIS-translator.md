```js
function scrape(doc, url) {
	var DOI = url.match(/\/(10\.[^#?]+)/)[1];
	//TODO adjust the url here
	var risURL = "http://citation-needed.services.springer.com/v2/references/" + DOI + "?format=refman&flavour=citation";
	//Z.debug(risURL)

	//TODO adjust the url here
	var pdfURL = doc.getElementById("articlePdf").href;
	//Z.debug("pdfURL: " + pdfURL);
	ZU.doGet(risURL, function(text) {
		var translator = Zotero.loadTranslator("import");
		translator.setTranslator("32d59d2d-b65a-4da4-b0a3-bdd3cfb979e7");
		translator.setString(text);
		translator.setHandler("itemDone", function(obj, item) {
			//item = complementItem(doc, item);
			item.attachments.push({
				url: pdfURL,
				title: "Full Text PDF",
				mimeType: "application/pdf"
			})
			item.complete();
		})
		translator.translate();
	})
}
```

See also https://github.com/zotero/translators/search?utf8=%E2%9C%93&q=32d59d2d-b65a-4da4-b0a3-bdd3cfb979e7