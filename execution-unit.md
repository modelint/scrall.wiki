Here is an illustration of the top level of the Scrall grammar in which we break down a model Activity into its primary units of execution such as execution units, statements, blocks, sequence tokens and so forth.

A populated Activity in the metamodel is probably best visualized as a flat data flow diagram. That said, the textual specification of the components of an Activity in just about any action language make use of indenting, blocks, etc. and lend themselves to hierarchical patterns.


An _activity_ corresponds to the metamodel definition of a state, 
method, or synchronous (external entity) operation Activity.

An _execution unit_ represents a set of Actions that are all enabled by the same set of Sequence Flows, if any.