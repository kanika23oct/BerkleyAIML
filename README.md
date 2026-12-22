# UC Berkeley - Professional Certificate in Machine Learning and Artificial Intelligence
## Required assignment 5.1: Will the Customer Accept the Coupon?

**Dataset**:  UCI Machine Learning repository, collected through a survey on Amazon Mechanical Turk

**Tools Used**  : pandas;  numpy ;  seaborn; matplotlib  ; Jupyter notebook

**Student**: Kanika Maheshwari


## Description
This project uses survey data to compare customers who accepted the coupon with those who declined it.

## Table of Contents

- [Starting Links](#starting-links)
- [Executive Summary](#executive-summary)
- [Results Summary](#results-summary)
- [Problem Statement and Research Questions](#problem-statement)
- [Dataset Overview](#dataset-overview)
- [Coupon Types](#coupon-types)
- [Data Preparation](#data-preparation)
- [Findings and Interpretation](#findings-and-interpretation): [Bar](#bar-coupons), [Coffee House](#coffee-house-coupons)
- [Recommendations and Next Steps](#recommendations-and-next-steps)
- [Project Deliverables](#project-deliverables)

## Starting Links
[**Coupon Analysis Jupyter Notebook**](coupon_acceptance_data_analysis.ipynb) ,  [**Coupon DataSet**](data/coupons.csv), [**Visualizations**](graphs/), [**Requirements**](requirments.txt)

## Executive Summary
The project aims to examine the dataset of 12684 records to study the behavior of the drivers for coupon acceptance based on driving destination, weather, temperature, time, passenger and location of coupon. The total acceptance rate of the coupon is 56.84%. The coupon types sent to the drivers are coffee House, Restaurants(<20), carry out & Take away coupon types, bar, Restaurants(20-50). The Bar coupon one of the least groups of coupon distribution  with total coupons given out being 2017.  The most coupons are given out for **Coffee House** 3996 . I will use it as the individual investigation. It will give the comparison among one of the least and biggest coupon distribution group


### Results Summary

| Scenario | Result | Interpretation |
| --- | --- | --- |
| All coupons | 56.84% accepted | Overall acceptance rate |
| Bar coupons | 41.0% accepted | Lower than the overall rate |
| Bar visits <=3 | 37.1% (1818 offers) | Lower than the >3 visits group |
| Bar visits >3 | 76.9% (199 offers) | Higher than the <=3 visits group |
| Bar visits at least once a month and age >25 | 69.5% (both conditions); 33.5% (all others) | The group meeting both conditions accepted more often |
| Bar visits at least once a month, no kid passenger, not farming occupation | 71.3% (meets conditions); 29.6% (all others) | The group meeting these conditions accepted more often |
| Bar: at least one rule vs. none | 58.9% (at least one); 29.8% (none) | Those meeting at least one rule accepted more often |
| Coffee House coupons | 49.9% accepted | About half were accepted |
| Coffee House visits at least monthly vs. others | 66.0% (monthly visitors); 35.0% (all others) | Monthly visitors accepted more often |
| Coffee House by time | 10AM 64.1%; 2PM 54.8%; 7AM 44.6%; 10PM 42.4%; 6PM 41.3% | Highest at 10AM; lowest at 6PM |
| Coffee House by passenger | Friend(s) 59.7%; Partner 57.0%; Kid(s) 48.3%; Alone 43.8% | Highest with Friend(s); lowest when Alone |
| Coffee House by destination | No Urgent Place 58.1%; Work 44.6%; Home 36.2% | Highest for No Urgent Place; lowest for Home |
| Coffee House by weather | Rainy 52.2%; Sunny 50.4%; Snowy 43.2% | Rainy and Sunny rates were similar; Snowy was lower |

## Problem Statement
Businesses are trying to attract people by giving promotions and coupons. The project aims to study the survey data to see which drivers were more likely to accept coupons based on habits and driving location.
The aim is also to send coupons to relevant groups to avoid creating unnecessary noise for them. The questions for the specific coupon groups I studied, Bar and Coffee House, are below.

### Overall research Questions

- What percentage of all coupons were accepted?
- How many coupons were offered for each coupon type?
- How were the recorded temperatures distributed by weather?

### Bar  Research  Questions

- What percentage of Bar coupons were accepted?
- How does acceptance compare for drivers who visit bars 3 or fewer times a month vs. more than 3 times?
- How does acceptance compare for monthly bar visitors over 25 vs. all others?
- How does acceptance compare for monthly bar visitors with no child passenger who do not work in farming, fishing, or forestry vs. all others?
- How does acceptance compare for drivers who meet at least one of the three Bar rules in the notebook vs. those who meet none?

### Coffee House research Questions

- What percentage of Coffee House coupons were accepted?
- How does acceptance vary by visit frequency? How do monthly visitors compare with all others?
- How does acceptance vary by time of day, passenger, and driving destination?
- How many Coffee House coupons were offered and accepted in each weather condition?

## Dataset Overview

The dataset has 12,684 survey responses and 26 columns. Each row shows a coupon offer in a driving scenario and the driver's response.

| Group | Columns | What they show |
| --- | --- | --- |
| Time and Location | `time`, `destination`, `toCoupon_GEQ5min`, `toCoupon_GEQ15min`, `toCoupon_GEQ25min`, `direction_same`, `direction_opp` | Time of day, destination, and travel time and direction to the coupon location |
| Weather | `weather`, `temperature` | Weather conditions and temperature |
| Driver and Passenger | `gender`, `age`, `maritalStatus`, `has_children`, `education`, `occupation`, `income`, `car`, `passanger` | Driver details, car, and who was riding with them |
| Visit and Takeout Habits | `Bar`, `CoffeeHouse`, `CarryAway`, `RestaurantLessThan20`, `Restaurant20To50` | How often drivers visit these places or get takeout |
| Coupon Details | `coupon`, `expiration` | Coupon type and time before it expires |
| Coupon Response | `Y` | `1` = accepted, `0` = declined |

## Coupon Types

The chart shows the different types of coupons sent to drivers. Coffee House had the most offers, and Bar had the second fewest.

| Coupon Type | Total |
| --- | --- |
| Coffee House | 3996 |
| Restaurant(<20) | 2786 |
| Carry out & Take away | 2393 |
| Bar | 2017 |
| Restaurant(20-50) | 1492 |
| **Total** | **12684** |

![Number of coupons by type](graphs/coupon_acceptance_distribution.png)

## Data Preparation

I removed the `car` column because about 99% of its values were missing. I filled in missing values in the five visit and takeout columns using the most common value in each column.

| Column | Missing before cleaning | Percent missing |
| --- | ---: | ---: |
| `car` | 12,576 | 99.15% |
| `Bar` | 107 | 0.84% |
| `CoffeeHouse` | 217 | 1.71% |
| `CarryAway` | 151 | 1.19% |
| `RestaurantLessThan20` | 130 | 1.02% |
| `Restaurant20To50` | 189 | 1.49% |

## Findings and Interpretation

### Bar Coupons

#### Overall Acceptance and Bar Visits

Drivers accepted 827 of 2,017 Bar coupon offers (41.0%). Drivers who visited bars more than 3 times a month accepted 76.9% of their offers, compared with 37.1% for those who visited 3 times or fewer. The more frequent group was smaller: 199 offers compared with 1,818.

#### Driver Groups and Bar Rules

- Drivers over 25 who visited bars at least once a month accepted 69.5% of offers, compared with 33.5% for all others.
- Monthly bar visitors who had no child passenger and did not work in farming, fishing, or forestry accepted 71.3%, compared with 29.6% for all others.
- Drivers who met at least one of the three Bar rules accepted 58.9%, compared with 29.8% for those who met none.

![Bar coupon acceptance by rule](graphs/acceptance_rate_by_rule.png)

#### Hypothesis, Conclusion, and Action Items

**Hypothesis:** I expected drivers who visit bars more often to accept Bar coupons more often.

**Conclusion:** Drivers who visited bars more often and drivers who met the listed conditions had higher acceptance rates in this survey.

- Test Bar coupons with more drivers who visit bars more than 3 times a month. The survey had only 199 offers in this group.
- Compare the Bar rules with targeting based on visit frequency alone to see if the extra conditions help.

### Coffee House Coupons

#### Overall Acceptance and Coffee House Visits

Drivers accepted 1,995 of 3,996 Coffee House coupon offers (49.9%). Those who visited at least once a month accepted 66.0% of offers, compared with 35.0% for all others. Drivers who never visited had the lowest acceptance rate (18.9%).

![Coffee House coupon acceptance by visit frequency](graphs/coffee_acceptance_rate_by_coffee_house_frequency.png)
![Monthly Coffee House visitors compared with all others](graphs/coffee_acceptance_rate_by_group.png)

#### Time, Passenger, Destination, and Weather

- **Time:** Acceptance was highest at 10 AM (64.1%) and lowest at 6 PM (41.3%).
- **Passenger:** Acceptance was highest with friends (59.7%) and lowest when driving alone (43.8%).
- **Destination:** Drivers with no urgent destination accepted most often (58.1%). Drivers going home accepted least often (36.2%).
- **Weather:** Drivers accepted 1,746 of 3,467 offers in sunny weather, 118 of 226 in rainy weather, and 131 of 303 in snowy weather. Snowy weather had the lowest acceptance rate (43.2%).

![Coffee House coupon acceptance by time](graphs/coffee_acceptance_rate_by_time.png)
![Coffee House coupon acceptance by destination](graphs/coffee_acceptance_rate_by_driving_destination.png)
![Coffee House coupons offered and accepted by passenger and weather](graphs/coffee_by_partner_weather.png)

#### Hypothesis, Conclusion, and Action Items

**Hypothesis:** I expected monthly Coffee House visitors to accept more often. I also expected acceptance to vary by time, passenger, destination, and weather.

**Conclusion:** Monthly visitors accepted Coffee House coupons more often than other drivers. Acceptance rates also varied across the times, passengers, and destinations in the notebook; snowy weather had the lowest rate.

At 2:00 PM, 54.8% of Coffee House coupons were accepted, the second-highest rate after 10:00 AM. This suggests 2:00 PM could be a good time for an afternoon coffee offer, though the survey did not ask whether drivers were taking a break.

- Offer Coffee House coupons to monthly visitors in a small pilot and track how many actually use them.
- Test offers at 10 AM first. Check passenger and destination groups separately, and collect more rainy and snowy responses before using weather to decide when to send offers.

## Recommendations and Next Steps

- Run a small Bar coupon pilot with frequent bar visitors and track actual coupon use. The survey had fewer offers in the group that visited more than 3 times a month.
- In a small pilot, compare actual coupon use for drivers who meet at least one Bar rule with those who meet none.
- Test Coffee House offers with monthly visitors at 10 AM and 2 PM, and track actual coupon use.
- Collect more rainy and snowy weather responses before making decisions based on weather.

Measure the pilots by how many people actually use the coupons, not just how many say they would accept them.

## Project Deliverables

| Item | What it contains | Link |
| --- | --- | --- |
| Notebook | Data cleaning, coupon comparisons, and charts | [Notebook](coupon_acceptance_data_analysis.ipynb) |
| Dataset | Survey responses used in the analysis | [Coupon data](data/coupons.csv) |
| Charts | Coupon counts and acceptance comparisons | [Graphs](graphs/) |
| Report | Bar and Coffee House findings and suggested next steps | [Findings and Interpretation](#findings-and-interpretation), [Recommendations and Next Steps](#recommendations-and-next-steps) |
| Requirements | Python packages used to run the notebook | [Requirements](requirments.txt) |
