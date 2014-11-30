The RobotTable class is the superclass for representing one table in a suite. A table is a section in the file being processed that begins with a header (eg: `*** Settings ***`, `*** Testcases ***`, etc) and ends with the next header or the end of the file. 

The Table class has the following subclasses:

* [[UnknownTable|The UnknownTable class]] is the class reserved for tables that are unknown to robot. For example, a table with a header like `** Bogus Table **` will be represented as an UnknownTable.

* [[SettingTable|The SettingTable class]] represents a robotframework settings table

* [[VariableTable|The VariableTable class]] represents a robotframework variable table

* [[TestcaseTable|The TestcaseTable class]] represents a robotframework testcase table

* [[KeywordTable|The KeywordTable class]] represents a robotframework keyword table