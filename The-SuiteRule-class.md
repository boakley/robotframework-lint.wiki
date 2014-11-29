The SuiteRule class is the superclass that all suite rules should inherit from. It has the following methods and attributes:

* **name** contains the name of the suite.

* **tables** is a list containing the tables in the suite (tables are the standard sections like `** Setup **`, `** Test Cases**`, etc. It also includes all non-standard tables that are normally ignored by robot (eg: any section that begins with one or more asterisks, but is following by something other than a standard robot section name, such as `** comment **`). Such tables are completely ignored with standard robot parsing, but these tables are made available to rflint so that you can write rules against them. Each object in the list will be of one of the following types from `rflint.parser.tables`:  `UnknownTable`, `SettingTable`, `MetadataTable`, `VariableTable`, `TestcaseTable`, or `KeywordTable`. 

* **rows** is a list of *row* objects. A *row* object is simply a list of each cell in a line of text in a robot file. Essentially it is the raw text but split into cells by the standard robot parsing rules (multiple spaces, tab, or pipe). In addition to the parsed data, a row object also records the line number from the file.

* **type** will be set to "suite", "resource" or the special python value `None`. 

* **keywords** is a generator that returns all of the keywords defined in the file.

* **testcases** is a generator that returns all of the testcases defined in the file.
 