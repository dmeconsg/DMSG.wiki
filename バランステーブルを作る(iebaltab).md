RCTなどで、グループ間(e.g., トリートメントとコントロールグループ)で、Covariatesがうまくバランスしているか(t値/F値が統計的に異なっていないか)を調べるときに使うコマンド。`$covariates` は事前に準備したcovariates(e.g., 家父長の年齢 / 学歴 / 家父長の性別など)、`Treatment_Status` はトリートメントグループなら1、コントロールグループなら0をとるダミー変数、`village` はクラスターとなる単位、`$outputs\balance_table` はtex形式で保存先のフォルダと保存したい名前、を表しているとする。`ftest`のオプションでf検定も同時に可能。

```		
iebaltab $covariates, ///
		grpvar (Treatment_status) ///
		vce (cluster village) ///
		savetex ("$outputs\balanceAcc") ///
		replace onerow ftest rowvarlabel
```

参考: [https://blogs.worldbank.org/impactevaluations/ie-analytics-introducing-ietoolkit:title]