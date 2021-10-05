# Fujitsu TX1310M3 setup memo
## BIOS設定

<pre>
Advanced
 SATA Configuration
  SATA Mode -> AHCI Mode
 CSM Configuration
  Lanunch CSM -> Enabled
  Boot option filter -> UEFI and Legacy
  Launch PXE OpROM Policy -> Do not launch
Boot
 Quiet Boot -> Disabled
 Boot error handling -> Pause and wait for key
 Keep Void Boot Options -> Enabled
</pre>

特に、`Launch CSM` を `Enabled` にしないと MBR デバイスからはブートできないしブート項目にも出てこない。

* XigmaNAS を使うので AHCI にする
* レガシーブートするので CSM Enabled にする
* PXE は使わないので Do not launch にする

## DVD 部
DVD の SATA コネクタは SlimSATA と呼ばれるもののようで、通常の HDD は直接刺さらない。
標準 SATA の電源コネクタは用意されておらず、PATA HDD 用に使われていた 4pin の MOLEX コネクタが一つ用意されている。

## 下部 HDD ベイ
ファンが前面についているので、後面にあたる HDD2 の冷却は HDD1 と比較してかなり劣る。
ミラーにしたディスクへ書き込んでいる今 HDD1 = 33℃、HDD2 = 40℃ と 7℃ 違う。


