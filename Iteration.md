### Iteration

It may be necessary to apply an action block successively to an ordered set of instances. A series of **Waypoints** may be serialized to logging domain. Here it may be important that **Waypoints** be serialized in the order they should be followed. Or in a signal IO domain it may be necessary to write a series of output values in a particular order.

In both cases it is necessary to specify the instance order somehow and then to specify the actions to be repeated for each ordered instance.

### Specifying an ordered instance set

There are two ways to define an ordered set of instances. You can use a reflexive association and specify an initial instance. Or you can specify one or more attributes each in either ascending or descending order.

	<< /OR1/next >> {
	   DRIVER.Write( PointID : ID, Value )
	}


	<< Aircraft( +^Altitude, -^Airspeed ) >> {
	   LOG.LogData( Item1: Altitude, Item2: Airspeed )
	}

If no order is specified, the implementation will choose whatever order suits it.

	<< Aircraft >> {
	    LOG.LogData( Item1: Altitude, Item2: Airspeed )
	}

In the above example, all instances of **Aircraft** will be logged, but in no particular order.