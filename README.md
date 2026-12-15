<p align="center"><img src="docs/images/banner.jpg" alt="AI-written text detection banner" width="100%"></p>

# AI-written text detection

Separates human-written answers from AI-generated or copied ones for the Mercor AI Text Detection competition on Kaggle. Each answer is turned into 2,179 engineered features and scored by gradient-boosted trees, then by an ensemble with a transformer model.

<p align="center"><img src="docs/images/how-it-works.png" alt="How AI-written text detection works" width="100%"></p>

## Data

Competition data: 269 labelled training answers and 264 test answers, each tied to a writing topic. The data belongs to the competition and is not included here; notebook outputs have been cleared for the same reason.

## Method

| Step | Detail |
| --- | --- |
| Exploration | Missing values, class balance, text length and topic-level patterns |
| Features | 2,179 features: stylometric statistics plus TF-IDF and embedding features |
| Model | XGBoost with 5-fold stratified cross-validation |
| Ensemble | XGBoost combined with a transformer-based classifier |

## Results

<p align="center"><img src="docs/images/results.png" alt="AI-written text detection results" width="100%"></p>

| Fold | ROC-AUC |
| --- | --- |
| 1 | 0.897 |
| 2 | 0.869 |
| 3 | 0.848 |
| 4 | 0.831 |
| 5 | 0.823 |
| **Mean** | **0.854 ± 0.027** |

The ensemble notebook also reports a perfect score on a 54-answer hold-out. With so few answers that figure is not reliable, so cross-validated AUC is the headline.

## What is in this repository

| File | Purpose |
| --- | --- |
| `eda_and_xgboost.ipynb` | Exploration, feature engineering and the cross-validated XGBoost model |
| `ensemble.ipynb` | Transformer features and the final ensemble |

## Author

Muhammad Umer Khan, [Neurals Solutions](https://neuralssolutions.com) · [Kaggle](https://www.kaggle.com/mehmedumer0028)

## License

MIT. See [LICENSE](LICENSE).
