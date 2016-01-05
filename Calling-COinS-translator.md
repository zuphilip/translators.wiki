```js
//call COinS translator
var translator = Zotero.loadTranslator("web");
translator.setTranslator("05d07af9-105a-4572-99f6-a8e231c0daef");
translator.setDocument(doc);
translator.setHandler("itemDone", function (obj, item) {
	//TODO some tweaking
	item.complete();
});
translator.translate();
```