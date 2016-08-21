
```javascript
	//TODO adjust url here and accept header below
	var callApi = 'https://pub.orcid.org/v2.0_rc2/' + orcid + '/work/' + workid;
	ZU.doGet(callApi, function(text){
		//Z.debug(callApi);
		//Z.debug(text);
		
		var translator = Zotero.loadTranslator("import");
		translator.setTranslator("bc03b4fe-436d-4a1f-ba59-de4d2d7a63f7");//CSL JSON
		translator.setString(text);
		translator.translate();
	}, undefined, undefined, {"Accept" : "application/vnd.citationstyles.csl+json"});
```