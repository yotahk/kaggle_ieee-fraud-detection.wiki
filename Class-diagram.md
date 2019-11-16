Reference: TIS Kubo 2018

# クラス図
![Class diagram](https://www.plantuml.com/plantuml/svg/bLHDJyCm3BtxL-G673Rjyp8Xj0an2Ma83jodqBfLf3QfaXGnmVuxJPUaMReoqLFYPx_twjfTAqsbhii2uAQW1vGhCe6RaZ9-U-T3KqWAgXHvhJGJ7BZGI0hCzAg5fm3qGsb94qrEUHjxVHGyOpdOwft81pEVlYgKh4IklUZCbbcII7JcMBlARo3D8slZ_EXfvaEIxv9obGbPeYIdKkqYBK4aE1_qtX0n7f8mws0W_qMaM6pUdcr19J5bYJuplR0lzq-F2-ZghAMZ2mMgdSxIWbkakfQuRTm9UR1IEUfzTW8kYIq7Nz2oMPf4DbTqJAgXwZwJEIdwYVPe5Dl-xJKgROE5eAazChMZ0MBIgSnhy_5L48kaScnQ4LdmRRdcrVJgwkFxEG6pEMGqUd2xuk_HJlYusOfUqiLrE6SWzp_ZiLkEVjq93dW2A5GA9koF53DCGx0Rh61uBwrOwoTKYzV79RHQlLrfqPvKYbX1g6ACdGypHBCTMhSGE0i6QpN0wtQXMCQFpehK2XN4qzywTWgmHfwQl-ml)

```
@startuml

'layer: 0
'main()

'layer:1
class Option
note left:layer1

abstract class AbstractConfig

class Log

abstract class AbstractExperiment

'layer:2
class Config
note left:layer2

class Experiment{
    run()
}

'layer:3
abstract class AbstractTransformer {
    transform()
}
note left:layer3

abstract class AbstractTrainer {
    train()
}

abstract class AbstractModelAPI {
    predict()
}

'layer:4
class Transformer {
    transform()
}
note left:layer4

class Trainer {
}

class ModelAPI {
}

'layer:5
class FeatureFactory {
    get_feature()
}
note left:layer5

abstract class AbstractFeature {
    create_features()
    run()
    save()
    get_train_test()
    load()
    isLatest()
    get_arguments()
    get_features()
    generate_features()
}

class Feature {
    create_features()
}

''''''''''''''''''''''''''''''''''

'layer:0
main --> Option
main --> AbstractConfig
main --> Log
main --> AbstractExperiment

'layer:2
AbstractConfig <|.. Config
AbstractExperiment <|.. Experiment
Experiment --> AbstractTransformer
Experiment --> AbstractTrainer
Experiment --> AbstractModelAPI

'layer:4
AbstractTransformer <|.. Transformer
AbstractTrainer <|.. Trainer
AbstractModelAPI <|.. ModelAPI

'layer:deep
Transformer --> FeatureFactory
FeatureFactory --> AbstractFeature
Trainer --> Model
ModelAPI --> Model
Transformer -->  Feature : uses
AbstractFeature <|.. Feature

@enduml
```

## Dataset
- constructor: 接続先のファイルをStorageから取得する
- load: 学習データ(データ/ラベル)を取得する
- batch_iter: 学習データを指定されたバッチサイズごとに取得するジェネレーター - describe: 基本統計量を出力する(表形式のデータなら、pandasに入れると楽)

## Transformer
- scikit-learnのBaseEstimator/TransformerMixinを継承して作成することを推奨
(save/loadが楽になるほか、Pipelineで処理できるようになる)
- fit: パラメーターの調整を行う
- transform: 変換を実施する -> pipelineで構築。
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
