# End-to-End Machine Learning Project: Student Exam Performance Predictor

A complete machine learning project that predicts a student's **math score** from demographic and academic inputs. It covers EDA, a modular training pipeline, hyperparameter tuning, a Flask web app, and deployment configuration for **AWS Elastic Beanstalk**.

## Features

- Exploratory data analysis and model experiments in Jupyter notebooks
- Modular pipeline: data ingestion, data transformation, model trainer
- Trains and compares 8 regression models using `GridSearchCV`, then selects the best by R² score
- Saves the preprocessor and best model as pickle files in `artifacts/`
- Flask web app with a form for live predictions
- Custom logging and exception handling
- AWS Elastic Beanstalk configuration (`.ebextensions`)

## Tech Stack

| Area | Tools |
|---|---|
| Language | Python 3.11 |
| ML | scikit-learn, XGBoost, CatBoost, pandas, NumPy |
| Web | Flask, HTML templates |
| Deployment | AWS Elastic Beanstalk |

## Models Compared

Random Forest, Decision Tree, Gradient Boosting, Linear Regression, K-Neighbors Regressor, XGBRegressor, CatBoost Regressor, AdaBoost Regressor.

## Input Features

| Feature | Type |
|---|---|
| `gender` | categorical |
| `race_ethnicity` | categorical |
| `parental_level_of_education` | categorical |
| `lunch` | categorical |
| `test_preparation_course` | categorical |
| `reading_score` | numeric (0-100) |
| `writing_score` | numeric (0-100) |

**Target:** `math_score`

## Project Structure

```
.
├── .ebextensions/        # AWS Elastic Beanstalk configuration
├── artifacts/            # train/test data, model.pkl, preprocessor.pkl
├── notebook/             # EDA and model training notebooks, dataset
├── src/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   ├── pipeline/
│   │   ├── predict_pipeline.py
│   │   └── train_pipeline.py
│   ├── exception.py
│   ├── logger.py
│   └── utils.py
├── templates/            # index.html, home.html
├── application.py        # Flask app (entry point for Elastic Beanstalk)
├── req.txt
└── setup.py
```

## Run Locally

```bash
# 1. Clone the repo
git clone https://github.com/Z0ROOOO/FirstProject.git
cd FirstProject

# 2. Create and activate an environment
python -m venv venv
venv\Scripts\activate          # Windows
# source venv/bin/activate     # Linux / macOS

# 3. Install dependencies
pip install -r req.txt

# 4. (Optional) Retrain the model and regenerate artifacts
python src/components/data_ingestion.py

# 5. Start the app
python application.py
```

Open `http://127.0.0.1:5000/predictdata` in your browser.

## Deployment

The app is configured for **AWS Elastic Beanstalk**:

- `application.py` exposes the Flask object named `application`, which is the name Elastic Beanstalk looks for.
- `.ebextensions/python.config` points Elastic Beanstalk at `application:application`.
- `req.txt` lists the dependencies installed on the environment.

## Screenshots

_Add screenshots here: the prediction form and an example prediction._

## Related Repository

A Docker + GitHub Actions CI/CD version of this project, deploying to AWS ECR and EC2, is in [AWS-CI-CD-Projects](https://github.com/Z0ROOOO/AWS-CI-CD-Projects).

## Author

**Abhay Singh**
GitHub: [Z0ROOOO](https://github.com/Z0ROOOO)
