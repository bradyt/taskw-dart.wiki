This is something of a placeholder note regarding the SHA-1 displayed
in app.

The current calculation iterates through pem files like taskd.ca,
taskd.cert, taskd.key, and server.cert if it cannot be validated with
a platform's APIs.

It iterates over the contents of these files for certificate blocks,
and for each one, computes the SHA-1. I hope that this is at least
correct for certificate files which have one block.

I suppose I should add a test at least for the simplest case.

It is rather inelegant that the app does not compute the SHA-1 for
private keys. I think that has already lead to some non-zero amount of
confusion.

I believe the SHA-1 is not what is expected for PEM files that contain
multiple certificate blocks.

I might need to accrue some usecases where the display is "broken", as
far as showing a list of SHA-1 hashes rather than a single expected
value.

If anyone notices usecases where a certificate's displayed SHA-1 is
not what you expect, that might help me in generating tests, I would
appreciate if you could report these.
