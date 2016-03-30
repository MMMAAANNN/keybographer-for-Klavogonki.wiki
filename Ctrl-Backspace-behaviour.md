From some experimentation, I have the following understanding of Ctrl-Backspace behaviour:

1. It deletes everything backwards until it encounters a pair of [non-alphanumeric character][alphanumeric character].
2. Exception for numbers: usage of `.` and `,` inside numbers. In cases like `877,871,887,878,787.1` Ctrl-Backspace will delete it altogether and will not stop in punctuation. However, if `.` or `,` is not surrounded by numeric characters, this exception does not apply.
3. Exception for apostrophe: if surrounded by alphanumeric characters, apostrophe (both `'` and `’`, but not the backtick `) is also considered a part of word and does not stop the Ctrl-Backspace.

Tested in Chrome.

Tip: to test if a character is a letter character (i.e. alpha-character), a simple check like this can be used: `char.toUpperCase() != char.toLowerCase()`. This works for most European languages.