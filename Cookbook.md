# TOC

1. [AST](#AST)
1. [Databases](#Databases)
1. [Data Migration](#Data-Migration)
1. [Docker](#Docker)
1. [Email Addresses](#Email-Addresses)
1. [Encryption](#Encryption)
1. [Epicea](#Epicea)
1. [Graphics](#Graphics)
1. [HTML Import/Export](#HTML-Import/Export)
1. [JSON APIs](#JSON-APIs)
1. [Libraries of Interest](#Libraries-of-Interest)
1. [Wikis (Other of Mine)](#Wikis-other-of-mine)
1. [Underscore Assignment](#Underscore-Assignment)
1. [Zinc](#Zinc)

# AST

## Method Generation Modification

### Usage Examples

- Format source: `(RBParser parseMethod: source) formattedCode`

### Users
- `MAElementDescription>>#addTo:as:` in Magritte-Developer
- `ConfigurationOf class>>#createBaselineFrom:` in DeNigrisPreferences

# Databases

> there are various options. file-based: SQLite via UDBC or Garage, Unqlite via punqlite. UDBC/Garage are for SQL DBMS, also supporting PostgreSQL, MySQL, ... sven wrote a PostgreSQL wire protocol implementation called P3. Glorp which is an ORM works over some of these.
voyage is an OO persistence API. its main backend is mongodb, although i think there is at least one other. - Pierce Ng via Discord #learning-help 10/8/2017

> Let's not forget Gemstone, which is commercial, but free for some limited use. It has all advantages of OOP and Smalltalk, no ORM problems. You can write prepared queries in Smalltalk on Gemstone DB side, which can be optimized (to avoid large memory consumption on client side in Pharo). There is a tool GTConnector? for Pharo which looked nice in presentation. We used Gemstone in my previous job and it was most stable component of entire stack I believe. - David Bajger via Discord #learning-help 10/8/2017

> For traditional multi-user ORM + SQL database I'd look at P3 from Sven for Postgres with GLORP… And I would probably generate GLORP descriptors from Magritte by default - Stephan Eggermont via Discord #learning-help 10/8/2017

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

# Docker
- [Image from Herby Vojčík](https://hub.docker.com/r/herbysk/pharo/)

# Email Addresses
There is no domain object, but there is the ability to parse a string list of addresses into a collection of strings representing the individual addresses, like so:
```smalltalk
MailAddressParser addressesIn: aString
```

# Encryption
## Libraries

- [PasswordCrypt](https://github.com/PierceNg/PasswordCrypt) - A Pharo Smalltalk FFI to sha-crypt for SHA-256/512-based password hashing.

## Blog Posts

- http://80738163270632.blogspot.com/2014/03/application-security-presentation.html

## ML Threads

- http://forum.world.st/Data-Encryption-tt4935052.html
- http://forum.world.st/Off-the-shelf-authentication-tt4925432.html
- http://forum.world.st/Validate-password-with-PBKDF2-tt4952973.html
- http://forum.world.st/Cryptography-packages-tt4915041.html
- http://forum.world.st/Useful-tools-tt4799187.html
- http://forum.world.st/Way-to-embed-efficiently-data-tt4786769.html
- http://forum.world.st/How-to-encrypt-a-stream-tt4762022.html
- http://forum.world.st/ANN-Application-Security-for-your-domains-tt4751274.html

# Epicea
Currently the UI lacks the ability to search multiple packages at once. Therefore, [Pharo Enhancements](https://github.com/seandenigris/Pharo-Enhancements) has a little utility method: `EpCodeChange allAffectingPackagesNamed: [ :e | e beginsWith: 'Magritte' ]`. See the method comment for more info.

# Graphics

## Cutting Edge Experiments

To load the latest Bloc and cool stuff from feenk on top:

1. If using shared repos, sync all local clones below, or DoIt: `IceRepository shareRepositoriesBetweenImages: false`
2. DoIt:
```smalltalk
Metacello new
   baseline: 'GToolkit';
   repository: 'github://feenkcom/gtoolkit/src';
   load.

Metacello new
   baseline: 'Bloc';
   repository: 'github://pharo-graphics/Bloc/src';
   load: #core.

Metacello new
   baseline: 'BlocTutorials';
   repository: 'github://pharo-graphics/Tutorials/src';
   load
```

# HTML Import/Export

## Strategies

### Smalltalk DSL
The advantage of this method is that all work is done in a Smalltalk image, with all the normal advantages

### Template
The advantage is that you can use standard web dev tools (e.g. Dreamweaver). This is probably more important when you have a team where different members have coding vs. web design responsibilities

## Generation DSL

`ZnHtmlOutputStream` comes standard with Pharo:
```smalltalk
ZnHtmlOutputStream streamContents: [ :s |
	s tag: 'body' attributes: {'width'. '10'} do: [
		s tag: 'div' attributes: {'style'. 'padding:0px'} with: 'my text' ] ]
```

## Import

There are several libraries, including:
- Soup, which is good for HTML that you don't control because it deals gracefully with malformed markup

## Pipeline Idea
Can we write simple glue code (e.g. a visitor) to generate ZnHtmlOutputStream DSL from an HTML model (e.g. Soup)?

# JSON APIs
- Here's [a good ML thread on the topic](http://forum.world.st/Best-Practices-for-Adapting-JSON-based-APIs-tp5103452.html)

# Libraries of Interest

## Logging
- Beacon
- [TinyLogger](https://github.com/jecisc/TinyLogger) - simple logging

## Object Graph Traversal
- [DeepTraverser](https://github.com/pharo-contributions/DeepTraverser)
- [ObjectTravel](https://github.com/pharo-ide/ObjectTravel) - lower level?
- [TreeQuery](https://github.com/juliendelplanque/TreeQuery) - not sure how applies exactly, but suggested by @CyrilFercilot

## Cool (Misc.)
* Equality/Hashing - http://smalltalkhub.com/#!/~CAR/ReusableBricks/packages/Equals via Noury

# Underscore Assignment

Pharo 2 or earlier must be used because [it seems this capability was removed in Pharo 3.0](https://pharo.fogbugz.com/f/cases/10376/). Here is an example:
```smalltalk
packagesToTransform := #('Functions' 'MorphicWrappers')
env := RBBrowserEnvironment new forPackageNames: packagesToTransform.
rule := RBUnderscoreAssignmentRule new.
RBSmalllintChecker runRule: rule onEnvironment: env.
change := RBCompositeRefactoryChange new.
“rule changes inspect”.
change changes: rule changes.
change execute
```

This was originally explained in the Pharo CollaborActive book, which has moved to [here](http://pharo.gemtalksystems.com/book). The original URL, http://book.pharo-project.org, doesn't seem to exist or be navigable via [the internet archive](https://wayback.archive.org/web/20130403003537/http://book.pharo-project.org/)

## Wikis (Other of Mine)

- [Magritte3](https://github.com/seandenigris/Magritte3/wiki)
- [gtoolkit](https://github.com/seandenigris/gtoolkit/wiki)
- [Calypso](https://github.com/seandenigris/Calypso/wiki)

# Zinc

## Non-ASCII URLs
Characters like diacritics are technically not allowed in URLs and must be encoded. Unfortunately, because Zinc's parser (e.g. via `#asUrl`) enforces this, one can't safely parse arbitrary URLs one finds, say, in a browser. Various workarounds have been discussed. The most general has been included in [my Pharo-Enhancements project](https://github.com/seandenigris/Pharo-Enhancements), which was adapted from [code posted by Sven on the ML](http://forum.world.st/ZnURL-and-parsing-URL-with-diacritics-tp5084551p5097492.html).

Alternatively, passing the URL through FileSystem first ([via Sven](http://forum.world.st/Umlauts-in-ZnUrl-tp4793736.html)) may result in an incorrectly parsed URL, even though it may "work" for some uses:

```smalltalk
'http://myhost/path/with/umlaut/äöü.txt' asFileReference asUrl.
```



## `aZnUrl` + a Compound Path String
The two easiest options are `aString addedToZnUrl: url` or the convenience method ` url / aString`, both of which return a copy of the URL (see [this Pharo Users ML thread](http://forum.world.st/ZnUrl-Add-multiple-segment-string-tp4672728p4677056.html) for motivation)