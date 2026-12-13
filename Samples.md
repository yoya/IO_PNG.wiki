[[Home]] > [[サンプル一覧|Samples]]

# サンプル一覧

`sample/` にあるスクリプトです。composer で入れた場合は `vendor/yoya/io_png/sample/` にあります。
PNG を出力するものは、結果を標準出力に書くのでリダイレクトして使います。`-f -` で標準入力から読めるものもあります (pngdump, pngfilter, pngrebuild, pngaddchunk, pngdelchunk, pngreplacechunk, pnggetchunk)。

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `pngdump.php` | `-f <png> [-D] [-h]` | 構造を表示する。`-D` で 1 チャンク 1 行、`-h` で各チャンクのバイト列の 16 進ダンプを加える |
| `pngchunk.php` | `-f <png> [-s]` | チャンクの位置と長さの一覧。`-s` でチャンクごとに種類と中身を `NN_<種類>.pnc` に書き出す |
| `pngcat.php` | `<pnc> [<pnc2> ...]` | `.pnc` を並べて、長さと CRC を付けた PNG を出力する |
| `pnggetchunk.php` | `-f <png> [-t <種類>] [-u]` | チャンクの中身を出力する。`-u` で zlib 展開する (iCCP なら ICC プロファイル、IDAT なら展開した画素列)。`-t` を省くと一覧 |
| `pngaddchunk.php` | `-f <png> [-t <種類> -d <データ>]` | IHDR の直後にチャンクを足す。iCCP (`-d` は ICC ファイル) と gAMA (`-d` は値) のみ。`-t` を省くと一覧 |
| `pngdelchunk.php` | `-f <png> [-t <種類>]` | その種類のチャンクを消す。`-t` を省くと一覧 |
| `pngreplacechunk.php` | `-f <png> [-t <種類> -d <データ>]` | チャンクの中身を差し替える。iCCP と gAMA のみ。`-t` を省くと一覧 |
| `pngcrc.php` | `-f <png> [-c]` | 各チャンクの CRC を確かめる。`-c` で CRC を直した PNG を出力する |
| `pngrebuild.php` | `-f <png>` | parse して、そのまま build する |
| `pngfilter.php` | `-f <png> [-s] [-n <filter> \| -r <filter>]` | 各行のフィルタ種別を表示する (Adam7 ならパスの順)。`-s` で集計、`-n` で種別を書き換えた PNG を出力する (画素は再フィルタしない)、`-r` で画素を保ってフィルタをかけ直した PNG を出力する |
| `pngextract.php` | `-f <file> -p <prefix>` | ファイル中の PNG シグネチャを探し、見つけた PNG を `<prefix>NNNN.png` に書き出す |

## pngdump.php

```
% php sample/pngdump.php -f input.png
Name:IHDR Size=13 CRC=647170345
  Width:4 Height:4 BitDepth:8 ColorType:2(RGB) Compression:0 Filter:0 Interlate:0
Name:gAMA Size=4 CRC=201089285
    Gamma:0.45455
Name:cHRM Size=32 CRC=2629456188
    WhitePoint:0.313,0.329
    Red:0.640,0.330 Green:0.300,0.600 Blue:0.150,0.060
Name:pHYs Size=9 CRC=10132504
    pixelsX:2835, pixelsY:2835, unitSpecName:Metre
    (inch pixelsX,pixelsY:72)
Name:tEXt Size=13 CRC=3875515940
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  43 6f 6d 6d 65 6e 74 00  68 65 6c 6c 6f           Comment hello   
...
Name:IDAT Size=42 CRC=662471952
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  78 9c 05 c1 31 01 00 20  00 c3 b0 02 b6 26 6c 67  x   1        &lg
...
Name:IEND Size=0 CRC=2923585666
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000000  00 00 00 80 3c 00 80 78  00 80 b4 00 80 01 00 3c      <  x       <
(omit)
% php sample/pngdump.php -f input.png -D
Name:IHDR Size=13 CRC=647170345 (4,4,8,2,0,0,0)
Name:gAMA Size=4 CRC=201089285 (0.45455)
Name:cHRM Size=32 CRC=2629456188 (0.3127,0.329,0.64,0.33,0.3,0.6,0.15,0.06)
Name:pHYs Size=9 CRC=10132504 (2835,2835,1)
Name:tEXt Size=13 CRC=3875515940 
Name:IDAT Size=42 CRC=662471952 
Name:IEND Size=0 CRC=2923585666 
```

IEND の行のあとは、全 IDAT を展開した画素列 (各行の先頭のバイトがフィルタ種別) です。

## チャンクの編集

```
% php sample/pngdelchunk.php -f input.png -t tEXt > del.png
% php sample/pngreplacechunk.php -f input.png -t gAMA -d 0.5 > g.png
% php sample/pngaddchunk.php -f input.png -t iCCP -d sRGB.icc > iccp.png
% php sample/pnggetchunk.php -f iccp.png -t iCCP -u > profile.icc
```

## チャンクの分割と結合

```
% php sample/pngchunk.php -f input.png
input.png[0] IHDR offset:8 length:25
input.png[1] gAMA offset:33 length:16
(omit)
input.png[6] IEND offset:193 length:12
% php sample/pngchunk.php -f input.png -s
% ls
00_IHDR.pnc  01_gAMA.pnc  02_cHRM.pnc  03_pHYs.pnc  04_tEXt.pnc  05_IDAT.pnc  06_IEND.pnc  input.png
% php sample/pngcat.php 00_IHDR.pnc 01_gAMA.pnc 05_IDAT.pnc 06_IEND.pnc > cat.png
```

## CRC の確認と修正

```
% php sample/pngcrc.php -f broken.png
Warning: chunkName:gAMA crc:16539909 namedata_crc32:201089285
broken.png[0] IHDR crc:647170345
broken.png[1] gAMA crc:16539909 => 201089285
(omit)
% php sample/pngcrc.php -f broken.png -c > fixed.png
```

1 行目の Warning は `parse()` が標準エラーに出すものです。

## フィルタ種別

```
% php sample/pngfilter.php -f input.png
0 1 2 3 
% php sample/pngfilter.php -f input.png -s
0:1
1:1
2:1
3:1
4:0
% php sample/pngfilter.php -f input.png -n 0 > f0.png
% php sample/pngfilter.php -f input.png -r 4 > f4.png
```

`-n` は種別のバイトだけを書き換えるので画像が変わります。`-r` は画素を保ちます。エラーのときは、メッセージを標準エラーに出して終了コード 1 で終わります。

## 埋め込まれた PNG の取り出し

```
% php sample/pngextract.php -f concat.bin -p out
out0000.png
out0001.png
```
