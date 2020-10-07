**Aim:** To make a multilingual ensemble QA system in order to improve QA quality.

**Hypothesis:** there are differences between QA systems caused by language features.

**New metric:** Multi-criteria target function -- to show the overall score of QA system from multiple points of view and to show how two (or more) systems combined together could correct mistakes of each other.

**Key Points:**
* Measure not only correct answers but also how the system deals with unanswerable questions (Spider Charts).
* NN based vs Rule-Based QA-system (Quality and Runtime comparison)
* Native language vs Machine translation (named entities)
* Language features: Russian is a synthetic and Fusional language (as German), while English is an Analytic language. Russian has many unique words. Russan also has non-fixed word order, which causes problems with language modeling (e.g. via n-grams). Additionally, Russian is written in Cyrillic letters.

**Future work:**
1. Named entity linking system for Russian
2. Linked data translation (to correctly translate named entities and measure translation quality)
3. Ensembling QA systems (3.1 Translating input data)

**Ensembling:** Bucket of models. A "bucket of models" is an ensemble technique in which a model selection algorithm is used to choose the best model for each problem. Model selection algorithm -- train a classifier based on systems' answers for Dev subset i.e. given question text get the most appropriate model and language. Use a predicted answer type as an additional feature.

Repository: [https://github.com/Perevalov/benchmarking_RuBQ](https://github.com/Perevalov/benchmarking_RuBQ)

Working document: [Google doc](https://docs.google.com/document/d/1mB200JwPivCfpdMo8sgWlvuc5FAoiNWb7c7erOB_5JI/edit)