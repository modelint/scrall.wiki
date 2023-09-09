Here is an illustration of the top level of the Scrall grammar in which we break down a model Activity into its primary units of execution such as execution units, statements, blocks, sequence tokens and so forth.

A populated Activity in the metamodel is probably best visualized as a flat data flow diagram. That said, the textual specification of the components of Activity content in just about any action language rely on some degree of indentation and nesting. The one dimentional nature of text inevitably leads us to hierarchical patterns.

Un-nesting, then, is a pervasive theme as we sift through our parsed action language to populate the corresponding metamodel elements.

Here is the top level of our parse tree with Leon's peg grammar graphical notation annotated:

[[images/grammar/xunit-10.png]]

### activity

An _activity_ corresponds to the metamodel definition of a state, 
method, or synchronous (external entity) operation Activity. It may be empty, as is sometimes the case when you define a State where an instance simply waits, or it may consist of multiple execution_units, each corresponding to a set of computations. We use the term 'computation' to refer loosely to any processing that occurs in an Activity. Non-state Activities may return a value such a Method or a Synchronous Operation on an External Entity. If so, an output_flow may be specified which itself may define some computation in order to produce the value.

_Throughout this discussion we will be using a mix of Scrall grammar and metamodel terms. All Metamodel concepts that have been formalized as metamodel classes such as Activity, State, Method, etc will be in initial caps as they are throughout the metamodel documentation. Scrall language elements such as activity, execution_unit, scalar_expression and such will always be in lowercase. Just because two names are the same such as activity and Activity, don't assume they mean exactly the same thing. When in doubt, consult the relevant poritions of the [metamodel wiki](https://github.com/modelint/shlaer-mellor-metamodel/wiki) and the [scrall grammar](https://github.com/modelint/scrall/blob/main/src/scrall/parse/scrall.peg) itself._

### execution_unit

An _execution_unit_ is a set of Scrall statements followed by an optional output_token. A token represents some named condition that we consider to be enabled when the set of statements has completed execution. Certain sets of statements may require that one or more input_tokens be enabled prior to executing.


### statement_set

An _statement_set_ represents a bundle of computation that can execute either immediately (upon activity invocation) or when certain conditions are met. There are two kinds of statement_sets.

### block

A _block_ is a set of statements enclosed in {} brackets. Any block may optionally be followed by a single output_token to indicate a condition that is set when all of the statements inside the block that were executable, given whatever conditional logic applies inside that block (decisions, switches, etc). This completion condition is defined by an _output_token_.

### sequenced_statement_set

An _sequenced_statement_set_ is either a single statement or a block of execution_units. Either of these terms may be preceded by input_tokens and thus represent processing dependent on a set of Sequence Flows. We will populate a Sequence Flow input for each input_token to each Action populated by the isolated_statemeent_set that has no dependence on any Data Flow.

### statement

A Scrall statement is one of several pre-defined patterns that populate a set of Actions and Flows within an Activity. Each such pattern is defined in the statement breakdown.

### component_block

Certain statements define internal blocks as part of their pattern. A decision statement, for example, specifies a true and an optional false result 