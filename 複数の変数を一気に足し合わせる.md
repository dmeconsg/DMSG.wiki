<p><br data-mce-bogus="1"></p>

複数の変数、特にデータ上で連続している変数を足し合わせるのに楽なコード。  
"-"は左の変数から右の変数までの全ての変数を…の意味。　　
```stata
    egen sum_x = rowtotal(x1 - x100)
```
ここでは例えば、種類別に分かれている所得データ（e.g. 農業所得: `Income_agriculture`, 賃金所得: `Income_wage`）を全て足して、合計の所得データを作る例。 
```stata
    egen TotalIncome=rowtotal(Income_agriculture-Income_wage)
```