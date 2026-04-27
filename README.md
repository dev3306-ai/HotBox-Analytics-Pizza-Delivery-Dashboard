# HotBox Analytics: Pizza Delivery Dashboard

**Live Dashboard:** [View on Tableau Public](https://public.tableau.com/views/HOTBOX/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

Project skeleton for HotBox Analytics, a pizza delivery analytics and dashboard project. This project involves comprehensive data cleaning, exploratory data analysis, and the preparation of a pizza delivery dataset for further dashboard creation.

## Project Structure

- `data/raw/`: Contains the raw source CSV files.
- `data/processed/`: Contains the cleaned and processed datasets (e.g., `pizza_data_cleaned.csv`).
- `notebooks/`: Contains the exploratory data analysis notebook (`hotbox_eda.ipynb`).
- `dashboard/`: Contains the Tableau workbook (`HotBox-Pizza Delivery Analytics.twb`).
- `assets/`: Directory for dashboard screenshots and other related images.
- `requirements.txt`: Python dependencies needed to run the notebook and dashboard.

## Quick Start

1. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows use: .venv\Scripts\activate
   ```

2. Install the necessary dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Launch the Jupyter Notebook for data cleaning and EDA:
   ```bash
   jupyter lab notebooks/hotbox_eda.ipynb
   ```

4. View the interactive dashboard:
   The completed dashboard is available online. [Click here to view it on Tableau Public](https://public.tableau.com/views/HOTBOX/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link).

## Key Insights

Based on the initial Exploratory Data Analysis:
1. Peak hour orders take longer on average, with delivery duration spiking during busy periods.
2. Stormy weather has the highest delay rate and longest average delivery time.
3. XL pizzas generate the highest average order value.
4. Promo orders tend to have a lower average order value, indicating discount-driven behavior.
5. Evenings (6-9 PM) are the busiest order windows across all months.
6. Customer ratings are consistently highest for Veg pizzas.
7. Digital Wallet and UPI dominate payment methods, indicating strong cashless adoption.

## Notes

- Replace the sample CSV headers with actual schema if needed.
- The Tableau workbook is provided in the `dashboard/` directory.
