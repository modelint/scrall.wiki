Consider the association R1 between Customer and Clerk where a single assigner establishes a “Clerk is serving Customer” 0..1:0..1 association. There must be an association class (because of the multiplicity) which we’ll call Service that formalizes R1.

Now we have an assigner state model on R3. There is only one state machine instance for the entire association.

But you can’t do this:

	availableClerk .= /R1/Clerk(1, !Serving customer )  // ILLEGAL

This is illegal because no initial point for the navigation has been specified. Instead, you must do something like this:

	availableClerk .= Clerk(1, !Serving customer ) // LEGAL

Here there is no relationship navigation at all and we are just selecting an arbitrary instance of Clerk whose **Serving customer** attribute is false.

This is also okay:

	busyClerk .= Clerk(1, Serving customer )
	[busyClerk] clerksCustomer .= busyClerk/R1/Customer

If an instance of a Clerk serving a customer is found, that Clerk’s current Customer can be found by traversing R1 *from* the selected Clerk instance. So you can traverse associations in an assigner state model, but you must explicitly supply some instance reference as the starting point.
