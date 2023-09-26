# LUNA のメモ

## 647180 XP 関係

### メモリに書き込むとメモリが化ける
リセット直後にメモリに書き込みを行うと、書き込み自体は正常に実行されるにもかかわらず、
書き込もうとした位置とは全然違う位置のメモリが化ける現象が発生する。

> 経緯はこのへん [twitter @moveccr](https://twitter.com/moveccr/status/1337084510886789120)

XP プロセッサは、リセットされたとき　XP 内蔵 I/O をすべて初期化する。が、この初期値が LUNA のハードウェアシステムと整合しないためこの現象が発生する(たぶん)。
必ず、なんらかのメモリ書き込みを行う前に、I/O RCR (36H) を 03H に設定すること。
<PRE>
36H RCR
Bit    7    6    5    4    3    2    1    0
Name   REFE REFW -    -    -    -    CYC1 CYC0
Reset  1    1    1    1    1    1    0    0

REFE: Refresh Enable
REFW: Refresh Wait State
CYC1,CYC0: Cycle Select
</PRE>

LUNA では SRAM を搭載しているので 647180 のもつリフレッシュ機能は使用しない。
これがイネーブルになっていると悪さをする、ということのようだ。

このほかに、ウェイト周りの DCNTL (32H) もリセット後は早期に設定するべきである。少なくとも外部 I/O にアクセスする前に設定しなければならない。
DCNTL は 20H に設定する。(メモリウェイト 0 サイクル、I/O ウェイト 3 サイクル)
<PRE>
32H DCNTL
Bit    7    6    5    4    3    2    1    0
Name   MWI1 MWI0 IWI1 IWI0 DMS1 DMS0 DIM1 DIM0
Reset  1    1    1    1    0    0    0    0

MWI: Memory Wait Insertion
 cycle = { 0,1,2,3 }[MWI]
IWI: I/O Wait Insertion
 cycle = { 0,2,3,4 }[IWI]
 ※プロセッサのマニュアルP32には {1,2,3,4} と書いてある。どちらが正しいかは不明。
</PRE>

XP 自身が挿入するウェイトについての制御であるため、MWI を 0 サイクルに設定しても実際のメモリアクセスがノーウェイトになるわけではない。
外部回路からのメモリアクセスウェイトはこの設定値とは関係なく挿入される。
IWI については 3 サイクルに設定するように資料にあるが、おそらく最も遅いデバイスに合わせた値と思われる。

ROM は 2 サイクルに設定している。
https://social.mikutter.hachune.net/@moveccr/109852836562889793
