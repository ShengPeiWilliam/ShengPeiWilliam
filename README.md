# Hi, I'm William

Master of Data Science graduate from UC Irvine with an engineering background in computer vision, focused on turning data into decisions about growth, user behavior, and supply and demand trade-offs. Experienced in experiment design, A/B testing, survival analysis, and Bayesian modeling with SQL, Python, R, and AWS. Seeking Data Scientist and Data Analyst roles in the Bay Area.

U.S. citizen based in San Jose, CA. No sponsorship needed.

[![Portfolio](https://img.shields.io/badge/Portfolio-0F5C4D?style=for-the-badge&logo=vercel&logoColor=white)](https://william-chen.vercel.app/)
[![Rearview](https://img.shields.io/badge/Rearview-1A1A1A?style=for-the-badge)](https://rearview-driver.vercel.app/)
[![Resume](https://img.shields.io/badge/Resume-1A1A1A?style=for-the-badge)](https://william-chen.vercel.app/resume.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-1A1A1A?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/shengpeichen)

---
### Projects

- [Rearview: Stacking Trade-offs in Food Delivery](https://github.com/ShengPeiWilliam/rearview) ([live](https://rearview-driver.vercel.app/)): Delivered for DoorDash for two months and built a dashboard from my own 465 deliveries. In my data, stacking saved me 1.6 minutes per order, but the second customer waited 8.1 more minutes.
- [Ad Campaign A/B Test: Statistical vs. Business Significance](https://github.com/ShengPeiWilliam/marketing-ab-testing): The lift across 588K users is statistically significant but practically negligible, until you look at who saw the most ads and when: the most-exposed 4% converted at 17.2% vs. 1.9%.
- [Citi Bike Demand Drivers by Rider Segment](https://github.com/ShengPeiWilliam/citibike-aws-pipeline): Bayesian structural time series on 1,065 days of trips. Members and casual riders respond to temperature alike, but working days split them by 1,000 rides a day.
- [Model Reliability on Small, Imbalanced Data](https://github.com/ShengPeiWilliam/bayesian-prior-sensitivity): Three Bayesian priors on subsamples of 20 to 189 rows. Positive-case count, not sample size, decides when estimates can be trusted.
- [Energy Load Forecasting: Sampling Cost vs. Accuracy](https://github.com/ShengPeiWilliam/energy-consumption-forecasting): XGBoost across three city zones. Sampling stable zones every 20 to 30 minutes cuts sensor and storage costs by 50% to 67% for only 1 to 2 points of MAPE.

More projects on my [portfolio](https://william-chen.vercel.app/).

---
### Experience

**Data Science Capstone Researcher**, University of California, Irvine (Sept. 2026 to Dec. 2026)
[Ethereum DApp Trend Analysis and Prediction](https://github.com/anishwac0311/Ethereum-Dapp-Trend-Analysis-and-Prediction)
- Noticed early size's weight drop from 33% to 19% after a market event; suspecting the market had changed, regrouped by market growth and rechecked in 2023 to 2024, showing the shift follows the market, not the event
- Compared logistic and Gompertz curves for 486 DApps and kept Gompertz, the better fit for 75% of successful ones; winners grew no faster but for longer, backing the team finding that early size alone nearly matches 27 features

**Project Engineer (Data Science Focus)**, SHINSOFT CO., LTD. (Aug. 2024 to Feb. 2025)
- Diagnosed that errors clustered by scene and proposed fine-tuning each camera to its own setting; as a first test, split 200K+ camera images by scene and fine-tuned an indoor model, lifting indoor accuracy by 15%
- Traced the root cause of recurring false alarms to too few examples of rare scenes rather than model capacity; generated synthetic images with a generative model (GAN) to fill the gap and retrained, improving precision by 5%
