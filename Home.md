# The setup
There are three steps to the setup:
1. [Using GUnit affirmations](https://github.com/estcube/GUnit/wiki/Documentation#using-gunit-macros-in-your-test "Using GUnit affirmations")
2. [Setting up a GDB server](https://github.com/estcube/GUnit/wiki/Documentation#setting-up-a-gdb-server "Setting up a GDB server")
3. [Using GUnit Python functions to execute the tests](https://github.com/estcube/GUnit/wiki/Documentation#using-gunit-python-functions-to-execute-the-tests "Using GUnit Python functions to execute the tests")
4. (Optional) [Using GUnit command line tools to execute the tests](https://github.com/estcube/GUnit/wiki/Documentation#using-command-line-tools "Using command-line tools")

## Using GUnit affirmations

TODO

Here is an example:
```cpp
#include "GUnit.hpp"

gunit::test t1(
  "test1",                  // Name of the test case
  [](){                     // Lambda expression
    gunit::affirm(20) > 10; // The test case to check
  }
);

gunit::test t2("test2", [](){
  gunit::affirm(10) > 20;
  gunit::affirm(11) > 20;
});

gunit::test t3("test3", [](){
  std::list l1 = std::list<int>();
  l1.push_back(10);
  l1.push_back(12);
  l1.push_back(14);

  std::list l2 = std::list<int>();
  l2.push_back(10);
  l2.push_back(12);
  l2.push_back(14);

  gunit::affirm(l1) == l2;
});

gunit::test t4("test4", [](){
  std::list l1 = std::list<int>();
  l1.push_back(10);
  l1.push_back(12);
  l1.push_back(14);

  std::list l2 = std::list<int>();
  l2.push_back(10);
  l2.push_back(22);
  l2.push_back(34);

  gunit::affirm(l1) == l2;
});

gunit::test t5("test5", [](){
  struct a {
    int b;
    char c;
    char d;
    char e;
    char f;
  };

  struct a one(10, 'a', 'e', 'i', 'o');
  struct a two(10, 'a', 'e', 'i', 'o');

  gunit::affirm(one) == two;
});

gunit::test t6("test6", [](){
  struct a {
    int b;
    char c;
    char d;
    char e;
    char f;
  };

  struct a one(10, 'a', 'e', 'i', 'o');
  struct a two(22, 'x', 'e', 'o', 'm');

  gunit::affirm(one) == two;
});

gunit::test t7("test7", [](){
  gunit::affirm(10) > 5;
  gunit::affirm(10) >= 10;
  gunit::affirm(10) <= 10;
  gunit::affirm(10) <= 15;
  gunit::affirm(1.0) == 1.0;
  gunit::affirm(2.0) != 1.0;
});

int main() {
  gunit::suite::run(); // The test are added into the global test list on creation of the test struct
  gunit::end();        // Signal the end of the unit test
  while(1);
}
```

## Setting up a GDB server
This is not handled by GUnit. The server has to be set up by the user. GUnit will act as a client.

## Using GUnit Python functions to execute the tests
This step depends on the target server.
### Object creation
Different targets have different initialization and loading sequences. For this reason, different constructors exist

#### GUnit.gdbserver(gdb_uri, build_dir='.')
This is the constructor for the gdbserver client. The arguments are `gdb_uri`, which is the address to the GDB server, and `build_dir`, which is the path where the test report will be created.

#### GUnit.openOCD(gdb_uri, build_dir='.', executable='gdb')
This is the constructor for the OpenOCD client. The arguments are `gdb_uri`, which is the address to the GDB server, `build_dir`, which is the path where the test report will be created, and `executable`, which determines what GDB executable should be used. The `executable` can be `arm-none-eabi-gdb` for ARM MCUs, for example.

### Testing
After the GUnit object is created, tests can be executed. Here is an example program:
```Python
gunit = GUnit.openOCD('localhost:9000', executable='arm-none-eabi-gdb')
gunit.test('test.elf')
gunit.junit()
```
#### GUnit.test(self, path=None)
TODO: why can the `path` be None?
Calling this will execute the tests and generate a raw test report. The argument `path` has to be set to the compiled executable which uses the macros (as shown above). Note that the executable has to include debug symbols and variables need to be tracked. As such, `-fvar-tracking` and `-g` compiler flags should be used when compiling for GUnit.

#### GUnit.junit(self)
This function will convert the raw test report into JUnit report. JUnit is standard, so the file can be provided to Jenkins, for example. The JUnit report will be created next to the raw report.

### Miscellaneous
#### GUnit.get_header(build_dir='.')
This will generate `GUnit.h`.

## Using command-line tools
GUnit offers three commands:
#### `gunit-header [-h] PATH`
<pre>
Generate the GUnit header.

positional arguments:
  PATH        The path where the output will be generated

optional arguments:
  -h, --help  show this help message and exit
</pre>
#### `gunit-openocd [-h] [-d DESTINATION] [-g GDB] URL BIN`
<pre>
Execute GUnit tests using a client for OpenOCD GDB server.

positional arguments:
  URL                   Address to the OpenOCD GDB server
  BIN                   Path to the binary of GUnit test suite

optional arguments:
  -h, --help            show this help message and exit
  -d DESTINATION, --destination DESTINATION
                        The path where the output will be generated
  -g GDB, --gdb GDB     GDB client used by GUnit
</pre>

#### `gunit-gdbserver [-h] [-d DESTINATION] URL BIN`
<pre>
Execute GUnit tests using a client for gdbserver GDB server.

positional arguments:
  URL                   Address to the gdbserver GDB server
  BIN                   Path to the binary of GUnit test suite

optional arguments:
  -h, --help            show this help message and exit
  -d DESTINATION, --destination DESTINATION
                        The path where the output will be generated
</pre>