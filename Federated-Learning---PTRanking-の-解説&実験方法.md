## パラメータの設定

`ptranking/ltr_federation/eval/federated_parameter.py`の`def default_para_dict`からそれぞれのパラメータの変更を行うことができる

```a.py
n_iterations = params["interactions_budget"] // n_clients // interactions_per_feedback
```

|  変数名  |  役割  |
| ---- | ---- |
|  `n_iterations` |  サーバーサイドでの更新回数  |
|  `n_clients`  |  クライアントの数  |
|  `interactions_per_feedback` |  クライアントサイドでの更新回数  |

`interactions_budget` をもとにサーバー/クライアントでのinteractionの回数が決まっていく

## 学習の進み方

### Linear Rankerを使う場合

- Scoring Functionを調整する

`ptranking/base/point/ranker.py`の`def ini_pointsf`でRankerのパラメータ内部を見ることができる





 
