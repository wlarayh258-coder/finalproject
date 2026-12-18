# Waterborne disease outbreaks: differences in outbreak size across water exposure types

## Abstract

Waterborne disease outbreaks place a heavy burden on public health in
the United States; between 2015 and 2020, outbreaks caused by drinking
water alone resulted in at least 2,140 cases of illness, 563
hospitalizations, and 88 deaths.([Kunz et al. 2024](#ref-Kunz2024)).
This study examined the association between water exposure type and
outbreak size using 2,859 reported waterborne outbreaks from 1971 to
2023. Negative binomial regression was used to adjust for year, season,
and geographic region. Compared with drinking water outbreaks, the
expected number of illnesses per outbreak was 52.4% lower for treated
recreational water, 53.5% lower for untreated recreational water, and
72.5% lower for other/environmental water (all p \< 0.05). These
findings suggest that water exposure type is associated with reported
outbreak size.

## 1. Data Preparation

### 1.1 Data Source and Selection

The data were obtained from the CDC National Outbreak Reporting System
(NORS) through the `waterborne` dataset in the `finalproject` R package
([Centers for Disease Control and Prevention, n.d.](#ref-CDC_NORS)).

Code

``` r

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

data("waterborne", package = "finalproject")
```

Examine data structure

Code

``` r

class(waterborne)
```

    [1] "list"

Code

``` r

length(waterborne)
```

    [1] 66713

Code

``` r

str(waterborne[[1]])
```

    List of 15
     $ :id            : chr "row-hyg9-jcdi~yik4"
     $ :version       : chr "rv-vb33.4br8-pajm"
     $ :created_at    : chr "2024-12-20T19:57:31.962Z"
     $ :updated_at    : chr "2024-12-20T19:57:31.962Z"
     $ year           : chr "1971"
     $ month          : chr "2"
     $ state          : chr "California"
     $ primary_mode   : chr "Water"
     $ etiology       : chr "Copper"
     $ etiology_status: chr "Confirmed"
     $ setting        : chr "Restaurant"
     $ illnesses      : chr "2"
     $ deaths         : chr "0"
     $ water_exposure : chr "Drinking water"
     $ water_type     : chr "Community"

Code

``` r

unique(unlist(lapply(waterborne, names)))
```

     [1] ":id"                          ":version"
     [3] ":created_at"                  ":updated_at"
     [5] "year"                         "month"
     [7] "state"                        "primary_mode"
     [9] "etiology"                     "etiology_status"
    [11] "setting"                      "illnesses"
    [13] "deaths"                       "water_exposure"
    [15] "water_type"                   "serotype_or_genotype"
    [17] "hospitalizations"             "info_on_hospitalizations"
    [19] "info_on_deaths"               "food_vehicle"
    [21] "ifsac_category"               "food_contaminated_ingredient"
    [23] "animal_type"                 

Convert list to data frame

Code

``` r

waterborne_df <- bind_rows(waterborne)
dim(waterborne_df)
```

    [1] 66713    23

Check missing and duplicate IDs

Code

``` r

sum(is.na(waterborne_df$`:id`))
```

    [1] 0

Code

``` r

sum(duplicated(waterborne_df$`:id`))
```

    [1] 0

No missing or duplicate record IDs were found.

Check transmission modes

Code

``` r

waterborne_df |> count(primary_mode)
```

    # A tibble: 6 × 2
      primary_mode                                          n
      <chr>                                             <int>
    1 Animal contact                                      655
    2 Environmental contamination other than food/water   132
    3 Food                                              24729
    4 Indeterminate/unknown                              5677
    5 Person-to-person                                  32414
    6 Water                                              3106

Select only outbreaks where water is the primary transmission route for
inclusion in the analysis.

Code

``` r

# Select waterborne outbreaks
waterborne_df <- waterborne_df |>
  filter(primary_mode == "Water")
dim(waterborne_df)
```

    [1] 3106   23

Of the 66,713 records initially reported, 3,106 were confirmed to be
waterborne outbreaks.

Code

``` r

# Check time
range(as.numeric(waterborne_df$year))
```

    [1] 1971 2023

The reported waterborne outbreaks spanned 1971–2023.

### 1.2 Variable Definitions and Data Cleaning

Code

``` r

# Select relevant variables
waterborne_data <- waterborne_df |>
  select(`:id`, year, month, state, water_exposure, illnesses)

dim(waterborne_data)
```

    [1] 3106    6

Code

``` r

# Check variable types
str(waterborne_data)
```

    tibble [3,106 × 6] (S3: tbl_df/tbl/data.frame)
     $ :id           : chr [1:3106] "row-hyg9-jcdi~yik4" "row-fpay-ixyk~rxc9" "row-nujn.f7jr~xx8b" "row-vd6g_xag7-e4sg" ...
     $ year          : chr [1:3106] "1971" "1971" "1971" "1971" ...
     $ month         : chr [1:3106] "2" "6" "6" "6" ...
     $ state         : chr [1:3106] "California" "Alabama" "Arkansas" "Missouri" ...
     $ water_exposure: chr [1:3106] "Drinking water" "Drinking water" "Drinking water" "Drinking water" ...
     $ illnesses     : chr [1:3106] "2" "3" "98" "2" ...

Code

``` r

# Count missing values
apply(waterborne_data, 2, function(x) sum(is.na(x)))
```

               :id           year          month          state water_exposure
                 0              0              0              0              0
         illnesses
                 0 

Examine water exposure categories

Code

``` r

waterborne_data |>
  count(water_exposure)
```

    # A tibble: 10 × 2
       water_exposure                                                    n
       <chr>                                                         <int>
     1 Drinking water                                                 1256
     2 Drinking water;Other/Environmental water                         11
     3 Drinking water;Recreational water -- treated                     14
     4 Drinking water;Undetermined water                                 5
     5 Other/Environmental water                                       180
     6 Other/Environmental water;Recreational water -- treated           1
     7 Recreational water -- treated                                  1085
     8 Recreational water -- treated;Recreational water -- untreated     1
     9 Recreational water -- untreated                                 361
    10 Undetermined water                                              192

Using drinking water as the reference category, and excluding outbreaks
where the exposure situation cannot be determined or where multiple
exposures are involved, the scope of the analysis is limited to drinking
water, other/environmental water, treated recreational water, and
untreated recreational water.

Code

``` r

exposure_levels <- c("Drinking water",
                     "Recreational water -- treated",
                     "Recreational water -- untreated",
                     "Other/Environmental water")

waterborne_clean <- waterborne_data |>
  filter(water_exposure %in% exposure_levels) |>
  mutate(water_exposure = factor(water_exposure,
                                 levels = exposure_levels))
```

Code

``` r

# Convert illness counts to numeric
waterborne_clean <- waterborne_clean |>
  mutate(illnesses = as.numeric(illnesses))
```

Code

``` r

# Define year and season
waterborne_clean <- waterborne_clean |>
  mutate(
    year = as.numeric(year),
    month = as.numeric(month),
    season = case_when(
      month %in% c(12, 1, 2) ~ "Winter",
      month %in% 3:5 ~ "Spring",
      month %in% 6:8 ~ "Summer",
      month %in% 9:11 ~ "Fall"
    ),
    season = factor(season)
  )
```

Code

``` r

# Define geographic regions
region_data <- tibble(
  state = c(state.name, "District of Columbia"),
  region = c(as.character(state.region), "South")
)

waterborne_clean <- waterborne_clean |>
  left_join(region_data, by = "state") |>
  mutate(
    region = ifelse(region == "North Central", "Midwest", region),
    region = factor(region)
  )
```

Geographic regions were defined according to the U.S. Census Bureau
classification ([U.S. Census Bureau, n.d.](#ref-CensusRegions)).

Summarize the available characteristics for analysis

Code

``` r

# Select complete records
waterborne_final <- waterborne_clean |>
  filter(!is.na(water_exposure),
         !is.na(illnesses),
         !is.na(year),
         !is.na(season),
         !is.na(region))
```

Code

``` r

# Summarize included and excluded records
waterborne_data |>
  mutate(status = case_when(
    water_exposure == "Undetermined water" ~ "Undetermined exposure",
    grepl(";", water_exposure) ~ "Multiple exposures",
    `:id` %in% waterborne_final$`:id` ~ "Included",
    TRUE ~ "Unassigned region"
  )) |>
  group_by(status) |>
  summarize(
    n = n(),
    median_year = median(as.numeric(year), na.rm = TRUE),
    median_illnesses = median(as.numeric(illnesses), na.rm = TRUE)
  ) |>
  mutate(percent = round(100 * n / sum(n), 2)) |>
  select(status, n, percent, median_year, median_illnesses) |>
  knitr::kable(
    col.names = c("Status", "N", "Percentage (%)",
                  "Median year", "Median illnesses"),
    caption = "Characteristics of included and excluded outbreaks"
  )
```

| Status                |    N | Percentage (%) | Median year | Median illnesses |
|:----------------------|-----:|---------------:|------------:|-----------------:|
| Included              | 2859 |          92.05 |        2007 |               10 |
| Multiple exposures    |   32 |           1.03 |        2022 |                2 |
| Unassigned region     |   23 |           0.74 |        2000 |               95 |
| Undetermined exposure |  192 |           6.18 |        2017 |                3 |

Characteristics of included and excluded outbreaks {.table .caption-top}

After excluding outbreaks where the source of exposure was unknown or
involved multiple sources, as well as those for which the specific
geographic area could not be determined, 2,859 of the 3,106 outbreaks
(92.05%) were included in the subsequent analysis.

## 2. Descriptive Statistics and Visualization

Code

``` r

# Summarize outbreak years
waterborne_final |>
  summarize(
    min_year = min(year),
    median_year = median(year),
    max_year = max(year)
  )
```

    # A tibble: 1 × 3
      min_year median_year max_year
         <dbl>       <dbl>    <dbl>
    1     1971        2007     2023

Code

``` r

# Summarize season and geographic region
season_table <- waterborne_final |>
  count(season) |>
  mutate(variable = "Season",
         category = as.character(season),
         percent = 100 * n / sum(n)) |>
  select(variable, category, n, percent)

region_table <- waterborne_final |>
  count(region) |>
  mutate(variable = "Geographic region",
         category = as.character(region),
         percent = 100 * n / sum(n)) |>
  select(variable, category, n, percent)

# Combine summary tables
bind_rows(season_table, region_table) |>
  knitr::kable(
    digits = 2,
    col.names = c("Variable", "Category", "N", "Percentage (%)"),
    caption = "Distribution of outbreaks by season and geographic region"
  )
```

| Variable          | Category  |    N | Percentage (%) |
|:------------------|:----------|-----:|---------------:|
| Season            | Fall      |  474 |          16.58 |
| Season            | Spring    |  604 |          21.13 |
| Season            | Summer    | 1394 |          48.76 |
| Season            | Winter    |  387 |          13.54 |
| Geographic region | Midwest   |  874 |          30.57 |
| Geographic region | Northeast |  590 |          20.64 |
| Geographic region | South     |  774 |          27.07 |
| Geographic region | West      |  621 |          21.72 |

Distribution of outbreaks by season and geographic region {.table
.caption-top}

The outbreaks occurred between 1971 and 2023, with a median year of
2007.The highest proportion of outbreaks occurred in summer (48.76%),
accounting for nearly half of all reported outbreaks, while winter had
the lowest proportion (13.54%). The Midwest accounted for the highest
proportion of outbreaks (30.57%), while the Northeast had the lowest
(20.64%)

Code

``` r

# Summarize outbreak size by water exposure
waterborne_final |>
  group_by(water_exposure) |>
  summarize(
    n = n(),
    mean = mean(illnesses),
    median = median(illnesses),
    IQR = IQR(illnesses),
    min = min(illnesses),
    max = max(illnesses)
  ) |>
  knitr::kable(
    digits = 2,
    col.names = c("Water exposure", "N", "Mean",
                  "Median", "IQR", "Min", "Max"),
    caption = "Descriptive statistics of outbreak size by water exposure type"
  )
```

| Water exposure                 |    N |   Mean | Median |   IQR | Min |    Max |
|:-------------------------------|-----:|-------:|-------:|------:|----:|-------:|
| Drinking water                 | 1240 | 455.39 |     13 | 55.00 |   2 | 403000 |
| Recreational water – treated   | 1082 |  44.45 |      8 | 19.00 |   2 |   5697 |
| Recreational water – untreated |  357 |  41.15 |     10 | 29.00 |   2 |   1341 |
| Other/Environmental water      |  180 |  17.02 |      7 | 15.25 |   2 |    121 |

Descriptive statistics of outbreak size by water exposure type {.table
.caption-top style="width:100%;"}

The median number of illnesses per outbreak ranged from 7 to 13 across
the four exposure categories. However, the mean varied considerably,
ranging from 17.02 to 455.39. This discrepancy was particularly
pronounced for drinking water outbreaks, suggesting that a small number
of large outbreaks may have influenced the mean.

To further examine these differences, I compared the distributions of
outbreak sizes across exposure categories using within-group percentages
and a logarithmic x-axis

Code

``` r

# Compare outbreak size distributions
waterborne_final |>
  group_by(water_exposure) |>
  mutate(weight = 1 / n()) |>
  ungroup() |>
  ggplot(aes(x = illnesses, weight = weight)) +
  geom_histogram(binwidth = 0.25, boundary = 0,
                 fill = "steelblue", color = "white") +
  facet_wrap(~water_exposure, ncol = 2) +
  scale_x_log10(labels = scales::comma) +
  scale_y_continuous(labels = scales::label_percent()) +
  labs(
    title = "Distribution of Outbreak Size by Water Exposure Type",
    x = "Number of illnesses per outbreak (log scale)",
    y = "Percentage of outbreaks"
  ) +
  theme_bw() +
  theme(
    plot.title = element_text(hjust = 0.5),
    strip.text = element_text(face = "bold")
  )
```

![](waterborne_files/figure-html/unnamed-chunk-19-1.png)

Among all four exposure categories, smaller outbreaks were more common
than larger ones. However, drinking water outbreaks were more
widespread, and a higher proportion of them involved hundreds of cases.
In contrast, outbreaks associated with recreational water and
other/environmental water were more concentrated in the small- to
medium-sized range.

## 3. Regression Analysis

### 3.1 Model Selection and Diagnostics

Since the number of reported illnesses per outbreak is a count variable,
I initially fitted a Poisson regression model with water exposure type
as the primary explanatory variable, adjusting for year, season, and
geographic region.

Code

``` r

# Fit Poisson regression
poisson_fit <- glm(
  illnesses ~ water_exposure + year + season + region,
  family = "poisson",
  data = waterborne_final
)
# Check overdispersion
deviance(poisson_fit) / df.residual(poisson_fit)
```

    [1] 1564.793

The residual deviance was 4,456,532, with 2,848 degrees of freedom,
resulting in a ratio of approximately 1,564.79. This indicates the
presence of significant overdispersion. Therefore, a negative binomial
regression model was selected, as this model allows for conditional
variances to exceed conditional means.

### 3.2 Unadjusted and Adjusted Associations

Code

``` r

# Unadjusted negative binomial model
nb_unadjusted <- mgcv::gam(
  illnesses ~ water_exposure,
  family = mgcv::nb(),
  method = "ML",
  data = waterborne_final
)

# Adjusted negative binomial model
nb_adjusted <- mgcv::gam(
  illnesses ~ water_exposure + year + season + region,
  family = mgcv::nb(),
  method = "ML",
  data = waterborne_final
)
```

Code

``` r

summary(nb_unadjusted)
```

    Family: Negative Binomial(0.308)
    Link function: log

    Formula:
    illnesses ~ water_exposure

    Parametric coefficients:
                                                  Estimate Std. Error z value
    (Intercept)                                    6.12115    0.05121  119.54
    water_exposureRecreational water -- treated   -2.32683    0.07514  -30.97
    water_exposureRecreational water -- untreated -2.40404    0.10859  -22.14
    water_exposureOther/Environmental water       -3.28664    0.14491  -22.68
                                                  Pr(>|z|)
    (Intercept)                                     <2e-16 ***
    water_exposureRecreational water -- treated     <2e-16 ***
    water_exposureRecreational water -- untreated   <2e-16 ***
    water_exposureOther/Environmental water         <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1


    R-sq.(adj) =  -0.000308   Deviance explained = 23.3%
    -ML =  14220  Scale est. = 1         n = 2859

Code

``` r

summary(nb_adjusted)
```

    Family: Negative Binomial(0.385)
    Link function: log

    Formula:
    illnesses ~ water_exposure + year + season + region

    Parametric coefficients:
                                                    Estimate Std. Error z value
    (Intercept)                                   150.392881   4.374905  34.376
    water_exposureRecreational water -- treated    -0.741890   0.072420 -10.244
    water_exposureRecreational water -- untreated  -0.765168   0.104341  -7.333
    water_exposureOther/Environmental water        -1.291659   0.131720  -9.806
    year                                           -0.073008   0.002186 -33.393
    seasonSpring                                    1.979383   0.100236  19.747
    seasonSummer                                    1.024963   0.088886  11.531
    seasonWinter                                    0.410771   0.112730   3.644
    regionNortheast                                -0.806303   0.090449  -8.914
    regionSouth                                    -0.669459   0.080959  -8.269
    regionWest                                     -0.598639   0.087673  -6.828
                                                  Pr(>|z|)
    (Intercept)                                    < 2e-16 ***
    water_exposureRecreational water -- treated    < 2e-16 ***
    water_exposureRecreational water -- untreated 2.24e-13 ***
    water_exposureOther/Environmental water        < 2e-16 ***
    year                                           < 2e-16 ***
    seasonSpring                                   < 2e-16 ***
    seasonSummer                                   < 2e-16 ***
    seasonWinter                                  0.000269 ***
    regionNortheast                                < 2e-16 ***
    regionSouth                                    < 2e-16 ***
    regionWest                                    8.60e-12 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1


    R-sq.(adj) =  -0.00163   Deviance explained =   41%
    -ML =  13731  Scale est. = 1         n = 2859

In the unadjusted model, all three exposure groups were associated with
a smaller expected outbreak size compared to drinking water. After
adjusting for year, season, and geographic region, these associations
weakened but remained statistically significant (all p \< 0.05). These
results indicate that, even after adjusting for time and geographic
factors, the type of water exposure remains associated with the reported
outbreak size. Compared with drinking water outbreaks, the expected
number of reported illnesses per outbreak was 52.4% lower for treated
recreational water, 53.5% lower for untreated recreational water, and
72.5% lower for other/environmental water. Overall, drinking water
exposure was associated with the largest expected outbreak size among
the four exposure categories.

## 4. Discussion and Limitations

After adjusting for factors such as year, season, and geographic region,
the type of water source exposure was significantly associated with the
reported outbreak size. Outbreaks involving drinking water were expected
to result in the highest number of cases; this finding may have been
influenced by extremely large-scale outbreaks.

This analysis has the following limitations. Underreporting and the
exclusion of outbreaks with incomplete or ambiguous information may have
led to selection bias. Unmeasured factors, such as pathogen type and the
number of people exposed, may also have influenced outbreak size.

## AI Disclosure

I used ChatGPT 6.3 Astra to assist with identifying and resolving errors
in my R code. An example prompt I used was “pls help me check why this
code is error and how to fix it.”

## References

Centers for Disease Control and Prevention. n.d. *National Outbreak
Reporting System (NORS)*. <https://data.cdc.gov/d/5xkq-dg7x>.

Kunz, Jasen M., Hannah Lawinger, Shanna Miko, et al. 2024. “Surveillance
of Waterborne Disease Outbreaks Associated with Drinking Water - United
States, 2015-2020.” *Morbidity and Mortality Weekly Report. Surveillance
Summaries (Washington, D.C. : 2002)* (United States) 73 (1): 1–23.
<https://doi.org/10.15585/mmwr.ss7301a1>.

U.S. Census Bureau. n.d. *Geography Program Glossary*.
<https://www.census.gov/programs-surveys/geography/about/glossary.html>.
