# Reference: TIS Kubo 2018

Factory method part is omitted. 

## Online Editor
https://plantuml-editor.kkeisuke.com

## Sequence chart

![Sequence chart](
https://www.plantuml.com/plantuml/img/XLHDJyCm3BtdL-JMJHeLNoSEQ0WnQGVG9E2CejKTaPgqIho1-FKaRTCu3HENgV5xVlRpdAmj2eD7rR3YikHRBL6AHlu0UxTW-CKzLq9g9lOeJm9XE37_wx77LjVomE-uXg_5ChA6UEGzVNTWf0ADEJTYaVzcXBPrQvHh8KiWO98XzHcs1oBpkQsWUTXjSsf08lSLMoCEa5D7u8n32xZ0Mgqu6hro8-layc-YEMgdobXnLKPRZ52oMM0uBT0RSoN0efEWB9Uq0O57uni_07xKmycNcXoC31QOYTkc5PLZ4omAxetxXA1fKrgKiE84APOP2Usp2hAsveQIiPt9JHQZk2w7_puVvxWelOfhCKJ2RZYebfWCgu-p0KrfMzKH88ghFeCqDqZGOjci29ROpRIcdIvkIhupKCazpcoIBUy6WYim1Oc7YFvhTwIcblD2ijL_6AUrC-SKJAo_jDhjmbpDtr4IcovZSLloZTJIViwcqRzQ98EyEIGwlbeaqkU5c-iVHCRMe2l_Mlu2
)


## Source for plantuml
```
@startuml
'0. Initialize
User -> main
activate main

main -> Config : new()
activate Config

main -> Experiment : new()
activate Experiment

main -> Transformer : new()
activate Transformer

main -> Trainer : new()
activate Trainer

main -> ModelAPI : new()
activate ModelAPI

main -> Storage : new()
activate Storage

main -> Experiment : set(tfm, trn, mapi)
main -> Experiment : run()


'1. Transform
Experiment -> Transformer : transform(train, test)

Transformer -> Feature : get_feature()

activate Feature
Feature -> Storage : load()
Feature -> Feature : create_features()
Feature -> Storage : save()
Feature -> Transformer : train, test
deactivate Feature

Transformer -> Experiment : train, test
deactivate Transformer

'2. Train
Experiment -> Trainer : train()
Trainer -> Model : fit()

activate Model
Model -> Model : fitImpl
Model -> Trainer : model
deactivate Model

Trainer -> Storage : save()
Trainer -> Experiment : model
deactivate Trainer

'3. Predict
Experiment -> ModelAPI : predict()
ModelAPI -> Model : predict()

activate Model
Model -> Model : predictImpl
Model -> ModelAPI : prediction
deactivate Model

ModelAPI -> Storage : save()
ModelAPI -> Experiment : None

deactivate ModelAPI
deactivate Storage

'4. Finish
Experiment -> main
deactivate Experiment
deactivate Config
deactivate main
main -> User

@enduml
```
