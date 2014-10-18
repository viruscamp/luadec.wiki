There is always a upvalue _ENV

```c
OP_GETGLOBAL --> OP_GETTABUP
OP_SETGLOBAL --> OP_SETTABUP
a --> _ENV.a

+ OP_LOADKX
+ OP_EXTRAARG

- OP_CLOSE

- Proto.nups
TString** Proto.upvalues --> Upvaldesc* Proto.upvalues

#if LUA_VERSION_NUM == 501
	#define luadec_freearray(L, b, n, t) luaM_freearray(L, b, n, t)
#endif
#if LUA_VERSION_NUM == 502
	#define luadec_freearray(L, b, n, t) luaM_freearray(L, b, n)
#endif

#if LUA_VERSION_NUM == 502
	#define OP_GETGLOBAL OP_GETTABUP
	#define OP_SETGLOBAL OP_SETTABUP
	#define OP_CLOSE -1
#endif
```