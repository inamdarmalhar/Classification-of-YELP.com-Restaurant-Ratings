# Classification of Yelp Restaurant Ratings

Which restaurant attributes predict a highly rated dining experience? This graduate team project at Stevens Institute of Technology (Spring 2017) used the Yelp academic business dataset to classify restaurants into rating tiers and identify the attributes that matter most.

## Highlights
- **Best model:** a random forest classifier with **82% accuracy**. It outperformed logistic regression and a PCA plus logistic regression pipeline.
- **Data prep:** cleaned nested and hierarchical JSON business attributes in R and converted them to a SAS dataset (`.sas7bdat`).
- **Features:** 15+ business attributes, including alcohol, ambience, parking, noise level, price range, delivery, reservations, outdoor seating, and kid-friendliness.
- **Target:** restaurants grouped into two tiers by Yelp star rating.

## Approach
1. **Data preparation (R):** flattened attribute arrays, encoded categorical attributes numerically, and filtered to restaurants only.
2. **Modeling (SAS):**
   - logistic regression on the encoded attributes
   - principal component analysis to reduce correlated features, followed by logistic regression
   - a random forest classifier to rank attribute importance
3. **Evaluation:** compared model accuracy and analyzed the most important attributes.

## Repository contents
| File | Description |
|---|---|
| `Project Report_Classification of YELP.com Restaurant Reviews.pdf` | Full report: methodology, results, and appendices |
| `SAS_code_final_business_dummy1.sas` | SAS code for data load, formatting, and modeling |

## Tech stack
SAS · R (tidyverse) · random forest · logistic regression · PCA

## Team
This was a team project for a graduate course at Stevens Institute of Technology. I was the **BI and insights lead**: I turned model outputs into findings about which attributes drive top-tier ratings, and I led the analysis and reporting of results.

*Data source: [Yelp Open Dataset](https://www.yelp.com/dataset), used for academic purposes. The raw dataset isn't redistributed here; download it from Yelp to reproduce the analysis.*
