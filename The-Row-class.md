The Row class is a parsed representation of one line in a test suite or resource file. A Row is essentially a list, with a few extra attributes:

* **linenumber** is the line number in the file where this row begins
* **raw_text** is the raw line of text from the file. This is useful if you need information that is thrown away by the parsing mechanism. 