# Improving Therapeutic Synergy Score Predictions with Adverse Effects using Multi-task Heterogeneous Network Embedding 

In the "Comparison between different types of models" experiment of the study "A Review of Deep Learning Approaches for Drug Synergy Prediction in Cancer", Muthene is retrained using the DrugComb dataset, and the hyperparameters are readjusted to ensure a fair comparison under consistent experimental conditions:

* batchsize=32
* learning rate=0.005
* epoch=20 

__How to predict different types of synergy scores:__

There is a bulit-in hyper-parameter in each above .py file named predicted_te_type, set it to 1, 2, 3, 4 can make the model predict ZIP, Loewe, HSA, and Bliss, respectively.

Instead of the framework name in the manuscript (i.e., Muthene), we use HNEMA (Heterogeneous Network Embedding with Meta-path Aggregation) here to define the function.
