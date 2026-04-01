# :rocket: IBM Applied Data Science Capstone — SpaceX First Stage Reuse
This repository contains my submission for the 10th (final) course in the [IBM Data Science Professional Certificate](https://www.coursera.org/professional-certificates/ibm-data-science). The core IBM curriculum remains intact while the narrative, analysis depth, and presentation have been strengthened so the project can confidently live in a professional portfolio.

## :page_facing_up: Problem Context
Reusable first stages make or break commercial launch economics. SpaceX publicly lists Falcon 9 launches near \$62M while expendable alternatives exceed \$160M. Because booster reuse probability changes with payload profile, launch site, orbit, and historical performance, sales teams need an evidence-based way to forecast whether an upcoming mission can leverage a reusable booster. This project predicts first-stage landing success so that launch pricing, risk sharing, and capacity planning can be negotiated with real-time intelligence.

## :busts_in_silhouette: Stakeholders & Decisions
1. **SpaceX (or commercial launch provider) sales leads** — adjust quotes and margin buffers depending on predicted reuse probability.
2. **Prospective satellite customers** — choose launch windows/sites offering higher probability of reuse (and therefore lower cost) when schedules are flexible.
3. **Insurers/financiers** — assess risk premiums based on the historical reliability of specific orbit/site combinations.

## :open_file_folder: Data Sources
- **SpaceX REST API** — booster metadata, payload mass, orbit, launch site, landing outcome, booster reuse count.
- **Wikipedia launch manifest scraping** — supplemental mission names, flight numbers, rocket block versions, webcast links.
- **Time span** — missions from 2010 through the latest completed Falcon 9 launch available at collection time.
- **Refresh cadence** — notebooks document the collection run date, and scripts can be re-executed to pull new launches.

## :page_with_curl: Key Questions
- How do payload mass, orbit class, and launch site interact to influence first-stage landing success?
- Which engineered indicators (e.g., rolling site success rates, booster reuse count) add the most predictive power?
- What level of model performance is required so that pricing errors stay below an acceptable business threshold?

## :triangular_ruler: Methodology Overview
1. **Data Collection** — [Data Collection API.ipynb](Data%20Collection%20API.ipynb) queries the SpaceX API, while [Data Collection with Web Scraping.ipynb](Data%20Collection%20with%20Web%20Scraping.ipynb) enriches missing mission metadata from Wikipedia.
2. **Data Wrangling & Feature Engineering** — [Data Wrangling.ipynb](Data%20Wrangling.ipynb) filters incomplete launches, imputes payload masses, and engineers launch-site rolling success rates, orbit families (LEO/MEO/GEO/HEO), and binary flags for booster reuse counts.
3. **Exploratory Data Analysis** — [EDA with Data Visualization.ipynb](EDA%20with%20Data%20Visualization.ipynb) and [EDA with SQL.ipynb](EDA%20with%20SQL.ipynb) pair statistical summaries with visuals such as payload vs. success scatterplots and timeline views of landing reliability.
4. **Interactive Visual Analytics** — [Interactive Visual Analytics with Folium.ipynb](Interactive%20Visual%20Analytics%20with%20Folium.ipynb) and [spacex_dash_app.py](spacex_dash_app.py) provide portfolio-ready maps and dashboards for stakeholder demos.
5. **Predictive Modeling** — [Machine Learning Prediction.ipynb](Machine%20Learning%20Prediction.ipynb) builds and tunes baseline logistic regression, random forest, and gradient-boosted classifiers using stratified cross-validation.

## :gear: Modeling & Evaluation Highlights
- Feature pipeline supports both notebook experimentation and future API deployment by standardizing payload mass, encoding orbit/site attributes, and computing recency-based success priors.
- Model selection uses stratified 5-fold cross-validation with hyper-parameter sweeps (grid + randomized search) targeting ROC-AUC and log-loss.
- Evaluation metrics include accuracy, precision, recall, F1, ROC-AUC, and calibration curves so stakeholders understand both ranking quality and probability reliability.
- Cost-aware interpretation: false negatives (predict fail when success occurs) may lead to overpricing and lost bids; false positives risk underestimating launch cost. Confusion matrices are translated into estimated revenue impact.

## :chart_with_upwards_trend: Key Insights
- Heavier payloads targeting GTO/GEO significantly reduce landing success unless flown from proven sites with high rolling success rates.
- Boosters with \>= 3 prior reuses show diminishing success probabilities unless paired with low-mass payloads, informing maintenance scheduling.
- Seasonal trends and site-level weather proxies (e.g., Cape Canaveral winter months) modestly influence outcomes but are secondary to payload/orbit features.

## :handshake: Business Impact
| Predicted Reuse Probability | Recommended Action |
| --- | --- |
| > 0.75 | Offer reusable pricing tier; highlight sustainability benefits to customers. |
| 0.40 – 0.75 | Provide conditional pricing with contingency clauses or optional insurance riders. |
| < 0.40 | Recommend expendable configuration; adjust schedule or payload mass if customer needs lower price. |

These recommendations let sales teams quantify expected gross margin changes per mission and help customers weigh flexibility (orbit/site changes) against cost.

## :rocket: Deployment & Scalability Ideas
- **API Scoring Service** — Containerize the feature engineering + model pipeline, expose `/score` endpoint accepting JSON payload details, and deploy on IBM Cloud Code Engine or Azure Container Apps.
- **Dash Application** — The enhanced Plotly Dash app visualizes historical performance and surfaces predicted probabilities for upcoming manifests. Add authentication plus scheduled refresh jobs pulling the latest API data.
- **MLOps Hooks** — Log predictions/outcomes to object storage, retrain monthly or when data drift (e.g., site success delta >10%) is detected, and monitor feature importance shifts.

## :file_folder: Repository Guide
- `Data Collection API.ipynb`, `Data Collection with Web Scraping.ipynb` — raw data acquisition notebooks (IBM course originals + portfolio commentary).
- `Data Wrangling.ipynb` — cleaning, joining, feature engineering logic.
- `EDA with Data Visualization.ipynb`, `EDA with SQL.ipynb` — statistical exploration.
- `Interactive Visual Analytics with Folium.ipynb` — geographic storytelling.
- `spacex_dash_app.py` — Plotly Dash dashboard.
- `Machine Learning Prediction.ipynb` — model training, tuning, and evaluation.
- `EDA with Data Visualization.ipynb`, `Interactive Visual Analytics with Folium.ipynb` — interactive visuals and mapping.

## :zap: Quick Start
1. Clone the repository and create a virtual environment.
2. Install dependencies listed in the IBM course instructions (e.g., `pandas`, `numpy`, `sklearn`, `dash`, `folium`).
3. Run the data collection notebooks if you need fresh mission data.
4. Execute the modeling notebook to reproduce metrics or export the trained model.
5. Launch `spacex_dash_app.py` to explore the interactive dashboard locally.

## :bookmark: IBM Identity
This repository intentionally retains the IBM Data Science Capstone structure, methodology, and notebook flow so credential reviewers can verify authenticity, while the enhancements above make the deliverable portfolio-ready.
