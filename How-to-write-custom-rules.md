You can create your own rules by creating classes that inherit from one of the following classes in `rflint.common`: `SuiteRule`, `TestRule`, `KeywordRule` or `GeneralRule`. Custom rules should be put in the `site-rules` folder. The only difference between these classes is how and when they are called.

* Classes that inherit from `SuiteRule` will be called once for each suite, and be handed a `suite` object as its only parameter. 
* Classes that inherit from `TestRule` will be called once for each testcase, and will be handed a `testcase` object as its only parameter
* Classes that inherit from `KeywordRule` will be called once for each keyword, and will be handed a `keyword` object as its only parameter
* Classes that inherit from `GeneralRule` behave the same as if they inherit from `SuiteRule`. This class is useful when you want to write a rule that receives a suite object, but which may actually do a test that conceptually isn't a suite rule. 

## Example

The following rule checks for duplicate test names. It is a suite rule, since we want it to run once for each suite. In the rule we iterate over all of the testcase names looking for duplicates

    from rflint.common import SuiteRule, ERROR

    def normalize_name(string):
        '''convert to lowercase, remove spaces and underscores'''
        return string.replace(" ", "").replace("_", "").lower()

    class DuplicateTestNames(SuiteRule):
        '''Verify that no tests have a name of an existing test in the same suite'''
        severity = ERROR

        def apply(self, suite):
            cache = []
            for testcase in suite.testcases:
                # normalize the name, so we catch things like
                # Smoke Test vs Smoke_Test, vs SmokeTest, which
                # robot thinks are all the same
                name = normalize_name(testcase.name)
                if name in cache:
                    self.report(suite, testcase.linenumber, "Duplicate testcase name")
                cache.append(name)

