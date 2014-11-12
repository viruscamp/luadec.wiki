# Lua 5.1
```
is_vararg = 0 : a function without param ...
is_vararg = 2 : main function, can use ...
  standalone interpreter has a global arg

function defined with ..., like function f(...) or function f(x,...)
#ifdef LUA_COMPAT_VARARG
  always has another param : arg
is_vararg = 3 : use ... in function body, arg = nil
  If you use both ... and arg, you will get here
is_vararg = 7 : not use ... in function body, arg = {...}
  for compatity with 5.0
  If you use neither ... nor arg, you will get here

function defined with ..., like function f(...) or function f(x,...)
#ifndef LUA_COMPAT_VARARG
is_vararg = 2 : function has ... in params like function f(...)
  arg is global if you has not defined arg as local
```

# Lua 5.2 and 5.3
```
is_vararg = 0 : a function without param ...
is_vararg = 1 : a function use ... , main included
  standalone interpreter has a global arg
```