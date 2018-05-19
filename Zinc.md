# Cookbook

## `aZnUrl` + a Compound Path String
The two easiest options are `aString addedToZnUrl: url` or the convenience method ` url / aString`, both of which return a copy of the URL (see [this Pharo Users ML thread](http://forum.world.st/ZnUrl-Add-multiple-segment-string-tp4672728p4677056.html) for motivation)