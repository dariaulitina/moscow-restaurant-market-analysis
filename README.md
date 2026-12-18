# Moscow Food Service Market Analysis

Exploratory analysis of Moscow's food service market to identify opportunities for a new establishment.

## Data
`rest_info.csv` (8,406 records) and `rest_price.csv` (4,058 records), joined by establishment ID. The data cover categories, locations, opening hours, ratings, chain status, seating capacity and prices. Raw datasets are not included.

## Approach
- Data inspection, missing value analysis, text normalization and duplicate removal.
- Exploratory analysis of categories, districts, chain status, seating, ratings and prices.
- Phi_K association analysis and business recommendations.

## Results
- 8,401 establishments after cleaning; 5 duplicate records removed.
- 5,199 independent establishments (61.89%) and 3,202 chain establishments (38.11%).
- Central district has the highest mean bill (RUB 1,191.06); South-Eastern district the lowest (RUB 654.10).
- Price category has the strongest observed Phi_K association with rating (0.24) among the features examined. Group means increase with price category.

## Usage
Install dependencies with `pip install -r requirements.txt` and open the notebook in Jupyter. Authorized access to the original data is required for reproduction.
