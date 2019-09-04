- [Why does my image take so long to load?](http://forum.world.st/WorkingSession-log-tp4957187.html)

## Epicea
Currently the UI lacks the ability to search multiple packages at once. Therefore, [Pharo Enhancements](https://github.com/seandenigris/Pharo-Enhancements) has a little utility method: `EpCodeChange allAffectingPackagesNamed: [ :e | e beginsWith: 'Magritte' ]`. See the method comment for more info.