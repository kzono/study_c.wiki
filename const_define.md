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

[main.c](study_c/const_define/ary_size/main.c)

