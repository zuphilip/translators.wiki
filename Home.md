Here I collect some useful stuff about translator coding. I do this mainly for myself, but everybody who find something useful is welcome to read more.

# Common code blocks for translators

## Licence block

```
/*
	***** BEGIN LICENSE BLOCK *****

	Copyright © 2015 Philipp Zumstein
	
	This file is part of Zotero.

	Zotero is free software: you can redistribute it and/or modify
	it under the terms of the GNU Affero General Public License as published by
	the Free Software Foundation, either version 3 of the License, or
	(at your option) any later version.

	Zotero is distributed in the hope that it will be useful,
	but WITHOUT ANY WARRANTY; without even the implied warranty of
	MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
	GNU Affero General Public License for more details.

	You should have received a copy of the GNU Affero General Public License
	along with Zotero. If not, see <http://www.gnu.org/licenses/>.

	***** END LICENSE BLOCK *****
*/
```
## detectWeb, getSearchResults, doWeb

```
function detectWeb(doc, url) {
	//TODO: adjust the logic here
	if (url.indexOf('/article/')>-1) {
		return "newspaperArticle";
	} else if (getSearchResults(doc, true)) {
		return "multiple";
	}
}

function getSearchResults(doc, checkOnly) {
	var items = {};
	var found = false;
	//TODO: adjust the xpath
	var rows = ZU.xpath(doc, '//a[contains(@href, "/article/")]');
	for (var i=0; i<rows.length; i++) {
		//TODO: check and maybe adjust
		var href = rows[i].href;
		//TODO: check and maybe adjust
		var title = ZU.trimInternal(rows[i].textContent);
		if (!href || !title) continue;
		if (checkOnly) return true;
		found = true;
		items[href] = title;
	}
	return found ? items : false;
}


function doWeb(doc, url) {
	if (detectWeb(doc, url) == "multiple") {
		Zotero.selectItems(getSearchResults(doc, false), function (items) {
			if (!items) {
				return true;
			}
			var articles = new Array();
			for (var i in items) {
				articles.push(i);
			}
			ZU.processDocuments(articles, scrape);
		});
	} else {
		scrape(doc, url);
	}
}
```

## Calling metadata translator
### Translator template

### Good examples of translators

https://github.com/zotero/translators/blob/master/JRC%20Publications%20Repository.js

derived from this:

https://github.com/zotero/translators/blob/master/Le%20Monde.js

https://github.com/zotero/translators/blob/master/medes.js

# Common mistakes and how to avoid them

* Whenever possible use relative urls and not absolute urls.
* Specify always author types, e.g. `item.creators.push( ZU.cleanAuthor(author, "author") );`
* test for regular expressions: use `.search()` (or `.test()`) instead of `.match()`
* don't use regular expressions if just testing for the presence of some text, instead use `indexOf`
* The only special characters or metacharacters (which therefore have to be escaped) inside a character class are the closing bracket (]), the backslash (\), the caret (^), and the hyphen (-), e.g. `/[\^\-\]\\]/` but `/[?:,.!;]/`.
* use `url` instead of `doc.location.href`
* try to use the generic attachement titles "Snapshot" and "Full Text PDF" 
* escape periods in regexp
* test with `getElementsByTagName` has to use the `length` because the function otherwise will evaluate to an empty array
* **timestamps**: It is essential to update the timestamp, that translator will work differently, i.e. to update the translators at the users. But don't need to bump timestamps for changes that don't affect translator behavior (e.g. test updates, licence information).
* Don't use `for each` anymore, because it is depracated. Don't use `for ... of` because it is not working in Internet Explorer and older browser. Whenever possible use a simple `for (var i=0; i<...; i++) {`.
* Don't use `let` because it is currently only working in Firefox but not in other browsers. Use `var` instead and remember that the scope is bounded by the surrounding function, use different variable names to avoid conflicts.

# Advanced Translator Coding
* If a site uses AJAX calls, we may need to handle such asynchronous calls with `Z.monitorDOMChanges`, e.g. https://github.com/zotero/translators/commit/2b5ffc72d5136767b79f1b1131eaa976e98f441a