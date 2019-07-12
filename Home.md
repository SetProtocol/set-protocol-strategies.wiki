# Introduction
Welcome to the set-protocol-strategies wiki!

The Strategies repo contains information about Set Protocol’s Smart Contract Managed Rebalancing Sets and any supporting smart contracts (i.e. oracles). Smart Contract Managed Rebalancing Sets are tokenized portfolio management strategies, built as an extension to Set Protocol. Rebalancing Sets enable strategies to be programmed into ERC20 compliant tokens. For the end user, no action is required to have underlying allocations periodically updated based on the predefined strategy. Anyone with an Ethereum public/private key pair can create, issue, redeem, purchase, and rebalance a Rebalancing Set. To learn more about Managed Sets, see the whitepaper [here](https://www.setprotocol.com/pdf/managed_sets_whitepaper.pdf).

# General Architecture
Each Smart Contract Managed Rebalancing Set system is made of three distinct parts: 1) Manager Contract that generates rebalancing proposals based off on-chain data, 2) Oracles that are used to provide data to the Manager Contract and, 3) the Rebalancing Set Token that stores state (balances, allocations, etc.) regarding the strategy.

## Implementation
The implementation of this system follows the same general pattern for all Smart Contract Managed Rebalancing Sets with some differences based on strategies (see specific strategy implementations below):
1. Manager checks that enough time has passed since last rebalance and that there isn’t a new proposal currently under way.
2. Manager queries its respective Oracles and determines whether price triggers have been met for a new rebalance
3. Manager selects new allocations for the strategy (represented by Set Tokens) by either creating a new Set Token or selecting between previously created Set Tokens.
4. Manager calculates auction parameters based off the difference in value between the old collateral and new collateral.
5.Manager sends proposal to Rebalancing Set Token which puts Rebalancing Set Token into Proposal state and starts the countdown to the beginning of the auction.

# Contracts
## Oracles
### Maker Oracles
Currently all of Set’s oracles are in one way or another reliant on oracles used by MakerDAO (Maker) to secure their system, at present Set uses WETH and WBTC oracles deployed by Maker. Set uses Maker’s Oracles in two ways, 1) to read current price data for use in the Manager contracts and 2) to log data for use in “Meta” oracles that use historic price data to calculate various price indicators used in the Manager contracts.

At a high level, Maker’s oracles (also known as `medianizer`) read from a set of approved price feeds and choose the median price from those feeds. Price feeds are meant to be updated 1) when the source price feed is greater than 1% away from current price, or 2) 6 hours has passed since last update. It should be noted, as a consequence, that Maker’s oracles do not provide instantaneous “live” prices and as a result there can be a lag or delay in accounting for price movements in Set’s system. For more on Maker's oracles read [here](https://developer.makerdao.com/feeds/).

### HistoricalPriceFeed

Currently, HistoricalPriceFeeds use data from Maker’s oracles to build a price history for the underlying asset, but any oracle adhering to Maker's interface could be used. The HistoricalPriceFeed is intended to represent the historical prices of one asset at consistent time intervals. Additionally there is a defined upper limit to the amount of historical data, after which old data is overwritten. The HistoricalPriceFeed’s functions are as follows:

**constructor(uint256 _updateFrequency, address _medianizerAddress, string _dataDescription, uint256[] _seededArray):** Upon instantiation the parameters of the price feed are set. The _updateFrequency sets the minimum amount of time allowed to pass between data points and the _medianizerAddress gives what oracle to read data from (thus implying the underlying asset it’s gathering data for). Additionally a _dataDescription is passed so that one can easily tell the parameters of the HistoricalPriceFeed off-chain, and the price feed can be seeded with values in order for immediate use in production.

**poke():** Requires lastUpdatedAt + updateFrequency < current block timestamp. Assuming condition is met the underlying oracle’s price is logged and the lastUpdatedAt timestamp is updated. Anyone can call this function to update the HistoricalPriceFeed.

**read(uint256 _dataDays):** Returns array of _dataDays amount of historical price data. The returned array starts with the most recent price. If not enough data has been logged to satisfy _dataDays then the call will revert.

**changeMedianizer(address _newMedianizerAddress):** Allow for an update to the underlying medianizer address in case old medianizer is corrupted or not maintained. Only owner of price feed can call.

### MovingAverageOracle
The MovingAverageOracle leverages data available from the HistoricalPriceFeed to calculate a simple moving average of a desired amount of data points. The MovingAverageOracle’s functions are as follows:

**constructor(address _priceFeed, string _dataDescription):** Sets the address of the HistoricalPriceFeed to read from and _dataDescription is passed so that one can easily tell the parameters of the MovingAverageOracle off-chain.

**read(uint256 _dataPoints):** Queries array of data from HistoricalPriceFeed of length _dataPoints and calculates the simple moving average of those data points.

**getSourceMedianizer():** Returns the medianizer that the HistoricalPriceFeed underlying the MovingAverageOracle uses.

### Current Deployed Contracts
**HistoricalPriceFeed**

|Network|Address|updateFrequency|Asset|medianizerAddress|
|---|---|---|---|---|
|Mainnet|0x7956cE4fbA992987A11bd44ff0Ddb62504711Be8|Daily|Wrapped Ethereum|0x729D19f657BD0614b4985Cf1D82531c67569197B|
|Kovan|0x44Fd7B522255d6Ff8DF234488F9031e5c91373d7|Daily|Wrapped Ethereum|0x9Fe3077E4468e503a304909B6005E69D5C5B8907|

**MovingAverageOracle**

|Network|Address|Asset|priceFeedAddress|
|---|---|---|---|
|Mainnet|0x90b242eDd278E636E02C2054C861Fd46A7B96271|Wrapped Ethereum|0x7956cE4fbA992987A11bd44ff0Ddb62504711Be8|
|Kovan|0x813F19236b7d241A6a3b42384DEd85bc159549Da|Wrapped Ethereum|0x44Fd7B522255d6Ff8DF234488F9031e5c91373d7|

## Strategies
Manager contracts encode the logic for determining new allocations. Each manager has its own little quirks based on the assets and strategies involved but in general maintain a similar proposal process. The steps found in each proposal process can be found below, for some Managers certain parts will be repeated, the math may vary, or additional checks may be required, you can find those deviations illuminated below.

### General Proposal Implementation
1. **Check Rebalancing Set conditions:** A user calls the “propose” function on the Manager with the address of the associated Rebalancing Set Token. The Manager validates 1) the rebalanceInterval has elapsed since the last rebalance and 2) that the rebalancing Set address is tracked by Core.

2. **Query data from oracles:** The Manager pulls the most current price information (represented as an 18 decimal unsigned integer) from its associated oracles.

3. **Verify price triggers met:** Once the price data has been received, a series of calculations are run to verify that the percent allocations of the current Set are outside the allocation bounds.

4. **Determine next allocation:** Following the allocation verification, the nextSet is created by determining the units and naturalUnit (for more on unit and naturalUnits see our [white paper](https://www.setprotocol.com/pdf/set_protocol_whitepaper.pdf)) required to meet the target allocation. Once this math is completed, the nextSet address to rebalance into is created by calling Core’s external createSet function with the SetTokenFactory address.

5. **Determine proposal parameters:** The Manager next calculates the auction price parameters. The auctionTimeToPivot is hard-coded into the contract upon instantiation. The auctionStartPrice and the auctionPivotPrice are determined as a function of the “fair price” of the auction and the auctionTimeToPivot. “Fair price” is the ratio of the total cost of the nextSet to the total cost of the currentSet. If the nextSet is worth $1,500 and the currentSet SetToken is worth $1,200, the “fair value” is 1500/1200=1.25.

 In order to aid price discovery there must be ample granularity in auction prices. Most Managers target 30 
 minutes spent within every 1% range. Using this target the total price range of the auction is calculated with 
 the formula:

 By placing the “fair value” at the center of the range, the auctionStartPrice and the auctionPivotPrice can be 
 calculated. With the returned address from the nextSet creation, all the parameters can be derived for the 
 proposal.