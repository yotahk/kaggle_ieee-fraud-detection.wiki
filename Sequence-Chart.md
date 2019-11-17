# Reference: TIS Kubo 2018

Factory method part is omitted. 

## Online Editor
https://plantuml-editor.kkeisuke.com

## Sequence chart

![Sequence chart](
https://www.plantuml.com/plantuml/svg/XPHDQyCm38Rl_XM-fOKkxEkqm-WOA_ImKTXs7gPHEaFi15ljndxzx2IkvRYbbn3hVIJvLHmlBGg3UzMmuhhaQorHYaR-0VkqOFZL8rT2QYQsA0y2OLWn__JQSwjhkUCFNCFFR1wf8HwvbzyEZ5IWCMUZ5laF8xIjMwFS5h848YOPKf-XlH39rxQ2vccppj6WHFOTMoDsaAEZSCQX1PnXhHOSZLwuaNLoVXeqU-sgCbRSbD4M8qWs2moh6NfZhWLOT2KevP9M871l_CPtW5_riFAjZWv6WWKoSTkqed8qqMB1hN6l46hQ58ibh3X0gcL6mlPP1TcsfeQIiT5SDxpRSlZA-U368z7pRZCX4aw1asg9oLZwE1lK55khZWYnkEepY8MX16sMJOLeYR6irl7q5dSbtnYev1OdDibvxWR0DJW6YOUeNhGxegdbl95izGdZj7VYxgtLxiDE4_eVhhWl-KfgQRydxlhxXgIGsu94n_k6HFgyyC_vguon9UZAttF_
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

ModelAPI -> Experiment : None

deactivate ModelAPI

'4. Finish
Experiment -> main
deactivate Experiment
deactivate Config
deactivate main
main -> User

@enduml
```
