# TOC

1. [AST](#AST)
1. [Commands](#Commands)
1. [Contributing](#Contributing)
1. [Databases](#Databases)
1. [Data Import/Export (Fuel, CSV, etc.)](#Data-ImportExport)
1. [Docker](#Docker)
1. [Email Addresses](#Email-Addresses)
1. [Encryption](#Encryption)
1. [Epicea](#Epicea)
1. [(u)FFI](#uFFI)
1. [Graphics](#Graphics)
1. [Host Window Customization](#Host-Window-Customization)
1. [Iceberg/Git](#IcebergGit)
1. [JSON APIs](#JSON-APIs)
1. [Launcher](#Launcher)
1. [Libraries of Interest](#Libraries-of-Interest)
1. [Markup (HTML/XML)](#Markup-HTMLXML)
1. [Metamodel (i.e. Ring)](#Metamodel)
1. [Parsing](#Parsing)
1. [PDFs](#PDFs)
1. [Playground Pages](#Playground-Pages)
1. [Processes, External](#Processes-External)
1. [Refactoring](#Refactoring)
1. [Rich Text](#Rich-Text)
1. [Underscore Assignment](#Underscore-Assignment)
1. [Visualization](#Visualization)
1. [Web Stacks](#Web-Stacks)
1. [Wikis (Other of Mine)](#Wikis-other-of-mine)
1. [Zinc](#Zinc)

# AST

## Method Generation Modification

### Usage Examples

- Format source: `(RBParser parseMethod: source) formattedCode`

### Users
- `MAElementDescription>>#addTo:as:` in Magritte-Developer
- `ConfigurationOf class>>#createBaselineFrom:` in DeNigrisPreferences

# Commands

Pharo uses the [Commander library](https://github.com/seandenigris/Commander). See its README for an overview and [here is an example usage](https://github.com/seandenigris/Simple-Persistence/tree/master/src/SimplePersistence-Core.package/SpPersistInstVarCommand.class).

## Menu Items - How to Create

1. Inherit from the most appropriate subclass of `CmdCommand` in the image. For example, if your command works on method(s), you will use `SycMethodCommand`.
2. Use existing commands for inspiration, but two likely methods you'll implement are `#execute` and class-side `#canBeExecutedInContext:`

* NB. Be conscious of situations where multiple items may be selected
* Example: Magritte-GT's `ClyTagInspectorExtensionCommand`

# Contributing
I.e. to External (i.e. non-personal) Projects

**Warning: WIP.** I am learning as I go. This section is very shaky and untested at the moment; just a collection of things I need to test out.

## Setup
When contributing code to shared/public projects, there are three possible starting points (in ascending order of complexity):

### 1. Project Not Loaded i.e. not already in your image
**Example**: Any random Pharo-based project on GH

#### Solution
- Fork (if you haven't already)
- Load your fork via Metacello API; it might be good to specify a release tag as a commitish if the project uses them (but release tags are not synced to forks)

### 2. Project Loaded, But Iceberg Repo Missing Local
**Example**: Pharo itself
- Problem: Because the image already knows what commitish you have, you can clone your fork and it will figure out a path from there to the checked out commitish
- Solution: Re-Clone repo from your fork. Iceberg -> Repair repository -> clone again

### 3. Project Loaded, But No Iceberg Repo
**Example**: Iceberg

#### Problem
Since there is no Iceberg repo, you don't know what commitish you have loaded

#### Solution
1. Add repo for upstream (not fork as above)
1. Determine commitish loaded (e.g. for Iceberg, look in BaselineOfIDE>>#loadIceberg
1. Tell Iceberg that the commit above represents what is currently loaded:
   1. It seems you can now just "Adopt Commit" from within the tool
   1. If that doesn't work, the "old" way was:
      1. Checkout commitish e.g. for release, Iceberg -> Repository -> Right click on committish on left pane -> Checkout tag
      1. When merging, DO NOT LOAD PACKAGES...

Once you have an Iceberg repository with a commitish loaded (even if the head is detached), all paths converge to follow these steps:
1. Backstop branch (optional): Iceberg -> Repair repository -> create new branch pointing to image commit
2. Issue branch: In Iceberg, if issue GH -> New branch for issue; otherwise just new branch
3. Commit - cherry pick if needed
4. Push to fork - FYI it's normal to show lots of commits here
5. PR - may have to choose correct base, but can always be changed later based on feedback from maintainers

### Questions
- What happens if you just load your out-of-date fork in #3 and then follow Marcus's steps for Pharo

### References
- How to Contribute to Pharo (from 2019-07-18 Tech Talk by Marcus Denker https://www.youtube.com/watch?v=90T0OSb_Fuo)
- 2020-01-23 Tech Talk re external project contributions (https://www.youtube.com/watch?v=-jenQJp5m2U) by Pablo

# Databases

## File-Based
* SQLite
  * [The SQLite3 API is very well documented, and the UDBC-SQLite3 project (https://github.com/astares/Pharo-UDBC) is a nice and clean binding to it.](http://forum.world.st/Re-Pharo-users-Digest-Vol-77-Issue-67-tp5104319.html)
  * https://github.com/juliendelplanque/SQLite3. Here's a usage example [gist](https://gist.github.com/seandenigris/c5b2d2b025b255be1c70a2ace42e19ed).
* Unqlite via punqlite
* PostgreSQL - sven wrote a PostgreSQL wire protocol implementation called P3
* Any SQL DB via UDBC/Garage (e.g. the above, MySQL)

> Glorp which is an ORM works over some of these. Voyage is an OO persistence API whose main backend is mongodb, although i think there is at least one other. - Pierce Ng via Discord #learning-help 10/8/2017

> Let's not forget Gemstone, which is commercial, but free for some limited use. It has all advantages of OOP and Smalltalk, no ORM problems. You can write prepared queries in Smalltalk on Gemstone DB side, which can be optimized (to avoid large memory consumption on client side in Pharo). There is a tool GTConnector? for Pharo which looked nice in presentation. We used Gemstone in my previous job and it was most stable component of entire stack I believe. - David Bajger via Discord #learning-help 10/8/2017

> For traditional multi-user ORM + SQL database I'd look at P3 from Sven for Postgres with GLORP… And I would probably generate GLORP descriptors from Magritte by default - Stephan Eggermont via Discord #learning-help 10/8/2017

# Data Import/Export
## Sanitizing Input
When importing a large amount of data, inconsistencies (e.g. due to manual error) are common. For instance, "all" names are stored as "last name, first name" except that some omit the comma, some are "first name last name", etc. Rather than trying to extend parsers and other input processing machinery to handle every case, it may be easier to map and fix the anomalies first. For example:
```smalltalk
cleanNameInput: aString
	| map |
	map := { 
		'Smiiiiith, John' -> 'Smith, John'. "Last name misspelled"
		'Doe Jr., Jane' -> 'Doe, Jane Jr.'. "generational in a weird place"
	} asDictionary.
	^ map at: aString ifPresent: [ :v | v ] ifAbsent: [ aString ]
```

For PetitParser, `#parse:withContext:` seems to be a good sanitation hook:
```smalltalk
MyParser >> #parse: aString withContext: context
	| cleanInput |
	cleanInput := self cleanInput: aString.
	^ super parse: cleanInput withContext: context.
```

## Fuel 

### Migration
One hurdle is that you can not serialize/materialize between Fuel versions. Thus, if you are migrating from Pharo 5 with Fuel version 1.9.3 to Pharo 6 or 7 with Fuel version 1.9.4, you have two initial options: upgrade Fuel in the source image or downgrade in the target image (or both) until you find a version that works in both images. If the above fails, for example because too many Pharo versions have been released (e.g. porting from Pharo 3 to Pharo 6), you may be able to migrate in steps across several versions (if your project loads in all of them!), but it would probably be easier to use a different library, like STON.

### Upgrading/Downgrading

#### Installation
Varies by Pharo platform. See [here](https://github.com/theseion/Fuel#installation) for options.

#### Pharo Default Fuel Versions

| Pharo Version | Fuel Default | Known Fuel Loadable |
| --- | --- | --- |
| 3 | 1.9.3 | 1.9.4 |
| 4-6 | 1.9.4 | ? |
| 7 | 1.9.4 | 3.x |
| 8 | 3.0.0 | ? |

### Handling Class Renames ([per Mariano](http://forum.world.st/Moving-data-into-new-package-image-version-tp4628820p4628830.html))
```smalltalk
materializer
	migrateClassNamed: pointClassName
	toClass: pointClass.
```

### Blocks (and Use by `SortedCollection`s)
The problem with serializing blocks is that they drag in their outerContext, even if the block is clean and doesn't (from the user perspective) need any information from it. If this method's bytecodes have changed, an error will be signaled. For example, (as [I reported on the Pharo ML](http://forum.world.st/Fuel-Error-in-Latest-Launcher-tp5080146.html)):
```
CompiledMethod(Object)>>errorSubscriptBounds: 
CompiledMethod(Object)>>at: 
InstructionStream>>interpretNextV3PlusClosureInstructionFor: 
OpalEncoderForV3PlusClosures class>>interpretNextInstructionFor:in: 
...
```
The issue is likely that you tried to serialize a block (often the `#sortBlock` of a `SortedCollection`). As [Mariano explains](http://forum.world.st/Fuel-transfer-from-Pharo-1-4-to-Pharo-6-1-tp5053401p5059816.html), "clean" blocks (which do not refer to objects outside their scope) are serializable, but with an important caveat:
```
Fuel does check if a closure is clean or not. If clean, it avoids serializing the whole stack. The way it does this is to simply clean the outerContext of the block to NOT have a sender. See methods CompiledMethod >> fuelAccept: 
So..a clean closure would avoid serializing the sender and the sender of the sender and ... the whole stack. But... at the very least it does need to serialize the outerContext of that closure. That outerContext (even if the block is clean) has a reference to the method in which the closure was compiled... Do you  see how even a clean closure will still serialize ONE compiled method? (#deleteMe in this case). That is the method that could have changed bytecodes (remember that by default, Fuel does NOT fully serialize the methods if they are installed in classes...it will simply serialize the necessary information for looking it up at runtime) and that's where Fuel could bark even for clean closures.
```
Where the trouble comes is if the serialized method bytecodes have changed (e.g. when upgrading from 32-bit to 64-bit).

[Mariano then describes a workaround](http://forum.world.st/Fuel-transfer-from-Pharo-1-4-to-Pharo-6-1-tp5053401p5053893.html):
> The idea is: always keep the string version instVars and sixx/fuel ignore the block version. block version getter compiles from string if nil. 
> I think you might have understood I use the same instVar and that sometimes I set a string and sometimes I set a closure. If that's the case, then yes, I ended up with 2 different instVars...

> Example:
Complete with pseudocode:
```smalltalk
FaAction class>>#fuelIgnoredInstanceVariableNames
	^ #('actionBlock')


FaPersistentObject subclass: #FaAction
	instanceVariableNames: 'action actionBlock'
	classVariableNames: ''
	package: 'FA-Core'


FaAction>>#actionBlock
	^ actionBlock
		ifNil: [ action isEmptyOrNil
				ifTrue: [ nil ]
				ifFalse: [actionBlock := self compile: action ] ]
```

#### Recovering Un-materialize-able Blocks/Methods
If you find yourself in the situation that you have serialized methods which you then can't materialize, maybe this exchange from the Fuel ML will be a starting point to recover your data:

>> Is there any way to hook in during materialization and say, if the
>> block is clean, recompile it instead of doing the usual?

> No, there's no way to hook in there but you could modify the methods beforehand, either manually of by compiling from the command line, for example.
> Without having tested it, you would do something like this:

> Modify FLGlobalCompiledMethodCluster>>materializeInstanceWith: so it doesn't raise an error when the byte codes have changed. That will make
> it possible to load the methods and associated blocks.
> Now it gets trickier as you might have to adjust the size and content of the block closure if the compiled method has changed. You can do that in
> FLVariableObjectCluster>>materializeInstanceWith: to modify the size of the block and in FLVariableObjectCluster>>materializeReferencesVariablePartOf:with:
> to change the contents. To know what you have to put in you'll have to look at the differences between the old and new methods and the byte codes they
> generate.
> You can, of course, just replace the materialized block with one that you compile on the fly too.

> Remember to never change what is read from the decoder, even when you don't need the result, as you'll end up a wrong offset.


> After having said all that, I belive your problem should be fixed by simply removing the FLMethodChaned error because what you'll get then is just
> a BlockClosure whose outer context is the compiled method that was found on the class, regardless of what that looks like. Now, this may still break
> your debugger but you can inspect the graph without problems.

> As far as I remember there are no replacement hooks on Materialization
> (only on serialization).
> In any case, how do you know the serialized block/method would have the
> source code? You know, most of the times the CompiledMethod just has a
> pointer to sources/changes file....unless it encodes the source in it (it
> was able to do that some time ago, but it was not the default).
>> In the longer term, I’m wondering if this process could/should be the
>> default for clean blocks? Or maybe Fuel could replace them with
>> FullBlockClosures (would that even work/help)? It seems to me that for
>> clean blocks - and maybe most blocks even if not clean - the user doesn’t
>> care about the outer context, which is just an implementation detail, as
>> long as referenced literals are copied. That said, I’m definitely not an
>> expert in this area :)
> First, here we're actually talking about method contexts, not (only) compiled methods.

> The thing is we don't know anything about the context. We don't know that entry 5 corresponds to the variable named 'myvar' and the position of that variable
> may have changed (or it may have been deleted) so we would risk assigning the value to the wrong variable. So to achieve this (which I'm not sure is possible) we would need to record meta
> information on the variables. Actually, we would probably have to build an AST because we don't know that two compilers will generate the exact same byte code,
> e.g., due to optimizations (inlining, for example). Then, at least we could probably keep the variables that still exist and fill the others with nil.

> In summary, having to deal with closures is cumbersome :). For clean blocks, ignoring the fact that

#### SortedCollections
The cleanest and easiest way to serialize a `SortedCollection` is to:
1. Use the default sorting behavior (i.e. `#<=`), which means `#sortBlock` will be nil.
2. Implement `#<=` on the domain object elements.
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

# uFFI
- [Tradeoffs vs. a plugin per Juan Vuletich on Cuis ML](https://lists.cuis.st/mailman/archives/cuis-dev/2020-May/001736.html)

## Determining a library's dependencies
From [this GH issue](https://github.com/badetitou/Pharo-LibVLC/issues/1#issuecomment-561320684):
- Linux: `ldd file.so`
- MacOs: `otool -L libvlc.dylib`

## Pointers
Research:
- http://forum.world.st/uFFI-What-is-the-difference-between-FFIExternalObject-and-FFIOpaqueObject-tt5117043.html
- http://forum.world.st/typedef-pointerArity-for-FFIOpaqueObjects-td4914975.html
- http://forum.world.st/UFFI-isPointer-absolute-or-versus-naturalPointerArity-td4917236.html
- http://forum.world.st/You-can-cheat-in-FFI-as-long-as-you-don-t-get-caught-tt5014618.html#a5015087
- Inside a struct: http://forum.world.st/FFI-How-to-declare-pointer-to-external-structure-in-fields-tt5116802.html
- http://forum.world.st/FFI-ByteArrays-Authentic-or-Fabricated-tt5116955.html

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

# Host Window Customization
* Change Title: `DisplayScreen hostWindowTitle: 'Hi there'`
* Change Icon (Linux-only): `DisplayScreen hostWindowIcon: (FileLocator imageDirectory / 'icon1.ico') fullName.`. For other platforms, you get the cryptic message: `Error: File existing but not found by the VM sorry, try another location...`. Vincent Blondeau explained in the Discord Pharo development channel on 10/20/2019 that he implemented in Linux because that's where he works.

# Iceberg/Git

## Local Repo Diverged
Let's say you commit via Iceberg, and then find out that there were commits on a remote that you should have fetched first. If there are no conflicts between your local commit and those missed, you can:
1. Drop to the command line and: `git rebase origin/master` (assuming the remote is named `origin`)
2. Get Iceberg to realize it's out of sync with the local file repo. One way is to bring up the context menu on the project and then "Extra" -> "Recalculate dirty packages".
3. Repair repository - choose to discard image changes (don't worry we're not really going to do that). When the preview dialog comes up, select "DO NOT CHECKOUT..." from the dropdown. This will make sure that nothing in the image is changed except Iceberg and the local file repo will be in sync again.

## Syncing a Fork (e.g. on GitHub)
If your personal fork is behind the canonical, from [GitHub docs](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork) (assumes fork remote is named `origin`, canonical is `upstream`, and we want to sync the `master` branch):
1. If needed, add remote(s) e.g. `git remote add upstream git@github.com:magritte-metamodel/magritte.git`
1. `git fetch upstream`
1. `git merge upstream/master`
1. `git push origin master`

## Working on Multiple Features of the Same Project in the Same Image
Scenario: While working on a feature branch that I've made commits to, I want to commit a fix that's part of an unrelated feature.
Solution: Here's how to submit "just the second fix". NB: for *every* checkout described below, select `DO NOT CHECKOUT ANY PACKAGES` in the preview window:
1. Checkout the commit on the first issue branch just before work began (i.e. the commit that's already part of the repo)
2. Repair detached HEAD state by creating a "new branch from image commit" for the second feature
3. Commit second feature fix
4. Checkout the first feature branch. Remember that the second feature fix will now show as uncommitted, so if you want the second fix to remain loaded, when you make further commits to the first feature you'll need to uncheck those changes. 
5. As needed, switch between feature branches to make additional commits to either feature.

# JSON APIs
- Here's [a good ML thread on the topic](http://forum.world.st/Best-Practices-for-Adapting-JSON-based-APIs-tp5103452.html)

# Launcher

## Add Template Example (*Hack*)
```smalltalk
officialGroup := PharoLauncher new templateRepository roots detect: [ :e | e name = 'Official distributions' ].
officialGroup templatesAndGroups add: (self last copy 
	setName: 'GToolkit' url: 'https://github.com/feenkcom/gtoolkit/releases/latest/download/GT.zip' asUrl;
	yourself)
```

# Libraries of Interest

## Logging
- Beacon
- [TinyLogger](https://github.com/jecisc/TinyLogger) - simple logging

## Object Graph Traversal
- [DeepTraverser](https://github.com/pharo-contributions/DeepTraverser)
- [ObjectTravel](https://github.com/pharo-ide/ObjectTravel) - lower level?
- [TreeQuery](https://github.com/juliendelplanque/TreeQuery) - not sure how applies exactly, but suggested by @CyrilFercilot

## Cool (Misc.)
* [Equality/Hashing](http://smalltalkhub.com/#!/~CAR/ReusableBricks/packages/Equals) via Noury
* [Iterators](https://github.com/juliendelplanque/Iterators)

# Markup (HTML/XML)

## HTML

### Creation/Generation Strategies

#### Smalltalk DSL
The advantage of this method is that all work is done in a Smalltalk image, with all the normal advantages. For example, `ZnHtmlOutputStream` comes standard with Pharo:
```smalltalk
ZnHtmlOutputStream streamContents: [ :s |
	s tag: 'body' attributes: {'width'. '10'} do: [
		s tag: 'div' attributes: {'style'. 'padding:0px'} with: 'my text' ] ]
```

#### Template
The advantage is that you can use standard web dev tools (e.g. Dreamweaver). This is probably more important when you have a team where different members have coding vs. web design responsibilities

### Import

There are several libraries, including:
- Soup, which is good for HTML that you don't control because it deals gracefully with malformed markup.
- XMLParser and friends.
- Here's [a Squeak-Dev ML thread](http://forum.world.st/HTML-parser-again-again-td3018595.html) discussing some options and their tradeoffs.

#### Remove Extraneous Whitespace (i.e. empty nodes)
- XMLParser: Send `#removeAllFormattingNodes`. See [ML](http://forum.world.st/How-to-get-rid-of-empty-XML-nodes-tt5059684.html) for rationale on why these nodes exist in the first place.

### Pipeline Idea
Can we write simple glue code (e.g. a visitor) to generate ZnHtmlOutputStream DSL from an HTML model (e.g. Soup)?

## Pillar & Microdown
Pillar is an extensible rich text model, which includes a markdown syntax. See [here](https://github.com/seandenigris/pharo/wiki/Cookbook#pillar) for more info. [Microdown](https://github.com/pillar-markup/MicroDown) is a subset of Markdown which is parsable into a Pillar model and can be used for rich text class comments.

# Metamodel
One can use Ring to work with code that would not load cleanly into a Pharo image (e.g. missing classes). Pavel shared this script on Discord `#general` 12/2/19 @ 1:41pm EDT:
```smalltalk
repoName := 'pharo'.
repo := IceRepository registry detect: [ :e | e name = repoName ] ifNone: [ nil ].
commit := repo headCommit.
commit packageNames.
env := RGEnvironment new.
commit packageNames do: [ :packageName |
    | snap |
    snap := commit snapshotFor: (RPackage named: packageName).
    snap importInto: env asPackageNamed: packageName ] displayingProgress: 'loading'.

env clean.
env browse.
```
And here's an example of rewriting the Ring model:
```smalltalk
class := RGClass named: 'MyClass'.
class package: (class environment ensurePackageNamed: 'MyPackage').
class compile: 'myMethod
    self assert: 1 = 2' classified: 'accessing'.

method := class >> #myMethod.
parseTree := method parseTree.
r := RBParseTreeRewriter new.
r replace: '`@receiver assert: `@arg = `@arg2' with: '`@receiver assert: `@arg equals: `@arg2'.
(r executeTree: parseTree) ifTrue: [ class compile: parseTree formattedCode classified: method protocol].
class environment browse.
```

# Parsing

## PEG Grammars
There are apparently at least to syntaxes: the original - and more common - Byran Ford syntax, and Xtreams syntax.

## Converting e.g. ABNF (e.g. from rfc) to PEG
I described my experience on Pharo Users, both documenting the twists and turns [here](http://forum.world.st/Xtreams-Extending-Bootstrap-tp4902579.html) as well as some more general useful lessons [here](http://forum.world.st/Xtreams-Debugging-Grammars-tp4902581p4903438.html):
> Two problems I found copy/pasting grammars from standard docs: 
> - Repititions (*) were prefix instead of postfix 
> - "\" had to be escaped to "\\" 

> I still wonder about debugging techniques, though. If one was building a grammar from scratch, it might be easy to start with blocks that are constantly working, but the grammar in RFC 5322 is very interwoven. It's hard to see which rules are necessary up front.

## PetitParser(2)
PetitParser was redesigned by Jan Kurs. Tudor Girba wrote [this thorough explanatory blog post](http://www.humane-assessment.com/blog/introducing-petitparser2/). In summary:
- Optimization offers 2-5 time speed increase
- `#asParser` -> `#asPParser` so both lib versions can be loaded simultaneously. Per Tudor: "This transition is needed for parsers that rely on deeper constructs from the original PetitParser, such as concrete names of classes."
- More understandable because Parsers have been split into Nodes and Visitors.
- Streams eliminate need to have entire input in memory.

## Xtreams
VW Library ported to Pharo
- Repos
  - http://www.squeaksource.com/Xtreams, from which the Pharo 4 Config Browser loads
  - https://github.com/seandenigris/Xtreams-Pharo, which is a port of the above to GH, with some additional experiments/improvements/documentation
  - https://github.com/mkobetic/Xtreams
  - http://smalltalkhub.com/#!/~juampi/Xtreams/, which claims to be porting Xtreams to "Pharo 6". [Per Juan Pablo Sandoval](http://forum.world.st/Xtreams-Which-Repository-tp4887888p4887923.html):
> I am working on the repository #2, ~juampi/Xtreams.  It is a temporal fork from the repo #1. 

> At the moment, I was playing with the configuration of Xtreams to avoid the warnings and/or errors during the load on Pharo5. I think it is ok now for Pharo5. 

> The next steps are: 
> - Updating the code of the repo to latest code in VW. I did my first attempt, but as I am not a Xtreams/VW expert, it is taking more time than I expected. BTW, any suggestion for this step would be appreciated.
> - Improving the API of Xtreams.


# PDFs

External Libraries [1]:
* http://www.unixuser.org/~euske/python/pdfminer/
* https://github.com/zejn/pypdf2xml
* pdf2xml (also Python) is slightly quicker than pypdf2xml but doesn’t handle Type 2 fonts properly.

1. http://forum.world.st/LiteratureResearcher-where-graphs-PDFs-and-BibTex-happily-live-together-tp5005883p5012110.html

# Playground Pages

* To name a page, double-click on the tab label
* The only way to access is currently via Spotter ([per Doru](http://forum.world.st/Listing-Named-Play-Pages-tp4908505.html))

# Processes, External

## OSProcess

Interesting ML Threads:
- [Sending SIGINT (or Not)](http://forum.world.st/Canceling-a-PipeableOSProcess-tp3991640.html)
- [Command Shell is much cooler than I know](http://forum.world.st/PipeableOSProcess-shell-interaction-tp4692906.html)
- [Blocking Output Trap](http://forum.world.st/Does-PipeableOSProcess-require-some-finalization-clean-up-tt4630507.html#a4630753)
- [ENV Variables](http://forum.world.st/OSProcess-PATH-tp3603346.html)

### PIDs
Sometimes you need to know the pid of a long-running process. Let's say we want to run Jenkins. The problem with the standard idiom:
```smalltalk
aString := '/usr/bin/java -jar "/path/to/jenkins.war'.
p := PipeableOSProcess command: aString.
```
is that `p` is a *shell* process that launched `java`, not the `java` process itself.

#### Solutions

### `ProxyPipeline` (via David T. Lewis)
This looks like the first choice for most situations 
> CommandShell itself uses a ProxyPipeline to represent one or more process proxies from a command line, so you can use that class directly to evaluate a command line: 
```smalltalk
ProxyPipeline command: '/bin/sleep 10'
```

### Total Control
For example, if you need/want to do your own argument parsing, see [PipeableOSProcess - The Long Way](#pipeableosprocess---the-long-way)

#### Other (Worse) Solutions

##### Ugly Workaround using Shell Magic
```smalltalk
  p := PipeableOSProcess command: '/usr/bin/java -jar "/path/to/jenkins.war" & { echo $! ; }'. 
  p output lines first.
```

##### Using `exec` (via Norbert Hartl)
> You should be able to exec your command. An `exec /usr/bin/java -jar "/path/to/jenkins.war"` (if it works) will replace the shell with the execution of the java process.

The downside, per David T. Lewis, is:
> it may a bit confusing because the process proxy will think that it is running a shell even though that shell has done an exec to replace itself with the /usr/bin/java executable.

##### Using CommandShell (via David T. Lewis)
> One way to avoid this confusion is to do the unix shell processing in 
Smalltalk rather than relying on an external unix shell. That is what 
CommandShell does, so you could run the /bin/sleep program like this and 
let CommandShell do all the work that would otherwise be done by /bin/sh. 
>        `CommandShell command: '/bin/sleep 10'`
> _But this is still not quite right, because CommandShell will also open a user 
interface window, and that is not what you want._

##### UnixProcess (via Yanni Chiu)
```smalltalk
process := UnixProcess 
	forkJob: job 
	arguments: args 
	environment: env 
	descriptors: nil. 
	^ process pid 
```
> Note that no "sh" is run, so you may need to set some environment 
variables yourself.

### PipeableOSProcess - The Long Way
This gives you total control (at the obvious cost of LOC!). Reasons you may want to use this:

- If you need/want to do your own argument parsing (e.g. a path with "can't" in it can get complicated to escape for both Smalltalk and the shell (i.e., `can\''t`)
- If you need/want the pid of a (esp. long-running) child process. See [PIDs](#pids)

```smalltalk
	env := CommandShell new environment.
	pwd := '/'.
	args := Array
		with: '-jar'
		with: '/path/with/another space/jenkins.war'.
	desc := Array with: nil with: nil with: nil.
	p := PipeableOSProcess
		new: '/usr/bin/java'
		arguments: args
		environment: env
		descriptors: desc
		workingDir: pwd
		errorPipelineStream: nil
```

1. http://forum.world.st/Running-in-background-with-OSProcess-tp4615534.html

# Refactoring

- Change the class of an instance (*use with caution*): `MyClass #adoptInstance: anObject` (thanks to Charles Monteiro via Pharo Discord)

## Rewriting

### Examples / Documentation
Replace all calls to `#deprecated:` to `#deprecated:on:in:` (to fix Pharo Issue 4718):
```smalltalk
        RBParseTreeRewriter new
                replace: '``@object deprecated: ``@arg1 '
                with: '``@object deprecated: ``@arg1 on:(''', dateString,  ''') in:(''Pharo', versionNumber asString, ''')'.
```

#### Semantic Analysis
Which classes are referenced in this source code?
```
source := 'Object new. String new'.
ast := RBParser parseExpression: source. 
ast annotateInClass: UndefinedObject. 
ast allChildren 
 select: [ :each | each isVariable and: [ each variableBinding isLiteralBinding ] ]) 
     collect: [ :each | each variableBinding binding value ] 

   "--> an OrderedCollection(Object String)" 
```

- [Scoping](https://gist.github.com/gcotelli/8a6afbbd04809f79aa6fff25674458db)
- [Statements, Adding](http://forum.world.st/Adding-a-statement-when-rewriting-td4668879.html)
- Syntax via [refactory.com](https://refactory.com/rewrite-tool/) (includes images, but code poorly formatted) or [U Illinois CS via wayback](https://web.archive.org/web/20150611033245/http://st-www.cs.illinois.edu/users/brant/Refactory/Rewrite.html) (no images, but code formatted better)
- ML Posts
  - http://forum.world.st/RB-API-td3781019.html
  - http://forum.world.st/Classes-referenced-in-code-string-td4244214.html
  - http://forum.world.st/Adding-a-statement-programmatically-tp4454447p4459879.html
- I found http://www.refactory.com/tools/refactoring-browser/rewrite-tool to be quite helpful re the basics. 
- `look in the notes folder inside the ParseTreeRewriter chapter on github.` [per Steph](http://forum.world.st/Rewrite-rules-doc-tp4775759p4775928.html)
- https://ci.inria.fr/pharo-contribution/job/PharoForTheEnterprise/lastSuccessfulBuild/artifact/RewriteTool/RewriteTool.pier.pdf
- [http://st-www.cs.illinois.edu/users/brant/Refactory/Lint.html via wayback](https://web.archive.org/web/20150611033230/http://st-www.cs.illinois.edu/users/brant/Refactory/Lint.html)
- http://www.lukas-renggli.ch/blog/ob-rb-3
- http://www.lukas-renggli.ch/blog/ignoring-lint-rules

# Rich Text

## Pillar
[Pillar](https://github.com/pillar-markup/pillar-documentation) is a text document model with associated markup syntax. Its primary reason for existence is to have total control, with the usual caveat that some features (e.g. footnotes) may be missing or limited compared to mainstream external libraries. This is described at length [here](http://forum.world.st/why-Pillar-td4868487.html). See [the documentation](https://ci.inria.fr/pharo-contribution/job/EnterprisePharoBook/lastSuccessfulBuild/artifact/book-result/PillarChap/Pillar.html) for more info.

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

# Visualization

## Roassal - Updating in Moose 7
Moose 7 loads Roassal packages directly instead of using the baseline, so it is not straightforward to update. There are a few extra steps (described in code comments below):
```smalltalk
"Delete existing Roassal2 package"

Metacello new
    baseline: 'Roassal2';
    repository: 'github://ObjectProfile/Roassal2/src';
    load.

"Checkout local master to sync working copy"
```

# Web Stacks

## Essentials:
> GLORP, ApplicationSecurity, Gettext, integrating with Java, UnifiedFFI, lambda in the cloud, remote access, monit/supervisord, CI/CD with Jenkins and Smalltalk CI, loading tons of dependencies, and how to write a CLI with a CommandLineHandler for solution management. - Phil Back, Discord #offtopic 2/12/18 1:17pm

- [Possible stacks e.g. monit, supervisord](http://forum.world.st/Ci-automated-deploy-of-seaside-to-Digital-Ocean-tp5076408.html)
- [Ramon Leon's Ubuntu Setup](http://onsmalltalk.com/scaling-seaside-redux-enter-the-penguin)
- [Discussion re Docker and other](http://forum.world.st/Microservices-using-Pharo-tp5080515.html)

## Bootstrap
- Standalone: As (hopefully by the time you read this) clarified [on the ML](http://forum.world.st/Bootstrap-project-for-Seaside-with-separated-Magritte-support-in-a-new-project-BootstrapMagritte-on-b-tp4735585.html), the canonical repo is now https://github.com/astares/Seaside-Bootstrap.
- [Willow](https://github.com/ba-st/Willow) has Bootstrap support built in

## Login
- [OpenID (by Philippe Marschall)](http://www.squeaksource.com/openid.html)
- [HPI Tutorial - "Tasks and Sessions"](http://www.hpi.uni-potsdam.de/hirschfeld/seaside/tutorial)
- [SmallReddit Example App by Ramon Leon](http://www.squeaksource.com/SmallReddit.html)
- https://github.com/seandenigris/TF-Login
- https://github.com/DuneSt/Heimdall

### Pattern [from Michael Gorsuch](http://forum.world.st/Login-process-tp92251p92254.html)
> I have been building my sites with a subclass of WATask as the root 
> component.  I implement the workflow in it's 'go' method. 
>
> The first task in my workflow is to build a new Welcome component 
> (subclass of WAComponent) and #call it. 
>
> The Welcome component has two child components that it displays during 
> #renderContentOn.  One child is the registration form, the other is 
> the login form.  When these components were initialized, I defined 
> onAnswer for each one, so that when they #answer, it sends it back to 
> Welcome, which will then #answer the original #call from my workflow. 
>
> Both of those subcomponents validate the input, and if all is well, 
> they #answer with a User object.  If something went wrong, the stuff 
> the message into an instance variable called 'errors' that is always 
> checked when the components are rendered. 
>
> When one of the forms suceeds, and the user object is sent back with 
> #answer, I then store it in my session (I subclassed WASession and 
> added an instance variable called 'user'). 

### Pier?
> Pier has a security system which is based upon an internal list, and 
> there is an extension to it that enables authentication from some 
> external table. (I think the package is called Pier-ExternalValidation)

## JS
- [Callbacks to seaside](http://smalltalkhub.com/#!/~JohanBrichau/SeasideGoogleMapsV3)

## Resources
- http://onsmalltalk.com/seaside
- http://onsmalltalk.com/using-magritte-with-seaside

# Wikis (Other of Mine)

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