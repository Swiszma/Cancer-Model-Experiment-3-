# Cancer-Model-Experiment-3
A Machine Learning Model to diagnose breast tumors as either Malignant (1) or Benign (0).

# Tree-Based Algorithms vs. Linear Boundaries in Oncology Classification #

## Project Overview & Clinical Objective ##
The objective of this study was to classify breast cancer tumors (Malignant vs. Benign) using the 30-feature Wisconsin Breast Cancer Dataset. In the medical domain, the cost of a False Negative (missed cancer) is fatal, while the cost of a False Positive (false alarm/biopsy) is an acceptable safety measure. Therefore, the absolute success metric for all models was achieving 100% Recall (0 False Negatives) while simultaneously minimizing the "Panic Rate" (False Positives).

## The Benchmark: Logistic Regression ##
Before testing tree-based algorithms, I established a highly optimized linear baseline:
- The Setup: Using StandardScaler, class_weight='balanced', and an L1 (Lasso) penalty.
- The Result: The model aggressively deleted 28 noisy features, drawing a smooth, linear mathematical boundary using only perimeter_worst and concave points_worst.
- The Score: At the standard 50% threshold, it achieved 100% Recall (0 Missed Cancers) with only 5 False Positives.

## Experiment 1: The Single Decision Tree (The Weak Learner) ##
To test a non-linear, non-distance-based approach, I deployed the CART (Classification and Regression Trees) algorithm. Because Trees do not use spatial geometry, StandardScaler was omitted.
- The "Naked" Tree: An unconstrained tree achieved 100% Training Accuracy but failed miserably on Test Data (10 False Negatives, 7 False Positives). It fundamentally Overfit by memorizing hyper-specific patient noise.
- The Pruned Tree: I used GridSearchCV to limit the tree's growth (max_depth=3, min_samples_leaf=10). While this stopped the overfitting, it caused Underfitting. The rules became too generic, resulting in 11 False Negatives and 0 False Positives.
- Explainable AI (XAI) Breakthrough: By visualizing the Tree's flowchart, I discovered that the algorithm naturally chose perimeter_worst and concave points_worst as its root questions. This intrinsically validated our Logistic Regression feature-selection, proving these two biological markers are the ultimate indicators of malignancy.

## Experiment 2: Random Forest (The Wisdom of the Crowd) ##
To fix the high variance (chaos) of the single Decision Tree, I deployed a Random Forest, planting 500 trees using Bagging (Row Sampling) and Feature Sampling.
- The Baseline Forest: By allowing 500 weak trees to hold a democratic vote, the chaotic errors canceled out. At a 50% threshold, the Forest missed only 5 Cancers and caused 0 False Alarms, vastly outperforming the single tree.
- Hyperparameter Tuning: A comprehensive GridSearchCV (n_estimators=100, max_depth=3) confirmed that a shallower, more conservative forest was optimal, but it still missed 5 patients at the 50% threshold.
- Threshold Hacking (The Paramedic Model): To force 100% Recall and save the remaining 5 patients, I wrote a Threshold Scanner to override the 50% majority vote. I discovered I had to drop the voting threshold to 20% (requiring only 1 out of 5 trees to vote "Malignant").
- The Result: While the 20% threshold successfully hit 0 False Negatives, the artificial paranoia caused the False Positive "Panic Rate" to jump to 10, which is not satisfactory for an oncology setting.

## Final Standings & Algorithm Mechanics ##
The Winner: Logistic Regression (0 Missed Cancers, 5 False Alarms)
- Why did Random Forest lose? Decision Trees (and by extension, Random Forests) split data using rigid, orthogonal (vertical and horizontal) lines-like drawing stair-steps. Human biology and cell mutations often follow smooth, diagonal, overlapping correlations. To perfectly separate the overlapping edge cases with "stair-steps," the Forest required an extreme 20% threshold, which inadvertently trapped 10 healthy patients inside the cancer boundary.
- Why did Logistic Regression win? By deleting 28 noisy features via L1 regularization, it simplified the universe. It was then able to draw a clean, smooth, diagonal line through the 2 remaining features, successfully isolating the cancer cells with half the false-alarm rate of the Random Forest.

## Lessons Learned & Conclusion ##
- The "No Free Lunch" Theorem: Complex, highly praised algorithms (Random Forests) do not automatically beat simpler, traditional algorithms (Logistic Regression). The algorithm must match the geometric shape of the data.
- Explainability Builds Trust: Feature Importance (Random Forest) and Flowcharts (Decision Trees) are invaluable tools for verifying biological truths, even if the models themselves aren't deployed.
- Metrics Require Business Context: Evaluating these models purely on "Accuracy" would have resulted in deploying an AI that missed 11 cancer patients. By manipulating classification thresholds and using domain ethics (class_weight='balanced'), I successfully aligned machine learning mathematics with human life-saving protocols.

## Resources ##
You can see model [here](https://drive.google.com/file/d/1A5cvzlrj-qGxawZVoDEwI1xdEzleT9f5/view?usp=drive_link)
