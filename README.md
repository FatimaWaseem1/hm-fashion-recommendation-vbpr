# Multimodal Fashion Recommendation on H&M Data

Do fashion-specific image and text features recommend clothes better than general-purpose ones? This project tests that on the H&M Personalized Fashion Recommendations dataset, using VBPR (Visual Bayesian Personalized Ranking) and FashionCLIP.

It builds on Rippberger and Neidhardt (2025), who found that text features beat image features with VBPR on the same data.

## Data

| | Train | Test |
|---|---|---|
| Period | 12 weeks to 15 Sep 2020 | 16 to 22 Sep 2020 |
| Purchases | 534,626 | 125,341 |
| Customers | 33,168 | 33,168 |
| Items | 28,593 | 14,754 |

The split is by time, so no model sees the future. Customers have at least five purchases in training and at least one in the test week. 6.6% of test purchases are of items that never appear in training.

## Baseline results

| Model | MAP@12 | Recall@12 |
|---|---|---|
| Random | 0.0001 | 0.0005 |
| BPR (default) | 0.0039 | 0.0133 |
| BPR (tuned) | 0.0092 | 0.0282 |
| Most popular | 0.0101 | 0.0274 |
| **Repurchase** | **0.0330** | **0.0657** |

Recommending what a customer bought recently is by far the strongest baseline. Tuning more than doubled BPR's MAP@12, but it still only roughly matched the popularity baseline.

The VBPR experiments are in notebook 04. Its saved copy has no outputs, so those results are not reported here.

## Approach

VBPR is trained with six feature sets:

- ResNet50 images
- Sentence-BERT text
- ResNet50 and Sentence-BERT combined
- FashionCLIP images
- FashionCLIP text
- FashionCLIP images and text combined

Each is run with three seeds (42, 7, 123). BPR settings were tuned on a separate validation week.

## Notebooks

| Notebook | What it does |
|---|---|
| [01_data_preparation](notebooks/01_data_preparation.ipynb) | Explores the data and creates the train and test split |
| [02_baselines_and_evaluation](notebooks/02_baselines_and_evaluation.ipynb) | MAP@12 and Recall@12, the baselines and BPR tuning |
| [03_item_features](notebooks/03_item_features.ipynb) | Creates the Sentence-BERT, ResNet50 and FashionCLIP embeddings |
| [04_vbpr](notebooks/04_vbpr.ipynb) | Trains VBPR on each feature set, plus a repurchase hybrid |

## Run it

The notebooks were written for Kaggle.

1. Accept the rules of the [H&M competition](https://www.kaggle.com/competitions/h-and-m-personalized-fashion-recommendations) to get the data (about 30 GB, not included here).
2. Upload the notebooks to Kaggle and add the competition data as an input.
3. Run them in order, adding each notebook's output as an input to the later ones. The input paths contain my Kaggle username, so change them to yours.
4. Turn on GPU and internet for notebooks 03 and 04. On a T4 they take about 30 minutes and 2 hours.

## References

- Rippberger and Neidhardt (2025). *Comparative Analysis of Fashion Captioning for Multimodal Fashion Recommendation.* RecSys Workshop.
- He and McAuley (2016). *VBPR: Visual Bayesian Personalized Ranking from Implicit Feedback.* AAAI.
- Rendle et al. (2009). *BPR: Bayesian Personalized Ranking from Implicit Feedback.* UAI.
- Chia et al. (2022). *Contrastive language and vision learning of general fashion concepts.* Scientific Reports.
- Salah et al. (2020). *Cornac: A Comparative Framework for Multimodal Recommender Systems.* JMLR.

Built for the Artificial Intelligence Applications module at the University of Greenwich.
