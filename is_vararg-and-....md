Lua 5.1
```
Proto.is_vararg = 0 : a function not use ...
Proto.is_vararg = 2 : main function, can use ... and has a global arg

function defined with ..., like function f(...) or function f(x,...)
#ifdef LUA_COMPAT_VARARG
  always has another param : arg
    Proto.is_vararg = 3 : use ... in function body, arg = nil
    Proto.is_vararg = 7 : do not use ... in function body, arg = {...}, for compatity with 5.0

function defined with ..., like function f(...) or function f(x,...)
#ifndef LUA_COMPAT_VARARG
  Proto.is_vararg = 2 : function has ... in param like function f(...), if use arg will get global arg
```

Lua 5.2
```
Proto.is_vararg = 0 : a function not use ...
Proto.is_vararg = 1 : a function use ... , main included, main has a global arg
```