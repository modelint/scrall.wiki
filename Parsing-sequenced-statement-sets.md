The parsed Scrall will give us a block or statement that may be preceded by any number of sequence\_tokens.

When one or more of these tokens are present we will need to populate the corresponding Sequence Flows.

To do this, we will need to determine the source and destination actions of each Sequence Flow.

The source will found in a statement\_set that is followed by an input sequence\_token with the same name as the output sequence\_token and the destination will be in each sequenced\_statement\_set that is preceded by that name.

### Sequence flow input

Let’s start with the input and say that we have some sequence token named `1` indicating that a statement\_set has completed execution. (Creative names aren’t usually necessary when it comes to sequencing within an Activity).

In terms of the metamodel, what this really means is that each terminal action of each statement in the statement\_set is the source of a Sequence Flow. If there is more than one Sequence Flow we flow them all through a Gate which outputs a single Sequence Flow to indicate that all of the Gate inputs have been enabled.

Here is a Scrall scalar\_assignment statement that invokes a method on the local instance followed by an output sequence\_token:

[[images/grammar/xunit-20.png]]

This statement will be populated as two Actions with their specified Flows and specification inputs. The terminal action will output a Sequence Flow labeled by the name in the output sequence\_token.

[[images/grammar/xunit-30.png]]

A terminal Action is any Action populated from a statement that does not output any Data Flow.

Now consider a block of statements that must complete before another block may proceed.

[[images/grammar/xunit-40.png]]

Two methods must be invoked on the local instance (in no particular order) before another two local methods, also not ordered, are allowed to execute.

[[images/grammar/xunit-50.png]]

Each terminal Action in the first block emits an unlabled Sequence Flow. These each feed into a Gate whose sole purpose is to emit the labeled Sequence Flow when each of the input Sequence Flows has been enabled. Note that a Flow has one source and one or more targets. So the output Sequence Flow is a single Flow even though it is fed to multiple Actions.


