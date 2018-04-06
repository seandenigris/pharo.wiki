There is a very annoying gotcha which comes up from time to time on the MLs. The offset of a `DateAndTime` et al is computed based on the current offset of the locale of the image. While this might not seem like too big of a deal at first glance, the problem is DST. Consider this thought experiment: at 11:59pm before DST changes, eval `aDate := '1/1/1901' asDate`. Now, wait two minutes and at 12:01am eval `self assert: '1/1/1901' asDate = aDate` and… whammo, an exception! The "different" offsets render equal dates unequal depending on when the objects were created.

## Ideal Solutions
- Lookup Offset from an authoritative source, like [the iana DB](http://www.iana.org/time-zones) on *object's* date, not today's
- Reify Timezone, Not Offset; Then you could resolve the proper offset later, but would still need a resource like above. This would at least fix the comparison problem because TZ1 would equal TZ2.

## Complications
- `LocalTimeZone`'s offset is hardcoded in practice because it it calculated in a primitive
- `DateAndTime class>>#localOffset:` is set at every image startup and there's no way to disable it other than removing Locale from the startup list

1. https://stackoverflow.com/questions/2532729/daylight-saving-time-and-time-zone-best-practices