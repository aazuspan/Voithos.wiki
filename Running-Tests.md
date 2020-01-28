Automated tests are run on all Voithos pull requests. To ensure that your PR will pass and to catch issues early, it is recommended that you run local tests. Even if you are writing a new command and are not writing any tests for the command, there are existing tests that will run for all commands to ensure compatibility. 

### To Run Tests
- cd into voithos_django where `manage.py` is located
- run `python -m scripts.run_tests`
- View the results
  - If the test says 'OK', all tests have passed. You're good to go!
  - If the test says 'FAILED', one or more tests encountered issues. Move on to [diagnosing failed tests](#Diagnosing-Failed-Tests)

### Diagnosing Failed Tests
- Find which test failed
  - Each failed test will show up in the command line. For example, `FAIL: test_no_duplicate_names (test_all_commands.AllCommandsTest)` means that a test method called `test_no_duplicate_names` failed. That method is a member of the class `AllCommandsTest`, which is found in the file `test_all_commands`.
- Read the Traceback to determine what the cause of the failure was
- If the failure is related to your code and the cause is apparent, refactor as necessary to pass the test
- If the failure is related to your code and the cause is not apparent, take a look at the test class. Documentation in that class may make it obvious why your code failed the test.
- If the failure is not related to your code, make sure your are up to date with the remote repository by using `git pull`
  - If this doesn't fix the issue, there could be a broken test or another deeper problem. Please create an Issue thread explaining the test failure so that it can be resolved.