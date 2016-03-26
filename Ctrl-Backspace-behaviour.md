From some experimentation, I have the following understanding of Ctrl-Backspace behaviour:

1. It deletes everything backwards until it encounters a pair of [non-alphanumeric character][alphanumeric character].
2. The only exception is usage of `.` and `,` inside numbers. In cases like `877,871,887,878,787.1` Ctrl-Backspace will delete it altogether and will not stop in punctuation.

Tested in Chrome.