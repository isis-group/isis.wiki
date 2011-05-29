# Testing

Testing is very integral part of the ISIS development process and we make an effort to respect the methods of *Test Driven
Development (TDD)* as far as possible. The core elements of TDD are build upon unit tests which are deeply integrated
into the implementation process. Each implementation step provides a unit test case along with the implemented feature
to provide a standardized way for testing the feature's functionallity.

## Unit Test module

The most general component in a testing tree structure is a unit test module. In general it is a binary file that performs the tests. 
It consists of one (*single-file test module*) or a number of source files (*multi-file test module*) which can be compiled
to an executable or a shared library file. It consists of four parts that are: the *setup*, the *body*, the *cleanup* and
the *test runner*. If it's build as an executable then the test runnner is compiled in. As a shared library it is loaded by an
external test runner.

Within the ISIS project test modules are compiled as executables. Hence, to speed up the build process and to decrease the number
of linking stages, test modules should be rarely used. It's a good practice to provide one test module per application, component or plugin.

## Unit Test Case

To support the unit test implementation, the ISIS project uses the
[Boost Test Library](http://www.boost.org/doc/libs/1_41_0/libs/test/doc/html/index.html). It provides a set of c++
macross which make it possible to implement a test case executable with just a few lines of code as one can see in this
small example:

```c++
#define BOOST_TEST_MODULE myAlgebraicTestSuite
#include <boost/test/included/unit_test.hpp>

BOOST_AUTO_TEST_CASE(additionTest)
{
    BOOST_CHECK((1 + 1) == 2);
    BOOST_CHECK((2 - 4) != 2);
}

BOOST_AUTO_TEST_CASE(multiplicationTest)
{
    BOOST_CHECK((3 * 4) == 12);
    BOOST_CHECK((2 * 4) != 2);
}
```

This small code fragment provides enough to build an executable that runs the specified unit tests named
*additionTest* and *multiplicationTest* . In terms of unit testing the following rules hold: 

* The executable represents a whole test module which can contain an arbitrary number of test suites and test cases.
* The macro `BOOST_TEST_MODULE` defines the name of the test module.
* The macro `BOOST_AUTO_TEST` provides the code for the framing helper functions and classes necessary to implement a test case. 

The macro `BOOST_CHECK` provides access to assertion tests and produces a nicely formated output if there is anything
going wrong. So, if there is a time when `1 + 1` is not `2` anymore then the first test case will be marked as failed and
writes an error message to stderr. Beside the `BOOST_CHECK` macro there are a number of additional tools that performs
different actions in case of testing and errors. The boost unit test online documentation describes them with the following
example:

```c++
#define BOOST_TEST_MODULE MyTest
#include <boost/test/included/unit_test.hpp>

int add( int i, int j ) { return i+j; }

BOOST_AUTO_TEST_CASE( my_test )
{
    // seven ways to detect and report the same error:
    BOOST_CHECK( add( 2,2 ) == 4 );        // #1 continues on error

    BOOST_REQUIRE( add( 2,2 ) == 4 );      // #2 throws on error

    if( add( 2,2 ) != 4 )
      BOOST_ERROR( "Ouch..." );            // #3 continues on error

    if( add( 2,2 ) != 4 )
      BOOST_FAIL( "Ouch..." );             // #4 throws on error

    if( add( 2,2 ) != 4 ) throw "Ouch..."; // #5 throws on error

    BOOST_CHECK_MESSAGE( add( 2,2 ) == 4,  // #6 continues on error
                         "add(..) result: " << add( 2,2 ) );

    BOOST_CHECK_EQUAL( add( 2,2 ), 4 );	  // #7 continues on error
}
```

 1. uses the `BOOST_CHECK` tool, which displays an error message (by default on std::cout) that includes the expression that failed, the source file name, and the source file line number. It also increments the error count. At program termination, the error count will be displayed automatically by the Unit Test Framework. 
 1. uses the `BOOST_REQUIRE` tool, is similar to approach 1., except that after displaying the error, an exception is thrown, to be caught by the Unit Test Framework. This approach is suitable when writing an explicit test program, and the error would be so severe as to make further testing impractical. `BOOST_REQUIRE` differs from the C++ Standard Library's `assert()` in that it is always generated, and channels error detection into the uniform Unit Test Framework reporting procedure. 
 1. is similar to approach 1., except that the error detection and error reporting are coded separately. This is most useful when the specific condition being tested requires several independent statements and/or is not indicative of the reason for failure. 
 1. is similar to approach 2., except that the error detection and error reporting are coded separately. This is most useful when the specific condition being tested requires several independent statements and/or is not indicative of the reason for failure. 
 1. throws an exception, which will be caught and reported by the Unit Test Framework. The error message displayed when the exception is caught will be most meaningful if the exception is derived from std::exception, or is a char* or std::string.
 1. uses the `BOOST_CHECK_MESSAGE` tool, is similar to approach 1., except that similar to the approach 3. displays an alternative error message specified as a second argument.
 1. uses the `BOOST_CHECK_EQUAL` tool and the functionality is similar to approach 1.. This approach is most attractive for checking equality of two variables, since in case of error it shows mismatched values.

Both examples above contain the line `#include <boost/test/included/unit_test.hpp>` which includes ALL declarations and definitions used to get the test running without linking against the boost testing library. If one got a large number of test module files it might be a better idea to dynamicly link the executables against a pre-compiled library version of the UTF (Unit Testing Framework). More informations on this subject can be found in the chapter 
[Standalone library compilation](http://www.boost.org/doc/libs/1_41_0/libs/test/doc/html/utf/compilation/standalone.html) in the boost test user guide.

## Test Suites
If one need a more sophisticated structure of his tests it's a common practice to group test cases in test suites. With the help of test suites the unit tests can be organized in a tree-like hierarchy structure. Tests suites should be used within the ISIS project to group test cases for minor logical units like classes or sets of methods which belongs together in a functional sense.

A test suite can be defined in different ways. The most flexible variant allows the user to manually define the test suite structure. This is discussed in detail in
[Manual registered test suites](http://www.boost.org/doc/libs/1_41_0/libs/test/doc/html/utf/user-guide/test-organization/manual-test-suite.html) in the Boost test user guide. A simpler way to create a test suite is to use Boost macros which will do all the work for us:

```c++
BOOST_AUTO_TEST_SUITE (myTestSuite)

// ... test case declarations ...

BOOST_AUTO_TEST_SUITE_END ()
```

All one need to do is to provide a test suite environment enclosed in the BOOST_AUTO_TEST_SUITE and BOOST_AUTO_TEST_SUITE_END macros. The concept of the test suite environments is similar to that of C++-namespaces. After it had been closed, a named test suite can be reopened in the remaining part of the source file to add new
test cases and functionality.

### valgrind
The use of valgrind is highly recommended. There is a suppression file in the source root (valgrind.supp).

Do `valgrind --show-below-main=yes --leak-check=full --show-reachable=yes --suppressions=../isis/valgrind.supp tests/CoreUtils/propMapTest` for example.


