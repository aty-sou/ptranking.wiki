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

- `ptranking/base/point_ranker.py`の`def ini_pointsf`でRankerのパラメータ内部を見ることができる

  - 引数`num_layers = 1`にする

- `ptranking/ltr_adhoc/eval/parameter.py`の`default_pointsf_para_dict` で変更することができる



- `ptranking/base/utils.py`の`def get_stacked_FFNet`ではニューラルネットそのものを構成している


### noiseを追加する

- 重みにnoiseを追加する

- 後から考える部分: ニューラルネットと線形モデルでどのように重みにnoiseを追加するのかということ

### click modelについて

- そもそもクリックモデルはどのような役割を持っているのか




 
