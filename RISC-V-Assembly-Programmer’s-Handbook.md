# RISC-V Assembly Programmer’sHandbook

[ISA Specification](https://github.com/riscv/riscv-isa-manual/releases/download/Ratified-IMAFDQC/riscv-spec-20191213.pdf)
Chap.25 の抜粋とメモ

## 整数および浮動小数レジスタのアセンブラニーモニックと標準呼出規則での役割 
| Register | ABI Name | Description | Saver |
|:---|:---|:---|:---|
|x0|zero|Hard-wired zero|--|
|x1|ra|Return address|Caller|
|x2|sp|Stack pointer|Callee|
|x3|gp|Global pointer|--|
|x4|tp|Thread pointer|--|
|x5|t0|Temporary / altername link register|Caller|
|x6-7|t1-2|Temporaries|Caller|
|x8|s0 / fp|Saved register / frame pointer|Callee|
|x9|s1|Saved register|Callee|
|x10-11|a0-1|Function arguments / return values|Caller|
|x12-17|a2-7|Function arguments|Caller|
|x18-27|s2-11|Saved registers|Callee|
|x28-31|t3-6|Temporaries|Caller|
|f0-7|ft0-7|FP temporaries|Caller|
|f8-9|fs0-1|FP saved registers|Callee|
|f10-11|fa0-1|FP arguments / return values|Caller|
|f12-17|fs2-11|FP saved registers|Callee|
|f28-f31|ft8-11|FP temporaries|Caller|

<dl>
  <dt>Caller-save<\dt>
  <dd>関数内で上書きして良く，逆に他の関数を呼び出す場合は退避が必要．<\dd>
  <dt>Callee-save<\dt>
  <dd>関数内で上書きする場合は値を退避し，関数終了時には値を復元しなければならない．<\dd>
<\dl>

## 実際にアセンブリを書く際の各レジスタの役割について
| Register | Description |
|:---|:---|
|a0|返り値 or 引数1|
|a1|引数2|

これらの情報は公式の情報ではなく、ilp32 にしたがって GCC-10.2.0 により出力されたバイナリを参考にしている。