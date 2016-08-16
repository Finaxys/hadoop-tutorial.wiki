In this project, you can control a certain number of the simulation parameters.
Those parameters are located at the project root, in the `properties.txt` file.

Here is a list of each simulation parameter and its role :
   

### Time related properties

| Property | Signification | Default value |
|---|---|---|
| simul.days | Number of days in the simulation | 2 |
| simul.tick.opening | Number of Ticks before the beginning of the day | 1 |
| simul.tick.continuous | Number of Ticks during the day | 100 |
| simul.tick.closing | Number of Ticks after the end of the day | 1 |
| simul.time.startdate | The start date of the simulation | 09/13/2015 |
| simul.time.openhour | The market's opening hour | 9:00 |
| simul.time.closehour | The market's closing hour | 17:30 |


### Agents properties

| Property | Signification | Default value |
|---|---|---|
| atom.agents | Used to choose between anonymous agents or agents with names for the simulation. List of named agents is defined in the *symbols.agents.basic* property.| random |
| atom.agents.random | Number of anonymous agents to create if value of *atom.agents* property is defined to *random* | 100 |
| symbols.agents.basic | The list of agent names to use if the property "atom-agents" is set to "basic" | Paul,...,Alain |
| simul.agent.cash | Starting cash for agents | 1 |
| simul.agent.minprice | Used to build buy/sell prices when agents send orders | 1 |
| simul.agent.maxprice | Used to build buy/sell prices when agents send orders | 20 |
| simul.agent.minquantity | Used to generate quantities when agent send orders | 10 |
| simul.agent.maxquantity | Used to generate quantities when agent send orders | 50 |


### OrderBook (symbols) properties

| Property | Signification | Default value |
|---|---|---|
| atom.orderbooks | Property used to choose a certain OrderBook or use random ones (here we use DOW30 with symbols defined in symbols-orderbooks-DOW30 property) | DOW30 |
| atom.orderbooks.random | The number of random OrderBooks to create if we choose to use random order books in the simulation | 10 |
| symbols.orderbooks.DOW30 | The list of symbols for the DOW30 (an OrderBook corresponds to one symbol) | MMM,AXP,AAPL,...,WMT |



### Market makers properties
| Property | Signification | Default value |
|---|---|---|
| atom.marketmaker | Property that manages the absence/presence of *MarketMakers* in the simulation | false |
| atom.marketmaker.quantity | Number of *MarketMakers* if *atom.marketmaker* is set to true | 10 |


### Others

| Property | Signification | Default value |
|---|---|---|
| simul.worker | Number of workers to generate data in a parallelized way | 10 |
| simul.flushRatio | Number of milisecond between two flush in ATOM | 1000 |
| simul.bufferSize | Buffer size : must be equals to simul.flushRatio | 1000 |
