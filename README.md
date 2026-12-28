# Hi, I'm William

Master of Data Science graduate from UC Irvine with an engineering background in computer vision, focused on turning data into decisions about growth, user behavior, and supply and demand trade-offs. Experienced in experiment design, A/B testing, survival analysis, and Bayesian modeling with SQL, Python, R, and AWS. Seeking Data Scientist and Data Analyst roles in the Bay Area.

U.S. citizen based in San Jose, CA. No sponsorship needed.

[![Portfolio](https://img.shields.io/badge/Portfolio-0F5C4D?style=for-the-badge&logo=vercel&logoColor=white)](https://william-chen.vercel.app/)
[![Rearview](https://img.shields.io/badge/Rearview-1A1A1A?style=for-the-badge)](https://rearview-driver.vercel.app/)
[![Resume](https://img.shields.io/badge/Resume-1A1A1A?style=for-the-badge)](https://william-chen.vercel.app/resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-1A1A1A?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/shengpeichen)

---
### Featured Projects

- [Rearview: Stacking Trade-offs in Food Delivery](https://github.com/ShengPeiWilliam/rearview) ([live](https://rearview-driver.vercel.app/)): Delivered for DoorDash for two months and built a dashboard from my own 465 deliveries. In my data, stacking saved me 1.6 minutes per order, but the second customer waited 8.1 more minutes.
- [Ad Campaign A/B Test: Statistical vs. Business Significance](https://github.com/ShengPeiWilliam/marketing-ab-testing): The lift across 588K users is statistically significant but practically negligible, until you look at who saw the most ads and when: the most-exposed 4% converted at 17.2% vs. 1.9%.
- [Citi Bike Demand Drivers by Rider Segment](https://github.com/ShengPeiWilliam/citibike-aws-pipeline): Bayesian structural time series on 1,065 days of trips. Members and casual riders respond to temperature alike, but working days split them by 1,000 rides a day.
- [Model Reliability on Small, Imbalanced Data](https://github.com/ShengPeiWilliam/bayesian-prior-sensitivity): Three Bayesian priors on subsamples of 20 to 189 rows. Positive-case count, not sample size, decides when estimates can be trusted.
- [Energy Load Forecasting: Sampling Cost vs. Accuracy](https://github.com/ShengPeiWilliam/energy-consumption-forecasting): XGBoost across three city zones. Sampling stable zones every 20 to 30 minutes cuts sensor and storage costs by 50% to 67% for only 1 to 2 points of MAPE.

### More Projects

**Marketplace and Experimentation**
- [Rearview Notes](https://github.com/ShengPeiWilliam/rearview-notes) ([live](https://shengpeiwilliam.github.io/rearview-notes/posts/03-can-kaplan-meier-help/)): One driving hunch per post, each checked against my own delivery data with one statistical idea. The latest: the 15-minute median wait I logged misses the orders I gave up on, and survival analysis lifts the honest figure to 19.
- [Cookie Cats Retention Experiment](https://github.com/ShengPeiWilliam/bayesian-ab-testing): Mobile game experiment on 90K players. One-day retention is inconclusive, while seven-day retention clearly favors the earlier gate.

**Statistical Modeling**
- [Synthetic Data Fidelity in Rare Strata](https://github.com/ShengPeiWilliam/mimic-synthetic-fidelity): CART-based synthesis on 70,954 MIMIC-IV ICU stays. Positive-case count, not sample size, decides what is estimable, and synthesis weakens the interaction regardless.
- [Bike Rental Count Regression (Poisson / NB GLM)](https://github.com/ShengPeiWilliam/bikerental-poisson): Count regression on daily bike rentals. Diagnoses severe overdispersion (variance/mean = 833) and resolves it with a Negative Binomial model.
- [Bike Rental Regression Baseline (OLS, Ridge, Lasso)](https://github.com/ShengPeiWilliam/bikerental-ml): Linear baseline for daily bike rentals, comparing OLS, Ridge, and Lasso under rolling-origin cross-validation with full residual diagnostics.

**Predictive Modeling**
- [Customer Churn Prediction](https://github.com/ShengPeiWilliam/telecom-churn-ml): Telecom churn classifier on 500K+ records. Traced a 32-point train/test accuracy gap to inconsistent splits and corrected it by restratifying.
- [StarCraft II Skill Classification](https://github.com/ShengPeiWilliam/skillcraft-ml): Reformulated a published pairwise task into 6-class classification, outperforming the baseline in 3 of 4 league pairs.

**Retrieval and Tools**
- [Two-Tower Retrieval](https://github.com/ShengPeiWilliam/movierec-two-towers): Two-tower neural retrieval for movie recommendation on 100K implicit feedback interactions, indexed in ChromaDB and served via FastAPI.
- [UCI Dataset Assistant (RAG)](https://github.com/ShengPeiWilliam/askuci): RAG chatbot that answers questions about 689 UCI ML Repository datasets.
- [PR Description Generator](https://github.com/ShengPeiWilliam/git-pr-generator): CLI that turns Git commits into structured PR descriptions, built on an agent skill framework.

---
### Experience

**Data Science Capstone Researcher**, University of California, Irvine (Sept. 2026 to Dec. 2026)
[Ethereum DApp Trend Analysis and Prediction](https://github.com/anishwac0311/Ethereum-Dapp-Trend-Analysis-and-Prediction)
- Noticed early size's weight drop from 33% to 19% after a market event; suspecting the market had changed, regrouped by market growth and rechecked in 2023 to 2024, showing the shift follows the market, not the event
- Compared logistic and Gompertz curves for 486 DApps and kept Gompertz, the better fit for 75% of successful ones; winners grew no faster but for longer, backing the team finding that early size alone nearly matches 27 features

**Project Engineer (Data Science Focus)**, SHINSOFT CO., LTD. (Aug. 2024 to Feb. 2025)
- Diagnosed that errors clustered by scene and proposed fine-tuning each camera to its own setting; as a first test, split 200K+ camera images by scene and fine-tuned an indoor model, lifting indoor accuracy by 15%
- Traced the root cause of recurring false alarms to too few examples of rare scenes rather than model capacity; generated synthetic images with a generative model (GAN) to fill the gap and retrained, improving precision by 5%
