# Reference: TIS Kubo 2018

## Online Editor
https://plantuml-editor.kkeisuke.com

## Sequence chart

![Sequence chart](https://plantuml-server.kkeisuke.app/svg/lPJFIiD04CRlynHxiuA-G0zIGOKU144zoz1CDP3T3RFJgc_lP9EOQH93JrvAThxVn_obcoJ8Sl0Ll2PYTttZF9O1S2Vb4ONQ5pI_ZNR_LHENdeAujUE3uGO5m53gkKF1H8sXYbYiBXW_Bou7OoS3z9nQdYKolfDQQfIFWUtYm2G73greVQUfeEU4jVoYo-FSgBuNnf3saRsslsxOzhNAhYidbCIKQsW0QstAZfuU23KdZSTZ9B3OnBLZ_QItVHj8ooaI7kcaoRRSkT2qwJBq3TjzTqBkBHCAFyQ2gYcQmz2AOshhQoCD-zHhq_rD5Zf35bHNyRjhfU_8vvGdZyLh-zSpgvcA_ihEkx7ppkeFSnxn8chFOw6uFFpRfsqp1wNAdOnsh1hyGcRJy_Jq8Zek5spAqL0PmqoaN_g6Gg7_J3y0.svg)


## Source for plantuml
```
@startuml
User -> main
activate main

main -> Experiment : run
activate Experiment

Experiment -> Dataset : load('raw')
activate Dataset

Dataset -> Storage : path
activate Storage
return path

Dataset -> Dataset : load

return traindataset
  
Experiment -> Transformer : transform(train, test)
activate Transformer

Transformer -> SomeFeature : run
activate SomeFeature
SomeFeature -> SomeFeature : create_features
Transformer -> SomeFeature : save
return train, test
return train, test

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
