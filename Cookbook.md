- [Why does my image take so long to load?](http://forum.world.st/WorkingSession-log-tp4957187.html)

# Epicea
Currently the UI lacks the ability to search multiple packages at once. Therefore, [Pharo Enhancements](https://github.com/seandenigris/Pharo-Enhancements) has a little utility method: `EpCodeChange allAffectingPackagesNamed: [ :e | e beginsWith: 'Magritte' ]`. See the method comment for more info.

# JSON APIs
- Here's [a good ML thread on the topic](http://forum.world.st/Best-Practices-for-Adapting-JSON-based-APIs-tp5103452.html)

# Data Migration
## Fuel
One hurdle is that you can not serialize/materialize between Fuel versions. Thus, if you are migrating from Pharo 5 with Fuel version 1.9.3 to Pharo 6 with Fuel version 1.9.4, you have two initial options: upgrade Fuel in the source image or downgrade in the target image (or both) until you find a version that works in both images. If the above fails, for example because too many Pharo versions have been released (e.g. porting from Pharo 3 to Pharo 6), you may be able to migrate in steps across several versions (if your project loads in all of them!), but it would probably be easier to use a different library, like STON.

### Upgrading/Downgrading

#### Script (known to work in Pharo 3+)
```smalltalk
Metacello new
	configuration: 'Fuel';
	smalltalkhubUser: 'Pharo' project: 'Fuel';
	version: '1.9.4';
	load.
```

#### Pharo Default Fuel Versions

| Pharo Version | Fuel Default | Fuel Loadable |
| --- | --- | --- |
| 3 | 1.9.3 | 1.9.4 |
| 4+ | 1.9.4 | n/a |

### Handling Class Renames ([per Mariano](http://forum.world.st/Moving-data-into-new-package-image-version-tp4628820p4628830.html))
```smalltalk
materializer
	migrateClassNamed: pointClassName
	toClass: pointClass.
```

### Misc

- User report: https://gist.github.com/dassi/9da1aa153635f3df99643149d111021f

## STON
IMHO the main difference with Fuel is that you trade efficiency (plain text vs. binary) for flexibility (portable to Amber, human-readable). 
```smalltalk
"Serialize"
FileLocator home / 'my_file.ston' writeStreamDo: [ :s | STON put: myData onStream: s ].
"Re-materialize"
FileLocator home / 'my_file.ston' readStreamDo: [ :s | STON fromStream: s ].
```

### SortedCollection Bug?
This was [reported on the dev list](http://forum.world.st/STON-SortedCollection-Bug-tt4967138.html). The workaround was to define #<= on the element class to allow materialization, and then reset the sort block:
```smalltalk
aSortedCollection sortBlock: [ :a :b | a start < b start ]
```