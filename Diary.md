メモ程度の開発日記。

# TODO
- NNの導入
- テストコード、CI導入
- xgboostでtrainのみのときに、feature_importanceがNaNになる。修正してPR出す？

# 3/20
optunaのチューニングは上位者のスコア以上にならなかった。
これ以上パラメータチューンをやっても勉強にならないので、0016のensembleスコアでよしとする。
Private 0.930987 / Public 0.956657でFinish. 

# 3/15
Torqueはメンテされていないよう。Slurm導入を試みるが、Debianにうまく入らない。
仕方ないのでCentOSのインスタンスを立てて導入、うまくいった。

https://biomodeling.co.jp/2019/11/06/slurmmpichcudaの設定centos7/

# 3/14
GBDT 3種類をmixして、よいCVスコアを出せる混合モデルを作る。

# 3/8
optunaでの最適化を開始。lightgbmのoof cv score(auc)が軽く0.95を超えておりかなり期待できそう。
とりあえずn_trial=20回(各6-fold)で最適化を行っていく。

機械学習研究者＆エンジニアが頭を抱える実験管理に役立つツールを比較した
http://nonbiri-tereka.hatenablog.com/entry/2020/02/17/090613

やはりmlflowを入れることにする。
mlflow ui -p 8888 -h 0.0.0.0

log_paramは実験内でrun毎に変わるものだけ記載する。

optunaのdefを別出しする。
paramsをtrain時に受け取るように。
evals_resultを下にtrain_logを出すように。

# 3/7
実験管理ツールを色々調べていた。今の所、全てのモデルに対応しているツールはない。
また、実験管理用にファイルが生成されてしまう。
NNはTensorboard, GBTreeはMLFlowなどと分けて使うのは面倒すぎる。
やはりnotebookをバッチ実行できるようにする。
結局、実験デザインが決まらないのはフレームワークがないから。
自由すぎて改装、ファイル名などどうやって決めたらいいのか迷ってしまっている。
Experiment毎にスクリプトを用意して、その中のRun毎にconfigを用意する。

機械学習のコード設計
https://scrapbox.io/komofr/機械学習のコード設計

```
project/
 experiment1
  config/
   config_0001.json
   ...
  script.py
  run0001
   result_0001.json
   feature_importance.png
   model.pkl
  run0002
  run0003
  ...
 experiment2
  config/
   config_0001.json
   ...
  script.py
  run0001
  run0002
  run0003
  ...
 ...
```

name.ipynb, config_0000.json
-> CLIツールでname.ipynbに0000を与える
-> 0000_name.ipynbのフォルダ、notebook作成、実行
-> 結果を同じフォルダに格納。notebookにサマリ出力、result.jsonも。
-> Experiment間分析はnotebookで。

Experiment
- EDA
- Feature Study
　特徴量比較。
- Model Study
　モデルの比較。
- Parameter Study
　パラメータ最適化。Optuna, 手動。
　パラメータの違う実験セットが複数できる。

Kubeflow Pipelineもあるが。。実装がかなり大変そう。
https://ymym3412.hatenablog.com/entry/2020/01/07/051653

MLFlow
比較が楽。
バッチからも使えるので操作性よい。
metricsごとにファイルができてしまう。

Jupyter Notebook
再現が楽。
可視化が楽。
metricsのステップ追跡はめんどいかも？

Optunaを使ってみた。

http://docs.adaptivecomputing.com/torque/5-1-1/Content/topics/hpcSuiteInstall/manual/1-installing/installingTorque.htm

# 3/5
ひとまずCatBoostも実装完了。Public 0.923884, Private 0.949718. 
パラメータチューンすればもっとスコアが出そうなので、Optunaの実装を行っていく。

結果の可視化を簡単にするための施策が必要。
Notebookをもっと使っていく？
notebook上でsmallデータを使って開発→
充実したutil+notebookをバッチ投入という構成ができれば最強。
version毎にnotebookを1つ作るイメージ。
- notebookのショートカットキー(ctrl+y)設定
- Catboostをマルチコアで動かす
- notebookをコマンドラインからバッチ投入。optionを渡す。
- run_gbdt.pyをnotebookに移植。

実験管理ツールを入れる？
mlflow, neptuneなど。
- 使い方調べる
- 導入

MLテンプレ集

https://qiita.com/birdwatcher/items/8b9b9f87e7074e1663ab

MLflowのExperiment検討

https://qiita.com/masa26hiro/items/574c48d523ed76e76a3b

機械学習の実験は
- Parameter Study
- Model Study
- Feature Study

# 3/4
notebookをそのままローカルで実行しても、スコアが再現できない。
とはいえxgboostでPrivate 0.931408, Public 0.959876出ているのでよしとする。
notebookで作ったfeatureを使ってxgboost, lightgbm, catboostを回して、アンサンブルで
Private score > 0.945884出せるのでは？

Torqueをインストールしたい。

# 2/29
indexの意味がやっとわかるようになった。

# 2/28
Qiitaで質問をくれた人に回答。
isFraudが1を超える問題。。。何かがおかしい。

# 2/16
submission.csvに問題あり。
- TransactionIDがintではなくfloatになってしまっている。→csvload時にdtypesの指定がfloat32になっていたため。修正済。
- isFraudが1を超えている。

# 2/14
train, testにindexをsetしたときに学習に使われているのか？気になる。
TransactionDT, IDは学習に必要なのか？Discussionを調べる必要あり。

cdeotteのデータは最初にindex='TransactionID'を指定しているので、後で'TransactionID'をcolumnとして使いたければtrain.reset_indexしてからcolumnを取得しないとKeyErrorになる。

Kernelをバッチで再現するのには限界がある。
本質的でない、微妙な環境差異起因のデバッグに時間を奪われてしまうため、FEはnotebookで行い、trainをバッチで回す。
0014は1/4holdoutで実行。scoreがよくなければ、次は12month holdoutを試す。

# 2/13
columnsのaggで数値エラー？
pdbでデバッグしてみる。

# 2/12
Kernelsを読み込み。Referencesページにまとめた。
XGB Fraud with Magic - [0.9600]
結局、これが一番スコアが高いので使えそう。

まずは上記のfeatureを完全に再現して、XGB (0.960205 / 0.932369)を目指す。

# 2/11
issue #36をclose. ついにconfigをjsonに寄せることに成功した。
JSONの表現力の制約から、Pathは極力使わずstringとする。
結果をサマリするjsonを作成。スコアなどをdictで出していく。
feature_importanceなどのresultもresult_0000.jsonに記載すべきか？要検討。

issue #37をopen. 
- 1st place solutionを再現する
  - fold毎にboosterがリセットされている？あるべき姿を考える。
  - featureが再現できているか確認

閑話休題。Dashで使うdocsetの生成をやってみた。lightgbm, xgboost, catboost, tensorflowを作成。
→lightgbmのdocsビルドが通らない。。。
紹介ブログ
https://cocopon.me/blog/2015/01/creating-dash-docset/

公式
https://kapeli.com/docsets#dashDocset

sqliteの索引作成(python参考)
https://github.com/drbraden/pgdash

↑を一挙にできる？
https://medium.com/@pbojinov/creating-your-own-dash-docsets-255ac63fb83c

# 2/10
slackへの通知をへらすため、メッセージ毎に通知要否を指定するか、levelの使い分けルールを明確にする必要がある。
levelの使い分けを明確に決めることにする。
通知したいやつ->INFO以上, それ以外->DEBUGとする。

## 通知イメージ
```
start program
option opts
preprocess features
train
  training start model fold
  training end score
predict start end
end experiment
```

# 2/8
## xgboostでtrainのみのときに、feature_importanceがNaNになる。
fixしようがないので、諦める。importance_typeを変えても同じ。
issue #34は諦めてクローズ。

issue #35を作る。
- [x] ROOTDIRをなくす。
- [x] VERSIONをコマンドラインから読み込み、configを指定する。
- [x] RANDOM_SEEDもutilに持たせる。
- [x] slack通知ログを減らす。
- [x] configをjsonにする。

# 2/7
- [x] importanceを出力する。
- [x] trainのみの記録を出す。
→出るようになった。0010を実行中。

# 2/6
- [x] train.logのiterationが1つしか出ていないがなぜか・・・？原因を探る。
parameterがうまく渡せていない。params:dictだとだめで、デフォルト値が出ているだけ。
引数を1つ1つ指定すればうまくいくが。。。
→原因特定。xgboostはparamsにnum_boost_roundなどを入れていると受け取ってくれず、デフォルト引数が渡されてしまっていたためiteration10で止まっていた。API referenceに従い、引数をparamsではなく1つ1つ指定してtrainに渡せばok。
- importanceが取れていない。

→xgboostは修正完了。trainと、modelのパラメータを分ける必要あり。issueを立てて、lightgbmも合わせる。
xgboostのparamsはbooster paramsのことらしい。early_stoppingなどをparamsに入れると認識されない！！！

# 2/3
- [x] transformerのUSE_SMALL条件が悪く、2回runすると1/frac/frac倍のデータになっていたのでbug fix. 

# 2/1
- [x] #30をクローズ

データの命名ルールを決める。基本はrunスクリプト側で動的にパスを指定することになる。
util側では指定しないこと。(テストしづらいので)
output名は動的になることを認める。ただし、下記のルールに従う。
input名は静的であること。
```
data/feature/name_test(.small).pkl
data/feature/name_train(.small).pkl
data/raw/*.csv
data/model/model_0000(.small).json
data/submission/submission_0000.csv
log/main_0000(.small).log
log/train_0000(.small).tsv
```
つまり、run結果のディレクトリ、ファイル名はconfigに指定せず上記のルールに従うこととする。
{ファイル種類}_{VERSION}(.small).{拡張子}
VERSION, .smallは実行時にrunにて設定する。

上記を実現するため、#32を起票。
- [x] 不要なprint, TODO文をgrep, 削除
- [x] islatestをutil化する。
- [x] optionをログに吐く
- [x] smallデータは末尾に.smallを付ける
- [x] debug用のnotebookに、上記ルールに沿ったデータ読み込み用のメソッドを書いておく
- [x] #32をクローズ

# 1/14
numpy.ndarray, pandas.Dataframeの練習を行う。
ndarrayをdataframeに保存して、行名、列名まで付与するのが目標。
- [x] ndarrayを作る
- [x] ndarrayをそのままdataframeに変換する
- [x] 列名を付与する
- [x] 行名を付与する
- [x] index, set_index, reset_indexの使い方
feature_importanceの保存、dataframe, np.arrayの使い方、pdbの使い方がわかった。
基礎を勉強することは回り道のように見えて、効率化にかなり役立つ。

# 1/13
#昨日タスクの洗い出しは完了しているので、実装を行っていく。
無事完了。modelにはtrainのみと、train_and_validateの2種類を実装。
flowlightを参考にした。とにかくシンプルに、冪等性を重視。インスタンスに固定変数は持たせても良いが、できる限り可変変数を持たせない。
split_X_yがやっていることを解明する。pandasのindexの使い方がわからない。
save, loadは基本的にrunでやる。〇〇handlerみたいなクラスは作らず、mainからやったほうがよい。
feature_importanceの出力に苦戦。。。dataframeのindexが意味わからない。

# 1/12
### Trainerクラスは必要か？
できるだけ**状態を保持しない**ようにしたい。特に可変な値はデバッグ、テストが大変なため。関数型を意識する。
Modelクラスはclfをsave, loadする都合上仕方ないので保持を認める。
importanceとかのメトリックを保存したい。
→methodでもできる
TrainerConfigをそのまま受け取ってほしい。
→渡すものない。もはやn_splitだけなので、methodでよい

### modelの切り替え
model, featureの切り替えは必要。
→modelはconfigからswitchできるようにするため、factoryを作る。
factory.create_model(type, dict:params)で呼んで、
newするときにdictをすべて展開して渡す。
```
modelfactory = ModelFactory()
model = modelfactory.get_model(type, c_model)
->return LightGBMModel(c_model)
```
- model.config.TYPE, model.config.paramsとすればmodelの外から取得可能。
- model.save(prefix='aaa')すると、model.config.model_dir/model_name_VERSION_prefixみたいなとこに保存される。

### modelのparamsをいつ渡すか？
→model生成時に渡す。固定値なので、最初にわたすのがベスト。
mainからtrain()が呼ばれるときはparamsを渡さず、trainに関わる引数のみ渡す。
main.trainがparamsを必要とする場合は、modelが持っているparamsを参照する。

# 1/11
ディレクトリ変更を一気に完了させた。
始めに細かくタスクを洗い出すこと、こまめにcommitすること、baseline構築が重要。

# 1/10
やっぱり自分のディレクトリ構成が一番。
ただ、基本的にはソースコードをトップとしたい。
modelは重くなりがちなので、Gitでは管理しない。あくまで計算が途中で終了してしまったときのフォロー用。
logは後処理加工するものはmainの外に、後処理しないならできるだけmainに出す。
以下の改善を加える。
- .smallデータセットの作成。base_featureに追加。
- フォルダ名のsを除く
- run以外をutilに入れる
- datasetのDLはシェルスクリプトを作る
- submitはシェルスクリプトを作る
- シェルはmakeから走らせる
- ROOTDIR廃止。相対パスで書く。
- feature importanceとかを保存する。
```
data/model *ignore
data/submission *ignore
data/raw *ignore
data/feature *ignore

log/train_0000.tsv
log/main_0000.log
log/importance_0000.json
log/params_0000.json

util
feature
config

run0000.py
...
run9999.py
```
その他エンハンス課題
- [x] fitではなく、trainを使う。
- [x] 0006が動かない。Modelsを廃止しているので、0007の実装に合わせる。

今回#28のbranchでは、タスクを細かく分けて1タスク実装するたびに0007smallのrunを確認・commitをすることができ、見通しよく開発できた。やはり**始めにタスクを洗い出す**ことが重要。迷う時間が一番もったいない、方針を決めて一気に実装していこう。

# 1/9
ディレクトリ、実行環境について再考。
GitのソースをそのままKaggleで実行する方法が、ディレクトリ指定の問題でうまく動いていない模様。
NotebookだとException出てもそのまま実行されるし、ログも貧弱でやりづらい。。
NotebookはGPUリソースを使えること、可視化が楽
GCPはコード・データ管理が楽でどちらも一長一短。

# 1/6
GitのソースをそのままKaggleで実行する方法
サブフォルダがあったときにうまく動くのかは検証必要。
https://www.kaggle.com/wakamezake/titanic-submission-sample/output
https://qiita.com/wakame1367/items/a41708c970932c2c724f
https://github.com/lopuhin/kaggle-script-template
https://github.com/wakamezake/Titanic_submit_script

フォルダ構成はこれに合わせたい
https://upura.hatenablog.com/entry/2018/12/28/225234

ieee 1st place solution解説
part1
https://www.kaggle.com/c/ieee-fraud-detection/discussion/111284
part2
https://www.kaggle.com/c/ieee-fraud-detection/discussion/111308

# 1/5
validationが変動する理由がわからない。。。がそれ以上に今やっている学習方法がよくわかっていない。
TimeSeriesSplitしているが、意味あるのか？
Fold数が小さい?10万点のデータセットなので足りないことはないと思うが・・・
TimeSeriesSplitを使っているところもなぜかわからない・・・
初心に戻り、Chris DelotteのNotebookを再現することを目指す。
https://www.kaggle.com/cdeotte/xgb-fraud-with-magic-0-9600
IEEEは、uidをいかに求めるかが重要だったようだ。

# 1/4
環境のブラッシュアップ。dotfilesの修正でプロンプト、ls_colorsの設定。
ローカルにstartup_kpm-dev1.sh, shutdown_kpm-dev1.shを作成。インスタンス起動時にIPを取得して、自動でAtomの.ftpconfigを更新するようにできた。
インスタンス起動から大体20秒待てば、ssh可能になることがわかった。
インスタンスのstartup-scriptにdatetimectlでタイムゾーン設定を追加。
QiitaにABEJAの記事を投稿。
0008でXGBを実装。overfit気味だったため、色々とパラメータをいじって理解を深める。max_depthを6->4にしたら、overfit傾向が緩和された。
- [x] main.logにVERSION出るように修正。
- [x] fold毎の時間を出す。
- [x] ログに引数を表示する。-> 不要。pdbでできる。
- [x] 最後のfitで経過がわからない。-> callbackはevalがあるときにのみ発生するeval_resultを表示するためにあるので、残念ながら経過は見えない。
- [x] xgbも移植する。

# 1/3
抽象化プログラミングは変更が少ないことを前提としないと、再現性の担保が難しい。
今更だが、共通モジュールはできるだけ変更しないこと。。。
再現性がなくなってしまう可能性があるので、十分に注意。
withブロックを計測するようにした。
0007_lgbはconsistency確認できた。

# 1/2
configの実装で悩み、configはdict, アクセスはattribute(dot)でできるようにラッパーを作成した。
結果、実装はかなりいい感じになった。dictで持っておくと、func(**kwargs)で展開できる。
- [x] trainer, modelapiを同ファイルにまとめてexperimentに移植
- [x] modelをexperimentに移植
- [x] experimentのconfigの持ち方を決める。

# 1/1
使ったfeatureとmodelのパラメータがわかれば大体再現性は担保できる。
model1クラスに全てまとめる？modelapiは不要な気がする。
Kaggleで勝つ〜を見ていたところ、スクリプトは分割しすぎない方が再現性を担保できるとのことだった。
experimentを作り、そこに直接transfromer, modelを載せた方が良さそう。
テストの簡単さや、疎結合性は無視して再現性を重視することにする。
issue#22のlgb, xgbを作り直し。
exp_0001_xgb_nroman.py
cfg_0001.py
この2つをinputにする。
expの流れ
create_logger
configure
transform
train(model_path)
model.predict.save

def train():
if isLatest(model_path):
  model = pd.load_pickle(model_path)
  return model
model = XXXClassifier.fit()
return model

# 12/31
#22を立ち上げた。lgb, lgb_skl, xgbについてtrainの記録を出力することを目指す。
詳細はissueのTasksを参照。callback関数はmodelで定義する。必要な引数をtrainerから渡す。Foldなど。

# 12/27
完走実績まとめ: Public LB
- 0000_lgb_nroman 0.941629
- 0001_lgb_skl_nroman 0.935390
- 0002_xgb_magic 0.942728
- 0003_magic_lgb 0.958766
- 0004_lgb+nroman 0.935764
- 0005_xgb+magic 0.922868
0003でGold圏に入った！Public LB > 0.946627. 
Commitしてissue#20をclose. 

[x] train.logに値が出るように、loggerをcallbackへ渡す。
lgb_model.pyに実装してみた。問題なく動くが、loggerのformatがlightgbm標準出力と合っていないのでレイアウトが汚い。
issueとして立てて実装する。

細かいエンハンス的課題たち。
[ ] debug modeのときはデバッグ用の少量データセットを用意する。目標は1experimentあたり20秒。
[ ] 各スクリプトは単独実行可能なようにする。
[ ] tensorflowのNNモデルを入れてみる。
[ ] modelapiはset_modelをなくし、initでsetするか、loadするかにする。(予測時はmodel決まっているはず・・・？)
[ ] configのロジックをconfigureに寄せる。
[ ] configの先頭4文字のみを見るようにする。
[ ] configをjsonにする。
[ ] submissionにナンバリングが出るようにする。

LightGBM
https://lightgbm.readthedocs.io/en/latest/pythonapi/lightgbm.LGBMClassifier.html#lightgbm.LGBMClassifier.fit
https://lightgbm.readthedocs.io/en/latest/pythonapi/lightgbm.train.html#lightgbm.train

# 12/26
isFraudのあたりでreturnの設定ミスがあったので、結果が出力されていなかっただけだった。簡単にデバッグして、xgb+magicでconsistencyを確認。また、lgb+nromanでも実行完了。
configをjsonなどに変更し、設定値(feature, model)を表示する。
lightgbm.trainとlightgbm.fitの違いは以下。
https://teratail.com/questions/198971

LightGBMのn_estimatorsは構築する決定木の数を表している。
決定僕の数について、lighbgbm.trainはnum_boost_roundで、lightgbm.LGBMClassifier.fitはn_estimatorsで行う。
そのため、木を増やせば当然精度は上がる。n_estimatorsを下げても既に計算済みで、精度の向上はないためハイパラチューニングの対象にしてはいけない。
以下のサイトはパラメータ設定のノウハウを習得できてありがたい。
https://amalog.hateblo.jp/entry/hyper-parameter-search

DNNの実装は大変な模様。
https://www.slideshare.net/TakujiTahara/20190713-kaggle-tokyo-meetup-lt-nn-no-gokigentori-tawara-155334755?ref=https://amalog.hateblo.jp/

Troubleshooting Deep Neural Networks:
http://josh-tobin.com/troubleshooting-deep-neural-networks.html

# 12/25
今はmodelをtrainerで生成しているが、experimentで生成して渡してあげたいかも。
https://blog.amedama.jp
この人のブログはソースコードをかなり公開しており、かつシステム化されているので使いやすい。
model, trainer, modelapiの切り分けやメソッドの作り方が大体わかった。もう少しこの辺のクラスをブラッシュアップする。
early_stopping_roundsはmodelに直接引数として渡さないといけない。(paramsで渡すとなぜかbest_iterationsがNoneになってしまうので)。ひとまずmagic+lightgbmで疎通確認。isFraudが入っていないので、次はここのデバッグ。

# 12/23
lightgbmを使うときにfit, trainのメソッドの違いがわからない。
→lgb.LGBMClassifier.fitはscikit-learn準拠、lgb.trainは独自規格。fitの方が渡せる変数が多い？ドキュメントが充実しているよう。。
[x] lightgbmのmodelをtrainer, modelapiに分離する。

# 12/22
やること
[x] ModelのTYPEごとにクラス名、ファイル名を変える。
[x] modelまわりに基底クラスを導入する。
[x] modelをsave, loadできるようにする。

# 12/21
XGBのモデルを実装し、疎通ランを実行。
pathlibでhomeを取得するには、```p=pathlib.Path().home()```。
trainer, modelapiクラスの使い方がわかってきた。
trainerは、train用のfeatureセットを受け取り、foldに分けて（featureのtrainを、学習用のtrainとvalidationデータに分割する）、modelにわたす。
modelはclassifierの実装クラスを保持し、X_train, y_train, X_val, y_valを受け取ってcls.fitする。
modelapiはtest用のfeatureセットを受け取り、そのままX_train=test_featureを使ってmodelに投入、predictを返す。
結果の保存はtrainer, modelapiに命令する。
GCPのインスタンスにstartup-script, shutdown-scriptを設定。シェルスクリプトでhostnameを取得する方法に手こずったが、```export HOSTNAME=`hostname` ```でいけた。hostnameコマンドで取得した値を変数に突っ込んで、```$HOSTNAME```で参照すればOK。
Qiitaの記事に記載しておきたい。
0002_submission.csvをsubmitしたが、PublicLB 0.942728しかない。やはりfeature生成が不完全なのか。学習についてのデバッグを回していく必要がある。

# 12/18
https://www.kaggle.com/c/ieee-fraud-detection/discussion/108575
rawデータ読み込み後のlabel encodingを抜かしていたため、booleanなどが読めていなかった。
また、必要な列をフィルタするタイミングが1st placeの人のNotebookではわかりづらく、あったりなかったりで列数差異が出ていた。
以下は未だにdropする理由がわからない・・・が、一旦公開されているNotebookと多分同じ特徴量magicが作れたのでよしとする。
次はxgbの実装。
```magic.py:python
# Why drop these???
    cols_to_drop += ['D6', 'D7', 'D8', 'D9', 'D12', 'D13', 'D14']
    cols_to_drop += ['TransactionDT', 'DT_M', 'day', 'uid']
```

# 12/17
列数が多い原因を調査。read_csvで、読み込む列指定が抜けていた。それでもcolsが174列なので、Kaggleに上がっているNotebookの結果よりも少なくなってしまう。。。自分で作ったraw_train, test.pklをinputにすると再現できないので、csvをinputにして再現。
また、featureの実装スクリプトのif __name__=__main__を改善。CLIから実行するときに、loggerを設定。また、強制上書きオプション--forceを読み込めるよう改善。
Notebookより少し多いが、magic_featureのuid系を生成できた。次は多く出ている理由を確認する。また、これを使って学習。

# 12/16
gold solutionの再現に取りかかる。
magic featureは実装したが、なんか列数が多い。次はmodelまわり。あと、featureの単体実行時にloggerを生成してconsoleにoutputしたい。

# 12/15
#18を開く。Featureスクリプトを単体実行できるようにするissue. その後、1st solutionの再現を行う。
各スクリプトは、自分とROOTDIRの相対位置を保持する。
Taskは以下。
- raw, altgorでlightgbmのmain正常終了を確認
- ログを退避
- rawを修正、単体実行
  - ディレクトリ周りの設定は、argparseでROOTDIRを渡せばよさそう。
- mainからTransformer切り離し？必要に応じて。
- main正常終了を確認、ログのdiff確認
- altgorを修正、単体実行
- main正常終了を確認、ログのdiff確認

今更ながら、入力データのtrain, testで列名id-99とid_99が違うことが判明。今まではなぜ動いていたのか・・・？？？
結局わからず。id-を置き換えるよう、スクリプトを修正して学習までできることを確認、commit。
srcは必ずpathに含める。逆に、src以下は含めずに辿るようにする。
mainはもちろんだが、単体実行必要なスクリプトは、先頭にROOTDIR/srcをsys.pathにappendする。
ROOTDIRは__file__の相対pathで求めることを許容する。
ついでにconfigureから不要な要素を削除。

意外とあっさり直せたので、#18をPR、クローズ。次は

# 12/12
リポジトリ名を変更、再度アーキテクチャの見直し。
hakubishin3/kaggle_ieeeを参考に、featureスクリプトの単体実行性を上げることにする。
また、configオブジェクトはjsonから生成し結果出力する箇所もパクる。

# 12/6
#16で解決したissueをclose. 残るはcreate test codeだが、本プロジェクトは一旦終了し、次のプロジェクトを開始する。


# 12/5
変数特にtrain, testはインスタンス変数と持っていると、メモリを食ってしまい毎回delしないといけないのが大変、かつ忘れるとメモリ不足になるのでリスクが高い。オブジェクトはできるだけステートレスにして、設定のみをスタティックに保持するのが参照透過性も高く良い。そろそろ知見が溜まってきたので、Qiitaに投稿してもよいかな。
train, test時にTransactionID, DTを除くのはなぜだっけ？
一旦形は正しそうなoutputが出ているので、productionコードを実行してみた。reduce_mem_usageが強い！rawの1900MB→650MB, 1677MB→565MBなので1/3以下になっている。開始11分でfeatureの作成が完了、trainingに入る。prodのtrainingは1h20minくらいかかる。
最後まで走ったので、#16-rebuild-architectureは完了。残りはエンハンス課題とする。

## TODO
- experiment.pyでpksの部分を改善
- インスタンス変数に大容量データを持たないように
- 設定ファイル周り。オプション設定・依存化・インスタンス化はconfigure, 設定値はjsonかyamlで保管する。
- modelの保存・読み出し、永続化
- storageのpathを読むようにする

# 12/4
デバッグ完了。やはりインスタンス変数とクラス変数が混在する今の設定ファイルは美しくない。また、定数定義と依存・生成関係は切り離すべき。設定ファイル周りは、別課題とする。submission.csvにisFraudしか入ってない問題をやる。predict_proba、to_csv, sub周りを直す。

# 12/3
設定値をclass Config()のインスタンス変数に持つと、やはり汚くなる。
やはりクラス変数として持つことにする。
色々いじったら、None参照が多発したのでデバッグが必要。その後、できればjsonやyamlに設定ファイルを書き出したい。

# 12/2
storageの実装、trainer, modelapi, modelの分担整理をやっていく。storage.pyは、configやutilと同様、実行時にPATHに存在することを前提とする。インスタンスの生成はクラス内で行わないようにすることで、疎結合性を担保。
```
kaggle competitions submit -c ieee-fraud-detection -f  data/processed/0001_submission.csv -m 'My first submit from GCP instance'
```
あと、outputにisFraudしか入っていないのが問題。
Configはインスタンスの方がよい？self.~が嫌でクラス変数として定義してきたが、初期化処理があること、マルチプロセスで実行する可能性などを考えるとインスタンス変数として持った方が良さそう。。

# 12/1
reduce_mem_usageを使って省メモリ化。pickle/readされても型は残っているようで、保存前or読み込み後のどちらかで実行したい。
reduce_mem_usageが非常に重い。pickle/read_pickleの前後で型は保たれるので、columnの生成時に指定することにする。
つまり、raw.pyと、その他column生成時に呼ぶ、最低限の構成に。これでメモリが足りなかった場合は、testデータを最初に作らない/マシンのメモリを増やす、のいずれかで対応。
以下はよさげなノウハウが詰まっているブログ。
https://amalog.hateblo.jp/entry/kaggle-snippets
ひとまず、内容の正否はともかくpredictionまで出るようになった。
storageの実装、trainer, modelapi, modelの分担整理が必要。
tmuxのprefixはC-t。デタッチはprefix d、アタッチはtmux a -t XXX、新規はtmux new -s XXX, 確認はtmux ls。
https://cloud.google.com/compute/all-pricing?hl=ja
メモリを増した。n1-highmem-4は上記の料金表で4core 26GBが$0.05/H！めっちゃ安い。1日120円。。。

# 11/30
11/27に決めた方針ではrawをメモリに乗せておいて、feature生成時に都度渡す方式だったがそれだと一々受け渡す必要があるのと、メモリ不足の懸念が常にある。transformer, featureでrawをそれぞれ持ち、更にfeatureは生成したfeatureを保持する必要があるため。
それよりは明示的にrawを都度読み込んだ方がメモリ使用量を抑えられるので、設計を変更する。また、中間ファイルを出すようにしてやってデバッグをやりやすくする。
Dataframeの列数が0になってしまう問題は、dataframeから列を抽出する際にseriesで取り出してしまっていたためと判明。```df['A']```はseries, ```df[['A']]```はdataframeで抽出される。
自作のpackageをimportし、更にその下の階層を参照できるようにするにはpackage/__init__.pyにimportを書いておく。
debug modeでtrainまで疎通を確認。次はpredict, storageを実装する。
production modeで実行したところ、trainの5fold目でmemory不足。16GBでは足りないようだ。pandas.Dataframeの持っている型をキャストするよう、reduce_memory_usageを作る必要あり。

# 11/27
Featureのcreate_featureでどこまでやるか。
test, trainの行数と同じで、Key項目を持ったdataframeを返せばよいか。
行、列の操作を交互に行う場合は単純にfeatureをconcatするだけではだめな感じ。
例えば、
```
train:
A B   C
1 aaa hi
2 bbb bye

feature:
A f1   f2
1 bob  24
2 john 21

train.concat(feature)
A B   C   f1   f2
1 aaa hi  bob  24
2 bbb bye john 21
```
行操作は、Featureが全て作り終わったらやる。

それとも・・・train, testを受け取り、それに対してfeatureをつけたものを返す？これだとcreate_featureで行操作が可能なので、返却されるdfのshapeは変わる可能性がある。。が、create_featureという名前から変わってしまうのでやめたほうが良さそうだ。やはりfeatureはcolumnだけ作り、rawと行数を変えないようにしよう。

そうなると、不要な行の削除はtransformerでさらに行う必要がある。

あとは、shapeなどのデバッグ用の情報をどこで出すか。できるだけ下層に寄せるか、1層にまとめるか。
できるだけ下層に寄せたほうが、メタプログラミングがしやすいので、下層に寄せる。つまりaltgor.pyやnroman.pyでできるだけdebug用のinfoを出して、足りないのを上位層で補うことで再利用する際もdebug情報が出せるので使いやすい。

transformerからcreate_featuresをcallするときに、rawを渡してやることにした。
feature = create_feature(raw)みたいな感じで、都度都度rawを読み込んでfeatureを作る。
一旦nromanの疎通を確認したが、作ったfeatureが壊れている・・・columnsがない？mergeでミスっているよう。次はnromanの処理を見直す。

# 11/26
参照透過性と、カプセル化が競合している。引数を明示しようとすると、外から色々と命令を出す必要がある。
一方で引数を隠蔽すると、オブジェクトが色々な状態を持ってしまいテストがしづらいと思われる。
関数は基本的に引数を明示して、外からcallするpublic関数のみ引数を少なめにしてinterfaceに委ねるべきだと思った。
あとは、機械学習系のコード全般に対する理解が不足している。一旦Kaggle Kernelに戻って、使い方を勉強したほうがよいかも。
notebookをうまく使って、debugしていく。あとはdfのshape、labelを要所要所でoutputすることが必要。

# 11/24
Trainer, ModelAPIを介してModelにアクセスする理由はあるのか？
→ある。Trainerにaucなど、学習にのみ関与するものを定義することで他のプロジェクトでも使い回しができるようになる。

# 11/23
ログについてslackへの通知と、logへの出力、consoleへの出力レベルの再考が必要。send_messageだと今の所slackにしか出ていないログがあり問題。ただし、ログに出そうと思うとlogger.info('msg...')みたいに書くことになるのでsend_messageできない。。
出力の多さはlog(DEBUG) > console(INFO) >= slackとしたい。つまり、slackはstreamhandlerと同じように出力したい。
mylog.pyを大規模にリファクタリング。SlackHandlerを作成し、send_messageをなくした。これによってslack通知がfile, streamと同じようにハンドリングできるように。さらにcreate_loggerまわりも刷新。configをimportしない方式に。
かなりlog周りの理解が深まり、フォーマットも良い感じになった。疎通も確認したので、commit。
次は学習部分を分解していく。Altgorのtrain()が理解できない。。。

# 11/22
mainは依存性をガチガチに書いてOK、それ以外は基本的に不可。具象クラスのインスタンス生成はFactory methodに閉じ込めることにする。
データをどこの階層まで陽に出すか。
Experimentでは陽に出さず、Transformer, TrainerあたりでStorageに保存・読み込みを都度行う方が疎結合になりそう。
ただしI/Oが多いことのオーバーヘッドと、追跡性の低さが問題。それなら基本はオンメモリで渡して行くほうがよいか。
基本はオンメモリ、inputがない場合はファイルからinしてメモリに載せる, 既にoutputがある場合はファイルからinしてメモリに載せる。
Oは再計算が不要になるよう永続化するために使う。
create_features:
メモリにあるならrun
メモリにないならファイルから読む
ファイルにもないなら異常終了
Configを疎結合にすることは諦める。Storage, ConfigはGlobalで持ってもよいかも。
もしくはimport configure文をif句の中に入れる。

# 11/20
config, logは密結合だが、未定義の状態でnotebookから呼び出しても問題ないように改修した。
logは標準pathなので問題ないが、configはimportする前にpathを追加する必要ある。
今後の運用として、notebook, testを実行する際はconfigが必ず依存モジュールになってしまう。。。
やはりconfigは外部から渡したほうがよいか。もしくは、static変数として始めに注入するのもあり。

# 11/19
やはり、基本はConfigをグローバルで実装する。
テスト時はConfigを渡して実行できるよう、オプショナル変数として渡しておく。
各モジュールのコンストラクタで、引数のconfigがあるか確認しあれば引数を使う。
NoteBookとテストケースを書きながら、どう実装すればやりやすいか考えながらやることになりそう。

# 11/18
configure.pyの実装。
- Configをシングルトンで実装。
- class EnvironmentConfigの廃止。
- class StorageConfig()の設定。
ConfigをGlobalにすると、main以外でimportした際に初期化済なのかわからず困る。。。
やはりConfigは引数として渡す（DIする）のが正解。
そうすると、早速mylogの実装で詰まった。複数段メソッドを呼んだ後にconfigを参照したい箇所があり、そこまで引数を伝播させるのか？それともGlobalから持ってくるのか？どっちがいいのか。引数が長いとトレースも大変になってしまう。また、timerはversionが必要だが、今は引数をとっていない。。
一旦、runtimeについてはglobal変数でokということにする。次は現在の実装で動くかを試す。

# 11/17
インスタンスは全て最初に生成してしまえばよいだろのか。mainで生成するインスタンスと、そうでないものの切り分けとは？
Factoryで生成するインスタンスはmainでは生成しないので、少し混乱している。
Transformer, Trainer, ModelAPIはインスタンスをmainで生成してExperimentに渡す（コンストラクタで依存性の注入）？それともConfigで指定されたクラスで生成する？どっちがよいのだろうか。。。

回答：
mainから注入する場合は、依存性がわかりやすいがmainに依存クラスをハードコードすることになるので変更には比較的弱い。また、表記が冗長になる。
Configから注入する場合は、configにクラスを指定すれば注入元を変えられるのでお手軽だが、あまり一般的でない。変更が頻繁に発生する場合はFactory Methodを使えばよいのだ。
Transformer, Trainer, ModelAPIクラスは頻繁に入れ替えることを想定していない。従って、main()で生成しExperimentへ渡すことでDIすればよい。ただし、はじめからインスタンスがずっと存在し続けるのでイマイチかも。

## シングルトンの利用
Configはシングルトンで実装したほうが良さそう。以下のスレッドセーフ版を使う。
https://blanktar.jp/blog/2016/07/python-singleton.html

# 11/16
クラスの依存関係を明らかにし、モジュールの依存をlayerに落とし込む。
テストがしづらいのは、依存するインスタンスの生成をインスタンス内でやっているから。ファクトリメソッドを使うことで、インスタンスの生成を別に任せることができオブジェクト間の結合度が下がる。DIを使って、他の具象モジュールのimportをなくそう。

## オブジェクト指向の原則
- 上位のモジュールは下位のモジュールに依存してはならない。どちらのモジュールも「抽象」に依存すべきである
- 「抽象」は実装の詳細に依存してはならない。実装の詳細が「抽象」に依存すべきである

クラス図の矢印の使い分けについては、以下がわかりやすかった。
https://qrunch.net/@morichan/entries/3n3Rsvp6njvRJP7l

クラス設計については、以下。包含と継承の使い方など。
https://thinkit.co.jp/article/13112

綺麗な設計（同列or下位モジュールからの依存がない）でないと、テストコードは書けない。
plantUMLでかなり書けるようになった。また、抽象に依存した設計を作れたのでこれになるようリファクタリングしていく。
Experimentが手続き的なのが気になる。。。
Transfromer, Trainer, ModelAPIをAbstractにするとFactoryが必要になる？どうやってExperimentにインスタンスをもらうのかわからない。。。

# 11/15
設計の見直し。ドメインモデル貧血症、レイヤ相互依存が発生していないか？また、現時点だと依存性の注入ができていない。Transformer生成時に、configを渡すなど依存性を注入しておく必要がある。
上位のレイヤから下位のレイヤに依存(import)するのは問題ない。が、下位から上位に依存するのは問題。下位に上位の値を渡すには、コンストラクタなどで渡すべき。これを修正していく。その後train周りの実装。また、設定ファイルをjsonかyamlに切り替える？そうすれば、python以外からも参照可能となる。

# 11/13
特徴量生成・管理は以下のコードを参考にしている。
https://amalog.hateblo.jp/entry/kaggle-feature-management
デバッグのためにnotebookから個々のモジュールを呼び出して実行したいのだが、他のモジュールへの依存が密のため単体で実行できない。。
特に実行時引数がめんどくさい。get_optionsにまとめるのではなく、各モジュールでget_optionを定義するようにしたほうがよいのか？
抽象クラスのメソッドを引き継いでいると、ログ上のクラス名が抽象メソッドになってしまうのでなんとかしたい。
一旦Raw, altgorのfeature作成は動くようになった。クラス変数をメソッドから編集する場合はself.x = ~でアクセスする必要があり、x = ~で代入しているとエラーにならず空のオブジェクトになってしまうことに注意。
次はtrain周りを実装する。

# 11/11
transfromerを実装していく。
Storageについて気づいたこと：論理名とマシン、パス、物理名を紐付ける必要がある。
今はconfig_0000.pyに全て書いているが、もっとpythonで読み書きしやすいフォーマットにしないと自動生成したファイル名がstorageに追加されない。
もう少しaltgor.pyを分割した方が良さそう。次は一旦この状態で動作確認。
それか、これ以上分割せずに特徴量のセット単位で特徴量生成class(Feature)を作るか。この場合、特徴量生成の制御を設定ファイル+mainではなくスクリプトで行い、設定ファイルは特徴量の指定をすればよい。この方が楽なので、これにする。
あと、ファイル名の指定は何かしらうまい方法を見つける必要がありそう。
特にクラス名から自動生成されるファイル名を手で入れるのは骨なので、先行のクラスを指定してそこからアウトプット名を推測し、入力のfilenameとするなど。
あとはカテゴリエンコードなどは設定ファイルに書くか、コードに書くかが悩ましい。

# 11/10
Experiment.run()から呼ぶ関数を実装する。
まずはdatasetからtest, trainをloadする箇所。
Dataset, Storageの違いで混乱している。。。一旦storageなしで実装し、必要だったらstorageを実装する。
Datasetのclass名から、ファイル名が一意に定まるように作ればclass内にハードコードが必要なくなる？
業務要件がわかっていないので設計できない。。。
めんどくさいのでDataset, Storageを使わないことに。
以下のFeature生成用スクリプトがイケてる（存在するFeatureをskip）ので、そのまま使ってみるとかなりうまく動いた！
特徴量の名前がclass名から自動的に決まるのもイケてる。
あとは、Featureフォルダ上のファイルのハードコードをなくすためにStorageクラスを活用できるかも？
https://amalog.hateblo.jp/entry/kaggle-feature-management

# 11/9
StackTraceをlog, Slackに書き出せるようにした。
Slackへのメッセージを絵文字を使っていい感じにした。

# 11/8
pathなどの環境設定は、pythonを走らせる前に実行しておいた方がよいかも。

# 11/5
Configのネーミングに課題。モジュール名をconfiguratorにするとimport errorが出ている。
c.*みたいな名前にした。
modelapi, trainerでimportするmodelは、どうやって切り替えるか。動的モジュールを使う？それとも、毎回import文を書き換える？

# 11/3
アーキテクチャの見直し。#5は中止し、TIS Kuboに合わせるためのfeatureブランチに注力することに。
configの扱いが難しい。
基本的にpythonで記述し、configはインスタンス単位で分けた設定を保持。trainer, resourceなど。
インスタンス生成時にはインスタンスに応じたconfig.trainerなどをもらうことで設定がされる。
実行時にはconfigを指定する。0000とするとsrc/config/0000.pyが読み込まれ、そこから派生してtrain, resourceなどを読み込む。
実行時に指定されるものと、設定ファイルで指定されるものがある。デフォルト値は設定しておき、optionで上書きできるようにしておく。

```
- XXXX.py
  - VERSION -> get_optionで取得
  - EnvironmentConfig -> 環境変数の設定。rootdir, path追加など。
  - RuntimeConfig -> debugmode
  - LogConfig
  - DatasetConfig
  - ExperimentConfig
    - TransformerConfig
    - TrainerConfig
      - ModelConfig
    - ModelAPIConfig
      - ModelConfig
```

# 11/2
現状の課題を再整理。
- #4 テストコードの作成/CI化 -> まだテストするほど複雑な機能がない&テストの方法を考える必要あり。
- #5 依存解決システムの再構築(Luigiをやめる？)
- #6 Model, ModelAPI, Trainerへの分割
- #7 save_logをslackとconfigとに分ける

順番としては
 #7はいつでもできる。
 #5,#6の前にアーキテクチャの見直しが必要だが、実装がわからないのにアーキテクチャを作っても仕方ない感じはある。
 #4は一旦学習を回してみて、必要となるテストを見分ける必要あり。

アーキテクチャの見直し。plantUMLでシーケンス図を書いてみて整理。
本WikiのSequence chartを参照。
現状
```
@startuml
main -> Pipeline : run
Pipeline -> luigi : run

luigi -> TaskGetRawData: run
TaskGetRawData -> TaskGetRawData: get_raw_data
TaskGetRawData -> luigi

luigi -> TaskPickleRawData : run
TaskPickleRawData -> TaskPickleRawData : pickle_raw_data
TaskPickleRawData -> luigi

luigi -> TaskTrain : run
TaskTrain -> TaskTrain : model.train
TaskTrain -> luigi

luigi -> Pipeline

Pipeline -> main
@enduml
```


# 10/29
依存解決の方法は、3つある気がする。恐らく1. >2. >3. の順で実装しやすい。
1. 実行時に解決する
2. 実行前に解決する（inputから追う）
3. 実行前に解決する（outputから逆算）

1. は実行前に依存タスクを把握する必要がないので、何が呼ばれるか洗い出すのが難しいオブジェクト指向型のアーキテクチャに向いている。また、タスク本体にその依存タスクを記載する必要がない。input, output, runだけ実装すればよいのでタスクの定義をより疎結合にし普通のpythonスクリプトとして書ける。ただし、実行時は各タスクを呼んで、タスク内で実行要否の判定メソッドを呼ぶ。不要ならスキップ、のようにする。
2. は実行前に依存タスクを洗い出すことができるが、1., 3. と比べてあまりメリットがない。
3. は実行前に依存タスクを洗い出すことができるのに加えて、outputから逆算して不要なタスクは実行する必要がない。理想的だが後ろのタスクが前のどのタスクに依存しているのかを明記する必要あり。1. ほどの自由度がない。

Luigiは3. の考え方に基づいているが、TIS KuboのTrainer, Model, ModelAPIの概念は1. に近い。これが最近Pipelineの実装方法に悩んでいた原因だと気づいた。無理にoutputから逆算せず、素直に先頭から実行して不要なタスクはタスク実行時に判定、SKIPすればよい。
つまりこんな感じで呼ぶ。
が、これだとオンメモリの処理がSKIPされない。どうするか。→結局、オンメモリの処理は最初から流すしかないが、仕方ない。
```python:main.py
transformer = Transformer()
transformer.append_train(X_train, y_train)
transformer.append_test(X_test, y_test)
transformer.join_train_test()
transformer.clean_data()
transformer.extract_feature()

model = Model.get_model(config.model)
trainer = Trainer.get_trainer(model)
model_trained = trainer.train()

prediction = ModelAPI(model_trained).predict()
prediction.dump() -> isDone
model_trained.dump() -> isDone
```

# 10/28
preprocessを分割して、pipeline化することは難しいので諦める。
やはりジョブフローと、ジョブ定義の分割が必要。
ここをきちんと設計しないといけない。
また、パイプラインはTrainer, Model, ModelAPIなどのController的なインスタンスとの兼ね合いを考慮する必要ある。
パイプからControllerを呼ぶような設計になってしまう。
Controllerインスタンスから、スポットでパイプを呼びたい。
Trainer.train() -> train.pipe.run()されるかんじ。
というか、別にパイプでなくてもよい。自分のユースケースとしては前の処理が終わっていなければ実行する、がやりたいだけ。
タスク完了チェック、みたいのをいれるだけでよいかも。。
パイプ=実行開始時にすべてのタスクを洗い出すモデル。かなり高度な気がする。
それよりも早くコンペに参加しないといけない。#5は中止してブランチ削除。

```python:
tasks = Controller.BuildTasks
tasks.run()

class Task():
    def __init__():
        if __isDone__ == True: # 再ラン不要
            return
       
    def run():

    def __isDone__():
       if __isStatusFinished__() == False or
          __existsOutput__ == False or
          __outputLaterThanSrc__ == True:
           return False

    def output():
       return list
```

# 10/27
以下は実装せず。
## ジョブ設計
- 依存ジョブツリーの生成
- 実行対象の洗い出し
- ジョブの実行

### ジョブツリー生成
Goalに指定されたジョブからrequire()をさかのぼり、Goal達成に必要なジョブを洗い出す。
ジョブは上流ジョブのListをrequire()として持っているので、これをたどる。
require()がNoneならこれをStartジョブとする。
Startは複数存在し得る。
```
A-B-C-D
 \
E-F-G-H
```
HをGoalにするとツリーは以下。
```
A-B
   \
E-F-G-H
```
StartはA,Eになる。

### 実行対象の洗い出し
ジョブツリーのStartから、各ジョブについて実行が必要かチェックしていく。
各ジョブは最終実行時のステータスfinel_exe_status、最後の正常終了日時normalend_datetime, ソース更新日時src_datetime, 出力日時を検査される。
再実行が不要な場合：
- 前回正常終了しており、かつソース更新日時より新しい。
  - 出力がファイルの場合は、存在しており、かつソース更新日時より新しい。
  - 出力がメモリの場合は、必ず再実行。
再実行が必要な場合：それ以外。
- 前回正常終了しているが、ソースが更新された場合
- 前回正常終了していない場合
  - 初回実行
  - 異常終了

```python:
def need_re_run():
    if final_exe_status = True && normalend_datetime >= src_datetime:
        return False
    else:
        return True
```

# 10/23
lightgbmの学習記録evals_resultの形について、pprint.pprint(evals_result)を使って調査。
evals_resultの中身：
```
{'training': defaultdict(<class 'list'>,
                         {'auc': [0.8921092572808826,
                                  0.8929781396509698,
                                  0.9033285650625968]}),
 'valid_1': defaultdict(<class 'list'>,
                        {'auc': [0.7920555475815402,
                                 0.7939452415506447,
                                 0.8130335576098981[})
}
```
以下のように抽出すると、listに値が格納される。
```
train_metric = evals_result['training']['auc']  # train's auc as dict
[0.8921092572808826,
 0.8929781396509698,
 0.9033285650625968]
# valid1_metricも同じ
```
これをiterableとしてlogに出せばよい。
配列をzip, enumerateで回せるようになった。また、両方を同時に使って2つの配列の要素とindexを同時に取得することもできる。
https://note.nkmk.me/python-for-enumerate-zip/
これで学習履歴がlogに出せるようになった！tsvはcsvと比較してフォーマットが整って見えること、カンマを考慮しなくてよいことが強み。
lgb_oofの出力をやめて、#3をPRしてクローズ。
#8-run-from-makeを開始。1行修正して完了。PRしてクローズ。

# 10/22
#9の実装。
project.rootdirの設定ミス。誤ったディレクトリを指定しており、luigiで依存関係の解決ができないと悩んでいたら30分くらい無駄にした。
project.rootdirは自動で取得する設定にしたほうがよいかもしれない。
Directoryの切り方も悩む。feature raw, processed, model raw, processed, logなど。今のところ、data/にはfeature系を入れているが。
#9のhotfixをしたところ、誤ってmasterブランチで作業していた。そのままpushしてしまったため、以下で履歴を修正するインシデントがあった。ちゃんと作業ブランチを確認していかないと。
```git reset --hard HEAD^```
```git push -f origin master```
無事初の#9-hotfixが完了し、masterと#3のブランチにPRしmergeできた。
#3でloggingについて勉強。save_log.pyが何をしているのか、わかるようになった。
loggerについてはよい使い方、悪い使い方を知って置く必要あり。

悪い例：
```python:
# globalなloggingから読んでいるので、ログレベルを変更すると前モジュールのログレベルが変わってしまうらしい。
import logging
logger = logging.getLogger('log1')
logger.info('hoge')
```
良い例：
```python:
# 予め、専用のloggerをgetLogger('log1')などで作っておく。
# そうすれば、log1は個別に出力の制御ができる。
from logger import getLogger
logger1 = getLogger.('log1')
```

学習過程の記録方法
https://blog.amedama.jp/entry/2019/01/29/235642
https://amalog.hateblo.jp/entry/lightgbm-logging-callback
trainのlog出力で詰まった。原因はどんなデータが出るかわかっていない&辞書型の理解があいまいなこと。
次はmodel.pyを開き、まずはevals_resultの中身の型を調べる。
加えて、callback_apiとは何かも知りたい。

# 10/21
issue#8を起票。#3のブランチを作成。
git clone直後、テスト代わりにdebug modeでrun. 
バグ発覚。data/以下のディレクトリが存在しないため異常終了する。issue#9としてhotfixブランチを切り実装。

# 10/20
以下を参考に、リポジトリを分割した。
https://www.t3nro.net/2018/02/splitting-git-repository/
不要なyota-p/kaggleは削除した。
元のリポジトリ全体と、プロジェクト毎でそれぞれ.gitignoreを持っているのだがプロジェクト側の.gitignoreの設定が不完全だった。.slack_tokenをpushしてしまったため、自動で無効化された。publicリポジトリにpushする場合、自分が何をアップロードしようとしているのかわかった上でpushする必要がある。また、pushが良くなかった。今後はプルリクを投げて自分でコードレビューを行うようにする。
実験の始め方のworkflowについて、モデル・特徴量設定→make configで設定ファイルをチェック・自動生成→make runで実験番号採番、設定書き出し、実験実行はどうか？
GitHubにIssueを5つ作成。
優先順位を決め、順番にこなしていく。
issueを書いていると、自分がやろうとしているタスクがrefactoring系ばかりなことに気づいた。このままだと機械学習の本質に迫れない。納得いくわけではないが、Refactoring系は別Projectにまとめてほそぼそとやっていく。CompetitionのProjectに軸足を移す。 
日記をGitHub Wikiに移してみた。これまではMacのメモに色々と書いていたが、開発管理はGitHub、知見の共有はQiitaで行っていく。
次はissue#3の開発を行う。

# 10/19
GCPでDocker環境構築を再現。Qiitaの記事を更新して投稿した。
kaggle-devリポジトリを更新。tmuxやemacsについてもスクリプトで自動設定できるようにした。
kaggle-baseリポジトリはDockerのリポジトリだったが、自分でDockerFileを書かなくても環境構築できるのでリポジトリを削除した。
kaggle_Malwareは削除した。

# 10/18
TODO, ISSUEをメモで管理していたが、GitHub Issuesへ移行していくことに決めた。現状10個くらいをメモで管理していたので、メモがスッキリ。ただし、基本的にmasterに対するissueを記述するべきだと思う。また、コンペ毎にリポジトリを分けた方がよいかもしれない。ひとまず、lightgbm-implementのブランチはmasterにマージした。幸いGitHubはプライベートリポジトリを無制限に作れるようになったので、複数コンペに参加する場合も問題ない。コンペ中はプライベート、コンペ後はパブリックにすることでkaggleのレギュレーションに従いつつポートフォリオを公開できる。
環境まわりでやること: 
いらないリポジトリを削除する
テーマ毎にリポジトリを分ける
https://help.github.com/ja/articles/splitting-a-subfolder-out-into-a-new-repository
Docker環境構築手順をまとめ直す

# 10/16
既に実行済のlogがある場合は、上書きしてもよいか聞く制御が合ったほうが安全。
model, modelapi, trainerの実装を分離する。
modelのsaveが必要。まずはoutputとして何を求めるか、洗い出し。
出力イメージ: 
log/main/0000.log train以外のログ。エラー発生時に見る。
log/train/0000.log trainのログ。学習状況の可視化で見る。今は出せていない。
data/processed/submission.csv
features/ フォルダ作る？それともdataに入れる？modelと同様別フォルダの方が良い気がする。
models/ 学習済みモデル

# 10/15
本番データで流した(0000)。

# 10/14
上記解決。output()を定義するときに、
return luigi.LocalTarget(list)
としていたため。LocalTargetは1つのみ指定すること。複数指定する場合は、
for file in out_files:
	yield luigi.LocalTarget(file)
とする。
開発用データセットと本番用データの分け方を再考。ディレクトリを分ける？名前を分ける？分けずにいく？→分けずに行く。mode.DEBUGでモード指定、モード変更時には再度流す。開発と本番は違うマシンにする予定なので、問題ないかと思う。
実装は汚いが、とりあえずlightgbmが動くようにはなった。
Trainer, Model, ModelAPI, Experiment, StorageあたりをTISの資料に従って作成していく。
luigiの実装でハマった。preprocessより前のタスクを実行してくれない。
依存性が見えていないよう。やはり、run, output, requireを1クラスに書かないと行けないよう・・・仕方ないので書くことに。
pipelineクラスから処理を呼ぶ形。pipelineから呼ぶmethodはできるだけ変更されたくないので、汎用性の高い形で書く。outputに指定するファイルもどっかからパラメータで取得したほうがよいかもしれない。
Task*()クラスの定義をpipeline側にまとめたことで、script側はわかりやすくなったのでよしとする。
長年の懸案だったgetrawdataは、apiを呼ぶのではなくos.systemからコマンドを打つようにしたらあっさり実装できた。
これで、データダウンロード〜lightgbmで実行までを1つのpipelineとして実装できた！
次はmodel, modelapi, trainerの分離と特徴量生成部をブラッシュアップし、単体テストの実装、設定ファイルのブラッシュアップ、モデル・特徴選択部の実装、save_logをリファクタリングし、Resourceクラスを作成したい。あと、Tensorboardで可視化も。

# 10/13
gokartというライブラリを見つけた。
https://www.m3tech.blog/entry/2019/09/30/120229
luigiと違って、上流の依存タスクの洗い出しができる。
・・・と、思ったのだがluigi.complete()でも同じことができそう。
completeに、タスク完了に必要な状態を定義しておける。
luigiの書き方は冗長な気がしてきた。scikit-learnみたいに、1タスクを1行で書けるようにしたい。
開発用データセットと本番用データセットの場所をどう分離すべきか。→*.csvを*_10p.csvなど。
Luigiの使い方にハマってしまった。
Traceback (most recent call last):
  File "/opt/conda/lib/python3.6/site-packages/luigi/worker.py", line 184, in run
    raise RuntimeError('Unfulfilled %s at run time: %s' % (deps, ', '.join(missing)))
RuntimeError: Unfulfilled dependency at run time: GetRawData__99914b932b

# 10/11
class Preprocess(AbstractTask)を実装していたのだが...
設計を見直したほうがいいかも。
Transformer, Model, ModelAPI型にする？
オブジェクト型にしたほうがよいのか。一回、TIS 2018を読み直す。
基本的にoutputを指定すればrequiresを元に自動的にpipelineができてほしい。
調べてみると、sklearnにPipeline()というオブジェクトがあるらしい・・・！
そもそも、sklearnやtfの使い方がわかっていないのに設計はできないのでは...

# 10/10
名前の重複についてはpipeline上でしか現れてこないので、一旦放置する。
TaskGetRawDataImplを別ファイル出しした。
TaskGetRawDataだけのpipelineでpython main.py 0000 -nsが動くようになった。
設定ファイルの渡され方がよくわかっていない。
色々課題が出てくるので、Issue List, Todo Listを作ったほうがよさそう。
次は他のTaskを実装し、pipelineにつなぐ。

# 10/8
luigiWrapperをリネーム。AbstractTaskにした。
Taskクラスを個別に実装し、Pipelineで依存性のみ記述するようリファクタリングしているが、名前がclass TaskGetRawData(TaskGetRawDataImpl.TaskGetRawDataImpl):のようになってしまい美しくない。

# 10/7
luigiWrapperをいい感じにする
4日間が空いたため、ソースコード全体が把握できなくなってきた。
どのコードが動いて、どのコードが動かないかを明らかにしたい。
pipelineでLGBMが動くようになったら、テストを実装する。

# 9/22
pipeline.py
luigiWrapper.py #ファイル名着け直す
preprocess.py
次回は↑を開く
