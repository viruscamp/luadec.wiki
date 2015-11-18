```
dump   = header proto+ 0U
    header = ESC 'L' 'J' versionB flagsU [namelenU nameB*]
    proto  = lengthU pdata
        pdata  = phead bcinsW* uvdataH* kgc* knum* [debugB*]
            phead  = flagsB numparamsB framesizeB numuvB numkgcU numknU numbcU [debuglenU [firstlineU numlineU]]
            kgc    = kgctypeU { ktab | (loU hiU) | (rloU rhiU iloU ihiU) | strB* }
                ktab   = narrayU nhashU karray* khash*
                    karray = ktabk
                    khash  = ktabk ktabk
                        ktabk  = ktabtypeU { intU | (loU hiU) | strB* }
            knum   = intU0 | (loU1 hiU)

B = 8 bit, H = 16 bit, W = 32 bit, U = ULEB128 of W, U0/U1 = ULEB128 of W+1

versionB = 2(2.1.0) 1(2.0.x)

flagsU = {
 /* Compatibility flags. */
 #define BCDUMP_F_BE        0x01
 #define BCDUMP_F_STRIP     0x02
 #define BCDUMP_F_FFI       0x04
 #define BCDUMP_F_FR2       0x08  // new in 2.1.0
 #define BCDUMP_F_KNOWN     (BCDUMP_F_FR2*2-1) // lastflag*2-1
}

kgctypeU = enum {
  BCDUMP_KGC_CHILD, no value
  BCDUMP_KGC_TAB,  ktab
  BCDUMP_KGC_I64,  (loU hiU) ffi
  BCDUMP_KGC_U64,  (loU hiU) ffi
  BCDUMP_KGC_COMPLEX, (rloU rhiU iloU ihiU) ffi
  >= BCDUMP_KGC_STR : sizeStr = kgctypeU - BCDUMP_KGC_STR strB*
}

ktabtypeU = enum {
  BCDUMP_KTAB_NIL, -
  BCDUMP_KTAB_FALSE, no value
  BCDUMP_KTAB_TRUE, no value
  BCDUMP_KTAB_INT, int32 intU
  BCDUMP_KTAB_NUM, num (loU hiU)
  >= BCDUMP_KTAB_STR : sizeStr = ktabtypeU - BCDUMP_KTAB_STR strB*
}

2.1.0 use -DLUAJIT_ENABLE_GC64 to enabled LJ_GC64 for arm64 , which also disable JIT and enable LJ_FR2, and add BCDUMP_F_FR2 for flagsU.
LJ_FR2 use one more reg for method call like CALLM CALL for_iter
```