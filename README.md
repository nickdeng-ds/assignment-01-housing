# King County house sales

CISC7204 Assignment 01, Module 06 Final Project. This portfolio copy of the submitted notebook explores whether floor area, waterfront status and other recorded features help explain house sale prices in King County, Washington.

The analysis compares waterfront and non-waterfront price distributions, estimates the relationship between above-ground floor area and sale price, and compares linear, polynomial and Ridge regressions. The submitted run reported a Pearson correlation of 0.606 between above-ground area and price. On its one 15% held-out split, linear Ridge had an R² of 0.6479 and second-order polynomial Ridge had an R² of 0.7040. The split provides a limited estimate of predictive performance. Median imputation precedes the split in this coursework version, so an improved evaluation would fit preprocessing on training data and use a time-based validation design.

![King County sale-price distribution by waterfront status](waterfront-prices.png)

The box plot labels the two groups **Non-waterfront** and **Waterfront**. The dollar axis shows sale prices and the dots mark observations beyond the standard 1.5× interquartile-range whiskers.

![Relationship between above-ground floor area and sale price for King County homes](sale-price-and-floor-area.png)

## Reproduce

Install the dependencies with `python -m pip install -r requirements.txt`. Run `jupyter notebook analysis.ipynb` from this directory, then run all cells. The notebook uses a local `kc_house_data_NaN.csv` when supplied. Otherwise it downloads the file from the [IBM Skills Network course distribution](https://cf-courses-data.s3.us.cloud-object-storage.appdomain.cloud/IBMDeveloperSkillsNetwork-DA0101EN-SkillsNetwork/labs/FinalModule_Coursera/data/kc_house_data_NaN.csv).

The portfolio copy contains analysis code and derived figures. The raw dataset is hosted by its course provider and remains subject to its terms. The original data include record identifiers and location fields. The notebook drops identifier columns before analysis and the portfolio does not distribute the raw file.
