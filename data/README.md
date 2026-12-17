# Seoul Bike Sharing Demand data

Source: https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand

Download: https://archive.ics.uci.edu/static/public/560/seoul+bike+sharing+demand.zip

The UCI record attributes the dataset to Easwaramoorthy (2020), DOI 10.24432/C5F62R, and states a CC BY 4.0 licence. The records are observed hourly rental counts with historical weather and calendar fields. The archive was retrieved on 13 December 2026. SHA-256: `139e9908f0a3544bb222386855c9ce107e96467306bb8e4ce936aab59e7baac4`.

The [standalone notebook](../M516_Seoul_Bike_Demand_Standalone.ipynb) reads the original ZIP directly. The evaluation uses recorded weather as a proxy for forecasts, which may make the test results optimistic for advance planning.
