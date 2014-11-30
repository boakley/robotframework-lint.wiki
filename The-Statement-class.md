The Statement class defines a statement. A statement is a list of cells (strings) from one or more [[Rows|The Row class]] where the second and subsequent rows are [continuations](http://robotframework.org/robotframework/latest/RobotFrameworkUserGuide.html#dividing-test-data-to-several-rows). A statement is a list, which means you can iterate over each cell as you can with any list. 

In addition to the normal attributes of a list, a Statement has the following attributes which may be used in a rule: 

* **startline** is the line number in the file where the statement begins (ie: the line number of the first row that makes up the statement)
* **endline** is the line number in the file of the last [[row|The Row class]] that makes up the statement
