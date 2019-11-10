# Reference: TIS Kubo 2018

## Online Editor
https://plantuml-editor.kkeisuke.com

## Sequence chart

![Sequence chart](https://plantuml-server.kkeisuke.app/svg/pPHBJiGm38RtFaKlm0LcWGO95hD0GWBMo9gO4YcFodL7S7lSj6dJ1oEMiwaK_v_hFxQLOol8qda7xornTNTVURG1y2psWaB3gV_qaejrJVon9ChW2XJU8uVen3vzDyJMKv3gK75NyBC2K52QyuY2BVK9BgAPCyOuG0QKVPN8M9Eo3ShNp8vnO9AEmo2MUQiQcKlkJQwpjFN66DhFo5uxUUZ9uJJNB020alux-UGRTnrjyKB_T6T3_davbr58ZXAXy7CqvBPe2iCWhgdaT9Bcjkk6QPitVTyX3JKk_entoLVogUJYS3lRq32Pcrs6A-PIynzUJdqVbB9dMSrODPYWOjBxz7OZHYuPBkneoCQm4yb3Fr8m-Xhz0W00.svg)


## Source for plantuml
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
