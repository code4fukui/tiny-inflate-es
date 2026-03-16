# tiny-inflate
[README.ja.md](README.ja.md)にはこのリポジトリの日本語版READMEがあります。

これはJoergen Ibsenの[tiny inflate](https://bitbucket.org/jibsen/tinf)をJavaScriptにポーティングしたものです。ミニファイ後のサイズは約3KB、gzip圧縮後は1.3KBです。非常に小さいながらも、平均して[pako](https://github.com/nodeca/pako)よりも30%から50%ほど遅いものの、十分な速度です。ただし、最高のパフォーマンスを求める場合は、pako等の最適化された大きなライブラリを使用する必要があります。

## 例

tiny-inflateを使うには、2つのものが必要です: deflateで圧縮されたデータのバッファと、出力バッファを割り当てるための解凍サイズ(多くの場合ファイルヘッダーに格納されています)。入力および出力バッファは、node `Buffer`または`Uint8Array`のいずれかにすることができます。

```javascript
import { tinf_uncompress as inflate } from "https://code4fukui.github.io/tiny-inflate-es/tinf_uncompress.js";

var compressedBuffer = new Uint8Array([ ... ]);
var decompressedSize = ...;
var outputBuffer = new Uint8Array(decompressedSize);

inflate(compressedBuffer, outputBuffer);
```

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
