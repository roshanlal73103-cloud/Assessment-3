3 – Advanced Modeling: Ensembles, Hyperparameter Tuning & ML Pipeline
Dataset

This project uses the Hotel Booking Dataset. The cleaned dataset (cleaned_data.csv) generated in Part 1 was used for all experiments.

Target Variable

Classification Target: is_canceled
0 = Booking Not Cancelled
1 = Booking Cancelled
Task 1 – Decision Tree Baseline

A baseline Decision Tree Classifier was trained using default parameters.

Results
Metric	Value
Training Accuracy	(your value)
Testing Accuracy	(your value)
Interpretation

The baseline Decision Tree has no depth restriction and can easily memorize the training data. If training accuracy is much higher than testing accuracy, the model is overfitting. Decision Trees are high-variance models because they greedily split the training data and are very sensitive to small changes.

Task 2 – Controlled Decision Tree

Model Parameters:

max_depth = 5
min_samples_split = 20
Results
Metric	Value
Training Accuracy	(your value)
Testing Accuracy	(your value)
Interpretation
max_depth limits the maximum depth of the tree, reducing overfitting.
min_samples_split prevents splitting nodes with too few samples, making the model more robust.
Compared to the baseline model, the controlled tree usually has a smaller train-test gap and better generalization.
Task 3 – Gini vs Entropy

Two Decision Tree models were trained using different split criteria.

Criterion	Test Accuracy
Gini	(your value)
Entropy	(your value)
Formula
Gini Impurity
Gini=1−∑p
i
2
	​

Entropy
Entropy=−∑p
i
	​

log
2
	​

(p
i
	​

)
Interpretation
Gini = 0 means all samples belong to one class.
Entropy = 0 also represents a perfectly pure node.
The criterion with higher test accuracy performs better for this dataset.
Task 4 – Random Forest

Model Parameters

n_estimators = 100
max_depth = 10
random_state = 42
Results
Metric	Value
Training Accuracy	(your value)
Testing Accuracy	(your value)
ROC-AUC	(your value)
Top 5 Important Features
(Feature 1)
(Feature 2)
(Feature 3)
(Feature 4)
(Feature 5)
Feature Importance

Random Forest computes feature importance based on the average reduction in Gini impurity across all trees.

Unlike Linear Regression coefficients, feature importance indicates how useful a feature is for prediction rather than whether it has a positive or negative effect.

Bagging Concept

Random Forest uses Bootstrap Aggregating (Bagging).

Each tree is trained on a bootstrap sample of the training data.
Each split considers only a random subset of features.
Bagging reduces variance and produces a more stable model than a single Decision Tree.
Task 4a – Gradient Boosting

Model Parameters

n_estimators = 100
learning_rate = 0.1
max_depth = 3
Results
Metric	Value
Training Accuracy	(your value)
Testing Accuracy	(your value)
ROC-AUC	(your value)
Interpretation

Gradient Boosting builds trees sequentially, where each new tree corrects the errors made by previous trees. This often provides better predictive performance than a single Decision Tree.

Task 4b – Feature Ablation Study

The five least important features were removed and the Random Forest model was retrained.

Model	ROC-AUC
Full Model	(your value)
Reduced Model	(your value)
Interpretation
If the reduced model achieves similar AUC, the removed features contribute little predictive information.
Removing unimportant features simplifies the model and can reduce inference time and maintenance cost.
Conclusion

Among all ensemble models tested, Random Forest / Gradient Boosting (choose the better-performing model) achieved the best balance of accuracy and ROC-AUC on the Hotel Booking dataset.

The controlled Decision Tree generalized better than the unconstrained tree by reducing overfitting. Random Forest improved performance through bagging, while Gradient Boosting improved predictions by sequentially correcting previous errors.

The feature ablation study showed that removing low-importance features had (little/significant) impact on model performance, suggesting that a simpler model may still perform well.
If your X_test is numpy, create a 2xD array with realistic values or use X_test[:2].

Save best_model.pkl to repository (or, if >100MB, add a regeneration script that reruns GridSearch and saves the model).

B. What to report (for README and notebook outputs)

Task 4a: GradientBoosting train accuracy, test accuracy, test ROC-AUC (and training AUC if you computed it).

Task 4b:

List of the 5 lowest-importance features with their importance scores.

Full RF test AUC (with all features).

Reduced RF test AUC (with 5 features removed).

Short interpretation: whether the removed features were uninformative (if reduced AUC ≈ full AUC or higher) or contributing (if reduced AUC drops meaningfully).

Note production implication: removing features reduces inference cost and maintenance burden, acceptable only if AUC degradation is within tolerable bounds you define (e.g., <0.005–0.01 absolute drop).

Task 5 (cross-validated comparison):

For each model: mean AUC and std AUC from 5-fold CV. Include these four rows in a table in README.

Short note: cross-validation reduces variance from a single train/test split and gives a more robust estimate of generalization; it simulates multiple train/test splits and averages performance.

Task 6 (GridSearch):

Print best_params_ and best_score_.

State number of configurations evaluated: 18 parameter combinations × 5 folds = 90 fits (report this explicitly).

Short explanation: grid search exhaustively searches provided grid; randomized search is cheaper when many params and values; trade-off between thoroughness and compute cost.

Manual learning curve:

Table of training fraction | training AUC | test AUC for 20–100%.

In README: comment whether training AUC decreases with more data, whether test AUC increases, and whether model is data-limited or capacity-limited.

Serialization:

Ensure best_model.pkl exists and include the reload-and-predict block in notebook; show its prints to confirm no errors.

Summary comparison table in README:

Columns: model name, 5-fold CV mean AUC, 5-fold CV std AUC, test-set AUC.

Recommend one model and justify in 3–5 sentences (balance between CV AUC, test AUC, complexity, inference cost, stability).

C. Short guidance for interpretation text to include in README

Why cross-validation is more reliable: it averages performance across multiple stratified splits, reduces variance due to one lucky/unlucky split, and better reveals model stability.

Gini and Entropy formulas: include these exact formulas in README (entropy: 
H
(
p
)
=
−
∑
k
p
k
log
⁡
2
p
k
H(p)=−∑ 
k
​
 p 
k
​
 log 
2
​
 p 
k
​
 ; Gini impurity: 
G
=
1
−
∑
k
p
k
2
G=1−∑ 
k
​
 p 
k
2
​
 ). (You requested them in acceptance criteria — include these formulas with brief one-line descriptions.)

Feature importance interpretation: top-5 features should be shown with their relative importance values; explain a feature as “important” if removal reduces test AUC substantially. Define what “substantially” means for your business (e.g., AUC drop > 0.01 or relative drop).

Production trade-off: fewer features → lower latency, storage, monitoring. But only remove features if model performance remains acceptable. Also consider covariate drift risk: simpler models sometimes generalize better but may omit contingency signals.

D. One short example note for README about the ablation decision

Example phrasing: "Removing the 5 lowest-importance features changed test AUC from 0.842 to 0.839 (Δ = -0.003). This small drop suggests those features contributed marginally; removing them could be acceptable to reduce inference cost. If the AUC had dropped by >0.01, I would retain them."

If you want, I can:

Generate the exact README text (with the required sections: formulas, constrained vs unconstrained tree comparison, top-5 features, GridSearch results summary, summary comparison table and final recommendation) ready to paste into your repository — provide the numbers you obtain and I’ll plug them into the narrative; or

If you paste your actual run outputs (the prints for GB metrics, RF importances, CV results, grid.best_params_, learning-curve table, and saved model confirmation), I’ll produce the polished README and the final recommendation paragraph, and check that all acceptance criteria are clearly addressed.

Which would you like next: run these steps locally and paste results here for me to assemble the README, or have me draft the README template now with placeholders you can fill?


If your X_test is numpy, create a 2xD array with realistic values or use X_test[:2].

Save best_model.pkl to repository (or, if >100MB, add a regeneration script that reruns GridSearch and saves the model).

B. What to report (for README and notebook outputs)

Task 4a: GradientBoosting train accuracy, test accuracy, test ROC-AUC (and training AUC if you computed it).

Task 4b:

List of the 5 lowest-importance features with their importance scores.

Full RF test AUC (with all features).

Reduced RF test AUC (with 5 features removed).

Short interpretation: whether the removed features were uninformative (if reduced AUC ≈ full AUC or higher) or contributing (if reduced AUC drops meaningfully).

Note production implication: removing features reduces inference cost and maintenance burden, acceptable only if AUC degradation is within tolerable bounds you define (e.g., <0.005–0.01 absolute drop).

Task 5 (cross-validated comparison):

For each model: mean AUC and std AUC from 5-fold CV. Include these four rows in a table in README.

Short note: cross-validation reduces variance from a single train/test split and gives a more robust estimate of generalization; it simulates multiple train/test splits and averages performance.

Task 6 (GridSearch):

Print best_params_ and best_score_.

State number of configurations evaluated: 18 parameter combinations × 5 folds = 90 fits (report this explicitly).

Short explanation: grid search exhaustively searches provided grid; randomized search is cheaper when many params and values; trade-off between thoroughness and compute cost.

Manual learning curve:

Table of training fraction | training AUC | test AUC for 20–100%.

In README: comment whether training AUC decreases with more data, whether test AUC increases, and whether model is data-limited or capacity-limited.

Serialization:

Ensure best_model.pkl exists and include the reload-and-predict block in notebook; show its prints to confirm no errors.

Summary comparison table in README:

Columns: model name, 5-fold CV mean AUC, 5-fold CV std AUC, test-set AUC.

Recommend one model and justify in 3–5 sentences (balance between CV AUC, test AUC, complexity, inference cost, stability).

C. Short guidance for interpretation text to include in README

Why cross-validation is more reliable: it averages performance across multiple stratified splits, reduces variance due to one lucky/unlucky split, and better reveals model stability.

Gini and Entropy formulas: include these exact formulas in README (entropy: 
H
(
p
)
=
−
∑
k
p
k
log
⁡
2
p
k
H(p)=−∑ 
k
​
 p 
k
​
 log 
2
​
 p 
k
​
 ; Gini impurity: 
G
=
1
−
∑
k
p
k
2
G=1−∑ 
k
​
 p 
k
2
​
 ). (You requested them in acceptance criteria — include these formulas with brief one-line descriptions.)

Feature importance interpretation: top-5 features should be shown with their relative importance values; explain a feature as “important” if removal reduces test AUC substantially. Define what “substantially” means for your business (e.g., AUC drop > 0.01 or relative drop).

Production trade-off: fewer features → lower latency, storage, monitoring. But only remove features if model performance remains acceptable. Also consider covariate drift risk: simpler models sometimes generalize better but may omit contingency signals.

D. One short example note for README about the ablation decision

Example phrasing: "Removing the 5 lowest-importance features changed test AUC from 0.842 to 0.839 (Δ = -0.003). This small drop suggests those features contributed marginally; removing them could be acceptable to reduce inference cost. If the AUC had dropped by >0.01, I would retain them."

If you want, I can:

Generate the exact README text (with the required sections: formulas, constrained vs unconstrained tree comparison, top-5 features, GridSearch results summary, summary comparison table and final recommendation) ready to paste into your repository — provide the numbers you obtain and I’ll plug them into the narrative; or

If you paste your actual run outputs (the prints for GB metrics, RF importances, CV results, grid.best_params_, learning-curve table, and saved model confirmation), I’ll produce the polished README and the final recommendation paragraph, and check that all acceptance criteria are clearly addressed.

Which would you like next: run these steps locally and paste results here for me to assemble the README, or have me draft the README template now with placeholders you can fill?
