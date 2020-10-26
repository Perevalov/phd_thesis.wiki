**Aim:** To make a comparison between 2 QA systems and 2 languages. Find if there are any differences and explain its' causes.

**Hypothesis:** the differences between QA systems are caused by language features.

**New metric:** Multi-criteria target function -- to show the overall score of QA system from multiple points of view and to show how two (or more) systems combined together could correct mistakes of each other.

**Key Points:**
* Measure not only correct answers but also how the system deals with unanswerable questions (Spider Charts).
* NN based vs Rule-Based QA-system (Quality and Runtime comparison)
* Native language vs Machine translation (named entities)
* Language features: Russian is a synthetic and Fusional language (as German), while English is an Analytic language. Russian has many unique words. Russan also has non-fixed word order, which causes problems with language modeling (e.g. via n-grams). Additionally, Russian is written in Cyrillic letters.

**Future work:**
1. Linked data translation (to correctly translate named entities and measure translation quality)
2. Named entity linking system for Russian
3. Ensembling QA systems (3.1 Translating input data)

**Ensembling:** Bucket of models. A "bucket of models" is an ensemble technique in which a model selection algorithm is used to choose the best model for each problem. Model selection algorithm -- train a classifier based on systems' answers for Dev subset i.e. given question text get the most appropriate model and language. Use a predicted answer type as an additional feature.

**Papers to cite:**
* [Are All Languages Equally Hard to Language-Model?](https://ryancotterell.github.io/papers/cotterell+alc.naacl18.pdf)
* [Flesh Reading ease for Russian](https://www.researchgate.net/publication/324583915_Assessment_of_reading_difficulty_levels_in_Russian_academic_texts_Approaches_and_metrics)
* [Dependency distance as complexity measure](http://www.paaljapan.org/conference2011/ProcNewest2011/pdf/poster/P-13.pdf)
* [Dependency distance as complexity measure 2](https://www.researchgate.net/publication/273459859_Dependency_Distance_as_a_Metric_of_Language_Comprehension_Difficulty)
* R. Flesch. How to write plain English: A book for lawyers and consumers. Harpercollins, 1979
* [Lexical Complexity: Type Token Ratio](https://www.birmingham.ac.uk/Documents/college-artslaw/cels/essays/languageteaching/DaxThomas2005a.pdf)
* Ure, J (1971). Lexical density and register differentiation. In G. Perren and J.L.M. Trim (eds), Applications of Linguistics, London: Cambridge University Press. 443-452.
* [Translation problem for ML QA](https://link.springer.com/chapter/10.1007/978-3-540-70939-8_43)
* [Combining 5-W QA systems](https://www.isca-speech.org/archive/archive_papers/interspeech_2009/papers/i09_2703.pdf)
* [Combining QA-systems via Answer Validation](https://link.springer.com/chapter/10.1007/978-3-540-78135-6_47)
* [Imporving QA for Reading Comprehension by Combining](https://www.aaai.org/Papers/Workshops/2005/WS-05-10/WS05-10-008.pdf)
* [Ricardo Usbeck](https://arxiv.org/pdf/1710.08634.pdf)
* [Cross-lingual QA](https://www.aclweb.org/anthology/W16-1403.pdf)
* [Machine Tranlation errors](https://arxiv.org/pdf/1912.05200.pdf)
* [Multi Domain Multi Lingual QA](https://www.aclweb.org/anthology/L18-1440.pdf)
* [Towards End-to-End Multilingual Question Answering](https://doi.org/10.1007/s10796-020-09996-1)

Repository: [https://github.com/Perevalov/benchmarking_RuBQ](https://github.com/Perevalov/benchmarking_RuBQ)

Working document: [Google doc](https://docs.google.com/document/d/1mB200JwPivCfpdMo8sgWlvuc5FAoiNWb7c7erOB_5JI/edit)