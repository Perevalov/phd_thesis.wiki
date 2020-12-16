## ISWC 2020 SMART Augmentation Based Answer Type Prediction

Major issues: 
- Example of D3 is missing. How does the data look like after being annotated with named entities?
- In Table 2, weights are used to calculate the final score. However, the results of individual augmentation techniques are not reported; hence, it is not possible to evaluate the effectiveness of each augmentation techniques. 
- What combinations of weights are experimented to gain the optimal weight distribution is not clearly discussed. This is an important issue, as weighted scores are used to achieve the final score.
- I doubt about the effectiveness of the selected weights if we apply it on a new data or different test set since its selection methodology depends on the training data. 
- Proper error analysis and sample output are missing (even for the cases where the model fails).
 
Minor issues:
- Repetition of the fact that 95% of the answer types list has 5 elements in the introduction and dataset section.
- In experiment 4, used parameters could be written in-line in the paragraph
- Overall writing could be improved.

## ECIR 2021 Improving answer type classification quality through combined question answering datasets

### Review 1

In this work, the authors propose to improve the quality of answer type classification. The proposed method starts with understanding what the questions is asking. It then uses DBpedia ontology to extract top-level classes. The results show that the quality of answer type classification is strongly correlated to size of dataset and class distribution. The authors also generated four datasets of question classifications to enable follow up research.

        While the paper is self-contained, well-organized and easy to follow, I find that the novel contributions of this paper is vague. For example, is there any new methods proposed (rather than assembling/combining existing ones), or is there any new insights (the presented results are not surprising and are well-known in the literature) concluded from the analysis? Thus, I tend to make a recommendation to reject it.

        Other questions that can help authors further improve it:

        1. In Section 3.2, the authors say "not only train the classifier on each dataset individually but also ... create combinations". Thus, the number of the power set of non-empty element (which is 7 in the given example using a 3-element set) can increase exponentially with respect to the number of the original set (i.e., 2^n-1). Can this lead to computational difficulties if n becomes larger? In Section 5, the authors mention "there are 31 training sets", so I assume n=5 here (2^5-1=31). So what happens if there are more "columns"? Should this be a limitation of the proposed method?

        2. When the authors claim (in the last sentence in Section 5) "outperforms BERT on ...", is there any statistical significance that can be shown? Usually statistical test is very important for us to understand how significant the difference is. Any test results would be helpful.

        3. The authors mention "we provide ... a method to implement a robust and higher quality answer type classifier". How do you show that the method is robust? Is it robust to what scenario? The number of datasets/columns or something else?

### Review 2

Pros:
- The article is in general well written and information clearly presented,
- Generating more data resources via merging different data sets and also investigating their usefulness for the target task of improving answer type classification quality, is a benefit for the entire community,
- The proposed resources are made publicly available.


Cons:
- The paper is more of an experiment on running existing knowledge. There is no novel scientific contribution. Basically, the novel part it the merging algorithm, which is an engineering approach.
- The findings about a practitioner’s guide for data set calibration are also questionable because of the very specific nature of the experiments. Then, many assumptions are common sense, of course more data is better, but too much may be worst because of the class imbalance and other local properties. Have you consider when augmenting to try to correct some of the classes problems, such as significant unbalance?
- Would have been good to test a large pool of classification techniques for the validation.

Small things:
- “The fragment of the evaluation table of the 155 experiments”, I don’t think the number of experiments and the fact that those are a fragment is relevant. What would be more relevant is to present the most relevant test on which conclusions can be made.
- I would not use bold in the text as it highlights artificially some of the information.

### Review 3

This paper investigates the impacts of dataset combination, class distribution, size of dataset and model choices on the answer type classification task. Some reasonable yet straightforward results are provided after some experiments.


Strengths:
A manually labeled WebQuestions dataset has been made public, which is a contribution to the research of answer type classification.

Experimental results on exploring the impacts of dataset combination, class distribution, size of dataset, and model choices are all consistent with existing studies of the classification problems.

Weaknesses:
More insightful findings are necessary to make it a decent contribution to the community, since most of the insights presented in this paper are well-known research problems of classification methods, e.g., 'more data does not necessarily lead to better quality', 'the problem of unbalance training data', 'mismatch of class distributions in training and testing datasets', and so on.

To make the findings clearer, the answers to the three research questions presented in the introduction section needs a summary after the experiments section.

Two models - logistic regression and BERT based classifier, are applied to investigate the impact of model choices to the performance of answer classification task. I am a bit curious about the performance of rule-based answer classification method since it seems the KB datasets are generally well-formatted.

### Metareview

The paper addresses the answer type classification task in QA and investigates the impacts of combining multiple datasets.

The paper is generally well written and easy to follow, and the developed resources are deemed useful.
On the other hand, the scientific contributions are limited and there are no novel insights.
Also, the pool of techniques tested is rather small.

Additional comments from the metareviewer:
- It may be worth noting that this task has been addressed in the IR community (cast as a ranking as opposed to a classification problem). E.g., Garigliotti et al. Target type identification for entity-bearing queries. SIGIR'17
- For a recent large-scale benchmark dataset from the Semantic Web community, see the SMART task: https://smart-task.github.io/

The overall recommendation is reject.