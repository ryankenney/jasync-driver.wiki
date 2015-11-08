### Can you reuse the same AsynTask/SyncTask multiple times within the same DriverBody?

Yes! jasync-driver caches the result of each Task by execution location,
so it is safe to use the same Task multiple times in the same DriverBody definition.

### Can you reuse a DriverBody instance?

Yes. The DriverBody retains no state of it's own.

### Can you reuse a JasyncDriver instance?

Sort of. The JasyncDriver resets internal state when the DriverBody terminates cleanly.

