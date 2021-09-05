Migration reclassifies some subclass instance of a generalization to an instance of some other subclass in the same  generalization. Migration (also known as reclassification) both creates and deletes one subclass instance while maintaining a relationship to the same superclass instance. The source subclass instance is deleted while a new one is created in the target subclass. You can only migrate within the same generalization.

All attributes, including referential, in the new subclass must be assigned values as part of the migration action.

To specify migration, use the `>>` migrate symbol as shown:

	atcOn >> Off Duty Controller( Time logged off : Date.Now hms )

In this example, all instances in `atcOn` migrate to the Off Duty Controller class with the **Time logged off** attribute set to the current time. (If you only want to migrate one instance, ensure that `atcOn` is assigned only one instance.

If no instance set variable is specified, the local instance is presumed.

	>>On Duty Controller(Time logged in: Date.Now hms) &R3 my station

Here the local instance is migrated with both the attribute set and the new subclass instance is linked to the **my station** instance.

If no attributes need to be set, the simplest form is this:

	cv .= >>Closed Valve()

In this case, the local instance of Open Valve migrates to Closed Valve. No new attributes, referential or otherwise, need to be set in the new subclass.

Furthermore, the action returns an instance set for each newly created subclass. In this case there is only one.

### Multidirectional subclass

If the instance you want to migrate belongs to a generalization  with a superclass that participates in more than one generalization, you may need to perform multiple migration actions.

Let’s say that the superclass is **Valve** subclassed on R1 as **Open** and **Closed** and on **R2** as **Operational** and **Stuck**. And forget, for the moment, that this is probably a bad model. Now you attempt to open a valve which is **Closed** and **Stuck**. You succeed, and now you must perform two distinct migrations.

	>>Open()
	>>Operational()
