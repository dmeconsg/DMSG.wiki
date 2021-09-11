`local`は、複数の変数を指定するとき、また、何かの結果を一時保存するのに非常に有用である。その組み合わせ技として、local変数同士から新たなlocal変数を定義したいことがあった(例は一番下)。ここでは、二つのlocalの組から共通の変数を新しいlocalとして定義することを考える。

まずは二つのlocalを定義する。
```
local cov1 "X1 X2 X3"
local cov2 "X2 X3 X4"
```
(これらのlocalは``cov1'`などとすれば呼び起せる。)そしてこの共通部分である X2 X3を新しいlocalとして定義する。
```
local common : list cov1 & cov2
```
`display`でうまくいったか確認する。
```
dis `common'
```
localはすべて同時に回さないといけないことに注意が必要である。例えば↑をひとつづつ実行しても記憶されない。


参考: [Manipulating locals via macro lists](https://acarril.github.io/posts/macro-lists#unions-and-intersections)
