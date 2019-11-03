# Reference: TIS Kubo 2018

## Sequence chart

![Sequence chart](http://www.plantuml.com/plantuml/png/pP9DJWCn38NtFiLSW0kmG4M2HHT8IC01hCP0fFn4ZgU2s-DqC1EKCcBPpKJs-zxa9Swk2hBCCS1B9PwkRgQ8FW4Un1zHQAcWVPjs_r68VQGaq_N4yyfr2a17gUSE1IirGyZem1pM1p10sIV9Z6-aR45v1sEj3qmoSrh4rJViOPomvdOdROZrp9ZgQ-P8h3QnQjsp0m2wOiEyZoLienMFzBzqgjdFktcO0624mW_PKHZGfGsdxq2rf2Rrrrv5r-7Upv6EIiYVtsUn8yN6_Iekw3KK9dUPZs4Zd0tkzd6lZaRvWwovJ8CVo0n_qWjwXjF0DZjh-Pp6ZbseBJjARexX2m00)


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
