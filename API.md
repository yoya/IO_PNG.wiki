[[Home]] > [[機能|API]]

# 機能

公開メソッドとプロパティの一覧です。`_chunkList` と `Data` の形は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。

## メソッド

| メソッド | 内容 |
|---|---|
| `parse($pngdata)` | PNG (か JNG) のデータを読む。シグネチャが違うか 8 バイトより短いと `Exception` |
| `build($opts = array())` | `_chunkList` から PNG のデータを作って返す。長さと CRC は計算し直す。`$opts` は使わない |
| `dump($opts = array())` | 構造を表示する。`detail` が真なら詳しく (無ければ 1 チャンク 1 行)、`hexdump` が真なら各チャンクの元のバイト列も 16 進ダンプ (作り直したチャンクは出さない) |
| `getIHDRdata()` | IHDR の `Data` (配列)。無ければ `false` |
| `getIDATdata()` | 全 IDAT の `Data` をつないだもの (zlib データ)。無ければ `""` |
| `deleteChunks($name)` | その種類のチャンクをすべて消す |
| `dumpFilter($opts = array())` | IDAT の各行のフィルタ種別を空白区切りで表示する (Adam7 ならパスの順)。`summalize` が真なら種別 (0〜4) ごとの行数を表示する |
| `changeFilter($filter)` | IDAT の各行のフィルタ種別を `$filter` に書き換え、1 つの IDAT にまとめ直す (画素は再フィルタしない。インターレースは考慮しない) |
| `refilter($filter)` | 画素を保ったまま、各行のフィルタを `$filter` (0〜4) でかけ直す。Adam7 にも対応。IDAT を 1 つにまとめて圧縮し直し、iDOT を消す。失敗すると `Exception` |
| `IO_PNG::getNCompByColorType($colortype)` | ColorType の成分数 (GRAY 1, RGB 3, PALETTE 1, GRAY_ALPHA 2, RGB_ALPHA 4)。それ以外は `Exception` |

`dumpFilter()` と `changeFilter()` は、IHDR か IDAT が無いとメッセージを標準エラーに出して何もしません (`refilter()` は例外を投げます)。

## 定数とプロパティ

| 名前 | 内容 |
|---|---|
| `IO_PNG::SIGNATURE` | PNG のシグネチャ `"\x89PNG\r\n\x1a\n"` |
| `IO_PNG::SIGNATURE_JNG` | JNG のシグネチャ `"\x8bJNG\r\n\x1a\n"` |
| `IO_PNG::$colorTypeNameTable` | ColorType の名前 (`GRAY` `RGB` `PALETTE` `GRAY_ALPHA` `RGB_ALPHA`) |
| `_chunkList` | チャンクの配列 |
| `_pngdata` | `parse()` に渡したデータ |
| `_signature` | 読んだシグネチャ |
