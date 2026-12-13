[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、メソッドの一覧は [[機能|API]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_PNG` | PNG 全体。チャンク列の `parse()` / `build()` / `dump()`、IDAT のフィルタ種別の表示・変更 |
| `IO_Bit` (別パッケージ) | バイト単位の読み書き |

## データの持ち方

| プロパティ | 内容 |
|---|---|
| `_chunkList` | チャンクの配列 (下表) |
| `_pngdata` | `parse()` に渡した元のバイト列 (16 進ダンプと、サンプルでのチャンクの切り出しに使う) |
| `_signature` | 読んだシグネチャ (PNG か JNG)。`build()` はこれを書く。`parse()` していなければ PNG のシグネチャ |

`_chunkList` の各要素は次のキーを持つ配列です。

| キー | 内容 |
|---|---|
| `Name` | チャンクの種類 (`IHDR` など 4 文字) |
| `Size` | 中身の長さ (読んだときの値) |
| `Data` | 中身 (下表) |
| `CRC` | ファイルに書かれていた CRC |
| `_offset` / `_length` | ファイル中の位置と、長さ・種類・CRC を含めたチャンク全体の長さ |

`build()` が使うのは `Name` と `Data` だけです。追加するチャンクは、この 2 つだけ持てば足ります。

## Data の形

| チャンク | Data |
|---|---|
| IHDR | `Width` `Height` `BitDepth` `ColorType` `Compression` `Filter` `Interlace` の配列 |
| gAMA | 数値 (ファイルの値を 100000 で割ったもの。例 `0.45455`) |
| cHRM | `WhitePoint_x` `WhitePoint_y` `Red_x` `Red_y` `Green_x` `Green_y` `Blue_x` `Blue_y` の配列 (gAMA と同じく 100000 で割った値) |
| pHYs | `PixelsX` `PixelsY` `UnitSpec` (0: 不明, 1: メートル) の配列 |
| iDOT (Apple) | `count` `reserved` `height` `chunkSize` と、`offset` `height` `idatOffset` を持つ `entries` (`count - 1` 個) の配列 |
| それ以外 (PLTE, tRNS, iCCP, tEXt, IDAT, IEND など) | バイト列のまま |

ColorType は 0: GRAY, 2: RGB, 3: PALETTE, 4: GRAY_ALPHA, 6: RGB_ALPHA です。

## parse / build の流れ

- `parse()` は `_chunkList` を空にし、シグネチャを確かめたあと、長さ・種類・中身・CRC を順に読み、上の表のチャンクを値に直して `_chunkList` に積みます。IEND を読むか、データが 8 バイト未満になると終わります。
- `build()` は、シグネチャを書いたあと、値に直したチャンクを値から作り直し、それ以外は `Data` をそのまま書きます。長さと CRC はすべて計算し直します。
- 編集していなければ、`parse()` → `build()` で元と同じバイト列になります。gAMA と cHRM は 100000 倍して丸めて書くので、値に直しても元の整数に戻ります。

# 実装詳細

## 読み込み

- `IO/PNG.php` は、カレントディレクトリに `vendor/autoload.php` があればそれを読み、無ければ include_path から `IO/Bit.php` を読みます。
- シグネチャが PNG でも JNG でもないとき、または 8 バイトより短いときは `Exception` を投げます。チャンクの途中でデータが切れていると、IO_Bit の `IO_Bit_Exception` がそのまま出ます。
- CRC が合わないチャンクは、`Warning: chunkName:... crc:... namedata_crc32:...` を標準エラーに出して読み進めます。`CRC` には書かれていた値が入るので、`build()` すると正しい CRC に直ります (`sample/pngcrc.php -c`)。
- IEND が無くても例外にはならず、読めたところまでが `_chunkList` に入ります。

## ダンプ

- `dump()` は `detail` を指定しないと簡易表示 (1 チャンク 1 行) です。`detail` が真なら、チャンクの種類ごとに中身を表示します。
  - 簡易表示では、`Data` が配列ならその値を `,` で並べ、数値ならその値を、表示できる文字だけの文字列なら長さを括弧に入れて出します。
  - 詳細表示では、IHDR・gAMA・cHRM・pHYs を値で、PLTE を RGB で、tRNS を ColorType に合わせた単位 (GRAY は 2 バイト、RGB は 6 バイト、それ以外は 1 バイト) で、iCCP をプロファイル名と展開した ICC プロファイルの先頭 32 バイトで表示します。それ以外は先頭 16 バイトの 16 進ダンプです。
  - IEND の位置で、全 IDAT をつないで zlib 展開したデータ (各行の先頭にフィルタ種別のバイトが付いたもの) を、全部 16 進ダンプします。
- `hexdump` が真なら、各チャンクの元のバイト列も 16 進ダンプします。`_offset` と `_length` の無いチャンク (`refilter()` や `changeFilter()` で作り直した IDAT など) は出しません。

## フィルタ種別

`dumpFilter()` は、IHDR からパスごとの行数と 1 行のバイト数 (`1 + ceil(パスの幅 × 成分数 × BitDepth / 8)`) を求め、展開した IDAT の各行の先頭のバイトを読みます。インターレースが無ければ画像全体が 1 つのパスで、Adam7 なら画素のあるパスを順に読みます。行が途中で切れていると例外です。
`changeFilter()` は Adam7 を考慮せず、IHDR の幅で 1 行のバイト数 (`1 + ceil(Width × 成分数 × BitDepth / 8)`) を求め、Height 行ぶんの先頭のバイトを書き換えます。書き換えたデータを圧縮し直して 1 つの IDAT にし、元の IDAT をすべて消して IEND の手前に入れます。
`refilter()` は、`dumpFilter()` と同じくパスごとに行を区切り、各行を元のフィルタで戻してから、指定したフィルタをかけ直します。パスの最初の行は、前の行をすべて 0 として計算します。結果を圧縮し直して 1 つの IDAT にして最初の IDAT の位置に置き、残りの IDAT と、古い位置を指す iDOT を消します。
フィルタが 0〜4 の整数でないとき、IHDR が無いか Compression・Filter が 0 でないとき、Interlace が 0, 1 以外のとき、展開した長さが IHDR から求めた長さと違うときは例外です。

## チャンクの削除

`deleteChunks()` は `unset` で消すので、`_chunkList` の添字は詰められません。`_chunkList[0]` が IHDR であることはそのままです。

# 既知の制限

- `changeFilter()` (`pngfilter.php -n`) は各行のフィルタ種別のバイトを書き換えるだけで、画素を再フィルタしません。画像が変わります。インターレースも考慮しません。画素を保つには `refilter()` (`pngfilter.php -r`) を使います。
- `refilter()` は IDAT だけを扱い、APNG の fdAT は変えません。
- 詳細表示の `dump()` は、IDAT が無いと `gzuncompress(): data error` の Warning を出します。pHYs の UnitSpec が 0, 1 以外だと Undefined array key の Warning を出します。
- 詳細表示の `dump()` は、展開した画素列を全部 16 進ダンプするので、大きな画像では出力が大きくなります。
- IHDR の表示で Interlace が `Interlate:` と書かれます。
- `pngaddchunk.php` は、同じ種類のチャンクが既にあっても追加します。追加・差し替えのサンプルが扱うのは iCCP と gAMA だけです。
- `pngaddchunk.php` が追加する iCCP のプロファイル名は `icc` 固定です。
- `pngdump.php` は、`parse()` の例外を表示したあとも処理を続けます。
- iDOT は Apple 独自のチャンクで公開された仕様が無いため、キーの名前と意味は仕様で確かめられていません。
