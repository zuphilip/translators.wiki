A simple example
```js
function scrape(doc, url) {
	// TODO
	var urlRDF = url + ".rdf";
	ZU.doGet(urlRDF, function(text) {
		//call RDF translator
		var translator = Zotero.loadTranslator("import");
		translator.setTranslator("5e3ad958-ac79-463d-812b-a86a9235c28f");
		translator.setString(text);
		translator.translate();
	});
}
```