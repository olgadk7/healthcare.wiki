[[https://github.com/olgadk7/healthcare/blob/master/images/Screen%20Shot%202019-07-06%20at%208.39.20%20PM.png]]

There are many problems in healthcare, which makes it a prime candidate for analytical intervention. When I read that Medicare Part D, the federal-government prescription drug subsidy, has been releasing its prescription data, I took the opportunity to get a closer look at potentially two of the healthcare stories isights to which this data might contain: inflated drug prices and the opioid crisis. 

The yearly data files consist of 2 datasets: the raw dataset assembled per a distinct combination of a doctor's and drug's name (about 25 million rows in 2017) and a summary table containing each doctors' prescription costs and claims record for groups such as brand/generic drugs, MAPD/PDP plans, low/non-low incomes, opioid/antibiotic/antipsychotic disorders, in addition to doctors' and their patients' demographic. Although it's good practice to work with as unprocessed data as possible, at some point my SQLite database browser just couldn't handle data manipulations on 25m rows, so for now I resorted to work with the aggregated dataset. 

Some spending and volume findings, using 2015-2017 data: 

- Amount of prescribing doctors rose by 2.67% on average
- Total amount of brand prescription has fallen by 3.8% and total amount of generic has risen by 3.17% on average
- Total spending has increased 8.04% on average
- Proportion of spending on brand drugs out of sum of brand and generic spending: constant 80%, while the proportion of brand drugs claims out of sum of brand and generic claims is 18%.
- How much medicare could have saved if a generic drug was prescribed in every case a brand name was? $84,793,562,727 on average. 

To be able to look at the data through the lenses of prescription patterns, I've created two variables:

1. A binary whether overall a doctor prescribed more brand or generic. In 2017, 6.5% doctors prescribed more brand than generic in total. 
2. A percentage a doctor prescribed brand. The majority of doctors prescribed 0 brand drugs, on average they prescribed 18% brand, and there is a suspicious outlier doctors that prescribed 100% drugs [EXPLORE]. To illustrate, this is how that distribution looks like:

[[https://github.com/olgadk7/healthcare/blob/master/images/percentbrand,count2.png]]

This is the brand prescription pattern per state and per speciality:

[[https://github.com/olgadk7/healthcare/blob/master/images/percentbrand,state.png]]

[[https://github.com/olgadk7/healthcare/blob/master/images/percentbrand,speciality.png]]

For the most part, the brand prescription pattern is evenly distributed in practices of different sizes, except for an outlier cluster towards the higher end of the brand percentage. It seems that some doctors who prescribed a lot of brand are extremely popular:

[[https://github.com/olgadk7/healthcare/blob/master/images/percentbrand,bene.png]]



The thing about brand and generic drugs is: the cost is always higher yet the claim count is always lower, in every state and in every specialty:

[[https://github.com/olgadk7/healthcare/blob/master/images/costs_claims_state.png]]

(costs and claims per specialty is a really ugly chart, so I'm skipping it.)

As such, cost per claim is always higher for brand:

[[https://github.com/olgadk7/healthcare/blob/master/images/costs_per_claim.png]]


Similarly:

[[https://github.com/olgadk7/healthcare/blob/master/images/costs_per_claim_percentage.png]]


Looking at the disorder groups, the volumes data is extremely skewed [ELABORATE]. If we take proportions such as cost per claim, cost per beneficiary and claim per beneficiary (below), it looks like doctors that prescribe more generic have more variability in their practice:
[[https://github.com/olgadk7/healthcare/blob/master/images/opioid_costs_claim_bene.png]]



There is a feature called risk that's sounds promising but doesn't actually look correlated with the percent prescribed brand:
[[https://github.com/olgadk7/healthcare/blob/master/images/percentbrand%2Crisk.png]] 

Notes on tech: DB Browser is great for initial exploration, but not best for feature engineering / modifying tables. 
