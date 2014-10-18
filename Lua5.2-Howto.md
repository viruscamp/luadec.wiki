There is always a upvalue _ENV

```
OP_GETGLOBAL --> OP_GETTABUP
OP_SETGLOBAL --> OP_SETTABUP
a --> _ENV.a

+ OP_LOADKX
+ OP_EXTRAARG

- OP_CLOSE
```
