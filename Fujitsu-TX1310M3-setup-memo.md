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


