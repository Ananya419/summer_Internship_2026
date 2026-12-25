# Bluestock Fintech Summer Internship 2026

Work from my Data Analyst internship at Bluestock Fintech (May to July 2026). The repository holds two projects.

## 1. N100 Financial Intelligence (solo project)
Folder: [n100_financial_intelligence](n100_financial_intelligence)

An analytics platform for the Nifty 100 companies:
- **ETL** ([src/etl](n100_financial_intelligence/src/etl)): validates, normalises and loads raw financial data into SQLite
- **Ratio engine** ([src/analytics](n100_financial_intelligence/src/analytics)): profitability, valuation, cash-flow KPIs and CAGR
- **Screener** ([src/screener](n100_financial_intelligence/src/screener)): six preset screening strategies, configured in [screener_config.yaml](n100_financial_intelligence/config/screener_config.yaml)
- **Peer comparison and k-means clustering** of companies
- **FastAPI service** ([src/api](n100_financial_intelligence/src/api)) and an **eight-page Streamlit dashboard** ([src/dashboard](n100_financial_intelligence/src/dashboard))
- **Tests** for the ETL, KPIs, screener and API ([tests](n100_financial_intelligence/tests))

## 2. Mutual Fund Analytics (capstone)
Files at the repository root.

- **Data cleaning and SQL loading** ([src/day2_data_cleaning_db.py](src/day2_data_cleaning_db.py)) into a star-schema SQLite database, described in [data_dictionary.md](data_dictionary.md) and [sql/schema.sql](sql/schema.sql)
- **Performance analytics and fund scorecards** ([src/day4_performance_analytics.py](src/day4_performance_analytics.py))
- **Advanced analytics** ([src/day6_advanced_analytics.py](src/day6_advanced_analytics.py)) and EDA notebooks in [notebooks](notebooks)
- Charts in [outputs/charts](outputs/charts) and a presentation deck in [outputs](outputs)

**Run the capstone pipeline:** `pip install -r requirements.txt` then `python run_pipeline.py`

## Tech
Python, Pandas, NumPy, SQL (SQLite, SQLAlchemy), Matplotlib, Seaborn, scikit-learn, FastAPI, Streamlit, Jupyter