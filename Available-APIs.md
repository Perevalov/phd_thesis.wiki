# Port Selection Convention

* `41001-41019` -- Web UIs
* `41020-41039` -- Backend Services
* `41040-41049` -- Directory Listings
* `41050-41059` -- DBMSs
* `41060-41069` -- Qanary Components
* `41080-41089` -- Tensorflow Serving Models

## SMART 2021 Prediction API

* https://webengineering.ins.hs-anhalt.de:41024/docs

## GSoC Jayesh

* RDF-Viz: https://webengineering.ins.hs-anhalt.de:41022 (try with path /visualize/example)
* Chatbot: https://webengineering.ins.hs-anhalt.de:41023 (POST /webhook)
* UI: https://webengineering.ins.hs-anhalt.de:41019

## QA systems Wrapper

Host `docker10` Port `41021`

## TeBaQA

`curl -X POST https://tebaqa.demos.dice-research.org/qa-simple --data "query=Where was Angela Merkel born?&lang=en"`

## DeepPavlov Server

Host `docker11`
Port `41120`

## Postgres

Host `docker10`

Port `41050`

## Elasticsearch

Port `41051` / `9400`

## Web Engineering Demo Platform

Deployed on `docker10`

The link: http://webengineering.ins.hs-anhalt.de:41009

## Answer Type Classifier

Deployed on `docker10`

OpenAPI: [http://webengineering.ins.hs-anhalt.de:41066/apidocs/](http://webengineering.ins.hs-anhalt.de:41066/apidocs/)
OpenAPI: http://webengineering.ins.hs-anhalt.de:41020/docs/

## Answer Validation Classifier

Deployed on `docker10`

OpenAPI: [http://webengineering.ins.hs-anhalt.de:41003/docs](http://webengineering.ins.hs-anhalt.de:41003/docs)

## LinguaF 

Deployed on `docker10`

OpenAPI: [http://webengineering.ins.hs-anhalt.de:41008/docs](http://webengineering.ins.hs-anhalt.de:41008/docs)

## MLflow

Deployed on `docker10`

Access: [http://webengineering.ins.hs-anhalt.de:41004](http://webengineering.ins.hs-anhalt.de:41004/)

## RuSpot NEL tool

Deployed on `docker10`

Documentation here: [http://webengineering.ins.hs-anhalt.de:41001/apidocs/](http://webengineering.ins.hs-anhalt.de:41001/apidocs/)

# Internal tools
## RuBQ KGQA Baseline

localhost:9998

## code-server

localhost:9090

## jupyter-notebook

localhost:8080

## gAnswer

localhost:9999

`curl -G "http://localhost:9999/gSolve/" --data-urlencode 'data={"question":"Where was Barack Obama born"}'`

## elasticsearch

localhost:9400 | 41051

## mongodb

localhost:41052

