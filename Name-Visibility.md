## Reading

[Name Visibility](http://www.cplusplus.com/doc/tutorial/namespaces/)

* An entity declared outside any block has global scope.
* An entity declared inside a block has block scope.
* The visibility of a globally scoped entity starts from where it is declared and goes to the end of the file.
* The visibility of a block scoped entity starts from where it is declared and goes to the end of the block.
* Entities can be hidden within sub-blocks by entities of the same name.

~~~
#include <iostream>
#include <cassert>

using namespace std;

int main() {
    int k = 3;
    {
        int k = 4; // This k hides the k with greater scope.
        assert(k == 4);
    }
    assert(k == 3);
    {
        assert(k == 3);
    }
    cout << "All tests passed." << endl;
}
~~~
