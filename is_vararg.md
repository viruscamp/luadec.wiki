+ Lua 5.1
```
is_vararg = 0
  a function without param ...
  不带 ... 参数的函数
is_vararg = 2
  main function, can use ... , arg is always global
  主函数，可以用 ... ， arg 是全局变量
  standalone interpreter(lua.exe) set global arg with command line arguments ,at least {}
  独立解释器(lua.exe) 会用命令行参数填充 全局变量 arg ，至少会是 {}

function defined with ..., like function f(...) or function f(x,...) and with LUA_COMPAT_VARARG defined
有 ... 参数的函数， 比如 function f(...) 或 function f(x,...) 且定义了 LUA_COMPAT_VARARG 时
  always has another local arg
  始终有一个额外的局部变量 arg
is_vararg = 3
  use ... in function body, arg = nil, can be executed in a lua.exe without LUA_COMPAT_VARARG defined
  在函数中用了 ... ， 此时 arg = nil ， 此函数可以在没定义 LUA_COMPAT_VARARG 的解释器 lua.exe 中运行
is_vararg = 7
  not use ... in function body, arg = {...}, for compatity with 5.0 , cannot be executed in a lua.exe without LUA_COMPAT_VARARG defined
  函数中没有使用 ... , 此时 arg = {...} ，兼容 5.0 ，此函数不能在没定义 LUA_COMPAT_VARARG 的解释器 lua.exe 中运行

function defined with ..., like function f(...) or function f(x,...) and with LUA_COMPAT_VARARG undefined
有 ... 参数的函数， 比如 function f(...) 或 function f(x,...) 且未定义 LUA_COMPAT_VARARG 时
is_vararg = 2
  whether you use ... or not , without another local arg , can be executed in a lua.exe with LUA_COMPAT_VARARG defined
  不管用没用 ... arg ，默认没有定义 local arg  ， 此函数可以在定义了 LUA_COMPAT_VARARG 的解释器 lua.exe 中运行
```
```lua
-- R0 : param arg
-- R1 : param a
-- R2 : vararg arg
-- R3 : local arg
-- R4 : local a
local function vararg_var3(arg,a,...)
	-- LUA_COMPAT_VARARG is_vararg=3 , vararg as local arg=nil , override param arg
	local arg = 3 -- override vararg arg
	local a = 4 -- override param a
	return {...}
end

local function vararg_var7(arg,a,...)
	-- LUA_COMPAT_VARARG is_vararg=7 , vararg as local arg={...} , override param arg
	local arg = 3 -- override vararg arg
	local a = 4 -- override param a
	return nil
end
```

+ Lua 5.2 and 5.3
```
is_vararg = 0
  a function without param ...
  不带 ... 参数的函数
is_vararg = 1
  a function use ... , main included
  带 ... 参数的函数， 包括主函数
  standalone interpreter(lua.exe) set global arg with command line arguments ,at least {}
  独立解释器(lua.exe) 会用命令行参数填充 全局变量 arg ，至少会是 {}
```