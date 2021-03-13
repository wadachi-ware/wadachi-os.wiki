# GDB サーバーの建て方と接続

GDB によるデバッグ方法は主に、
- バイナリを直接渡して
- GDB サーバーを建てそこに接続する方法

の２つがある。前者はホストアーキテクチャのバイナリしかデバッグできないため、RISC-V バイナリをデバッグする場合は必然的に GDB サーバーを建てる必要がある。
GDB サーバーを用いると、例えば QEMU でホストアーキテクチャでは無いバイナリを実行しながら、それを gdb でデバッグするといったことができるようになる。

## cargo で GDB サーバーを建てる方法

cargo において GDB サーバーを建てる場合は次のようにすれば良い。

```
cargo (run/test) -- -s -S
```

<details><summary>コマンドの詳細な説明</summary><div>

cargo は `--` のあとにオプションを続けると、cargo ではなく ターゲットへのオプションとして認識する。つまり、`-s -S` は QEMU へ渡される。
さて、QEMU は `-s` が渡されると、バイナリ実行時に GDB サーバーを tcp::1234 に建てる。任意のポートで GDB サーバーを建てたいなら、`-s` の変わりに `-gdb tcp::54321` のように渡せば良い。
次に `-S` だが、これはクライアントが接続してくるまで命令の実行を待機するというオプションである。これが無いと、我々が接続する前に OS が終了してしまい、デバッグができなくなるため必要。

</div></details>

## バイナリの準備と接続

次に接続について説明する。まず、RISC-V toolchain の riscv32-unknown-elf-gdb を用意する（おそらく RISC-V 32bit なら何でも良さそう）。
これにデバッグするバイナリを渡す。例えば

```
riscv32-unknown-elf-gdb target/riscv32imac-unknown-none-elf/debug/wadachi-os
```

テストを GDB でデバッグする時は、debug/deps/wadachi_os-(hash) となっているので、`cargo test` した時にファイル名を確認する。

gdb が起動したら次にサーバーへ接続する。gdb 上で、`target remote localhost:1234` と実行すればポート1234へ接続する。
毎回長いコマンドを入力するには面倒なので、`~/.gdbinit` に次のように書いておくと少し楽になる。

```
define connect
  target remote localhost:1234
end
```

