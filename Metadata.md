## translaterID

## label

## creator

## target

The target is a regular expression in JavaScript and therefore some special character needs to be escaped, e.g. the point `.` has to be written as `\.` otherwise it will stand for any character in regular expression. In Scaffold you can work with normally escaping the character, but in the files they will have to be double escaped, e.g. `\\.`.

Good practice for the target regular expression is:
* Make sure periods are always escaped
* Where appropriate, always start with `^https?://`
* For optional subdomains, always use `([^/]*\.)?`, for mandatory subdomains, use `[^/]+\.`
* Remove all instances of non-capturing parentheses and replace with capturing parentheses. This doesn't matter in target regexp and makes it a bit cleaner.

Copied from from https://github.com/zotero/translators/pull/789

## minVersion

Default is here `3.0`.

If you call special functions from Zotero or ZU, then you might need to increase this minimum version number here.

## maxVersion

## priority

## inRepository

## translatorType

## browserSupport

Default value is here `gcsibv`.

## lastUpdated
