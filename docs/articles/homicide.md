# Homicide mortality: changes in age-adjusted rates over time across the United States

## Abstract

Homicide remains a major public health concern in the United States,
with substantial geographic variation in mortality rates ([Strassle et
al. 2025](#ref-Strassle2025)). This study examined temporal trends in
age-adjusted homicide mortality rates across 50 U.S. states and the
District of Columbia using CDC data from 2005 and 2014–2024. Among 579
state-year observations, mortality rates rose markedly around 2020–2021
and subsequently declined. Linear regression with state fixed effects
indicated an overall annual increase of 0.131 deaths per 100,000
population (95% CI: 0.104–0.157), despite temporal fluctuations.

## 1. Data Preparation

### 1.1 Data Source and Selection

The data were obtained from the Centers for Disease Control and
Prevention (CDC) through the cdcmurd dataset in the finalproject R
package.([Centers for Disease Control and Prevention,
n.d.](#ref-CDC_Homicide))

Code

``` r

# Load packages and data
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.5     ✔ tibble    3.3.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.2.2
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

Code

``` r

library(finalproject)

data("cdcmurd", package = "finalproject")

# Examine data structure
dim(cdcmurd)
```

    [1] 612   5

Code

``` r

str(cdcmurd)
```

    'data.frame':   612 obs. of  5 variables:
     $ YEAR      : int  2024 2024 2024 2024 2024 2024 2024 2024 2024 2024 ...
     $ Location  : chr  "AL" "AK" "AZ" "AR" ...
     $ Death.Rate: num  13.3 7.7 6.4 8.5 4.5 5.1 3 6.9 23.3 5.5 ...
     $ Deaths    : int  645 56 467 247 1768 305 104 67 172 1183 ...
     $ URL       : chr  "/nchs/state-stats/states/al.html" "/nchs/state-stats/states/ak.html" "/nchs/state-stats/states/az.html" "/nchs/state-stats/states/ar.html" ...

Check yearly and jurisdictional coverage

Code

``` r

table(cdcmurd$YEAR)
```

    2005 2014 2015 2016 2017 2018 2019 2020 2021 2022 2023 2024
      51   51   51   51   51   51   51   51   51   51   51   51 

Code

``` r

table(table(cdcmurd$Location))
```

    12
    51 

This dataset contains 612 observations covering all 50 U.S. states and
the District of Columbia. Twelve observations are provided for each
jurisdiction, corresponding to 2005 and the years 2014–2024,
respectively. However, data for 2006–2013 are missing.

### 1.2 Variable Definitions and Data Cleaning

Code

``` r

# Count missing values
apply(cdcmurd, 2, function(x) sum(is.na(x)))
```

          YEAR   Location Death.Rate     Deaths        URL
             0          0         28          0          0 

Code

``` r

# Summarize missing rates by year and location
cdcmurd |>
  filter(is.na(Death.Rate)) |>
  group_by(YEAR) |>
  summarize(
    missing_n = n(),
    locations = paste(Location, collapse = ", ")
  ) |>
  knitr::kable(
    col.names = c("Year", "Missing rates", "Locations"),
    caption = "Distribution of missing homicide mortality rates"
  )
```

| Year | Missing rates | Locations              |
|-----:|--------------:|:-----------------------|
| 2005 |             3 | ND, VT, WY             |
| 2014 |             3 | NH, ND, VT             |
| 2015 |             2 | NH, VT                 |
| 2016 |             5 | ME, NH, ND, VT, WY     |
| 2017 |             6 | ME, NH, ND, RI, VT, WY |
| 2018 |             2 | ME, VT                 |
| 2019 |             1 | VT                     |
| 2020 |             1 | VT                     |
| 2021 |             2 | VT, WY                 |
| 2022 |             2 | VT, WY                 |
| 2023 |             1 | WY                     |

Distribution of missing homicide mortality rates {.table .caption-top}

Of the 612 observation records, 28 had missing homicide mortality rates.
The missing records were concentrated in six states, with Vermont
accounting for 10 of the 28 missing records.

Code

``` r

# Examine death counts for missing rates
cdcmurd |>
  filter(is.na(Death.Rate)) |>
  summarize(
    min_deaths = min(Deaths),
    median_deaths = median(Deaths),
    max_deaths = max(Deaths)
  )
```

      min_deaths median_deaths max_deaths
    1         10          16.5         19

Code

``` r

# Compare with the overall median
median(cdcmurd$Deaths)
```

    [1] 250

All 28 observations with missing mortality rates had fewer than 20
deaths, with a median of 16.5 compared with 250 for the full dataset.
According to the CDC, mortality rates based on small death counts may be
unstable, and estimates that do not meet reliability standards are not
reported ([Centers for Disease Control and Prevention,
n.d.](#ref-CDC_Homicide)). This may explain the observed missingness.

Code

``` r

# Examine zero mortality rates
cdcmurd |>
  filter(Death.Rate == 0) |>
  select(YEAR, Location, Deaths, Death.Rate) |>
  knitr::kable(
    caption = "Observations with zero homicide mortality rates"
  )
```

| YEAR | Location | Deaths | Death.Rate |
|-----:|:---------|-------:|-----------:|
| 2021 | NH       |     15 |          0 |
| 2020 | NH       |     14 |          0 |
| 2018 | RI       |     16 |          0 |
| 2015 | WY       |     17 |          0 |
| 2005 | NH       |     19 |          0 |

Observations with zero homicide mortality rates {.table .caption-top}

Five observations had recorded mortality rates of zero despite having 14
to 19 reported deaths.These data points will be excluded from the
analysis.

Code

``` r

# Recode zero rates and exclude missing values
homicide_clean <- cdcmurd |>
  mutate(Death.Rate = na_if(Death.Rate, 0)) |>
  filter(!is.na(Death.Rate))
```

After excluding 28 missing rates and five inconsistent zero rates, 579
of the 612 state-year observations were retained for analysis.

## 2. Descriptive Statistics and Visualization

Code

``` r

# Center year and define jurisdiction factor
homicide_clean <- homicide_clean |>
  mutate(
    year_centered = YEAR - 2005,
    Location = factor(Location)
  )
```

Code

``` r

# Summarize homicide mortality rates by year
annual_stats <- homicide_clean |>
  group_by(YEAR) |>
  summarize(
    n = n(),
    mean = mean(Death.Rate),
    sd = sd(Death.Rate),
    median = median(Death.Rate),
    IQR = IQR(Death.Rate),
    min = min(Death.Rate),
    max = max(Death.Rate)
  )

annual_stats |>
  knitr::kable(
    digits = 2,
    col.names = c("Year", "N", "Mean", "SD",
                  "Median", "IQR", "Min", "Max"),
    caption = "Annual descriptive statistics of age-adjusted homicide mortality rates per 100,000 population"
  )
```

| Year |   N | Mean |   SD | Median |  IQR | Min |  Max |
|-----:|----:|-----:|-----:|-------:|-----:|----:|-----:|
| 2005 |  47 | 6.10 | 4.16 |   5.80 | 4.15 | 1.6 | 28.3 |
| 2014 |  48 | 5.12 | 2.60 |   4.85 | 3.45 | 1.9 | 13.7 |
| 2015 |  48 | 5.84 | 3.13 |   5.55 | 3.77 | 1.7 | 17.5 |
| 2016 |  46 | 6.45 | 3.31 |   6.30 | 4.65 | 1.9 | 16.8 |
| 2017 |  45 | 6.69 | 3.36 |   6.50 | 4.80 | 2.2 | 15.6 |
| 2018 |  48 | 6.25 | 3.64 |   6.00 | 4.12 | 1.8 | 19.4 |
| 2019 |  50 | 6.32 | 4.04 |   5.60 | 4.97 | 1.7 | 21.3 |
| 2020 |  49 | 8.05 | 4.76 |   7.30 | 5.50 | 1.6 | 24.4 |
| 2021 |  48 | 8.53 | 5.66 |   7.30 | 6.60 | 1.7 | 30.0 |
| 2022 |  49 | 7.93 | 4.84 |   7.20 | 5.90 | 1.8 | 23.7 |
| 2023 |  50 | 7.48 | 5.46 |   6.50 | 4.82 | 1.9 | 33.1 |
| 2024 |  51 | 6.51 | 4.33 |   5.60 | 4.35 | 1.4 | 23.3 |

Annual descriptive statistics of age-adjusted homicide mortality rates
per 100,000 population {.table .caption-top}

Code

``` r

# Plot annual mortality trends
annual_rates <- annual_stats |>
  pivot_longer(c(mean, median),
               names_to = "Statistic", values_to = "Rate")

ggplot(annual_rates, aes(YEAR, Rate, color = Statistic)) +
  geom_point() +
  geom_line(data = filter(annual_rates, YEAR >= 2014)) +
  labs(title = "Trends in Age-Adjusted Homicide Mortality Rates",
       x = "Year", y = "Deaths per 100,000 population") +
  theme_minimal()
```

![](homicide_files/figure-html/unnamed-chunk-9-1.png)

Between 2019 and 2021, both the mean and median homicide rates rose
sharply, then trended downward through 2024. The mean peaked at 8.53 per
100,000 population in 2021 and subsequently declined to 6.51 by 2024,
while the median returned to the 2019 level of 5.60. These patterns
indicate that homicide rates across jurisdictions exhibit nonlinear
temporal trends.

To examine variation in temporal patterns across jurisdictions, I
plotted the annual age-adjusted homicide mortality rates for each state
and the District of Columbia.

Code

``` r

# Plot mortality trends by jurisdiction
homicide_clean |>
  filter(YEAR >= 2014) |>
  tidyr::complete(Location, YEAR = 2014:2024) |>
  ggplot(aes(YEAR, Death.Rate)) +
  geom_line(color = "steelblue", na.rm = TRUE) +
  geom_point(color = "steelblue", size = 0.8, na.rm = TRUE) +
  facet_wrap(~ Location, ncol = 6) +
  scale_x_continuous(breaks = c(2014, 2019, 2024)) +
  labs(
    title = "Homicide Mortality Trends by Jurisdiction, 2014–2024",
    x = "Year",
    y = "Age-adjusted deaths per 100,000 population"
  ) +
  theme_bw() +
  theme(
    strip.text = element_text(face = "bold", size = 9),
    axis.text = element_text(size = 8),
    plot.title = element_text(hjust = 0.5)
  )
```

![](homicide_files/figure-html/unnamed-chunk-10-1.png)

Homicide mortality rates varied considerably across jurisdictions. Many
states experienced an increase around 2020–2021, followed by a decline.
However, the magnitude of these changes differed across jurisdictions.
Mississippi and Louisiana showed relatively pronounced fluctuations,
whereas Hawaii and Utah remained relatively stable. These differences
highlight the importance of accounting for jurisdiction-specific
characteristics when examining temporal trends.

## 3. Regression Analysis

Given the differences in homicide mortality rates across jurisdictions,
I fitted a linear regression model with state fixed effects to estimate
the overall within-jurisdiction time trend. Calendar year was centered
at 2005, and jurisdiction was included as a categorical variable to
account for time-invariant differences across jurisdictions.

Code

``` r

# Fit linear regression with state fixed effects
lm_fixed <- lm(Death.Rate ~ year_centered + Location,
               data = homicide_clean)

# Estimate the annual time trend
broom::tidy(lm_fixed, conf.int = TRUE) |>
  filter(term == "year_centered") |>
  select(estimate, std.error, conf.low, conf.high, p.value) |>
  mutate(p.value = format.pval(p.value, digits = 3, eps = 0.001)) |>
  knitr::kable(
    digits = 3,
    col.names = c("Estimate", "SE", "Lower 95% CI",
                  "Upper 95% CI", "P-value"),
    caption = "Estimated annual change in age-adjusted homicide mortality rates"
  )
```

| Estimate |    SE | Lower 95% CI | Upper 95% CI | P-value |
|---------:|------:|-------------:|-------------:|:--------|
|    0.131 | 0.014 |        0.104 |        0.157 | \<0.001 |

Estimated annual change in age-adjusted homicide mortality rates {.table
.caption-top}

After accounting for state fixed effects, age-adjusted homicide
mortality rates increased by an estimated 0.131 deaths per 100,000
population per year (95% CI: 0.104–0.157, p \< 0.05). Despite the
fluctuations observed in the descriptive analysis, the results indicate
an overall upward trend within jurisdictions over the study period.

## 4. Discussion and Limitations

Age-adjusted homicide mortality rates showed an overall upward trend
within U.S. jurisdictions, although the magnitude and timing of changes
varied across jurisdictions. Rates increased markedly around 2020–2021
and subsequently declined.

There are also some limitation need to be considered. The absence of
data from 2006 to 2013 and the exclusion of missing or inconsistent
mortality rates may affect trend estimates. Additionally, the linear
model may not fully capture temporal fluctuations, and conventional
standard errors may underestimate uncertainty due to repeated
observations within jurisdictions.

## AI Disclosure

I used ChatGPT 6.3 Astra to assist with identifying and resolving errors
in my R code. An example prompt I used was “pls help me check why this
code is error and how to fix it.”

## References

Centers for Disease Control and Prevention. n.d. *Homicide Mortality*.
<https://www.cdc.gov/nchs/state-stats/deaths/homicide.html>.

Strassle, Paula D., Parkes Kendrick, Mathew M. Baumann, et al. 2025.
“Homicide Rates Across County, Race, Ethnicity, Age, and Sex in the US:
A Global Burden of Disease Study.” *JAMA Network Open* (United States) 8
(2): e2462069. <https://doi.org/10.1001/jamanetworkopen.2024.62069>.
