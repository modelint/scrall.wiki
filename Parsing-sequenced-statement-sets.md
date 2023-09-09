The parsed Scrall will give us a block or statement that may be preceded by any number of input_tokens.

When one or more of these tokens are present we will need to populate the corresponding Sequence Flows.

To do this, we will need to determine the source and destination actions of each Sequence Flow.

The source will found in a statement_set that is followed by an output_token with the same name as the input_token and the destination will be in each sequenced_statement_set that is preceded by that name