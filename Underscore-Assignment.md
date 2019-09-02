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