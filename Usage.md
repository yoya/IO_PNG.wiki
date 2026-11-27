[[Home]] > [[利用方|Usage]]

# 利用方

メソッドの一覧は [[機能|API]]、`_chunkList` の形は [[設計|Design]]、コマンドラインのツールは [[サンプル一覧|Samples]] にあります。

例の `input.png` は、4x4 の RGB 画像に gAMA, cHRM, pHYs, tEXt を付けたものです。

## チャンクの一覧と画像の大きさ

```php
require_once 'IO/PNG.php';

$png = new IO_PNG();
$png->parse(file_get_contents('input.png'));
$ihdr = $png->getIHDRdata();
echo "{$ihdr['Width']}x{$ihdr['Height']} depth:{$ihdr['BitDepth']} color:{$ihdr['ColorType']}\n";
foreach ($png->_chunkList as $chunk) {
    echo $chunk['Name'], " size:", $chunk['Size'], "\n";
}
```

```
4x4 depth:8 color:2
IHDR size:13
gAMA size:4
cHRM size:32
pHYs size:9
tEXt size:13
IDAT size:42
IEND size:0
```

## 構造のダンプ

```php
$png->dump(['detail' => true]);                    // pngdump.php -f input.png と同じ
$png->dump();                                      // pngdump.php -f input.png -D と同じ (1 チャンク 1 行)
$png->dump(['detail' => true, 'hexdump' => true]); // 各チャンクのバイト列も 16 進ダンプ
```

出力の例は [[サンプル一覧|Samples]] の pngdump.php にあります。

## 編集して書き戻す

tEXt を消し、gAMA を変え、IHDR の直後に新しい tEXt を入れます。
追加するチャンクは `Name` と `Data` だけで足ります。長さと CRC は `build()` が計算します。

```php
$png = new IO_PNG();
$png->parse(file_get_contents('input.png'));
$png->deleteChunks('tEXt');
foreach ($png->_chunkList as $idx => $chunk) {
    if ($chunk['Name'] === 'gAMA') {
        $png->_chunkList[$idx]['Data'] = 1 / 2.2;   // 書くときに 45455 になる
    }
}
array_splice($png->_chunkList, 1, 0, [
    ['Name' => 'tEXt', 'Data' => "Software\0IO_PNG"],
]);
file_put_contents('output.png', $png->build());
```

```
% php sample/pngdump.php -f output.png -D
Name:IHDR Size=13 CRC=647170345 (4,4,8,2,0,0,0)
Name:tEXt Size=15 CRC=1517833307 
Name:gAMA Size=4 CRC=201089285 (0.45455)
Name:cHRM Size=32 CRC=2629456188 (0.3127,0.329,0.64,0.33,0.3,0.6,0.15,0.06)
Name:pHYs Size=9 CRC=10132504 (2835,2835,1)
Name:IDAT Size=42 CRC=662471952 
Name:IEND Size=0 CRC=2923585666 
```

何も変えずに `build()` すると、元と同じバイト列になります。

## IDAT を展開する

`getIDATdata()` は全 IDAT をつないだ zlib データを返します。展開すると、各行の先頭にフィルタ種別のバイトが付いた画素列になります。

```php
$png = new IO_PNG();
$png->parse(file_get_contents('input.png'));
$ihdr = $png->getIHDRdata();
$raw = gzuncompress($png->getIDATdata());
$ncomp = IO_PNG::getNCompByColorType($ihdr['ColorType']);           // RGB なら 3
$stride = 1 + (int) ceil($ihdr['Width'] * $ncomp * $ihdr['BitDepth'] / 8);
for ($y = 0; $y < $ihdr['Height']; $y++) {
    echo "row $y filter:", ord($raw[$y * $stride]), "\n";
}
```

```
row 0 filter:0
row 1 filter:1
row 2 filter:2
row 3 filter:3
```

インターレースした画像では、行の大きさがこの計算と合いません。
