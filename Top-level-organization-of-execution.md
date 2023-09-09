Here is an illustration of the top level of the Scrall grammar in which we break down a model Activity into its primary units of execution such as execution units, statements, blocks, sequence tokens and so forth.

A populated Activity in the metamodel is probably best visualized as a flat data flow diagram. That said, the textual specification of the components of Activity content in just about any action language rely on some degree of indentation and nesting. The one dimensional nature of text inevitably leads us to hierarchical patterns.

Un-nesting, then, is a pervasive theme as we sift through our parsed action language to populate the corresponding metamodel elements.

Here is the top level of our parse tree with Leon's peg grammar graphical notation annotated:

[[images/grammar/xunit-10.png]]

### activity

An _activity_ corresponds to the metamodel definition of a state, 
method, or synchronous (external entity) operation Activity. It may be empty, as is sometimes the case when you define a State where an instance simply waits, or it may consist of multiple execution\_units, each corresponding to a set of computations. We use the term 'computation' to refer loosely to any processing that occurs in an Activity. Non-state Activities may return a value such a Method or a Synchronous Operation on an External Entity. If so, an output\_flow may be specified which itself may define some computation in order to produce the value.

_Throughout this discussion we will be using a mix of Scrall grammar and metamodel terms. All Metamodel concepts that have been formalized as metamodel classes such as Activity, State, Method, etc will be in initial caps as they are throughout the metamodel documentation. Scrall language elements such as activity, execution\_unit, scalar\_expression and such will always be in lowercase. Just because two names are the same such as activity and Activity, don't assume they mean exactly the same thing. When in doubt, consult the relevant portions of the [metamodel wiki][1] and the [scrall grammar][2] itself._

### execution\_unit

An _execution\_unit_ is a set of Scrall statements followed by an optional output\_token. A token represents some named condition that we consider to be enabled when the set of statements has completed execution. Certain sets of statements may require that one or more input\_tokens be enabled prior to executing.


### statement\_set

An _statement\_set_ represents a bundle of computation that can execute either immediately (upon activity invocation) or when certain conditions are met. There are two kinds of statement\_sets.

### block

A _block_ is a set of statements enclosed in {} brackets. Any block may optionally be followed by a single output\_token to indicate a condition that is set when all of the statements inside the block that were executable, given whatever conditional logic applies inside that block (decisions, switches, etc). This completion condition is defined by an _output\_token_.

### sequenced\_statement\_set

An _sequenced_statement_set_ is either a single statement or a block of execution\_units. Either of these terms may be preceded by input\_tokens and thus represent processing dependent on a set of Sequence Flows. We will populate a Sequence Flow input for each input\_token to each Action populated by the sequenced\_statement\_set that has no dependence on any Data Flow.

### statement

A Scrall statement is one of several pre-defined patterns that populate a set of Actions and Flows within an Activity. Each such pattern is defined in the statement breakdown.

### component\_statement\_set

Certain statements define internal blocks as part of their pattern. A decision statement, for example, specifies a true and an optional false result. Here the statement or block of statements is enabled by some condition defined in the statement type such as if true / if false as opposed to input tokens which are meaningless in this context.

That said, any statement\_set may enable an outgoing Sequence Flow by means of an output\_token

[1]:	https://github.com/modelint/shlaer-mellor-metamodel/wiki
[2]:	https://github.com/modelint/scrall/blob/main/src/scrall/parse/scrall.peg