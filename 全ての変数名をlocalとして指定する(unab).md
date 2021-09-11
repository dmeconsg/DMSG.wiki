`local`を用いて変数の組を指定することでミスを防ぎ作業効率を上げることができる。ここでは全ての変数を指定することを考える。`var1 - var100`のように指定することも考えられるが、それでは変数の順番が変わったり、追加されたりしたときに都度都度修正する必要が出てきてしまう。また`*`で全ての変数を指定できるが、筆者たちは`local`環境で`*`が文字として認識されてしまうなど（？）、うまく機能しないことを経験した。

データセット内の全てをlocalとして指定するには`unab`を使えばよい。
```
unab allvar: _all
```
ここで`allvar`は自分でつけたlocal変数の名前である。これまで同様に
```
dis `allvar'
```
とすればうまく指定されていることを確認できる。

参考: 

[https://www.statalist.org/forums/forum/general-stata-discussion/general/48217-local-all-variables:title]
