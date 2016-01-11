* [How does async-driver compare to Java Futures?](#how-does-async-driver-compare-to-java-futures)
* [Can you reuse the same AsynTask/SyncTask multiple times within the same DriverBody?](#can-you-reuse-the-same-asyntasksynctask-multiple-times-within-the-same-driverbody)
* [Can you reuse a DriverBody instance?](#can-you-reuse-a-driverbody-instance)
* [Can you reuse a JasyncDriver instance?](#can-you-reuse-a-jasyncdriver-instance)

### How does async-driver compare to Java Futures?

It's definitely related. The difference here is that jasync-driver does two things:

1. Cache the result of each asynchronous action for multiple retrievals
2. Wire up the callback of each asynchronous action to trigger the full DriverBody execution

Java Futures accomplishes #1, but not #2. jasync-driver could have been build on top of Java Futures,
but this would pull in dependencies that I wanted to avoid since my particular target was GWT.

### Can you reuse the same AsynTask/SyncTask multiple times within the same DriverBody?

Yes! jasync-driver caches the result of each Task by execution location,
so it is safe to use the same Task multiple times in the same DriverBody definition.

### Can you reuse a DriverBody instance?

Yes. The DriverBody retains no state of it's own.

### Can you reuse a JasyncDriver instance?

I suppose. The JasyncDriver resets internal state when the DriverBody terminates cleanly,
but there's no strong reason to keep a reference to this object around to be reused.

