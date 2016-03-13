## Reading

[Character sequences](http://www.cplusplus.com/doc/tutorial/ntcs/)

## C-strings

* array of char is used to represent strings
* strings are null-terminated

~~~
char s[] = { 'a', 'b', 'c', '\0' };
cout << s << endl;
cout << s[1] << endl;
s[1] = 'z';
cout << s << endl;
~~~

## Built-in string class

~~~
string s = "abc";
cout << s[1] << endl;
cout << s << endl;
s[1] = 'z';
cout << s << endl;
assert(s.size() == 3);

const char * t = s.c_str();
~~~
