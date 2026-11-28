# 紹介

IO_PNG は、PNG ファイルをチャンク単位で解釈・ダンプ・編集する PHP ライブラリです。
チャンクの列を読み、IHDR や gAMA などのよく使うチャンクは値に直し、それ以外はバイト列のまま持ちます。編集したチャンクの列は PNG に書き戻せます。
バイト単位の読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

PHP 5.5 以降と IO_Bit (3.x か 4.x) が必要です。

```
% composer require yoya/io_png
```

include_path に置く場合は、IO_Bit と一緒に `IO/` を置きます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_PNG.git
% cp -r IO_Bit/IO IO_PNG/IO <PHP_INCLUDE_DIR>/.
```

## できること

- チャンクの列を読む (PNG と JNG のシグネチャ)。CRC が合わないチャンクは警告を出して読み進める
- IHDR, gAMA, cHRM, pHYs, iDOT (Apple) を値に直す。編集していなければ元と同じバイト列に書き戻せる
- チャンクの追加・削除・差し替えをして書き戻す。長さと CRC は書き戻すときに計算し直す
- 構造のダンプ (PLTE, tRNS, iCCP の中身、IDAT を展開した画素列の 16 進ダンプを含む)
- IDAT の各行のフィルタ種別の表示・変更
- 別のファイルに埋め込まれた PNG の取り出し (`sample/pngextract.php`)

画素のデコードやエンコードはしません。

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_PNG/wiki/Design) | クラスの構成、`_chunkList` の形、parse / build の流れ、実装の詳細、既知の制限 |
| [利用方](https://github.com/yoya/IO_PNG/wiki/Usage) | 読む・編集して書き戻す・IDAT を展開するコード例 |
| [機能](https://github.com/yoya/IO_PNG/wiki/API) | 公開メソッドとプロパティの一覧 |
| [サンプル一覧](https://github.com/yoya/IO_PNG/wiki/Samples) | `sample/` のスクリプトの使い方 |
| [PNG 形式](https://github.com/yoya/IO_PNG/wiki/Format) | PNG の構造の解説 (入門から実務まで、図付き) |

# テスト

```
% php tests/run.php
```

IO_Bit は vendor/ (composer install) か include_path から読みます。composer install していなければ `php -d include_path=.:../IO_Bit tests/run.php` のようにします。失敗すると終了コード 1 を返します。
