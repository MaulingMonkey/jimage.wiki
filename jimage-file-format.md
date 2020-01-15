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
00000010: F8 73 00 00 93 5C 09 00 1F E2 09 00 FF FF FF FF    xs...\...b......
00000020: 00 00 00 00 00 00 00 00 00 00 00 00 FE FF FF FF    ............~...
...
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
| | | possible end of header... implicit index size?
| `1C` | 4 | `0xFFFFFFFF` = -1 = ...?
| `20` | 4 | `0x00000000` = 0
| `24` | 4 | `0x00000000` = 0 
| `28` | 4 | `0x00000000` = 0
| `2C` | 4 | `0xFFFFFFFF` = -1