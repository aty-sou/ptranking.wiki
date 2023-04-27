## パラメータの設定

- 以下のコードで実験のパラメータの設定を行う

  - `ptranking/ltr_federation/eval/federated_parameter.py`の`def default_para_dict`
    - l31行目、num_clientの数などを変える

  - federated_server のl66 FederatedClientのn_clients=self.num_clientsに変更

- `ptranking/base/ranker.py`の`class Evaluator()`でndcgなどの関数

- `ptranking/ltr_adhoc/eval/parameter.py` の `class CVTape / def fold_evaluation:` foldごとの評価を行う




- パラメータは以下のような関係性になっている

```a.py
fed_epochs = interaction_budget // num_clients // interactions_per_feedback
```

|  変数名  |  役割  |
| ---- | ---- |
|  `fed_epochs` |  サーバーサイドでの更新回数  |
|  `num_clients`  |  クライアントの数  |
|  `interactions_per_feedback` |  クライアントサイドでの更新回数  |

- `interactions_budget` をもとにサーバー/クライアントでのinteractionの回数が決まっていく

## 学習の進み方

### Online LTR

- `ptranking/ltr_federation/federated_debiasing/federated_pdgd.py` `def online_learning_to_rank` でfederated rankerの定義

- まずはランキングシステムを見る

```a.py
with torch.no_grad()
```

- 適合度を計算する

- ndcgを計測する

- 計算した適合度順に文書を並べ替える

### click relevance と stop relevance

- 文書の適合度によって、文書をクリックする確率や、探索をやめる確率を定める

- 確率によって、Perfect、Navigational、Informationalなどの探索モデルを考える





### Linear Rankerを使う場合

- Scoring Functionを調整する

- `ptranking/base/point_ranker.py`の`def ini_pointsf`でRankerのパラメータ内部を見ることができる

  - 引数`num_layers = 1`にする

- `ptranking/ltr_adhoc/eval/parameter.py`の`default_pointsf_para_dict` で変更することができる



- `ptranking/base/utils.py`の`def get_stacked_FFNet`ではニューラルネットそのものを構成している


### noiseを追加する

- 重みにnoiseを追加する

- `ptranking/ltr_federation/util/dp.py` `def gamma_noise`でgammma noiseを生成している

- `e_s_list = [(1.2, 3), (2.3, 3), (4.5, 5), (10, 5)]` のようなリストでdifferential privacyのパラメータ**Sensitivity**や**epsilon**を保管する

[参考: 差分プライバシーによるデータ活用最前線](https://event.dbsj.org/deim2022/post/tutorial/deim2022_tutorial_T5.pdf)


- 後から考える部分: ニューラルネットと線形モデルで重みにnoiseを追加する方法の違い

 
