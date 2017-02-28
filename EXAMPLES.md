## Initialization
Initialization of a string can happen in 4 ways:

1. Explicit, without a specific size: `string s = string_new();`
2. Explicit, with a specified size of x(in bytes): `string s = string_new_size(x);`
3. Explicit, copying an existing string q: `string s = string_mknew(q);`
4. Implicit, when a function returns: `string s = string_append("a", "b");`

## Appending strings
libstring's most commonly used function is string_append. string_append can take
2 strings (regular C-strings or libstring-style strings) and will return the
appended result. For example:

```c
s = string_append("abcd", "efgh");
s = string_append(s, "ijkl");
```

# todo: others