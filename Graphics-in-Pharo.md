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