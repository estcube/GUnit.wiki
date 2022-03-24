Usually, the application under testing will have more than one suite of tests. For the fastest testing times, all the suites should be executed in one binary. Here is one solution for doing that.


If we have two following suites:
```cpp
#include "GUnit.hpp"

// suite1.cpp
gunit::test t1("A test in suite 1", [](){...});

int main() {
  gunit::suite::run();
  gunit::end();
}

// suite2.cpp
#include "GUnit.hpp"

gunit::test t2("A test in suite 2", [](){...});

int main() {
  gunit::suite::run();
  gunit::end();
}

```

We have two problems here. Firstly, there are two `main` functions, therefore these files can not be linked into a single executable. Secondly, there are two calls to `gunit::end`. GUnit will stop working after the first call. The solution is to create a new file that coordinates the test suites. Firstly, the original suites have to be changed to this:
```cpp
// suite1.cpp and, equivalently suite2.cpp
#include "GUnit.hpp"

gunit::test t1("A test in suite 1", [](){...});

void suite1(bool fail=false, std::string *fail_reason=nullptr) {
  if (fail)
    gunit::suite::fail(*fail_reason);

  else
    gunit::suite::run();
}

#ifdef MAIN_UNIT
int main() {
  suite1();
  gunit::end();
}
#endif
```
Then the coordinator file:
```cpp
// suites12.cpp
#include "GUnit.hpp"

// Declare external functions
void suite1(bool fail=false, std::string *fail_reason=nullptr);
void suite2(bool fail=false, std::string *fail_reason=nullptr);

void suites12(bool fail=false, std::string *fail_reason=nullptr) {
  if (fail) {
    // Propagate the fail
    suite1(fail, fail_reason);
    suite2(fail, fail_reason);
  }

  else {
    // Execute suites
    suite1();
    suite2();
  }
}

#ifdef MAIN_UNIT
int main() {
  suites12();
  gunit::end();
}
#endif
```
Now the only thing left to do is to define MAIN_UNIT for the main unit test and leave it undefined for others. This will mean that the `main` is only in the main unit test and there is only a single call to `gunit::end`. Notice that the sub-tests and the main unit test are very similar? This is because this solution is recursive. The same logic can be used to make `suites12` a sub-test in a bigger bundle of unit tests.

## Cascade
GUnit offers functionality to automatically determine the sub-tests of the main unit test. The command `gunit-cascade` takes the main unit test as the argument and returns all the sub-tests. It uses information inside the unit tests. The user has to note the path to the other unit test in comment starting with `//#` and put the path in square brackets. The path can be relative or absolute. Here is an example (note that the second suite is in the parent directory):
```cpp
// Declare external functions
void suite1(bool fail=false, std::string *fail_reason=nullptr); //# From path [suite1.cpp]
void suite2(bool fail=false, std::string *fail_reason=nullptr); //# This unit test is in [../suite2.cpp]
```