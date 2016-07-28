In this project, you can control a certain number of the simulation parameters.
Those parameters are located at the project root, in the `properties.txt` file.

Here is a list of each simulation parameter and its role :
   


| Property | Signification | Default value |
|---|---|---|
| simul.days | Number of days in the simulation |  |
| simul.tick.opening | Number of Ticks before the beginning of the day |  |
| simul.tick.continuous | Number of Ticks during the day |  |
| simul.tick.closing | Number of Ticks after the end of the day |  |
| simul.time.startdate | The start date of the simulation |  |
| simul.time.openhour | The market's opening hour |  |
| simul.time.closehour | The market's closing hour |  |
| simul.agent.cash | [help] Value signification ? |  |
| simul.agent.minprice | [help] Value signification ? |  |
| simul.agent.maxprice | [help] Value signification ? |  |
| simul.agent.minquantity | [help] Value signification ? |  |
| simul.agent.maxquantity | [help] Value signification ? |  |
| atom.orderbooks | = DOW30  -  [help] Value signification ? |  |
| atom.orderbooks.random | [help] Value signification ? |  |
| atom.agents | [help] Value signification ? |  |
| atom.agents.random | [help] Value signification ? |  |
| atom.marketmaker | [help] Value signification ? |  |
| atom.marketmaker.quantity | [help] Value signification ? |  |
| symbols.orderbooks.DOW30 | [help] Value signification ? |  |
| symbols.orderbooks.test | [help] Value signification ? |  |
| symbols.orderbooks.test2 | [help] Value signification ? |  |
| symbols.agents.basic | [help] Value signification ? |  |
| symbols.agents.test2 | [help] Value signification ? |  |
| simul.worker | ATOM ceux qui vont générer els données de façon parralele | 10 |
| simul.flushRatio | Après combien de messages ATOM envoie les données | 1000 |
| simul.bufferSize | Combien de temps il garde les données en buffer avant de les flusher | 1000 |
