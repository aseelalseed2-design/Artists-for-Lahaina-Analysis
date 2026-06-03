[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aseelalseed2-design/Artists-for-Lahaina-Analysis/blob/main/notebook.ipynb)
# Artists for Lahaina 2023: Charity Auction Data Cleaning

## 🎯 Project Objective
This project focuses on transforming raw, unstructured charity auction data into a clean, analytical format. By processing the dataset, we aim to uncover insights into fundraising performance, valuation accuracy, and artist contributions.

## 🛠️ Tech Stack
* **Python**: Data processing and cleaning.
* **Pandas**: Structural data manipulation.
* **Regular Expressions (re)**: Parsing unstructured text fields.
* **Tableau**: Visualizing performance insights and executive reporting.

## 📋 Project Workflow
1. **Data Loading**: Importing the raw `lahaina_auction_raw_data.csv`.
2. **Text Cleaning**: Parsing and standardizing monetary values (Estimated Value vs. Winning Bid).
3. **Feature Engineering**: Creating a `bid_to_value_ratio` to assess auction efficiency.
4. **Data Export**: Generating a clean `art_auction_cleaned.csv` ready for Tableau integration.

## 📊 Key Findings
* The project successfully parsed 968 entries.
* Established a strong positive correlation between estimated values and final bids, confirming a robust valuation model.
* Identified high-impact "star pieces" that exceeded expectations, driving the overall fundraising success.

## 🚀 How to Run
1. Open the project in **Google Colab**.
2. Upload the `lahaina_auction_raw_data.csv` file.
3. Run the notebook to generate the `art_auction_cleaned.csv`.
4. Import the cleaned file into **Tableau** for final visualization.

## 🔗 Repository Contents
- `notebook.ipynb`: The complete Python data cleaning pipeline.
- `art_auction_cleaned.csv`: The processed dataset optimized for analysis.
- `lahaina_auction_raw_data.csv`: The original raw data source.
