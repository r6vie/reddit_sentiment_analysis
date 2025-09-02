# Final Project: Sentiment Analysis and Stock Prediction

This project investigates the relationship between Reddit sentiment and stock price movements. It includes data collection, exploratory data analysis, and sentiment analysis, followed by statistical correlation.

## Project Structure
1. **DanielWorkingNotebook.ipynb**: Performs sentiment analysis, correlation analysis and Granger causality test between Reddit sentiment scores and stock price changes.
2. **CSDS133_Final_Data_Collection.ipynb**: Fetches Reddit data and stock historical data.
3. **CSDS133_Final_EDA.ipynb**: Conducts exploratory data analysis on the collected data.

## Prerequisites
Ensure the following libraries are installed on your system:
- Python 3.x
- Required libraries:
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `scipy`
  - `finvader`
  - `statsmodels`
  - `wordcloud`
  - `praw`

Use the following command to install all dependencies:
```bash
pip install pandas numpy matplotlib seaborn scipy finvader statsmodels wordcloud praw
```

## How to Run the Project
1. Clone or download the repository containing the notebooks and data.
2. Set up API access for Reddit:
   - Create a Reddit app and obtain the `client_id`, `client_secret`, and `user_agent`.
   - Replace the placeholders in the Data Collection notebook with your credentials.
3. Run the notebooks in the following order:
   - `CSDS133_Final_Data_Collection.ipynb`: Collect the required Reddit and stock data.
   - `CSDS133_Final_EDA.ipynb`: Perform exploratory data analysis.
   - `DanielWorkingNotebook.ipynb`: Conduct sentiment analysis and correlation studies.
4. Accessing our data
   - Both professor Ozguner and Joy will be given access to out shared google drive so 
     Can access the data "CSDS 133 Final Project". 
   - The stock data and partitioned stock data is in the zip as they are files <1mb. The 
     original dataset from PRAW is about 7mb and we weren't sure what consituted a large file
     So we chose not to include it. All our data is accessable in the google drive however

## Output
- Visualizations of sentiment distribution and activity trends.
- CSV files containing processed data.
- Correlation results between sentiment and stock price movements.

## Notes
- Ensure all data files are in the correct relative paths before running the notebooks.
- Adjust the parameters in the Data Collection notebook to fetch more or fewer posts as needed.
- Running the Data Collection Notebook too much will upset the reddit devs

## References
- FinVader for sentiment analysis.
- Reddit API for data collection.
