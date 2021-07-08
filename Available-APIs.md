## Port Selection Convention

* `41001-41019` -- Web UIs
* `41020-41039` -- Backend Services
* `41040-41049` -- Directory Listings
* `41050-41059` -- DBMSs
* `41080-41089` -- Tensorflow Serving Models


## Postgres

Host `docker10`

Port `41050`

TODO: change port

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

## gAnswer QA system

Deployed on `docker10`

Request example: `curl -G "http://docker10.ins.hs-anhalt.de:9999/gSolve/" --data-urlencode 'data={"question":"Where was Barack Obama born"}'`

## Ask Platypus QA system (UI only)

`https://askplatyp.us/`

## Internal tools

* `code-server` localhost:9090
* `jupyter-notebook` localhost:8080
* `gAnswer` localhost:9999
* `elasticsearch` localhost:9400