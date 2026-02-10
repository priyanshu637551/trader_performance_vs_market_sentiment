Objective

This project analyzes how Bitcoin market sentiment (Fear and Greed Index) affects trader behavior and performance on Hyperliquid. The goal is to identify patterns that can inform smarter trading strategies.

Datasets Used

Fear Greed sentiment dataset containing daily market classification

Historical Hyperliquid trader data containing trade level information such as PnL, size, timestamp, and account

Methodology

Cleaned both datasets and checked for missing values and duplicates

Converted timestamps to a common Date format for alignment

Merged trade data with daily sentiment classification

Created key daily metrics per trader:

Daily PnL

Number of trades

Average trade size as leverage proxy

Win rate

Compared these metrics across different sentiment states

Segmented traders into:

High size vs Low size traders

Frequent vs Infrequent traders

Visualized patterns using bar charts to derive insights

Key Insights

Traders generate higher profits during Fear and Extreme Fear compared to Greed periods

Win rate is higher during Greed but overall PnL is lower, indicating small wins and large losses

Traders execute more trades during Fear periods

Average trade size is highest during Fear, indicating larger position taking

High size traders perform very well in Fear but poorly in Greed

Frequent traders overtrade during Greed and reduce profitability

Strategy Recommendations

Reduce position size and avoid overtrading during Greed periods

Use larger position sizes during Fear periods where volatility creates opportunity

Frequent traders should limit trade count during Greed days

Risk management rules should adapt dynamically to market sentiment

How to Run

Place datasets inside folders:

fg/ for fear greed CSV

hd/ for historical trades CSV

Open the notebook and run cells sequentially

Charts and insights will be generated automatically

Outputs

Clean merged dataset with daily trader metrics

Charts comparing behavior across sentiments

Trader segmentation analysis

Actionable strategy insights
