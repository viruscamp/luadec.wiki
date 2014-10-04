* 记一款宽带拨号器加密算法逆向实例  
http://www.cnblogs.com/Dahaka/archive/2011/08/06/2129380.html  
跟踪，脱壳，符号确定lua，脚本 bad opcode，OpCode 重定义

* 【原创】Corona SDK的iphone游戏存档校验分析一例  
http://bbs.pediy.com/showthread.php?t=155193  
Corona SDK，二进制搜索，解包，bad header，自定义文件头

* 【原创】就算Lua也hook给你看-Corona SDK 游戏魔女防御战的作弊插件  
http://bbs.pediy.com/showthread.php?t=163435  
luadec -dis ， 二进制编辑 luac

* Angry Birds Rio encrypts settings/highscores with AES  
http://forum.xda-developers.com/showpost.php?p=12853986&postcount=19  
跟踪，AES密钥，bad header，chunkspy --auto ，lua_number_format=float

* 【求助】某热门游戏 android so部分解密算法  
http://bbs.pediy.com/showthread.php?t=188534  
cocos2d-x ， xor加密，hook luaL_loadbuffer

* 【原创】Lua脚本反编译入门之一  
http://bbs.pediy.com/showthread.php?t=186530  
5.2 ，luac格式，指令简介，OpCode 重定义

* 【原创】用LuaDec逆回LUA脚本内容  
http://bbs.pediy.com/showthread.php?t=90963  
hook luaV_execute luaD_precall ， 直接拿到 Proto* 扔给 luadec

* 【原创】逆个 用了lua的程序  
http://bbs.pediy.com/showthread.php?t=95765  
hook luaL_loadbuffer

* cocos2d-x-lua工程的lua脚本加密  
http://www.cnblogs.com/mrblue/archive/2013/06/06/3122543.html  
  1. 用 luajit 与 luajit 字节码
  1. luaL_loadfile 的 getF 在这里解码
  1. LuaEngine::addLuaLoader

* cocos2d-x/cocos/scripting/lua-bindings/manual/CCLuaStack.cpp LuaStack::luaLoadBuffer  
https://github.com/cocos2d/cocos2d-x/blob/v3/cocos/scripting/lua-bindings/manual/CCLuaStack.cpp#L734  