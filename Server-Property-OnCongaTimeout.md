## OnCongaTimeout Property

The OnCongaTimeout property specifies a call back function to be called at every server timeout.
This function is expected to exist in the namespace or object instance defined by the [Context](Server-Property-Context)
property. This callback may be the name of a method of some class.

The right argument to the function is the instance of the server. The result
of the callback should be 0.

