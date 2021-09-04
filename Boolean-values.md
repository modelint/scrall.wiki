The values `true` and `false` are keywords in Scrall. That said, most of the cases where you might use them have been eliminated. That’s because you can use the `set` and `unset` operations defined on the Boolean data type.

Let’s say we have a boolean **Shuffle** attribute in a music application which either does or does not shuffle the play order in a song list.

	song list.Shuffle.set // now its value is true
	song list.Shuffle.unset // now its value is false
	(song list.Shuffle) ? ...  // You don't need a literal to test the value

But, if you want, you can do this:

	song list.Shuffle = true
	(song list.Shuffle == true)? ...

There are situations where you will need the boolean value keywords such as:

	=>> true    // return true
