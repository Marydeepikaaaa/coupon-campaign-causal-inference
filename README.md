# Coupon Campaign Causal Inference

**Causal Inference | Marketing Analytics | R**

## Project Overview

This project evaluates whether a targeted regional coupon campaign actually caused an increase in sales or simply reached customers who were already more likely to purchase.

Using a simulated 30-region panel and 5,000-customer dataset with non-random treatment assignment, I applied causal inference methods to separate the incremental impact of the coupon campaign from existing differences in customer behavior.

## Business Question

**Did the regional coupon rollout generate incremental sales, and which customers responded most strongly to the campaign?**

## Analytical Approach

The analysis combined regional and customer-level causal methods:

- Examined pre- and post-treatment sales trends across treated and control regions
- Evaluated selection bias using customer loyalty and past-purchase behavior
- Applied **Synthetic Control** to construct a counterfactual for the treated region
- Measured the post-treatment gap between actual and synthetic sales
- Used **Causal Random Forests (grf)** to estimate heterogeneous treatment effects
- Applied **Best Linear Projection** to identify customer characteristics associated with treatment-effect variation
- Used **Rank-Weighted Average Treatment Effect (RATE)** analysis to evaluate targeting performance

## Key Findings

- Synthetic Control showed a clear post-treatment divergence between the treated region and its estimated counterfactual.
- The estimated **average post-treatment sales-index lift was approximately 18.7** for the analyzed treated region.
- Customer-level treatment effects were heterogeneous, indicating that the campaign did not affect all customers equally.
- **Loyalty was the strongest statistically significant driver of treatment-effect variation** in the Best Linear Projection.
- The results support more targeted promotional strategies rather than broad, uniform coupon distribution.

## Visual Analysis

### Regional Sales Trends
![Regional Sales Trends](Regional%20Sales%20Trends.png)

The treated and control regions followed similar patterns before the intervention, while a noticeable divergence appeared after the coupon rollout.

### Customer Profile Comparison
![Customer Profile Comparison](Customer%20profile%20Comparision.png)

Coupon recipients had higher average loyalty and past-purchase levels, highlighting selection bias and demonstrating why a simple treated-versus-control comparison could be misleading.

### Synthetic Control: Treated vs Synthetic
![Synthetic Control](Synthetic%20Control%20Treated%20vs%20Synthetic.png)

The synthetic control closely approximates the treated region before treatment. After treatment, actual sales rise above the synthetic counterfactual, providing evidence of incremental campaign impact.

### Synthetic Control Gap / Treatment Effect
![Synthetic Control Gap](Synthetic%20Control%20Gap.png)

The treated-minus-synthetic gap becomes predominantly positive in the post-treatment period, showing the estimated incremental sales effect.

### CATE Distribution
![CATE Distribution](CATE%20Distribution.png)

Estimated conditional average treatment effects vary across customers, demonstrating heterogeneous responses to the coupon campaign.

### RATE – Coupon Campaign
![RATE Coupon Campaign](RATE%20Coupon%20Campaign.png)

RATE analysis evaluates whether customers ranked as more responsive by the causal model actually exhibit stronger treatment effects.

### Pre-Treatment Sales Distribution by Region
![Pre-Treatment Sales Distribution](Pre-Treatment%20Sales%20Distribution%20by%20Region.png)

Pre-treatment sales varied substantially across the 30 regions, reinforcing the need to construct an appropriate counterfactual rather than rely on a simple average control group.

### Purchase Probability by Loyalty Score
![Purchase Probability by Loyalty Score](Purchase%20Probability%20by%20Loyalty%20Score.png)

Purchase probability increases with loyalty, supporting the importance of accounting for customer characteristics when evaluating campaign effectiveness.

## Business Implications

The analysis demonstrates why an observed increase in sales should not automatically be interpreted as causal impact. Because coupon recipients differed systematically from untreated customers, causal methods were necessary to estimate the campaign's incremental effect.

The results suggest that promotional campaigns can be improved by identifying customers with stronger expected treatment responses and prioritizing targeted distribution rather than applying the same promotion broadly.

## Tools & Methods

**R** · **Synthetic Control** · **Causal Forests (grf)** · **CATE** · **RATE** · **Best Linear Projection** · **Causal Inference** · **Data Visualization** · **Marketing Analytics**

## Data Note

This project uses **simulated data** created for academic analysis. The findings demonstrate the application of causal inference methods and should not be interpreted as results from an actual Nike campaign.
