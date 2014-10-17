# Overview

Cauliflower Vest source includes unit and integration tests written with [pymox](http://code.google.com/p/pymox/).

# Run Tests

Run ` make test ` from the top of the untarred tarball to run all unit tests.

For each test module you should see output something like below:

```
Testing util_test
..
----------------------------------------------------------------------
Ran 2 tests in 0.000s

OK
```

If any test fails and you haven't modified the code, you're likely missing a dependency. See [AdminSetup wiki](wiki/AdminSetup) to make sure you followed the install process.

You may see log output as the tests are running. This is not a problem, it just means that logging code is being called which has not been mocked out, and error conditions are being tested. For example:

```
WARNING:root:/Users/FOO/cauliflowervest-0.8/src/tests/gae_server.zip/lib/cacerts/urlfetch_cacerts.txt missing; without this urlfetch will not be able to validate SSL certificates.
WARNING:root:No ssl package found. urlfetch will not be able to validate SSL certificates.
Testing models_test
......
----------------------------------------------------------------------
Ran 6 tests in 0.004s

OK
```

# Success or Failure

When all tests have passed, the last thing visible in output will be "OK", the pass result from the last test.

When a test has failed one will see something similar to this:

```
======================================================================
ERROR: testMethod (module.MethodTest)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "build/bdist.macosx-10.7-intel/egg/mox.py", line 1868, in new_method
    func(self, *args, **kwargs)
  File "src/tests/cauliflowervest/something/something/foo_test.py", line 158, in testMethod
    self.Some Code Makes An Error
Exception information
----------------------------------------------------------------------
Ran 5 tests in 0.002s

FAILED (errors=1)
make: *** [test] Error 1
```

Note that make returned error exit status 1 as the final output to the screen because one or more tests failed. The failing test may not be visible immediately above the final failure. Look through the terminal window scroll buffer.