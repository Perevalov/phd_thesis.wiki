OKQB (O-CUBE) -- Open Knowledge graph Question answering Benchmark

A platform like GERBIL but improved.

UI usability issues:
* After starting an experiment a user has to reload the page (and lose all the fields) to run one more
* No "cache" for custom datasets and systems
* Structure of datasets is not clear
* No description for metric selection
* No multiple languages available
* Limit fields while a dataset selected (e.g. a dataset X has only `en` questions, thus the field lang should accept only `en`)

Functionality issues:
* POST request with non-JSON parameters should be changed to GET with path parameters
* QALD-JSON format should be improved
* Make a customizable delay for Queries while benchmarking
* Support unordered AND ordered answers
* Support QANARY calls (with configurable components) AND URL endpoint calls