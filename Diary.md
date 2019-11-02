# Diary
メモ程度の開発日記。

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

モジュールの基本的なAPI設計: TIS Kubo 2018を参考にして、シーケンス図を起こす。
## Dataset
- constructor: 接続先のファイルをStorageから取得する
- load: 学習データ(データ/ラベル)を取得する
- batch_iter: 学習データを指定されたバッチサイズごとに取得するジェネレーター - describe: 基本統計量を出力する(表形式のデータなら、pandasに入れると楽)

## Transformer
- scikit-learnのBaseEstimator/TransformerMixinを継承して作成することを推奨
(save/loadが楽になるほか、Pipelineで処理できるようになる)
- fit: パラメーターの調整を行う
- transform: 変換を実施する
- inverse_transform: 逆変換を行う

## Trainer
- constructor: 学習させるモデル、学習に使用するパラメーターを受け取る・宣言す る(メンバ変数として必要なもの)。
- calc_loss: 最適化の対象となる誤差の計算プロセスを定義する
- set_updater(compile): calc_lossの最適化プロセスを定義する(lossが複雑でない場
合、calc_lossとまとめる場合も多い)
- train: 学習に使用するDatasetを受け取り、batch_iterから取得したデータを Transformerで前処理しcalc_lossの値をupdaterで更新する
- (report): 学習の進捗を記録するが、実務上はTensorBoardに書き込むことが多い。 保存先はtrainメソッド実行時に指定する。

## Model
- constructor: modelの構築を行う
- (forward): modelの伝搬プロセスを定義する(KerasのSequentialのように、定義= 伝搬になる場合も多いため、明示的にメソッドを設けるかは場合による)
- predict: modelによる予測を行う

## ModelAPI
- constructor: Storageから、必要な静的ファイルのパスを取得し内容を変数内(メモ リ)に展開する
- predict: 配列などの一般的な変数からモデルによる予測を行う。

## Experiment
- constructor: Trainerインスタンスを生成する。 
- run: Trainer.trainを実行する。

## Storage
- constructor: local/globalの指定を行う(global=クラウドストレージに接続)
- experiment_path: overwriteするか否かとExperimentの型を受け取り、実験結果 の保存先を返す
- stage: Experimentの型を受け取り、実験で作成されたモデルファイルをステージ ングフォルダにコピーする
- deploy: stageされたファイルを、新しいバージョンのモデルとしてデプロイする。 バージョンが指定され、force=Trueの場合、上書きを行う(force=Falseの場合既存 のバージョンがあったら例外を投げる)。
- path: クラスの型とバージョンを引数に、各種ファイルの保存先を返す


![シーケンス図](http://www.plantuml.com/plantuml/png/pP9DJWCn38NtFiLSW0kmG4M2HHT8IC01hCP0fFn4ZgU2s-DqC1EKCcBPpKJs-zxa9Swk2hBCCS1B9PwkRgQ8FW4Un1zHQAcWVPjs_r68VQGaq_N4yyfr2a17gUSE1IirGyZem1pM1p10sIV9Z6-aR45v1sEj3qmoSrh4rJViOPomvdOdROZrp9ZgQ-P8h3QnQjsp0m2wOiEyZoLienMFzBzqgjdFktcO0624mW_PKHZGfGsdxq2rf2Rrrrv5r-7Upv6EIiYVtsUn8yN6_Iekw3KK9dUPZs4Zd0tkzd6lZaRvWwovJ8CVo0n_qWjwXjF0DZjh-Pp6ZbseBJjARexX2m00)

```
@startuml
User -> main
activate main
main -> logger_main
activate logger_main
main -> logger_train
activate logger_train

main -> Experiment : run
activate Experiment

Experiment -> Dataset : load
activate Dataset

Dataset -> Storage : path
activate Storage
return path

Dataset -> Dataset : load

return traindataset

Experiment -> Transformer : transform
activate Transformer

Transformer -> Transformer : transformImpl
Transformer -> Transformer : save
return traindataset

Experiment -> Trainer : train
activate Trainer

Trainer -> Model : train
activate Model
Model -> Model : trainImpl
Model -> Storage : stage
activate Storage
Model -> Storage : deploy
return
return model
return model

Experiment -> Dataset : load
activate Dataset

Dataset -> Storage : path
activate Storage
return path

Dataset -> Dataset : load

return preddataset

Experiment -> Transformer : transform
activate Transformer

Transformer -> Transformer : transformImpl
Transformer -> Transformer : save
return preddataset

Experiment -> ModelAPI : predict
activate ModelAPI
ModelAPI -> Model : predict
activate Model
Model -> Model : predictImpl
return prediction
return prediction

return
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
