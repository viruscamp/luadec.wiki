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
	#define NUPS(f) (f->nups)
	#define UPVAL_NAME(f, r) (f->upvalues[r])
	#define luadec_newupvalues(L, n) luaM_newvector(L, n, TString*);
	#define luadec_freearray(L, b, n, t) luaM_freearray(L, b, n, t)
#endif
#if LUA_VERSION_NUM == 502
	#define NUPS(f) (f->sizeupvalues)
	#define UPVAL_NAME(f, r) (f->upvalues[r].name)
	#define luadec_newupvalues(L, n) luaM_newvector(L, n, Upvaldesc);
	#define luadec_freearray(L, b, n, t) luaM_freearray(L, b, n)
#endif

#if LUA_VERSION_NUM == 502
	#define OP_GETGLOBAL OP_GETTABUP
	#define OP_SETGLOBAL OP_SETTABUP
	#define OP_CLOSE -1
#endif
```