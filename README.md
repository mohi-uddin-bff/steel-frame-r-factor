# Response modification factor (R) of steel frames

Code, data, trained models and web tool for the study
**"Explainable machine learning prediction of pushover-based response modification factors of steel moment and braced frames"**.

All results are for **BNBC 2020 seismic zone 4 and soil type SD**.

- **Web tool:** https://mohi-uddin-bff.github.io/steel-frame-r-factor/
- **Notebook:** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mohi-uddin-bff/steel-frame-r-factor/blob/main/notebooks/R_factor_ML_colab.ipynb)

## What is here

| Folder | Contents |
| --- | --- |
| `data/` | `R_factor_database.csv`: 449 frames with pushover results. `R_factor_training_data.csv`: the six inputs and R |
| `notebooks/` | One Google Colab notebook: preprocessing, cross-validation of 12 models, figures, export, single-frame prediction |
| `model/` | `R_factor_three_models.joblib`: the three selected models; `R_factor_model.joblib`: random forest only. Both fitted on all 449 records (scikit-learn 1.9.1) |
| `docs/` | The web tool served by GitHub Pages (`index.html` and `model.js`) |

## Run the analysis

**Google Colab:** open the notebook with the badge above and choose *Runtime → Run all*.
Upload `data/R_factor_database.csv` when asked, or paste its raw link into `DATA_URL`.

**On your own computer** (Python 3.12 or later):

    pip install -r requirements.txt jupyter
    jupyter notebook notebooks/R_factor_ML_colab.ipynb

A full run takes about 30 to 45 minutes on a two-core computer.

**Web tool:** choose the structural system and bracing, then type the number of bays, span length, building height
and irregularity index of your frame. It shows the predictions of all three models and warns when a value lies
outside the data, between sampled values, or when the models disagree.
To use it offline, download the `docs` folder and open `index.html` in a browser.

## Data

| Column | Meaning |
| --- | --- |
| `System` | `SMF` special moment frame, `CBF` concentrically braced frame, `EBF` eccentrically braced frame |
| `Bracing` | `None`, `V` or `X` |
| `Bays` | Number of bays in each direction |
| `Span_ft` | Span length (ft) |
| `Height_ft` | Building height (ft), 12 ft per story |
| `Irregularity_Index` | Irregularity ratio A/L; 0 is regular |
| `R` | Rs × Rμ from nonlinear static pushover analysis |

`R_factor_database.csv` also has the pushover responses (`Vu`, `Vy` in kip; `Dy_in`, `Du_in` in inches),
the fundamental period `T_s` (s) and the derived factors `Rs` = Vu/Vy, `mu` = Du/Dy and `R_mu`.

The records come from three-dimensional ETABS 17 models.

## Accuracy and limits

Twelve regression models were cross-validated. The three with the lowest cross-validation error on the training
set are saved and used by the web tool.

| Model | R² on 90 test frames | RMSE on test frames | R², nested cross-validation on all 449 |
| --- | --- | --- | --- |
| Random forest (reference) | 0.80 | 0.72 | 0.80 |
| Extra trees | 0.81 | 0.70 | 0.77 |
| Gradient boosting | 0.81 | 0.70 | 0.78 |

Accuracy differs a lot by system. In nested cross-validation the R² within moment frames is 0.76 to 0.79,
but only 0.15 to 0.30 within concentrically or eccentrically braced frames.

The models are a preliminary screening aid. They do not replace pushover or response-history analysis,
they cover only the sampled values, and predictions for braced frames are indicative only.

## Citation

See `CITATION.cff`. Add the journal reference and DOI here after publication.

## Licence

Code: MIT (see `LICENSE`). Data: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

## Use of AI assistance

The data preprocessing, machine learning and plotting code and the web tool were written with the assistance
of Claude (model Claude Sonnet 5.6, Anthropic). The authors are responsible for checking them.
