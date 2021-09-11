STATAは変数名が長いと`invalid name`となってしまう。しかし、全ての変数名をひとつづつ変えるのは手間だしミスしてしまうかもしれない。いいデータなら似たような単語に似たような変数名がついているので、そのパターンを用いて同時に省略することを考える。

例えば、変数が以下のようになっているとする。
`population_Tokyo Population_Nagano Population_Chiba Population_Osaka`
ここで省略して`population`⇒`pop`のように書き換えよう。
東京だけ書き換える場合は、
```
rename population_Tokyo pop_Tokyo
```
とすればよいが、`population`がつくものすべてを同時に指定しよう。
```
rename population_* pop_*
```
STATAで`*`はすべての意味だが、このように応用できる。

参考: [https://www.stata.com/manuals/drenamegroup.pdf]
