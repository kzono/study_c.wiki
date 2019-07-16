# 定数定義の方法
C言語で定数を定義する方法

 + define マクロ(#define)
 + const


# const のほうが優れている理由
 + スコープを制御できる
 + デバッガでシンボル名を使って表示できる。わかりやすい。

一方、const より define マクロが優れている点があるか？少し調べてみた。
仮説１：「define マクロのほうが const を使うより使用メモリが少ない」

実際にサンプルコードを書いて、サイズを比べてみた。

[main.c](https://github.com/kzono/study_c/blob/8596050c9ec61ee998fc9e4c9bb2a021b4eba2a3/const_define/ary_size/main.c#L2)

コンパイラには gcc 7.4.0 を使用した。ファイルサイズは[filesize.list](https://github.com/kzono/study_c/blob/master/const_define/ary_size/filesize.list)となった。

 | ファイル名 | ファイルサイズ |
 ------------|--------------
 | define_macro.o | 1480  |
 | static_const.o | 1816 |
 | static_const_O3.o | 1320 |

static_const.o と　static_const_O3.o　は、ソースコードは同じで、コンパイルオプションだけが異なる。それぞれが最適化オプションなしと最適化オプション O3 をつけたものだ。最適化オプションなしだと、define マクロのほうが const よりオブジェクトファイルのサイズが小さい。

最適化オプション O3 をつけると、define マクロより const なオブジェクトファイルのほうがサイズが小さい。


念の為、 objdump -x で、各セクションのサイズを表示させてみた。デフォルトだと、.rodata セクションのサイズが4byte だが、最適化すると 0byte になった。static const int N = 5; という定数のメモリ領域が最適化されたものと思われる。