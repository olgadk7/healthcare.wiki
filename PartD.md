[[https://github.com/olgadk7/healthcare/blob/master/images/Screen%20Shot%202019-07-06%20at%208.39.20%20PM.png]]

There are many problems in healthcare, which makes it a prime candidate for analytical intervention. When I read that Medicare Part D, the federal-government prescription drug subsidy, has been releasing its prescription data, I took the opportunity to get a closer look at potentially two of the healthcare stories that have been in the news a lot: inflated drug prices and the opioid crisis. 

The yearly data files consist of 2 datasets: the raw dataset assembled per a distinct combination of a doctor's and drug's name (about 25 million rows in 2017) and a summary table containing overall drug utilization, drug costs, and beneficiary counts in addition to beneficiary demographics. Although it's good practice to work with as unprocessed data as possible, at some point my SQLite database browser just couldn't handle any more data manipulations on 25m rows, so for now I resorted to work with the aggregated dataset. 


Some spending and volume findings, using 2015-2017 data: 

- Amount of prescribing doctors rose by 2.67% on average
- Total amount of brand prescription has fallen by 3.8% and total amount of generic has risen by 3.17% on average
- Total spending has increased 8.04% on average
- Proportion of spending on brand drugs out of sum of brand and generic spending: constant 80%, while the proportion of brand drugs claims out of sum of brand and generic claims is 18%.
- How much medicare could have saved if a generic drug was prescribed in every case a brand name was? $84,793,562,727 on average. 

Let's see what the prescription patterns are like:

In 2017, there are 6.5% doctors who prescribed more brand than generic

The majority of doctors prescribed 0 brand drugs, on average they prescribed 18% brand, and there is a suspicious outlier doctors that prescribed 100% drugs, to illustrate, this is how that distribution looks like:
[[https://github.com/olgadk7/healthcare/blob/master/images/percentbrand,count.png]]


There is a feature called risk that's sounds promising but doesn't actually look correlated with the percent prescribed brand:
[[https://github.com/olgadk7/healthcare/blob/master/images/percentbrand%2Crisk.png]] 

The price of generic drug is higher than the price of the brand drug equivalent in every state:

[[https://github.com/olgadk7/healthcare/blob/master/images/brand:generic_cost_perstate.png]]
