# CUATS Coding Challenge
Added all strategies here and backtested them over Jan 2014-Dec 2024 period(changed the actual strategy period in order for it to be same for each)

Results + Descritptions:
Momentum Strategy  - The momentum strategy buys assets with the strongest past return (12-month or 1-month) and
expects them to outperform assets with the lowest past return. Value strategy buys assets that are
fundamentally cheap and intends to gain on the assets' reversion to their long-term means. The
combined long-short strategy allows the investor to secure market-neutral exposure to gains from
both anomalies.
Sharpe Ratio	0.456
Alpha	0.009
Net Profit (%)	+137.249%
Drawdown (%)	14.400%

Monthly Macro Factor Cross-Asset Rotation

The strategy is a monthly, macro factor driven cross asset rotation that allocates capital to the subset of SPY (US equities), GLD (gold), BND (US aggregate bonds), and BTCUSD (bitcoin) expected to deliver positive returns over the next 21 trading days.

Sharpe Ratio	0.775
Alpha	0.069
Net Profit (%)	+683.41%
Drawdown (%)	41.900%

VIX trading strategies using long positions in VIX options because of the limited risk associated with a VIX options holding (compared with a high risk associated with a holding of VIX futures)

The investment universe consists of options on the VIX Index. The option trades are triggered when the daily roll–the spread between front VIX futures and the VIX, divided by the number of business days until the settlement of the VIX futures contract- is less than -0.10 VIX futures point in the case of backwardation and greater than +0.10 point in the case of contango. Trader purchases the closest to expiration at-the-money VIX calls when the VIX futures curve is in backwardation and purchases the closest to expiration at-the-money VIX puts when the VIX futures curve is in contango. Trades are entered and exited at the mid-point of closing bid-ask quotes, and new trades are entered as soon as they are triggered. The holding period for each trade is five business days. We estimate that 5% of the trading account is used for each trade, and backtested results from academic paper are scaled accordingly (5-day return from exhibit 6 is multiplicated by 1/20).

Sharpe Ratio	
Alpha	
Net Profit (%)	+%
Drawdown (%)	%

Expected options returns using machine learning

The Expected Options Return Predictability Algorithm is a machine learning-driven trading strategy designed to forecast future returns of equities and execute informed long and short positions. By leveraging historical price data and advanced predictive models, the algorithm aims to capitalize on short-term market inefficiencies and enhance portfolio performance.

Sharpe Ratio	
Alpha	
Net Profit (%)	+%
Drawdown (%)	%

Market Timing with Aggregate and Idiosyncratic Stock Volatilities

Market variance for the preceding quarter is calculated as the squared daily excess stock market return. Then the idiosyncratic variance for each stock in the S&P 500 is calculated by using regression analysis. Fama and French factors (Market, Size, Book-to-Market) are the independent parameters in the regression, and residuals from the regression for each stock are weighted and summed based on the market cap value of the stock to obtain the summary idiosyncratic variance. The expected excess stock market return for the next quarter is then calculated from the regression, with the market variance and summary idiosyncratic variance as independent variables. The equity weight in the portfolio is determined from the expected excess stock market return, expected stock market variance, and investor’s risk aversion coefficient. The portfolio is rebalanced quarterly.

Sharpe Ratio	
Alpha	
Net Profit (%)	+%
Drawdown (%)	%

Mispricing and Idiosyncratic Volatility Effect in Stocks
The investment universe consists of all stocks in the CRSP database. At the beginning of each month, sort stocks into quintiles based on the mispricing measure of Stambaugh et al. (2012), Stambaugh et al. (2015), and Stambaugh and Yuan (2017), obtained from the website of Robert Stambaugh (http://finance.wharton.upenn.edu/~stambaug/). Then, within each quintile, sort stocks into the five value-weighted portfolios according to their idiosyncratic volatility. For each stock, compute the idiosyncratic volatility as a standard deviation of the residuals in a regression of stock’s daily returns in a recent month on the three factors defined by Fama and French (1993): MKT, SMB, and HML. Within the highest mispricing quintile, buy the portfolio with the lowest idiosyncratic volatility and sell the portfolio with the highest idiosyncratic volatility. The resulting portfolio is value-weighted and rebalanced monthly.

Sharpe Ratio	
Alpha	
Net Profit (%)	+%
Drawdown (%)	%