[[https://github.com/olgadk7/healthcare/blob/master/images/main.png]]

Healthcare is integral to the quality of life in a modern society, yet the United States is the sickest of the rich countries: the costs in the US health-care system are higher than in any other capitalist countries, but this does not lead to better outcomes - 39 countries have longer life expectancies. (Rosling, Hans. Factfulness)

This makes it a prime candidate for analytical intervention. In the last couple of years, Centers for Medicare and Medicaid Services (CMS) has been releasing some previously unaccessible data, including payments drug companies make to physicians ([OpenPayments dataset](https://www.cms.gov/OpenPayments/Explore-the-Data/Dataset-Downloads.html)), as well as doctors’ medication choices in Medicare’s prescription drug program ([Medicare Part D dataset](https://www.cms.gov/Research-Statistics-Data-and-Systems/Statistics-Trends-and-Reports/Medicare-Provider-Charge-Data/Part-D-Prescriber.html)). ProPublica has previously analyzed the OpenPayments data in conjunction with the prescription data, showing that doctors who received money from drug and device makers — even just a meal – are two to three times as likely to prescribe brand-name drugs than doctors who didn’t. So I took the opportunity to get a closer look at what else drives the prescription choices (and what might be inflating drug prices and the opioid crisis).

The yearly data files consist of 2 datasets: the raw dataset assembled per a distinct combination of a doctor's and drug's name (about 25 million rows in 2017) and a summary table containing each doctors' prescription costs and claims record for groups such as brand/generic drugs, MAPD/PDP plans, low/non-low incomes, opioid/antibiotic/antipsychotic disorders, in addition to doctors' and their patients' demographic. Although it's good practice to work with as unprocessed data as possible, I was more interested in the demographic and utilization than pure transactions, so I chose to work with the aggregated dataset. 

Some spending and volume findings, using 2015-2017 data: 

- Amount of prescribing doctors rose by **2.67%** on average
- Total amount of brand prescription has fallen by **3.8%** and total amount of generic has risen by **3.17%** on average
- Total spending has increased **8.04%** on average (while average annual inflation rate is 3.22%)
- Proportion of spending on brand drugs out of sum of brand and generic spending: constant 80%, while the proportion of brand drugs claims out of sum of brand and generic claims is 18%.
- How much medicare could have saved if a generic drug was prescribed in every case a brand name was? **$84,793,562,727** on average. 

To be able to look at the data through the lenses of prescription patterns, as well as predict future patterns, I've created two variables:

1. A binary whether overall a doctor prescribed more brand or generic. In 2017, 6.5% doctors prescribed more brand than generic in total. 
2. A percentage a doctor prescribed brand. The majority of doctors prescribed close to 0 brand drugs - I'm dropping those as this group is not the focus of the analysis. On average doctors prescribed 18% brand, and there are 3479 doctors who only prescribed brand drugs to be examined after I look at the rest of the data. This is how the distribution of percent prescribed brand looks like:

[[https://github.com/olgadk7/healthcare/blob/master/images/percentbrand,count2.png]]

This is the brand prescription pattern per state and per speciality:

[[https://github.com/olgadk7/healthcare/blob/master/images/percentbrand,state.png]]

[[https://github.com/olgadk7/healthcare/blob/master/images/percentbrand,speciality.png]]


The thing about brand and generic drugs is: the cost is always higher yet the claim count is always lower, in every state and in every specialty:

[[https://github.com/olgadk7/healthcare/blob/master/images/costs_claims_state.png]]

(costs and claims per specialty is a really ugly chart, so I'm skipping it.)

As such, cost per claim is always higher for brand:

[[https://github.com/olgadk7/healthcare/blob/master/images/brandgeneric_costperclaim_countpercentage.png]]

Looking at the disorder and demographic groups, most values cluster around 0 (distributions are extremely skewed, spreading thinly over the right tail). If we take proportions such as cost per claim, cost per beneficiary and claim per beneficiary (below), it looks like doctors that prescribe more generic have more variability in their practice:
[[https://github.com/olgadk7/healthcare/blob/master/images/opioid_costs_claim_bene.png]]

[[https://github.com/olgadk7/healthcare/blob/master/images/la_opioid_costs_claim_bene.png]]

[[https://github.com/olgadk7/healthcare/blob/master/images/antibiotic_costs_claim_bene.png]]

[[https://github.com/olgadk7/healthcare/blob/master/images/antipsych_costs_claim_bene.png]]

[[https://github.com/olgadk7/healthcare/blob/master/images/income_costs_claim_bene.png]]

[[https://github.com/olgadk7/healthcare/blob/master/images/insurance_costs_claim_bene.png]]

These boxplots are great for spotting **outliers**. Collecting outliers from each group, we can say that prescribers with highest prescribing proportions live in Los Angeles, while the reasons they're outliers for are equally distributed, marginally led by the antipsychotic practice:   
[[https://github.com/olgadk7/healthcare/blob/master/images/outliers.png]]

In terms of states, 

[[https://github.com/olgadk7/healthcare/blob/master/images/outliers_states.png]]


The top 10 features most correlated to percentage brand prescribed among the outlier group are:
```
antibiotic_bene_count          -0.599175
generic_drug_cost              -0.586127
antibiotic_claim_count         -0.539969
brand_claim_count              -0.533213
opioid_bene_count              -0.492423
antibiotic_cost_per_bene        0.040108
lis_cost_per_claim              0.040718
pdp_cost_per_claim              0.073475
average_age_of_beneficiaries    0.230611
nonlis_cost_per_claim           0.275322
```

In terms of modeling, I fit the data to Linear Regression, Decision Tree, Random Forest and Ensemble's Voting Regressor models. The latter slightly underperformed compared to Random Forest, which tells me the component models are not perfectly independent. When re-training on the top 20 features, performance did not change, which tells me the model is not biased. When I used only the engineered features, I got the best performance yet. Looking at the residual plots, however, all other models' and feature subsets had random distributions of fitted VS residual values, but engineered features had some quite clear patterns:
[INSERT WHEN CONDA ENVIRONMENT IS FIXED]

This is how a single tree sees engineered features importances ([good resolution](https://github.com/olgadk7/healthcare/blob/master/images/tree_engineered.png)):
[[https://github.com/olgadk7/healthcare/blob/master/images/tree_engineered.png]]

Let’s see how this tree makes predictions to estimate what kind of practice corresponds with doctors' preference for brand-name drugs. Starting at the root node (depth 0, at the top): the single best question we can ask is whether his costs per claim for beneficiaries without a low-income subsidy are *less* than 131 dollars. If it is, then you move down to the root’s left child node (depth 1, left) asking what are his costs per claim for generic drugs, as well as, what are his cost per claim for beneficiaries covered by a stand-alone prescription drug plan (as opposed to plans that cover drugs *and* health services) and generally decide that this doctor will be in the lower quartile of brand prescription percentage. 

If the answer to the first, root question is that the doctor’s costs per claim for beneficiaries without a low-income subsidy are *more* than 131 dollars, then you move down to the root’s right child node and ask what are what are his costs per claim for generic drugs, as well as, his costs per claim for beneficiaries *with* a low-income subsidy and generally see that this would be a higher volume of brand prescription kind of practice. A doctor might even end up among the outlier brand prescribers, prescribing brand in 84% of all cases, which happened in almost 1 percent of sample population, if his:
1. costs per claim for beneficiaries without a low-income subsidy are *more* than $131 AND
2. costs per claim for generic drugs are less than $675 AND
3. costs per claim for beneficiaries *with* a low-income subsidy are less than $158 AND
4. costs per claim for generic drugs are less than $61 AND
5. costs per claim for beneficiaries without a low-income subsidy are *more* than $213

I could certainly get some diversity in questions the tree is asking, i.e. expand the features selection, but it sounds like a big decider here is who is picking up the bill. 

These are the features that *Random Forest* deemed as most important (will put in a bar graph once conda environment is fixed):
'pdp_drug_cost', 'lis_drug_cost','lis_claim_count', 'nonlis_claim_count', 
'antipsych_drug_cost_ge65', 'nppes_provider_state_FL', 'beneficiary_age_65_74_count', 
'antibiotic_cost_per_claim', 'antipsych_claim_per_bene_ge65', 'antibiotic_claim_per_bene', 
'beneficiary_average_risk_score', 'total_day_supply', 'generic_cost_per_claim', 
'antipsych_cost_per_claim_ge65', 'antipsych_cost_per_bene_ge65', 'total_day_supply_ge65', 
'opioid_day_supply', 'nonlis_drug_cost', 'nppes_provider_city_NEWTON', 
'la_opioid_prescriber_rate'

We cannot say, however, whether the relationship between these predictors and the dependent variable is positive or negative, like we can in linear models. An ensemble of decision trees can have arbitrary complex rules for each feature, as we saw above. Lastly, feature importance is an artifact of a model, not an underlying dataset, i.e. it can work in a different way under different conditions. 

In the next steps, I would like to join the prescription dataset with other data, such as ([FDA's Drug Safety-related Labeling Changes](https://www.accessdata.fda.gov/scripts/cder/safetylabelingchanges/)) or indeed, the prescription data for population at large, not just for those enrolled at Medicare PartD, which would allow further investigation into the income inequality hypothesis.

This research did not find any considerable insights in terms of what drives drug prices or the opioid crises, but my hunch is, as with other public health accomplishments in human history, such as antibiotics and public sanitation (sewer systems and chlorinated water), the new improvements will come from social infrastructure reforms with an across-the-board effect on diseases and disorders.
