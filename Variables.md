# Variables

When we draw an activity’s data flow diagram, an action may output one or more intermediate results which are later referenced as inputs to one or more other actions in the same activity.

[[images/variables-10.png]]

Labeled flows or data stores may be represented by temporary variables in action language. Input to a store may be represented by an assignment statement with the variable on the LHS. Output from a store may appear in text as a variable reference within one or more nested actions.

While it may be more familiar to think in terms of variables, you will run into some strange looking actions where variables appear to do things they shouldn't.

It is best to think in terms of flows instead. So rather than say "The result of Compute() is assigned to the variable y" we would say that the Compute() action outputs its result via the labled flow x".

And from here on in we will use the term labeled flow rather than variable.

Variables are not necessary when the output of one expression is nested inside of another.

### Categories of variables

There are three general categories of variables:

* instance set (ex: set of Aircraft instance references)
* table (ex: altitudes and headings)
* scalar (ex: position, distance, pressure)

An instance set is zero or more instance references on a single class. A table is a relation as defined in relational theory, a header row of zero or more attribute:data type pairs and a body of zero or more tuple rows where each row supplies a value for each header column. A scalar is a value with an opaque (not-necessarily-relational) internal structure such as an integer, coordinate pair or any arbitrarily complex data type.

### Types

A “type” is a definition of a set of values and the operations supported on those values. The type of an instance set is determined by its class name. The type of a table is determined by the table header. The type of a scalar is defined using a type definition system (not Scrall) to describe a set of values and supported operations on those values.

For both the instance set and table categories a standard set of operations given by theory is already defined on each. For scalars, a base set of operations is provided, but these can be extended and redefined and customized as the modeler sees fit.

Some general principles apply to all variables regardless of category and type.

### Scope
There is no such thing as a global variable in xUML. Every variable is local to the activity in which it is defined. To persist a value outside the scope of an activity, write the value to an attribute of some instance or send the value as an output parameter in a signal or domain interaction.

### Definition
The category of a value is defined implicitly. It can be inferred by the choice of assignment operator and/or the category of the source on the RHS of the assignment.

The type can usually be inferred unambiguously, though in some cases it may be necessary to explicitly declare the type on the LHS of an assignment. Once a variable has a value assigned it can take on new values, but its category or type may not be changed.

### Variable names
Names are case insensitive in Scrall. This is to discourage the use of confusing naming patterns such as `current Altitude` and `Current altitude` meaning different things.

There is no need for a `self` keyword in Scrall to avoid name collisions. Instead, model element names in the local context take precedence. Consequently, a variable name may not conflict with the local class name or any of the local class’s attribute names. 

So if you are defining an activity on the **Aircraft** class, you cannot define an `aircraft` variable since it would collide with the local class name and be interpreted as such. But you might use the name `tracked aircraft`, `my aircraft`, or even `the aircraft`; “my” and “the” are not keywords. Similarly, if there is an **Aircraft.Altitude** attribute, you cannot define an `altitude` variable, but you might try `current altitude`.  Be careful, however since a `Current altitude` attribute later added to the class will cause a naming collision in your action language.

### A variable holds a value at all times
There is no concept, in Scrall, of an uninitialized, undeclared or empty variable. These are implementation concepts tainted with the mechanics of memory management. In the world of sets, a thing either exists or it doesn’t!

There are no “null values” in Scrall. By definition, null is not a value anyway. Empty sets, however, are values and may be used with table and instance set variables.
