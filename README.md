# ds_rhakia

This repository contains my data science assignment for analysing trader behaviour using the Bitcoin Fear & Greed index.


## Project overview
The goal of this project is to study how trader activity (such as trade volume and profit/loss) changes under different market sentiment conditions (Fear vs Greed).


## Repository structure
ds_rhakia/
├── notebook_1.ipynb
├── csv_files/
│ ├── trader_clean.csv
│ ├── trader_parsed_time.csv
│ ├── daily_summary.csv
│ ├── merged_daily.csv
│ ├── sentiment_processed.csv
│ └── top_insights_grouped_stats.csv
├── outputs/
│ ├── rolling_total_pnl.png
│ ├── pnl_by_sentiment.png
│ └── corr_matrix.png
└── ds_report.pdf


---

## How to run the notebook
1. Open `notebook_1.ipynb` in Google Colab or Jupyter Notebook.
2. Upload the raw datasets:
   - `historical_data.csv`
   - `fear_greed_index.csv`
3. Run the cells in order.
4. The notebook will generate cleaned CSV files in `csv_files/` and plots in `outputs/`.

---

## Notes
- Raw datasets are not committed to GitHub.
- All generated files are saved in the respective folders for easy review.

