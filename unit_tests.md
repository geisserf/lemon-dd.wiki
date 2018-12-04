# **Unit Tests**
We use the [Catch Unit Test Framework](https://github.com/catchorg/Catch2) to implement unit tests:

- Tests use assertions to verify the tested code's behavior. If a test crashes or has a failed assertion, then it fails; otherwise it succeeds.

- A test case contains one or many tests. You should group your tests into test cases that reflect the structure of the tested code. When multiple tests in a test case need to share common objects and subroutines, you can put them into a test fixture class.

- A test program can contain multiple test cases.

***
# How to set up a unit test
- All tests should be put in directory src/test
- Test files should be named classname_tests.cc, where classname is the name of the class under testing (don't forget to modify src/test/CMakeLists.txt).
- Tests are build and run with `./run_tests.sh`
- `./run_tests.sh` builds and runs all tests
- `./runTests [test_case_flag]` runs the specific test case which is associated with the flag
