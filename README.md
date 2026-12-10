# Mawingu Airlines: Aviation Expansion Risk Analysis ✈️

Mawingu Airlines is considering a move into aviation and needs to know **which aircraft are lowest-risk to buy and operate**. This project cleans and analyses 90,348 accident records from the US National Transportation Safety Board (NTSB) to answer that question.

![Accident trend](images/yearly_trend.png)

## Business questions

1. Which aircraft models and engine set-ups have the least severe accident outcomes?
2. How do flight phase and weather affect how serious an accident is?
3. How have accidents changed over time, and where do they happen?

**Stakeholders:** Mawingu Airlines' executive board and the new aviation division.

## Data

- **Source:** NTSB aviation accident database (`data/raw/Aviation_Data.csv`), 90,348 records covering civil accidents in the US and serious accidents involving US aircraft abroad
- **Key fields:** make, model, engines, flight phase, weather (VMC or IMC), purpose, injury counts, injury severity, aircraft damage, date, country

### Cleaning approach
- Dropped columns over 80% empty (`Schedule`, `Air.carrier`, `FAR.Description`) and the mostly-empty latitude and longitude.
- **Labelled missing categories `Unknown`** instead of using the most common value. Mode-filling would make every unrecorded flight phase (32%) a "Landing".
- **Filled only missing injury counts**, guided by the severity label. A fatal event with no count gets 1 death; a non-fatal event gets 0. Recorded counts are never overwritten.
- Matched severity labels from the start of the text, because `Non-Fatal` also contains `Fatal`.
- Merged `CESSNA` and `Cessna`, and `UNK` and `Unk`. Filled missing event dates from the publication date minus the median reporting delay.

## Key findings

**1. Landing has the most accidents but is the least deadly phase.** Maneuvering (39% fatal), climb (30%) and cruise (27%) are where accidents kill.

![Flight phase risk](images/flight_phase_risk.png)

**2. Instrument weather (IMC) is the strongest risk factor.** 58% of IMC accidents were fatal and 56% destroyed the aircraft, against 16% and 18% in visual conditions.

![Damage by weather](images/weather_damage.png)

**3. Aircraft model matters more than brand.** Among models with 100+ accidents, twin piston and high-performance singles have the highest fatal share: Cessna 340A (44%), Beech Baron and Bonanza, and Mooney M20K. The Boeing 737 (3%), agricultural Grumman G-164s and classic Piper and Cessna taildraggers have the lowest.

| Highest fatal share | Lowest fatal share |
|---|---|
| ![Highest](images/highest_fatal_rate_models.png) | ![Lowest](images/lowest_fatal_rate_models.png) |

**4. Multi-engine turbofans (airliner-type jets) are safest; twin pistons are among the riskiest.**

![Engine configuration](images/engine_configuration.png)

**5. Aviation is getting safer.** Recorded accidents fell from 3,593 in 1982 to 1,607 in 2022, and fatal accidents from 656 to 301.

> **Two cautions.** First, these are shares of *accidents*, not rates per flight hour. The data has no exposure figures. Second, the US shows one of the *lowest* fatal shares (18%). That is because the NTSB records almost every US accident, including minor ones, but mainly serious ones abroad. Country comparisons are not like-for-like.

## Recommendations

1. **Start commercial operations with multi-engine turbofan aircraft**, such as the Boeing 737 family. They have the lowest fatal-accident share in the data.
2. **Avoid twin piston types for passenger work** (Cessna 340A and 421C, Beech Baron family). Judge each model on its own record, not on its brand.
3. **Invest in instrument-weather training and set conservative dispatch limits** for IMC.
4. **Focus recurrent pilot training on in-flight phases** (maneuvering, climb and cruise), as well as takeoff and landing.
5. **Before purchase,** add FAA flight-hour and fleet data to compare true accident rates per hour flown.

## Tableau dashboard

[View the Tableau dashboard](https://public.tableau.com/app/profile/doreen.wathimu/viz/AviationProject_17558631001470/AviationAnalysis?publish=yes)

## Repository structure

```
├── data/
│   ├── raw/Aviation_Data.csv               # NTSB source data
│   └── processed/aviation_cleaned_data.csv # output of the notebook
├── images/                                 # charts used in this README
├── notebooks/
│   └── aviation_project.ipynb              # cleaning, aggregation, charts and conclusions
├── requirements.txt
└── LICENSE
```

## How to run

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook aviation_project.ipynb
```

## Author

**Doreen Wathimu Gitari**, Data Analyst · [GitHub](https://github.com/Love-Reen) · [LinkedIn](https://www.linkedin.com/in/doreen-wathimu/)
