# Cookbook

## Non-ASCII URLs
Characters like diacritics are technically not allowed in URLs and must be encoded. Unfortunately, because Zinc's parser (e.g. via `#asUrl`) enforces this, one can't safely parse arbitrary URLs one finds, say, in a browser. The trick ([via Sven](http://forum.world.st/Umlauts-in-ZnUrl-tp4793736.html)) is to pass the URL through FileSystem first:

```smalltalk
'http://myhost/path/with/umlaut/äöü.txt' asFileReference asUrl.
```

## `aZnUrl` + a Compound Path String
The two easiest options are `aString addedToZnUrl: url` or the convenience method ` url / aString`, both of which return a copy of the URL (see [this Pharo Users ML thread](http://forum.world.st/ZnUrl-Add-multiple-segment-string-tp4672728p4677056.html) for motivation)