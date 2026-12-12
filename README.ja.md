# rig

[English](README.md)

Mac と Linux の各マシンに、同じ開発環境 (ログインシェルとその設定、マシンのロールに応じたパッケージ、マシン間の SSH) を入れるコマンドである。

> [!CAUTION]
> rig は、一人の開発者が自分の少数のマシンのために作っている実験的なソフトウェアである。ログインシェルを変更し、Homebrew または apt
> でパッケージを入れ、`sudo` でシステム設定 (リモートログイン、リモートマネジメント、スリープ、Thunderbolt ブリッジ) を変更する。
> コマンド、ホストファイル、`apply` の挙動は、0.x の間に互換性なく変わりうる。大切なマシンで使う前に、この点に留意されたい。

`rig apply` は実行内容を表示するだけで何も変更しない。`rig apply -y` で変更し、`rig apply --undo -y`
で元に戻す。

## 1. 必要なもの

- Apple シリコンの macOS、または x86_64 か arm64 の Debian/Ubuntu (リリースバイナリがある環境。
  それ以外は第8節の方法でソースからビルドする)。
- `curl` と `tar`。
- macOS では [Homebrew](https://brew.sh/)。`rig` を実行するシェルで読み込んでおく。Homebrew と apt
  自体は rig が入れない。

  ```bash
  eval "$(/opt/homebrew/bin/brew shellenv)"
  ```

## 2. インストール

```bash
curl -fsSL https://raw.githubusercontent.com/yamanori99/rig/main/install.sh | sh
```

`rig` は `~/.local/bin` に入り、そのディレクトリが zsh と bash の起動ファイルに追加される。インストールを実行した端末の
`PATH` にはまだ入っていないため、その端末では `~/.local/bin/rig` で呼ぶか、新しい端末を開く。Rust は不要である。
テンプレートはバイナリに含まれ、初回実行時にディスクへ書き出される。

インストール先やバージョンを変える変数は、パイプの `sh` の側に付ける (`curl` の側に付けても効果はない)。

```bash
curl -fsSL https://raw.githubusercontent.com/yamanori99/rig/main/install.sh \
  | RIG_BIN_DIR=/tmp/rig-bin RIG_VERSION=vX.Y.Z sh
```

リリース: <https://github.com/yamanori99/rig/releases>

## 3. マシンの設定

```bash
rig init -R workstation   # または -R compute (第5節)
rig apply                 # 確認のみ
rig apply -y
rig status
```

`rig init` はホストファイル `~/.rig-hosts/<name>.toml` を書く。`<name>` は短いホスト名 (`hostname
-s`) であり、`rig apply` も同じ名前でこのマシンのホストファイルを探す。rig は OS のホスト名を変更しないため、先に設定しておく (Mac
ではシステム設定 > 一般 > 共有のローカルホスト名。`.local` は付けない)。または `init` に `--name` を渡す。

`init` は既存のファイルを上書きしない。`File exists` と表示された場合、ホストファイルは既にあり、`init` を再度実行する必要はない。
`~/.rig-hosts/` を git で管理している場合は、`init` の代わりにそれを clone する。

パッケージを入れずにシェルと SSH の設定だけを適用するには、`rig apply -y --skip-packages` を実行する。

## 4. マシン間の SSH

マシンが1台だけなら、この節は不要である。

1. 全マシンのホストファイルを、各マシンの `~/.rig-hosts/` に置く。ホストの `[[ssh]]` (別名、アドレス、`lan`、`vpn`、
   `thunderbolt` のいずれか) はそのホストへの到達方法を表すため、接続**先**のマシンのファイルに書く (`hosts/examples/`
   を参照)。
2. 各マシンを第2節と第3節のとおりに設定し、それぞれで `rig apply -y` を実行する。これにより
   `~/.ssh/config.d/rig.conf` が書かれる。
3. マシン同士を到達可能にする (同じ LAN、Thunderbolt、VPN のいずれか)。macOS 12.1 以降では、`compute` ロールの
   `apply` がリモートマネジメント (`:5900`) を有効にする。システム設定 > 一般 > 共有 > リモートマネジメント (画面共有ではない)
   で一度許可する。
4. 外へ接続する各マシンで、次を実行する。

   ```bash
   rig host check     # TCP/22、続いて ssh
   rig host keys -y   # ssh が失敗した場合 (新しい相手ごとにパスワード1回)
   rig host check     # ssh ok を確認
   ```

`rig host keys -y` は、`~/.ssh/id_ed25519` が無ければ作り、相手に配布する。鍵は片方向にしか配られないため、
他のマシンへ接続するすべてのマシンでこれを実行する。ホストファイルを追加または編集したら、`rig apply -y` (または `rig host
ssh-config -y`) を再度実行し、`~/.ssh/config.d/rig.conf` を更新する。

## 5. ロール

| ロール | マシン | シェル | 機能 |
| --- | --- | --- | --- |
| `workstation` | 画面あり | zsh | GUI アプリ、Cursor の設定 |
| `compute` | 画面なし | bash | リモートログイン、リモートマネジメント、常時稼働 |

macOS のログインシェルは Homebrew の zsh または bash であり、`/bin/zsh` や `/bin/bash` ではない。
ホストファイルでは、パッケージの組の追加と削除、個々の機能の上書きができる。ロールの定義は `roles/`、例は `hosts/examples/` にある。

## 6. コマンド

```text
init, i       Write ~/.rig-hosts/<name>.toml
apply, a      Apply this host (preview; -y writes; --undo -y reverses)
status, s     Show this machine
host, h       list | check | keys | ssh-config
update        Install a newer release (preview; -y installs)
root          Print the data directory

-r, --root    Data directory (default: checkout, RIG_ROOT, or unpacked files)
-v            Version
-h, --help    Help (--help is longer)
```

各コマンドの説明は `rig COMMAND --help` にある。多くのコマンドは、データディレクトリを stderr に出力する。

## 7. ファイル、更新、アンインストール

`rig apply` が読むのは `~/.rig-hosts/` (リンクではなく実ディレクトリ) のホストファイルであり、データディレクトリ内の例ではない。
データディレクトリは `rig root` の1行目に表示される。macOS では `~/Library/Application
Support/dev.rig.rig/product/`、Linux では通常 `~/.local/share/rig/product/` であり、
checkout の中で実行した場合はその checkout になる。

```text
~/.rig-hosts/        自分のホストファイル
$(rig root)/
  overlay/           自分用の shell、tmux、Cursor の追加設定
  hosts/examples/    例 (編集しない)
  templates/         既定値 (編集しない)
  roles/
  packages/
```

`rig update -y` が置き換えるのは `~/.local/bin/rig` だけであり、`~/.rig-hosts/` と `overlay/`
は残る。新しいバージョンの初回実行時に、テンプレートが更新される。

アンインストールの前に、シェルの設定を戻したい場合は `rig apply --undo -y` を実行する (`-p`
を付けるとロールのパッケージも削除する)。その後、次を実行する。

```bash
curl -fsSL \
  https://raw.githubusercontent.com/yamanori99/rig/main/uninstall.sh | sh
```

これは `~/.local/bin/rig` を削除し、`~/.rig-hosts/` とデータディレクトリ (`overlay/` と状態を含む) は残す。
パイプの `sh` の側に `RIG_PURGE=1` を付けると、データディレクトリも削除する。`~/.rig-hosts/` は削除されない。

## 8. 開発

ビルドには [Rust](https://rustup.rs/) が必要である。

```bash
git clone https://github.com/yamanori99/rig.git
cd rig
RIG_FORCE_SOURCE=1 ./install.sh   # または cargo install --path crates/rig --force
```

checkout の中では、`rig` は埋め込みのファイルではなく checkout のファイルを使う。タグ `v*` を push すると、GitHub
Actions がリリースバイナリをビルドして公開する。Linux での確認には Apple `container` を使う
([testenv/apple-container/README.md](testenv/apple-container/README.md))。

```bash
./testenv/apple-container/scripts/up.sh --smoke
./testenv/apple-container/scripts/up.sh --smoke --from-release
```

push の前に `gitleaks protect --staged -c .gitleaks.toml` を実行する。

## License

[MIT](LICENSE)
