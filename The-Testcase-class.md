The Testcase class represents a robotframework testcase. An instance of this object is what is passed to instances of [[TestcaseRule|The TestcaseRule class]]. It has the following attributes:

* **linenumber** contains the line number in the suite or resource file where this testcase begins
* **name** contains the name of the testcase
* **parent** contains a reference to the parent (suite or resource file) that has this testcase
* **path** is an absolute path for the file that contains this testcase
* **rows** is a list of [[Rows|The Row object]] in the table. A row is built from one line of text in the source file, and is parsed to be a list of strings. 
* **settings** is a list of [[Statements|The Statement class]] for the settings in a testcase. 
* **statements** is a list of all [[Statements|The Statement class]] in the testcase. In effect, this is the combination of **steps** and **settings**
* **steps** is a list of [[Statements|The Statement class]] in the testcase, excluding settings.
* **tags** is a list of tags defined in the test. It does not include tags defined at the suite level, such as default tags and forced tags. 
