# Loop A comparison

CICIoT2023, one withheld attack family at a time. Every score below is the fraction of that family marked unknown while about 1% of benign test flows are also marked unknown. The benign rate stayed at 1.0% in every run that uses a cutoff.

## Constraints

- The loop is the family hold-out on CICIoT2023 only. Random 80/20 and 70/30 splits are Loop B. A second dataset is Loop C. Neither is in these numbers.
- Benign is never the withheld family. The seven hold-outs are DDoS, DoS, Mirai, Recon, Spoofing, Web, and BruteForce.
- The withheld family is absent from training and from the rows used to place the cutoff.
- Common families are DDoS, DoS, and Mirai. Rare families are Recon, Spoofing, Web, and BruteForce. Averages of those groups are unweighted.
- LightGBM is the proposed detector. The shallow random forest is kept beside it. A higher score does not replace the proposed model.
- Tree settings are fixed before any held-out score: 40 trees, depth 4, balanced class weights, seed 42. LightGBM also uses 15 leaves and a learning rate of 0.1. The forest looks at a square-root sample of the columns at each split. There is no search and no k-fold.
- The cutoff is frozen at the score that flags 1% of a benign validation slice. That slice is 20% of the benign rows in the training file, seed 42. It is not moved after the test recall is known.
- Ablations repeat Loop A for LightGBM on this dataset. The autoencoder and the CNN one-class SVM use the same files and the same 1% rule.

## Process

Each hold-out already has a training file and a test file under `datasets/preprocessed/CICIoT2023/`. The training file contains benign flows and every attack family except the withheld one. The test file contains every withheld-family flow plus a fixed 20% of benign and of the other families.

Columns come from `results/feature-selection/`. The list is fit on that hold-out's training rows only. Four hold-outs kept every remaining column. DoS, Mirai, and BruteForce stopped at 20.

The proposed trees, the all-column tree, and the sample-retention trees fit on every training row outside the benign validation slice. The 100% retention row is the saved proposed LightGBM score. The 50% and 10% rows are stratified by family with seed 42.

The autoencoder and the CNN are trained on benign fit rows only. The autoencoder is a small network that rebuilds those rows, and its score is the reconstruction error. The CNN builds an 8-number embedding and a linear one-class SVM scores that embedding. The unknown score there is the negative one-class decision.

For both trees the unknown score is 1 minus the highest probability among the classes in that training file. A test flow is unknown when its score is at least the frozen cutoff.

## Metrics

- **Recall.** Fraction of the withheld family marked unknown. This is the primary score.
- **Precision.** Among flows marked unknown, the fraction that belong to the withheld family.
- **AUROC.** How well the unknown score ranks the withheld family above benign, before a cutoff is applied.
- **Test false-positive rate.** Fraction of benign test flows marked unknown. The target is 1%.
- **Known-attack unknown rate.** Fraction of attacks the model was allowed to learn that are still marked unknown.
- **Best, average, and worst family,** plus the unweighted common and rare means.
- **No-cutoff run.** Fraction of the withheld family named as a known attack, and the fraction named benign. There is no unknown decision.
- **Explanations.** How many of the top five features for a withheld flow marked unknown are the same as the top five for a benign flow marked unknown. This count is not a detection score.

Accuracy and F1 are reserved for the random splits. They are not averaged with these hold-out scores.

## Withheld-family recall

| Family | LightGBM | Random forest | Autoencoder | CNN + one-class SVM | LightGBM, all columns |
|---|---:|---:|---:|---:|---:|
| DDoS | 0.0% | 0.0% | 90.0% | 13.0% | 0.0% |
| DoS | 0.0% | 0.0% | 58.7% | 87.3% | 0.0% |
| Mirai | 0.0% | 0.0% | 99.8% | 0.0% | 0.0% |
| Recon | 1.0% | 17.1% | 5.5% | 6.1% | 1.0% |
| Spoofing | 1.4% | 16.4% | 18.5% | 6.5% | 1.4% |
| Web | 2.4% | 0.4% | 7.7% | 0.6% | 2.4% |
| BruteForce | 1.1% | 2.7% | 0.8% | 2.0% | 2.3% |
| Average | 0.8% | 5.2% | 40.1% | 16.5% | 1.0% |

Flood recall for both trees is below 0.01%. Files and figures are under `proposed-model/`, `autoencoder/`, `cnn-ocsvm/`, and `no-feature-selection/`.

## Proposed trees

LightGBM's best family is Web at 2.4% and its worst is DDoS. Common-family recall is about 0%. Rare-family recall is 1.5%. The forest averages 5.2% because Recon reaches 17.1% and Spoofing reaches 16.4%. Its common-family recall is also about 0%, and its rare-family recall is 9.1%.

Flood AUROC is near 0 for both trees, so those flows score as more familiar than benign traffic. Rare-family AUROC is about 0.55 to 0.70, so the score does separate those families from benign traffic, and the 1% cutoff only catches the tail. When LightGBM does raise the flag, precision is 67% for Recon and 62% for Spoofing, and 2% to 5% for the three floods.

Figure: `proposed-model/family-results.png` and `proposed-model/common-vs-rare.png`.

## Autoencoder

Trained only to rebuild benign flows. Average recall is 40.1%, and the floods are the families it catches: DDoS 90.0%, DoS 58.7%, Mirai 99.8%. Web is 7.7% and BruteForce is 0.8%.

The same cutoff marks 73% of known attacks unknown on average. Precision is 91% when DDoS is withheld, because those floods dominate the flagged set, and it is near 0% for Web and BruteForce. Average AUROC is 0.85.

Figure: `autoencoder/comparison.png`.

## CNN and one-class SVM

The embedding is trained on benign flows, then a linear one-class SVM scores it. Average recall is 16.5%. DoS is 87.3%. Mirai is 0.0%. DDoS is 13.0%. The rare families stay between 0.6% and 6.5%.

It marks 56% of known attacks unknown on average. Average AUROC is 0.69. Precision is 83% for withheld DDoS and 66% for withheld DoS, and near 0% for Mirai, Web, and BruteForce.

Figure: `cnn-ocsvm/comparison.png`.

## All cleaned columns

The same LightGBM, with every column left after cleaning instead of the mutual-information subset. Average recall moves from 0.8% to 1.0%. BruteForce moves from 1.1% to 2.3%. DDoS, Recon, Spoofing, and Web already used every remaining column, so those four scores match the proposed model. Flood recall stays below 0.01%.

Figure: `no-feature-selection/comparison.png`.

## Sample retention

The same LightGBM on 100%, 50%, and 10% of the training rows. Average recall is 0.8%, 0.9%, and 1.0%. Flood recall stays below 0.01% at every size. The largest rare-family move is Web, from 2.4% at 100% to 3.3% at 50% and 2.3% at 10%.

Figure: `sample-retention/comparison.png`.

## No unknown cutoff

The same LightGBM must name a known class for every flow. It calls 100% of withheld DDoS, DoS, and Mirai a known attack. For Recon, Spoofing, Web, and BruteForce it calls 85.6%, 73.5%, 85.1%, and 79.4% a known attack, and the rest benign. The proposed unknown recall on those same families stays at 0% to 2.4%.

Figure: `no-unknown-threshold/comparison.png`.

## Explanations

No new training. The count is how many of the five strongest features are shared by a withheld flow marked unknown and a benign flow marked unknown.

| Family | LightGBM shared | Random forest shared |
|---|---:|---:|
| DDoS | 1 | 4 |
| DoS | 3 | 3 |
| Mirai | 3 | 4 |
| Recon | 5 | 4 |
| Spoofing | 5 | 5 |
| Web | 5 | 2 |
| BruteForce | 5 | 5 |

LightGBM's DDoS reasons differ from the reasons it gives a rejected benign flow. For Recon, Spoofing, Web, and BruteForce the five LightGBM reasons are the same five. The forest shares all five on Spoofing and BruteForce, and two on Web.

Figure: `no-explanations/comparison.png`.

## Across the comparisons

At the frozen 1% benign rate, both trees leave the three flood families unmarked. They assign those flows to a flood family they were allowed to learn. The benign-only autoencoder catches those floods and also flags most known attacks. The CNN one-class SVM catches DoS, misses Mirai, and flags about half of the known attacks. Removing columns or training rows leaves the tree's recall essentially unchanged. Removing the cutoff shows the tree is naming the withheld family as a known class. The short feature lists coincide with the lists for rejected benign flows on most rare families.
