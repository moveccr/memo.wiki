# nono のオレオレ技術メモ

## LANCE 関係

### ラント・パケットとは
Runt packet は 64bytes 未満のパケット。半二重通信では衝突時に送信を即座に停止するため、受信観測側では
短いパケットが得られる。これをラントパケットというらしい。

参考:
https://milestone-of-se.nesuke.com/nw-basic/switching/duplex-full-half/


## ビルド関係
### ておくれBSD でビルドするとき
だいたい公式のとおり。`pkgin` が便利なのでこれを最初に入れて使っている。

```
# pkgin in wxGTK30
```
