<p align="center">
  <img src="assets/header.svg" width="100%" alt="Animated banner: turning data into predictions, shipping production ML systems, building live data products">
</p>

### Products

Source code is private. These are live products I build and operate.

| Product | Description |
|:--|:--|
| [**SocialIntel**](https://socialintel.io) | Dataset marketplace with 100+ social media sources and custom datasets delivered in 1-3 days |
| [**PulseAggregator**](https://pulseaggregator.com) | Live news aggregation platform covering 15,000+ sources, built with Next.js |
| [**FinPull**](https://finpull.app) | Market context for traders, analysts and AI agents. Source and delay shown on every price. |

<img src="assets/divider.svg" width="100%" alt="">

### Projects

Full write-ups are in each repository. Pretrained models are hosted on Hugging Face and notebooks on Kaggle.

<table>
<tr>
<th align="left" width="20%">Project</th>
<th align="left">Overview</th>
<th align="left" width="20%">Tools</th>
<th align="left" width="9%">Links</th>
</tr>
<tr>
<th colspan="4" align="left">MACHINE LEARNING &nbsp;<sub>(5) &nbsp;Model comparison and evaluation</sub></th>
</tr>
<tr>
<td valign="top"><b>Churn Boosting Showdown</b></td>
<td valign="top">XGBoost, LightGBM and CatBoost compared on one churn task. Test ROC-AUC between 0.838 and 0.848</td>
<td valign="top"><code>XGBoost</code> <code>LightGBM</code> <code>CatBoost</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/churn-boosting-showdown">Code</a><br><a href="https://huggingface.co/hexsyro/churn-boosting-model">Model</a></td>
</tr>
<tr>
<td valign="top"><b>Ride Demand Forecaster</b></td>
<td valign="top">Feature engineering reduced test RMSE from 952 to 221 with the same Random Forest</td>
<td valign="top"><code>scikit-learn</code> <code>Pandas</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/ride-demand-forecaster">Code</a><br><a href="https://huggingface.co/hexsyro/ride-demand-model">Model</a></td>
</tr>
<tr>
<td valign="top"><b>Loan Default Detective</b></td>
<td valign="top">Six classifiers compared on shared metrics, including a data leak that was identified and removed</td>
<td valign="top"><code>scikit-learn</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/loan-default-detective">Code</a><br><a href="https://huggingface.co/hexsyro/loan-default-model">Model</a></td>
</tr>
<tr>
<td valign="top"><b>Complaint Triage</b></td>
<td valign="top">TF-IDF and LinearSVC model that routes consumer complaints into 10 product categories</td>
<td valign="top"><code>scikit-learn</code> <code>TF-IDF</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/complaint-triage">Code</a><br><a href="https://huggingface.co/hexsyro/complaint-triage-model">Model</a></td>
</tr>
<tr>
<td valign="top"><b>Kaggle Dress Rehearsal</b></td>
<td valign="top">Cross-validation, three hyperparameter search strategies and a leaderboard-overfitting simulation</td>
<td valign="top"><code>scikit-learn</code> <code>Optuna</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/kaggle-dress-rehearsal">Code</a><br><a href="https://www.kaggle.com/code/hexsyro/kaggle-dress-rehearsal">Notebook</a></td>
</tr>
<tr>
<th colspan="4" align="left">PRODUCTION ML &nbsp;<sub>(2) &nbsp;Deployable services and pipelines</sub></th>
</tr>
<tr>
<td valign="top"><b>Late-Delivery Batch Predictor</b></td>
<td valign="top">Rerun-safe batch predictions from PostgreSQL with input validation, run logging and scheduling</td>
<td valign="top"><code>PostgreSQL</code> <code>scikit-learn</code> <code>pytest</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/late-delivery-batch-predictor">Code</a><br><a href="https://huggingface.co/hexsyro/late-delivery-model">Model</a></td>
</tr>
<tr>
<td valign="top"><b>Diamond Price API</b></td>
<td valign="top">FastAPI prediction service with request validation, API-key authentication, tests and Docker</td>
<td valign="top"><code>FastAPI</code> <code>Pydantic</code> <code>Docker</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/diamond-price-api">Code</a><br><a href="https://huggingface.co/hexsyro/diamond-price-model">Model</a><br><a href="https://www.youtube.com/watch?v=TCdO8lpeYqo">Timelapse</a></td>
</tr>
<tr>
<th colspan="4" align="left">DATA ANALYSIS &nbsp;<sub>(4) &nbsp;Exploration and visualization</sub></th>
</tr>
<tr>
<td valign="top"><b>Neighborhood Pulse</b></td>
<td valign="top">Business category and rating analysis for Florida cities using Yelp data</td>
<td valign="top"><code>Pandas</code> <code>Matplotlib</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/neighborhood-pulse">Code</a><br><a href="https://www.kaggle.com/code/hexsyro/neighborhood-pulse">Notebook</a></td>
</tr>
<tr>
<td valign="top"><b>Recipe Rescue</b></td>
<td valign="top">Relationship between recipe complexity and user ratings in Food.com data</td>
<td valign="top"><code>Pandas</code> <code>NumPy</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/recipe-rescue">Code</a><br><a href="https://www.kaggle.com/code/hexsyro/recipe-rescue">Notebook</a></td>
</tr>
<tr>
<td valign="top"><b>Spotify Mood Ring</b></td>
<td valign="top">Year-over-year changes in the musical mood of popular songs across genres</td>
<td valign="top"><code>Pandas</code> <code>BeautifulSoup</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/spotify-mood-ring">Code</a><br><a href="https://www.kaggle.com/code/hexsyro/spotify-mood-ring">Notebook</a></td>
</tr>
<tr>
<td valign="top"><b>Gym Class Heroes</b></td>
<td valign="top">Exploratory analysis of the factors behind workout performance</td>
<td valign="top"><code>Seaborn</code> <code>Pandas</code></td>
<td valign="top" nowrap><a href="https://github.com/hexsyro/gym-class-heroes">Code</a><br><a href="https://www.kaggle.com/code/hexsyro/gym-class-heroes">Notebook</a></td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" alt="">

### Project Previews

<table>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hexsyro/churn-boosting-showdown"><img src="https://raw.githubusercontent.com/hexsyro/churn-boosting-showdown/HEAD/outputs/figures/all_libraries_loss.png" alt="Churn Boosting Showdown chart" width="280" height="126"></a><br>
<b>Churn Boosting Showdown</b><br><sub>Training vs validation loss</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hexsyro/ride-demand-forecaster"><img src="https://raw.githubusercontent.com/hexsyro/ride-demand-forecaster/HEAD/outputs/figures/rmse_by_stage.png" alt="Ride Demand Forecaster chart" width="280" height="165"></a><br>
<b>Ride Demand Forecaster</b><br><sub>Test RMSE by data stage</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hexsyro/loan-default-detective"><img src="https://raw.githubusercontent.com/hexsyro/loan-default-detective/HEAD/outputs/figures/roc_curves.png" alt="Loan Default Detective chart" width="168" height="170"></a><br>
<b>Loan Default Detective</b><br><sub>ROC curves, six classifiers</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hexsyro/complaint-triage"><img src="https://raw.githubusercontent.com/hexsyro/complaint-triage/HEAD/outputs/figures/confusion_matrix.png" alt="Complaint Triage chart" width="217" height="170"></a><br>
<b>Complaint Triage</b><br><sub>Confusion matrix</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hexsyro/kaggle-dress-rehearsal"><img src="https://raw.githubusercontent.com/hexsyro/kaggle-dress-rehearsal/HEAD/outputs/figures/leaderboard_probing.png" alt="Kaggle Dress Rehearsal chart" width="273" height="170"></a><br>
<b>Kaggle Dress Rehearsal</b><br><sub>Leaderboard overfitting test</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hexsyro/neighborhood-pulse"><img src="https://raw.githubusercontent.com/hexsyro/neighborhood-pulse/HEAD/outputs/business_categories.png" alt="Neighborhood Pulse chart" width="272" height="170"></a><br>
<b>Neighborhood Pulse</b><br><sub>Category mix by city</sub>
</td>
</tr>
<tr>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hexsyro/recipe-rescue"><img src="https://raw.githubusercontent.com/hexsyro/recipe-rescue/HEAD/outputs/complexity_rating_by_category.png" alt="Recipe Rescue chart" width="280" height="168"></a><br>
<b>Recipe Rescue</b><br><sub>Complexity vs rating by category</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hexsyro/spotify-mood-ring"><img src="https://raw.githubusercontent.com/hexsyro/spotify-mood-ring/HEAD/outputs/valence_by_genre_lines.png" alt="Spotify Mood Ring chart" width="280" height="163"></a><br>
<b>Spotify Mood Ring</b><br><sub>Valence trend by genre</sub>
</td>
<td align="center" valign="top" width="33%">
<a href="https://github.com/hexsyro/gym-class-heroes"><img src="https://raw.githubusercontent.com/hexsyro/gym-class-heroes/HEAD/outputs/questions/duration_vs_calories_burned.png" alt="Gym Class Heroes chart" width="280" height="168"></a><br>
<b>Gym Class Heroes</b><br><sub>Duration vs calories burned</sub>
</td>
</tr>
</table>

### Other Projects

| Project | Description |
|:--|:--|
| [**Goodreads Quote Scraper**](https://github.com/hexsyro/Goodreads-quote-scraper) | First project. A Python web scraper that extracts quotes from Goodreads and saves them to CSV |
| [**Phonq**](https://github.com/hexsyro/Phonq) | Hobby project. An open-source music platform focused on phonk music |
| [**Diamond Price API**](https://github.com/hexsyro/diamond-price-api) | Latest project. A validated, API-key-protected service that estimates diamond prices from physical attributes |

<img src="assets/divider.svg" width="100%" alt="">

### Tech Stack

| Area | Tools |
|:--|:--|
| **Data & ML** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-253858?style=flat-square) ![LightGBM](https://img.shields.io/badge/LightGBM-298438?style=flat-square) ![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black) ![Optuna](https://img.shields.io/badge/Optuna-005CAF?style=flat-square) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square) |
| **Backend & Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) |
| **MLOps & DevOps** | ![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white) ![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) |

<img src="assets/divider.svg" width="100%" alt="">

### Get in Touch

Open to freelance work and collaboration. The quickest way to reach me is on X - [@hexsyro](https://x.com/hexsyro)

#### My Coding Playlist -> [DARK UNDERGROUND](https://open.spotify.com/playlist/0ts6FcYHuLANOyuE2haPpx)
