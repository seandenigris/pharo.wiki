# Cookbook

## Non-ASCII URLs
Characters like diacritics are technically not allowed in URLs and must be encoded. Unfortunately, because Zinc's parser (e.g. via `#asUrl`) enforces this, one can't safely parse arbitrary URLs one finds, say, in a browser. Various workarounds have been discussed. The most general has been included in [my Pharo-Enhancements project](https://github.com/seandenigris/Pharo-Enhancements), which was adapted from [code posted by Sven on the ML](http://forum.world.st/ZnURL-and-parsing-URL-with-diacritics-tp5084551p5097492.html).

Alternatively, passing the URL through FileSystem first ([via Sven](http://forum.world.st/Umlauts-in-ZnUrl-tp4793736.html)) may result in an incorrectly parsed URL, even though it may "work" for some uses:

```smalltalk
'http://myhost/path/with/umlaut/äöü.txt' asFileReference asUrl.
```



## `aZnUrl` + a Compound Path String
The two easiest options are `aString addedToZnUrl: url` or the convenience method ` url / aString`, both of which return a copy of the URL (see [this Pharo Users ML thread](http://forum.world.st/ZnUrl-Add-multiple-segment-string-tp4672728p4677056.html) for motivation)