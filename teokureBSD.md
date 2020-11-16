ておくれBSDとも呼ばれている、

http://www.ceres.dti.ne.jp/tsutsui/netbsd/liveimage/

についてのメモ。

### キーボード設定
* `~/.xsession` 内の関係するコメントを外す。
* `~/.xinitrc` を作る。
```
#!/bin/sh
. ~/.xsession
```
* `/etc/wscons.conf` も関係するコメントを外す。
* `xorg.conf` を作る。
root で
```
# Xorg :0 -configure
```
して、できた xorg.conf.new を `/etc/X11/xorg.conf`にコピーする。

`Section "InputDevice"` を探し、
```
Option "XkbLayout" "jp"
Option "XkbModel" "jp106"
```
を追加する。

### vim のバックスペースが ^? になる問題
`~/.vimrc` に
```
if &term == "xterm"
  set t_kb=^V<BS>
  set t_kD=^V<DEL>
endif
set backspace=eol
```
とでも設定する。くわしくは https://vim-jp.org/vimdoc-ja/options.html#:fixdel

### スクリーンセーバーを止める
* `~/.xsession` に `xset s off` をそれっぽいところに書く。

### コンソールに降りる
* ログイン画面で `CTRL+R` を連打する。
