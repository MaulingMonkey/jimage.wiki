Unlike `.class` files, this is Little Endian

```
C:\Program Files (x86)\AdoptOpenJDK\jdk-13.0.1.9-hotspot>bin\jimage.exe info lib\modules
 Major Version:  1
 Minor Version:  0
 Flags:          0
 Resource Count: 29688
 Table Length:   29688
 Offsets Size:   118752
 Redirects Size: 118752
 Locations Size: 613523
 Strings Size:   647711
 Index Size:     1498766
```

# Header

```
  Offset: 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 	
00000000: DA DA FE CA 00 00 01 00 00 00 00 00 F8 73 00 00    ZZ~J........xs..
00000010: F8 73 00 00 93 5C 09 00 1F E2 09 00                xs...\...b..
```

| Off  | N | Desc |
| ---- | - | ---- |
| `00` | 4 | magic identifier `0xCAFEDADA` (`DA DA FE CA`, little endian)
| `04` | 2 | `0x0000` minor version
| `06` | 2 | `0x0001` major version
| `08` | 4 | `0x00000000` flags
| `0C` | 4 | `0x000073F8` = 29,688 = resource count
| `10` | 4 | `0x000073F8` = 29,688 = table length
| `14` | 4 | `0x00095C93` = 613,523 = locations size
| `18` | 4 | `0x0009E21F` = 647,711 = strings size
| `1C` | | **end of header**

# Pattern Changes of Note

## `0x0000001c` (28) - Start of 'resources'?  Appears to be i32s
* Unsigned i32s
* `file offset = 0x1C`

```
  Offset: 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 	
00000010:                                     FF FF FF FF                ....
00000020: 00 00 00 00 00 00 00 00 00 00 00 00 FE FF FF FF    ............~...
00000030: 00 00 00 00 00 00 00 00 FC FF FF FF 00 00 00 00    ........|.......
00000040: FB FF FF FF F4 FF FF FF 94 01 00 01 9A 01 00 01    {...t...........
00000050: 94 01 00 01 94 01 00 01 F3 FF FF FF 94 01 00 01    ........s.......
...
```

* First few values: `[-1, 0, 0, 0, -2, 0, 0, -4, 0, -5, -12, 0x01000194, 0x0100019A, 0x01000194, 0x01000194, -13, 0x01000194, ...`
* Perfect hash table uses `0x01000193` as an initial prime, looks like it's then incremented to fix collisions.

## `0x0001cffc` (118,780) - Start of 'table'?  Appears to be u32s

* Unsigned u32s
* `file offset = 0x1C + 4*29688`

```
  Offset: 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 	
0001cff0:                                     01 00 00 00                ....
0001d000: 11 00 00 00 26 00 00 00 3B 00 00 00 50 00 00 00    ....&...;...P...
0001d010: 65 00 00 00 7B 00 00 00 91 00 00 00 A7 00 00 00    e...{.......'...
0001d020: BC 00 00 00 D1 00 00 00 E7 00 00 00 FD 00 00 00    <...Q...g...}...
0001d030: 13 01 00 00 26 01 00 00 3C 01 00 00 4C 01 00 00    ....&...<...L...
...
```

First few values: `[0x01, 0x11, 0x26, 0x3B, 0x50, 0x65, ...`

## `0x000cfc6f` (851,055) - Start of 'strings'

* Strings
* Null terminated
* No length prefixes
* `file offset = 0x1C + 8*29688 + 613523`

```
  Offset: 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 	
000cfc60:                                              00                   .
000cfc70: 63 6C 61 73 73 00 6A 61 76 61 2E 62 61 73 65 00    class.java.base.
000cfc80: 6D 6F 64 75 6C 65 2D 69 6E 66 6F 00 6A 61 76 61    module-info.java
...
```

First few strings:
* (empty string)
* `class`
* `java.base`
* `module-info`
* `java.compiler`
* `java.datatransfer`
* `java.desktop`
* `java.instrument`
* `java.logging`
* `java.management`
* ...

## `0x0016de8e` (‭1,498,766‬) - First `.class` (CAFEBABE `J~:>` signature)

* `file offset = 0x1C + 8*29688 + 613523 + 647711`

```
  Offset: 00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F 	
0016de80:                                           CA FE                  J~
0016de90: BA BE 00 00 00 39 02 22 01 00 0B 6D 6F 64 75 6C    :>...9."...modul
0016dea0: 65 2D 69 6E 66 6F 07 00 01 01 00 10 6D 6F 64 75    e-info......modu
...
```