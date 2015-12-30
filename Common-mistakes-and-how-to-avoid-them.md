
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
* Attributes values of elemenents in the DOM e.g. `var attribute = ZU.xpath(doc, '//meta[@name="DC.type"]/@content')`:
   * <a href="https://developer.mozilla.org/en-US/docs/Web/API/Attr">Depracated</a>: `.textContent`
   * Possible: `.value`
   * Better: Take the corresponding node e.g. `ZU.xpath(doc, '//meta[@name="DC.type"]')` and then either use `getAttribute(.)` or the object property with `.` followed by the attribute name (e.g. here `.content`).
* Don't use `for each` anymore, because it is depracated. Don't use `for ... of` because it is not working in Internet Explorer and older browser. Whenever possible use a simple `for (var i=0; i<...; i++) {`.
* Don't use `let` because it is currently only working in Firefox but not in other browsers. Use `var` instead and remember that the scope is bounded by the surrounding function, use different variable names to avoid conflicts.
* Use `encodeURI()` or `encodeURIComponent()` when creating an URL by string concatenation, see <a href="http://stackoverflow.com/questions/75980/when-are-you-supposed-to-use-escape-instead-of-encodeuri-encodeuricomponent/3608791#3608791">here</a> for more information.