# Loop B

CICIoT2023, random splits, with every attack family present on both sides. These scores are kept separate from Loop A. They are not averaged with the hold-out recall.

## Constraints

- The loop is the random 80/20 and 70/30 splits on CICIoT2023. Loop A is the family hold-out. Loop C, a second dataset, is not in these numbers.
- Only the two proposed trees are trained. LightGBM is the proposed detector. The shallow random forest is kept beside it. The autoencoder, the CNN one-class SVM, and the four ablations stay on Loop A.
- Settings are the same fixed values as Loop A: 40 trees, depth 4, balanced class weights, seed 42. LightGBM uses 15 leaves and a learning rate of 0.1. The forest looks at a square-root sample of the columns at each split. There is no search and no k-fold.
- One family-stratified shuffle, seed 42, supplies both splits. The 70% training rows are the first 70% of that shuffle, and the 80% training rows are the first 80%.
- The column list is refit on the training side of that split. The Loop A hold-out lists are not reused. The rule is the same: the shortest list whose rare-family recall is within 0.02 of the best list.
- The cutoff is the score that flags 1% of a benign validation slice. That slice is 20% of the benign rows on the training side, seed 42. It is not moved after the test scores are known.
- The `family-DDoS` folders, and the same folders for the other six families, hold one score-and-reason figure each. They are not separate models. Each split is trained once.

## Process

The BruteForce hold-out train and test files together contain every cleaned row once: 20,008,907 rows and 26 columns. Each family is shuffled, and the training fraction is taken from the front of that shuffle.

Mutual information is computed on the training rows after a benign-and-rare validation slice is removed. A short LightGBM then scores candidate lengths of 5, 9, 12, 15, 20, and all 26 columns. The 80/20 split keeps 20 columns. The 70/30 split keeps all 26, because 20 columns fall more than 0.02 short of the best rare-family recall.

Both trees then fit on every training row outside the benign cutoff slice. The unknown score is 1 minus the highest class probability. A test flow is marked unknown when that score reaches the frozen cutoff. A flow is counted as correctly classified when it is given its own family name and is not marked unknown.

## Metrics

- **Accuracy and macro F1.** Familiar-family scores for the whole test split. Macro F1 treats the eight families equally.
- **Classification recall.** Fraction of a family's test flows given that family's name.
- **Unknown recall.** Fraction of a family's test flows marked unknown at the 1% cutoff. This is the same quantity as the Loop A recall, so the figures can be compared directly.
- **AUROC and benign false-positive rate.** Same roles as in Loop A. The benign rate stayed at about 1%.
- **Optimism gap.** Classification recall minus the Loop A unknown recall for the same family and the same tree. A larger gap means the random split gives a more favourable impression than the hold-out.

## Results

| Split | Model | Accuracy | Macro F1 | Average unknown recall |
|---|---|---:|---:|---:|
| 80/20 | LightGBM | 72.1% | 0.589 | 0.4% |
| 80/20 | Random forest | 63.4% | 0.535 | 0.9% |
| 70/30 | LightGBM | 75.4% | 0.604 | 0.6% |
| 70/30 | Random forest | 64.7% | 0.540 | 1.2% |

LightGBM classification recall on the 80/20 split, with the optimism gap beside it:

| Family | Named correctly | Loop A unknown recall | Optimism gap |
|---|---:|---:|---:|
| DDoS | 62.7% | 0.0% | 0.63 |
| DoS | 88.4% | 0.0% | 0.88 |
| Mirai | 99.7% | 0.0% | 1.00 |
| Recon | 51.1% | 1.0% | 0.50 |
| Spoofing | 82.4% | 1.4% | 0.81 |
| Web | 50.8% | 2.4% | 0.48 |
| BruteForce | 54.0% | 1.1% | 0.53 |

The 70/30 LightGBM recalls are 67.2%, 91.0%, 99.7%, 53.9%, 82.1%, 49.6%, and 63.0% in the same family order. The gaps stay between 0.47 and 1.00. The forest follows the same pattern, except Web on the 70/30 split, where classification recall falls to 10.4% and the gap shrinks to 0.10.

Unknown recall on both random splits stays near the Loop A result: about 0% for DDoS, DoS, and Mirai, and under 2% for the rare families. The benign false-positive rate is 1.0% for LightGBM on both splits.

Figures for each split are `family-results.png`, `common-vs-rare.png`, and `family-<name>/scores-and-explanations.png`. The numbers are in `summary.json`.

## Conclusion next to Loop A

The tree can name several families once it has seen them. Mirai classification recall is 99.7% on both splits, and DoS is about 88% to 91%. The same floods are almost never marked unknown in Loop A, so the optimism gap for those families is about 0.63 to 1.00. A random-split recall and a hold-out recall answer different questions. The random split measures a familiar family. The hold-out measures a family the tree never saw.

The favourable split is still well below a 98% accuracy claim. LightGBM accuracy is 72% to 75%, and macro F1 is about 0.59, because DDoS, Recon, Web, and BruteForce are only partly named even when examples of those families are in training. The 70/30 split does not reverse the 80/20 split.

Loop A already showed that a benign-only autoencoder catches many withheld floods, while the tree assigns them to a flood family it was allowed to learn. Loop B shows the other half of that result: when the flood family is in training, the tree usually names it. The unknown flag is not what produces the random-split score.
