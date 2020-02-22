FAQ
- [Why does my image take so long to load?](http://forum.world.st/WorkingSession-log-tp4957187.html)

# Graphics Mess (Inherited from Squeak)
From the legendary days of Xerox PARC, Alan Kay and Co. have been focused on shortening the typical century-plus that it takes to figure out how to actually utilize new technology (instead of using it to simulate old technology). This naturally puts one on the scale of "Cathedral building" i.e. a project that will not be complete in the lifetime of most of its workers. This creates a natural tension with us poor mere mortals trying to benefits from the scraps which fall from the table. Squeak's `Morphic` is an example of a system riddled with half-baked experiments that never received a promised cleanup pass and now remains buggy and difficult to understand.
## Editor Modification? Woe to thee who attempts!
A classic example of the frustration of dealing with this area is the editor.
- Here is [a great case study thread](http://forum.world.st/Customizing-the-Caret-of-a-PluggableTextMorph-td4640245.html#a4640249)

# Iceberg - Absolute Repo Paths
In the DeNigrisPreferences project, see [`DeNigrisPreferences >> #fixIcebergRepoLocations`](https://github.com/seandenigris/Pharo-Preferences/blob/8b446f7a7999eb44151c0a3c9217d31bb542c597/src/DeNigrisPreferences-Core/DeNigrisPreferences.class.st#L366) for a script you can adapt. There is an outstanding [Pharo issue about this](https://github.com/pharo-vcs/iceberg/issues/26).

# Time Zone Fiasco
There is a very annoying gotcha which comes up from time to time on the MLs. The offset of a `DateAndTime` et al is computed based on the current offset of the locale of the image. While this might not seem like too big of a deal at first glance, the problem is DST. Consider this thought experiment: at 11:59pm before DST changes, eval `aDate := '1/1/1901' asDate`. Now, wait two minutes and at 12:01am eval `self assert: '1/1/1901' asDate = aDate` and… whammo, an exception! The "different" offsets render equal dates unequal depending on when the objects were *created*. The fact that the offset is the one active at object *creation* is the key error, because it should be the offset active when the date *occurred*.

## Ideal Solutions
- Lookup Offset from an authoritative source, like [the iana DB](http://www.iana.org/time-zones) on *object's* date, not today's
- Reify Timezone, Not Offset; Then you could resolve the proper offset later, but would still need a resource like above. This would at least fix the comparison problem because TZ1 would equal TZ2.

## Complications
- `LocalTimeZone`'s offset is hardcoded in practice because it it calculated in a primitive
- `DateAndTime class>>#localOffset:` is set at every image startup and there's no way to disable it other than removing Locale from the startup list

## Workarounds

### Magritte
If you've used the wonderful Magritte library to describe your objects, you can convert dates to UTC with the following:
```smalltalk
"Cache description building, which can be slooooow"
dateDescs := aCollection first magritteDescription select: [ :e | e isKindOf: MADateAndTimeDescription ].
aCollection do: [ :e |
	dateDescs do: [ :d |
		(d read: e) ifNotNil: [ :val | e write: val translateToUTC using: d ] ] ].
```

### Other
- Setting timezone to UTC: You can't just set the timezone to UTC, because then e.g. `DateAndTime now` will be off by `offset` hours. Apparently the primitive already takes the offset into account.

## References
- https://www.w3.org/TR/timezone/

## Libraries to Research
- [Chalten](https://github.com/ba-st/Chalten) - solves the problem for dates, which are abstract i.e. not time-based; but times still use the potentially wrong current local offset (I created [an issue](https://github.com/ba-st/Chalten/issues/8))
- [ZTimestamp](https://github.com/svenvc/ztimestamp)
- [TimezoneDatabase](http://www.squeaksource.com/TimeZoneDatabase.html)
- Chronos (http://chronos-st.blogspot.com & https://wayback.archive.org/web/20130121220237/http://www.chronos-st.org)
- Thread re Chalten vs Chronos - http://forum.world.st/The-Timing-of-Time-tt48793.html

## Bug Reports
- http://forum.world.st/Timezone-offset-in-Date-why-tt4830101.html
- http://forum.world.st/DateAndTime-offset-just-bit-me-tt4938463.html
- http://forum.world.st/About-the-new-Date-tt4356246.html
- http://forum.world.st/Problem-with-Date-comparing-summer-time-CEST-tt4653354.html
- http://forum.world.st/Creating-Dates-before-after-Daylight-Saving-Time-change-tt4939975.html
- http://forum.world.st/Deactivated-Locale-Still-Sets-TimeZone-tt4914754.html
- http://forum.world.st/Fwd-A-UTC-based-implementation-of-DateAndTime-tt4774975.html
- Re timezone handling in general
  - http://forum.world.st/Time-Zone-Point-of-Curiosity-tt89773.html
  - http://forum.world.st/Working-with-timezones-tt4767466.html
  - http://forum.world.st/Discovering-the-Local-Time-Zone-Why-It-s-a-Hard-Problem-tt46478.html

1. https://stackoverflow.com/questions/2532729/daylight-saving-time-and-time-zone-best-practices