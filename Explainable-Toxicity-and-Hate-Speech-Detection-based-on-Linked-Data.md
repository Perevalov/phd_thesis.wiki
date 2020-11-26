Possible Unintended bias definition -- a model contains unintended bias if it performs better for comments containing some particular identity terms than for comments containing others.

Example of unintended bias -- the model may give comments that contain the word ‘gay’ scores above the threshold independently of whether the comment is toxic.

**Possible research questions:**
* What is toxicity, hate speech, insult, etc and how are they related? (Create an ontology (mindmap) of these terms)
* Can we cluster typical hate speech patterns? (Use BERT embeddings to visualize)
* What groups of comments or specific terms (race, sexuality, religion) are most frequent in hate speech?
* What is the unintended bias in such groups/terms?
* Do we have a cultural/language aspect in hate speech (e.g.different languages have different biases)?
* How well is the multilingual aspect presented in the literature?
* What are the most frequent entity types in hate speech w.r.t wikified data?
* Can we increase classification quality and remove unintended bias while adding contextual information from Wikidata to the comment text?

**Possible outcomes:**
* Create Russian hate speech dataset based on VK;
* Wikified datasets;
* Tool for removing toxic comments.

**Datasets:**
* [Jigsaw Multilingual Toxic Comment Classification](https://www.kaggle.com/c/jigsaw-multilingual-toxic-comment-classification/data)

We use one dataset to ensure we use the same definition for toxicity because the datasets are not standardized (see Challenges for Toxic Comment Classification: An In-Depth Error Analysis)


**References:**

1. [Measuring and Mitigating Unintended Bias in Text Classification](https://dl.acm.org/doi/pdf/10.1145/3278721.3278729)
2. [Can We Achieve More with Less? Exploring Data Augmentation for Toxic Comment Classification](https://arxiv.org/pdf/2007.00875.pdf)
3. [Challenges for Toxic Comment Classification: An In-Depth Error Analysis](https://arxiv.org/pdf/1809.07572.pdf)
4. [Nuanced Metrics for Measuring Unintended Bias with Real Data for Text Classification](https://arxiv.org/pdf/1903.04561.pdf)
5. [Automated Hate Speech Detection and the Problem of Offensive Language](https://arxiv.org/pdf/1703.04009.pdf)
6. [The Risk of Racial Bias in Hate Speech Detection](https://www.aclweb.org/anthology/P19-1163.pdf)
7. [A Survey on Hate Speech Detection using Natural Language Processing](https://www.aclweb.org/anthology/W17-1101.pdf)
8. [Hateful Symbols or Hateful People? Predictive Features for Hate Speech Detection on Twitter](https://www.aclweb.org/anthology/N16-2013.pdf)
9. [Hate speech detection: Challenges and solutions](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0221152)
10. [Reducing Unintended Identity Bias in Russian Hate Speech Detection](https://arxiv.org/pdf/2010.11666.pdf)
11. [A Multilingual Evaluation for Online Hate Speech Detection](https://dl.acm.org/doi/abs/10.1145/3377323)
12. [DETECTION OF HATE SPEECH IN SOCIAL NETWORKS: A SURVEY ON MULTILINGUAL CORPUS](https://d1wqtxts1xzle7.cloudfront.net/58627496/csit90208.pdf?1552635644=&response-content-disposition=inline%3B+filename%3DDETECTION_OF_HATE_SPEECH_IN_SOCIAL_NETWO.pdf&Expires=1605720543&Signature=VFHO9MW0g4r7v5yABxLO-ZGd1t~Kk-H6Re2a5vI5ueYyNWkKY-Ku-w-KUOOx3EYqneWfIRq2ikwoPX66HaqJVa8Y667zKuII-Cf4ftwfq5pzPhPzvFHfe-L02gmaYIrtkuuPncnxdFTmEcpXJtosCDF0cUukhnxSawu8dT55kQXcVgqrajc7BvAbC5-lPn-ctEtSzsAXp1FJUtm5wArquu6pNDQPmebD9gjODhrsHrSmSkVIWaCAOan4uuteFZo3ZwYgeWvcrPIjPHgvK30NRUgzXzm5oxCw5DrErqoos3OGL4MRX1b2DhLIwRvVx6EN6yEeHu0na8VTs70EVjQgpw__&Key-Pair-Id=APKAJLOHF5GGSLRBV4ZA)
13. [Language Agnostic Hate Speech Detection](https://dl.acm.org/doi/abs/10.1145/3397271.3401447)
14. [Deep Learning Models for Multilingual Hate Speech Detection](https://arxiv.org/abs/2004.06465)
15. [Multilingual and Multi-Aspect Hate Speech Analysis](https://arxiv.org/abs/1908.11049)
16. [Toxic, Hateful, Offensive, or Abusive? What Are We Really Classifying? An Empirical Analysis of Hate Speech Datasets](https://www.aclweb.org/anthology/2020.lrec-1.838.pdf)
17. [Impact of Politically Biased Data on Hate Speech Classification](https://www.aclweb.org/anthology/2020.alw-1.7.pdf)
18. [Explaining Offensive Language Detection](https://jlcl.org/content/2-allissues/1-heft1-2020/jlcl_2020-1.pdf#page=39)
19. [Hate and Toxic Speech Detection in the Context of Covid-19 Pandemicusing XAI: Ongoing Applied Research](https://openreview.net/pdf?id=7HP_0BgVX7v)

**Future work:**
* Multilinguality
* Linked data (wikification/depersonification)

Offensive language incorporates: hate speech, toxic speech, cyberbullying.

Use linked data to replace entities with types to make typical templates of hate speech.

**Metrics:**
* AUC
* False Positive Rate, False Negative Rate
* FP difference, FN difference
* Pinned AUC, pAUC difference

**Storyline 1:**

1. We need to know what are we understand by toxic, threat, insult, etc. [16]
2. How are these classes of offensive language are related to each other (ontology)
3. Prove hierarchy level of each class by measuring avg distance within the cluster
4. Show which words have a big effect on the result using LIME etc.
5. Create a system that assigns the text to the categories of offensive language and explains why.

**Storyline 2:**

1. The unintended bias often depends on the lack of context In the comment;
2. We can try to enrich comments with context by using generative models (GPT-2);
3. Enrich comments which length is less than the median in the dataset. with different gpt models?;
4. Measure target metrics;
5. Analyze results;
6. Make conclusions.