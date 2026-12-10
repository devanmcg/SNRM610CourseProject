# Landscape Metrics

This example uses the `landscapemetrics` package created by @hesselbarth2019 for **R** to demonstrate several landscape metrics, through their calculation and visualization. 


The [`landscapemetrics` package help file](https://r-spatialecology.github.io/landscapemetrics/#using-landscapemetrics) explains the structure of the included functions: All start with `lsm`; the second character specifies the level of analysis (`p` = patch, `c` = class, `l` = landscape); and the third part abbreviates the metric. 

## Getting started


``` r
# load this week's packages
  pacman::p_load(tidyverse, sf, terra, tidyterra, landscapemetrics, spatialEco)
```

Load land cover data for the example landscape: 




``` r
lc_sr <- rast('./NLCD.tif')
```

Ensure the landscape is compatible with `landscapemetrics`, especially that it has a meters-based projection: 


``` r
check_landscape(lc_sr)
```

```
##   layer       crs units   class n_classes OK
## 1     1 projected     m integer        14  ✔
```

The examples that follow use several functions from `landscapemetrics` and usually first show the raw output of the function being demonstrated. 
At the same time, the script include several additional wrangling steps that combine the pertinent values from individual function calls into information-rich tables that summarize the data and facilitate comparisons. 
You are encouraged to explore these wrangling steps, especially the mutating `*_join` functions that allow two different table-like objects to be combined by common columns. 
Other *dplyr* verbs used to make the tables more readable include `select`, `rename`, and `arrange`. 
These steps are optional for the Assignment, but spending some time learning how to use them will make completing the Assignment and the Course Project easier.

## Landscape-level metrics

One of the first decisions to make in landscape analysis is how to determine "clumpiness"---how many adjacent pixels must match to qualify as a patch? 
Two options focus on whether adjacent pixels should share full sides---requiring just four neighbors to make a patch---or if corner contact must be taken into account as well---requiring eight matching neighbors to qualify as a patch. 

Geometerically, the difference between the two is whether the diagonal relationship is included or not. 
Decades ago, this difference evoked how rooks and the queen move on a chess board:

> "...the cases, including diagonals and excluding diagonals, are ... referred to, by analogy with chess, as *queen* and *rook* cases, respectively."
>
> <footer class="blockquote-footer" style="text-align: right;">@freeman1953</footer>

The landscape ecology literature follows this convention, referring to 4-neighbor and 8-neighbor criteria for patchiness as rook's case and queen's case, respectively (Fig. \@ref(fig:RookQueenExample)).
`landscapemetrics` defaults to the queen's case.

<div class="figure">
<img src="./figures/neighborness.png" alt="Illustration of  two common options for defining neighborliness in landscape ecology, set as 4 or 8 in the `directions` argument in `landscapemetrics` functions, which defaults to 8." width="90%" />
<p class="caption">(\#fig:RookQueenExample)Illustration of  two common options for defining neighborliness in landscape ecology, set as 4 or 8 in the `directions` argument in `landscapemetrics` functions, which defaults to 8.</p>
</div>

`lsm_l_ta` calculates the total area of the landscape that falls into patches by the two different definitions:


``` r
lsm_l_ta(lc_sr, directions = 4) 
```

```
## # A tibble: 1 × 6
##   layer level     class    id metric value
##   <int> <chr>     <int> <int> <chr>  <dbl>
## 1     1 landscape    NA    NA ta     5256.
```

``` r
lsm_l_ta(lc_sr, directions = 8) 
```

```
## # A tibble: 1 × 6
##   layer level     class    id metric value
##   <int> <chr>     <int> <int> <chr>  <dbl>
## 1     1 landscape    NA    NA ta     5256.
```

To calculate what proportion of the landscape is in patches, find the total landscape area, and divide from the above:


``` r
aoi_ha <- as.numeric(st_area(aoi_sf) * 0.0001)
aoi_ha
```

```
## [1] 10026.6
```

Other functions calculate the mean patch area, and the standard deviation of patch area, as a measure of variability around the mean: 


``` r
lsm_l_area_mn(lc_sr, 4) 
```

```
## # A tibble: 1 × 6
##   layer level     class    id metric  value
##   <int> <chr>     <int> <int> <chr>   <dbl>
## 1     1 landscape    NA    NA area_mn  1.06
```

``` r
lsm_l_area_mn(lc_sr, 8)
```

```
## # A tibble: 1 × 6
##   layer level     class    id metric  value
##   <int> <chr>     <int> <int> <chr>   <dbl>
## 1     1 landscape    NA    NA area_mn  2.01
```


``` r
lsm_l_area_sd(lc_sr, 4)
```

```
## # A tibble: 1 × 6
##   layer level     class    id metric  value
##   <int> <chr>     <int> <int> <chr>   <dbl>
## 1     1 landscape    NA    NA area_sd  6.62
```

``` r
lsm_l_area_sd(lc_sr, 8)
```

```
## # A tibble: 1 × 6
##   layer level     class    id metric  value
##   <int> <chr>     <int> <int> <chr>   <dbl>
## 1     1 landscape    NA    NA area_sd  10.3
```

Summary statistics for the typical patch area in the AOI under two neighborliness conditions: 

| Neighborliness (directions) | Total patch area, ha (%) | Mean patch size ( ± sd) |
|:----------------------------|:------------------------:|:-----------------------:|
| Rook's case (4)             |  5,256 (52%)             |1.06 (± 6.6)             |
| Queen's case (8)            |  5,256 (52%)             |2.01 (± 10.3)            |

Note that the total amount of patchiness doesn't appear to change with the neighborliness criteria, but the average patch size doubles with the more diagonals-included Queen's case criterion. 
This makes intuitive sense: defining a patch as all eight adjacent pixels being identical is a stricter rule than just having the four fully-adjacent pixels define a patch. 
It takes twice as many pixels to satisfy the Queen's case, so qualifying patches are necessary larger.

`landscapemetrics` defaults to the Queen's case, which appears generally consistent with the landscape ecology literature. 
Thus the example script below accepts the default, `directions = 8`.
You are, however, welcome always to compare the effects of setting `directions = 4` in any of the functions used below to calculate landscape metrics.

## Class-level metrics 

For the purpose of landscape analysis, *classes* refer to the classifications used in categorical landscape raster data. 
The examples use the land cover classifications from the National Land Cover Database, which is the `lc_sr` raster: 


``` r
 lc_sr %>%
    droplevels() %>%  # drops unused levels (NLCD classes w/ no pixel in AOI)
    levels() %>% 
  knitr::kable() 
```



<table class="kable_wrapper">
<caption>(\#tab:unnamed-chunk-9)The 14 land cover classifications identified in the NLCD around Unity Environmental University.</caption>
<tbody>
  <tr>
   <td> 

| ID|Class                        |
|--:|:----------------------------|
| 11|Open Water                   |
| 21|Developed, Open Space        |
| 22|Developed, Low Intensity     |
| 23|Developed, Medium Intensity  |
| 24|Developed High Intensity     |
| 31|Barren Land (Rock/Sand/Clay) |
| 41|Deciduous Forest             |
| 42|Evergreen Forest             |
| 43|Mixed Forest                 |
| 52|Shrub/Scrub                  |
| 71|Grassland/Herbaceous         |
| 81|Pasture/Hay                  |
| 90|Woody Wetlands               |
| 95|Emergent Herbaceous Wetlands |

 </td>
  </tr>
</tbody>
</table>

### Summary statistics

View the total area of each land cover classification:


``` r
lsm_c_ca(lc_sr)
```

```
## # A tibble: 14 × 6
##    layer level class    id metric   value
##    <int> <chr> <int> <int> <chr>    <dbl>
##  1     1 class    11    NA ca        1.89
##  2     1 class    21    NA ca      232.  
##  3     1 class    22    NA ca      172.  
##  4     1 class    23    NA ca       63.3 
##  5     1 class    24    NA ca       18.4 
##  6     1 class    31    NA ca       48.4 
##  7     1 class    41    NA ca      367.  
##  8     1 class    42    NA ca      987.  
##  9     1 class    43    NA ca     2247.  
## 10     1 class    52    NA ca       44.6 
## 11     1 class    71    NA ca       36.5 
## 12     1 class    81    NA ca      534.  
## 13     1 class    90    NA ca      448.  
## 14     1 class    95    NA ca       55.2
```

Note that the function identifies the classes by their numeric ID, not their descriptive name, which isn't terribly helpful for interpretation. 
Fortunately, the *FedData* package has a function that provides information used in mapping land cover classifications, including the names for each class ID: 


``` r
FedData::nlcd_colors()
```

```
## # A tibble: 20 × 4
##       ID Class                        Color   Description                       
##    <dbl> <chr>                        <chr>   <chr>                             
##  1    11 Open Water                   #5475A8 Areas of open water, generally wi…
##  2    12 Perennial Ice/Snow           #FFFFFF Areas characterized by a perennia…
##  3    21 Developed, Open Space        #E8D1D1 Areas with a mixture of some cons…
##  4    22 Developed, Low Intensity     #E29E8C Areas with a mixture of construct…
##  5    23 Developed, Medium Intensity  #ff0000 Areas with a mixture of construct…
##  6    24 Developed High Intensity     #B50000 Highly developed areas where peop…
##  7    31 Barren Land (Rock/Sand/Clay) #D2CDC0 Areas of bedrock, desert pavement…
##  8    41 Deciduous Forest             #85C77E Areas dominated by trees generall…
##  9    42 Evergreen Forest             #38814E Areas dominated by trees generall…
## 10    43 Mixed Forest                 #D4E7B0 Areas dominated by trees generall…
## 11    51 Dwarf Scrub                  #AF963C Alaska only areas dominated by sh…
## 12    52 Shrub/Scrub                  #DCCA8F Areas dominated by shrubs; less t…
## 13    71 Grassland/Herbaceous         #FDE9AA Areas dominated by gramanoid or h…
## 14    72 Sedge/Herbaceous             #D1D182 Alaska only areas dominated by se…
## 15    73 Lichens                      #A3CC51 Alaska only areas dominated by fr…
## 16    74 Moss                         #82BA9E Alaska only areas dominated by mo…
## 17    81 Pasture/Hay                  #FBF65D Areas of grasses, legumes, or gra…
## 18    82 Cultivated Crops             #CA9146 Areas used for the production of …
## 19    90 Woody Wetlands               #C8E6F8 Areas where forest or shrubland v…
## 20    95 Emergent Herbaceous Wetlands #64B3D5 Areas where perennial herbaceous …
```

Pull out and store the relevant columns...


``` r
nlcd_codes <- FedData::nlcd_colors() %>%
                select(ID, Class)
```

... then complete a join operation to combine the categorical information with the class-level patch area statistics by the common ID column: 


``` r
lsm_c_ca(lc_sr) %>%
      select(class, value) %>%
      rename(ID = class, 
             TotalHa = value) %>%
      left_join(nlcd_codes, by = 'ID') # left_ limits the 20 NLCD classes to the 14 in the AOI
```

```
## # A tibble: 14 × 3
##       ID TotalHa Class                       
##    <dbl>   <dbl> <chr>                       
##  1    11    1.89 Open Water                  
##  2    21  232.   Developed, Open Space       
##  3    22  172.   Developed, Low Intensity    
##  4    23   63.3  Developed, Medium Intensity 
##  5    24   18.4  Developed High Intensity    
##  6    31   48.4  Barren Land (Rock/Sand/Clay)
##  7    41  367.   Deciduous Forest            
##  8    42  987.   Evergreen Forest            
##  9    43 2247.   Mixed Forest                
## 10    52   44.6  Shrub/Scrub                 
## 11    71   36.5  Grassland/Herbaceous        
## 12    81  534.   Pasture/Hay                 
## 13    90  448.   Woody Wetlands              
## 14    95   55.2  Emergent Herbaceous Wetlands
```

With a few more steps one can begin to build a table of class-level landscape metrics: 


``` r
# Total area, by land cover classification, in patches                
  class_stats <- 
    lsm_c_ca(lc_sr) %>%
      select(class, value) %>%
      rename(ID = class, 
             TotalHa = value) %>%
      left_join(nlcd_codes, by = 'ID') %>%
      arrange(desc(TotalHa)) %>%
    select(ID, Class, TotalHa)
  class_stats %>% knitr::kable()
```



| ID|Class                        | TotalHa|
|--:|:----------------------------|-------:|
| 43|Mixed Forest                 | 2247.39|
| 42|Evergreen Forest             |  986.67|
| 81|Pasture/Hay                  |  534.42|
| 90|Woody Wetlands               |  448.11|
| 41|Deciduous Forest             |  366.93|
| 21|Developed, Open Space        |  232.38|
| 22|Developed, Low Intensity     |  172.35|
| 23|Developed, Medium Intensity  |   63.27|
| 95|Emergent Herbaceous Wetlands |   55.17|
| 31|Barren Land (Rock/Sand/Clay) |   48.42|
| 52|Shrub/Scrub                  |   44.55|
| 71|Grassland/Herbaceous         |   36.54|
| 24|Developed High Intensity     |   18.36|
| 11|Open Water                   |    1.89|

There are also functions that calculate summary statistics for the patches in each class: 


``` r
# Mean patch area (ha) by class
  lsm_c_area_mn(lc_sr)
```

```
## # A tibble: 14 × 6
##    layer level class    id metric  value
##    <int> <chr> <int> <int> <chr>   <dbl>
##  1     1 class    11    NA area_mn 0.236
##  2     1 class    21    NA area_mn 0.391
##  3     1 class    22    NA area_mn 0.341
##  4     1 class    23    NA area_mn 0.250
##  5     1 class    24    NA area_mn 0.633
##  6     1 class    31    NA area_mn 3.03 
##  7     1 class    41    NA area_mn 1.56 
##  8     1 class    42    NA area_mn 3.98 
##  9     1 class    43    NA area_mn 8.29 
## 10     1 class    52    NA area_mn 0.99 
## 11     1 class    71    NA area_mn 0.914
## 12     1 class    81    NA area_mn 2.39 
## 13     1 class    90    NA area_mn 4.15 
## 14     1 class    95    NA area_mn 1.45
```


``` r
# Standard deviation of patch area by class
  lsm_c_area_sd(lc_sr)
```

```
## # A tibble: 14 × 6
##    layer level class    id metric   value
##    <int> <chr> <int> <int> <chr>    <dbl>
##  1     1 class    11    NA area_sd  0.245
##  2     1 class    21    NA area_sd  0.847
##  3     1 class    22    NA area_sd  0.593
##  4     1 class    23    NA area_sd  0.709
##  5     1 class    24    NA area_sd  1.83 
##  6     1 class    31    NA area_sd  8.29 
##  7     1 class    41    NA area_sd  3.09 
##  8     1 class    42    NA area_sd  9.51 
##  9     1 class    43    NA area_sd 28.3  
## 10     1 class    52    NA area_sd  0.829
## 11     1 class    71    NA area_sd  1.24 
## 12     1 class    81    NA area_sd  5.49 
## 13     1 class    90    NA area_sd 11.0  
## 14     1 class    95    NA area_sd  3.22
```

Add these to the table:


``` r
# Mean patch sizes, by land cover classification
  class_stats <-
    lsm_c_area_mn(lc_sr) %>%
      select(class, value) %>%
      rename(ID = class, 
             HaMean = value) %>%
      full_join(class_stats, ., by = 'ID') 
# Variability (SD) in patch sizes, by land cover classification
  class_stats <-
    lsm_c_area_sd(lc_sr) %>%
      select(class, value) %>%
      rename(ID = class, 
             HaSD = value) %>%
      full_join(class_stats, ., by = 'ID') 
class_stats %>%
  # handy line of script rounds all long decimals; keep in your back pocket
    mutate(across(where(is.numeric), ~ round(.x, 1))) %>% 
    knitr::kable() 
```



Table: (\#tab:AumCTab)Class-level summary statistics.

| ID|Class                        | TotalHa| HaMean| HaSD|
|--:|:----------------------------|-------:|------:|----:|
| 43|Mixed Forest                 |  2247.4|    8.3| 28.3|
| 42|Evergreen Forest             |   986.7|    4.0|  9.5|
| 81|Pasture/Hay                  |   534.4|    2.4|  5.5|
| 90|Woody Wetlands               |   448.1|    4.1| 11.0|
| 41|Deciduous Forest             |   366.9|    1.6|  3.1|
| 21|Developed, Open Space        |   232.4|    0.4|  0.8|
| 22|Developed, Low Intensity     |   172.3|    0.3|  0.6|
| 23|Developed, Medium Intensity  |    63.3|    0.3|  0.7|
| 95|Emergent Herbaceous Wetlands |    55.2|    1.5|  3.2|
| 31|Barren Land (Rock/Sand/Clay) |    48.4|    3.0|  8.3|
| 52|Shrub/Scrub                  |    44.5|    1.0|  0.8|
| 71|Grassland/Herbaceous         |    36.5|    0.9|  1.2|
| 24|Developed High Intensity     |    18.4|    0.6|  1.8|
| 11|Open Water                   |     1.9|    0.2|  0.2|

### Aggregation Index

While `landscapemetrics` provides functions to calculate several measures of *aggregation*---basically, how clumpy are landscape properties?---we focus here on the Aggregation Index, specifically: 

>AI assumes that a class with the highest level of aggregation (AI = 1) is comprised of pixels sharing the most possible edges. A class whose pixels share no edges (completely disaggregated) has the lowest level of aggregation (AI = 0).
>
> <footer class="blockquote-footer" style="text-align: right;">@he2000</footer>

Note that `lsm_c_ai` scales from 0 to 100:


``` r
lsm_c_ai(lc_sr)
```

```
## # A tibble: 14 × 6
##    layer level class    id metric value
##    <int> <chr> <int> <int> <chr>  <dbl>
##  1     1 class    11    NA ai      37.5
##  2     1 class    21    NA ai      36.0
##  3     1 class    22    NA ai      33.5
##  4     1 class    23    NA ai      33.4
##  5     1 class    24    NA ai      64.4
##  6     1 class    31    NA ai      82.7
##  7     1 class    41    NA ai      60.5
##  8     1 class    42    NA ai      73.3
##  9     1 class    43    NA ai      76.1
## 10     1 class    52    NA ai      57.9
## 11     1 class    71    NA ai      59.5
## 12     1 class    81    NA ai      74.7
## 13     1 class    90    NA ai      75.6
## 14     1 class    95    NA ai      67.8
```

Wrangle a bit to get a better look: 


``` r
 # Aggregation index
  ai_c <- 
  lsm_c_ai(lc_sr) %>%
    select(class, value) %>%
    rename(ID = class, 
           Agg = value) %>%
    left_join(nlcd_codes, by = 'ID') %>%
    arrange(desc(Agg))
ai_c
```

```
## # A tibble: 14 × 3
##       ID   Agg Class                       
##    <dbl> <dbl> <chr>                       
##  1    31  82.7 Barren Land (Rock/Sand/Clay)
##  2    43  76.1 Mixed Forest                
##  3    90  75.6 Woody Wetlands              
##  4    81  74.7 Pasture/Hay                 
##  5    42  73.3 Evergreen Forest            
##  6    95  67.8 Emergent Herbaceous Wetlands
##  7    24  64.4 Developed High Intensity    
##  8    41  60.5 Deciduous Forest            
##  9    71  59.5 Grassland/Herbaceous        
## 10    52  57.9 Shrub/Scrub                 
## 11    11  37.5 Open Water                  
## 12    21  36.0 Developed, Open Space       
## 13    22  33.5 Developed, Low Intensity    
## 14    23  33.4 Developed, Medium Intensity
```

These data indicate that of our vegetation types, Mixed Forest are the most aggregated---pixels classified as Mixed Forest tend to share a lot of edges with each other (AI = 76.1). 
One could interpret this as Mixed Forest being the "clumpiest" type of vegetation in the landscape around Unity Environmental University. 
(While Barren Land has a higher AI, recall from Table \@ref(tab:AumCTab) it is relatively rare in the landscape)
At the other end of the scale, most of the developed pixels are less aggregated (AI = 33-36), meaning they tend to share more edges with different classifications. 

Finally, add the Aggregation Index to the table of class-level statistics, and clean it up:


``` r
class_stats <-
  full_join(class_stats, 
            ai_c, 
            by = c('ID', 'Class') ) 
  
class_stats %>%
  mutate(across(where(is.numeric), ~ round(.x, 1))) %>%
  unite(`Mean patch size (ha, ± sd)`, c(HaMean, HaSD), sep = ' ± ') %>%
  rename(`Total area in patches (ha)` = TotalHa, 
         `Aggregation Index` = Agg) %>%
  select(-ID) %>%
  knitr::kable() 
```



Table: (\#tab:unnamed-chunk-19)Class-level landscape metrics for area around Unity Environmental University.

|Class                        | Total area in patches (ha)|Mean patch size (ha, ± sd) | Aggregation Index|
|:----------------------------|--------------------------:|:--------------------------|-----------------:|
|Mixed Forest                 |                     2247.4|8.3 ± 28.3                 |              76.1|
|Evergreen Forest             |                      986.7|4 ± 9.5                    |              73.3|
|Pasture/Hay                  |                      534.4|2.4 ± 5.5                  |              74.7|
|Woody Wetlands               |                      448.1|4.1 ± 11                   |              75.6|
|Deciduous Forest             |                      366.9|1.6 ± 3.1                  |              60.5|
|Developed, Open Space        |                      232.4|0.4 ± 0.8                  |              36.0|
|Developed, Low Intensity     |                      172.3|0.3 ± 0.6                  |              33.5|
|Developed, Medium Intensity  |                       63.3|0.3 ± 0.7                  |              33.4|
|Emergent Herbaceous Wetlands |                       55.2|1.5 ± 3.2                  |              67.8|
|Barren Land (Rock/Sand/Clay) |                       48.4|3 ± 8.3                    |              82.7|
|Shrub/Scrub                  |                       44.5|1 ± 0.8                    |              57.9|
|Grassland/Herbaceous         |                       36.5|0.9 ± 1.2                  |              59.5|
|Developed High Intensity     |                       18.4|0.6 ± 1.8                  |              64.4|
|Open Water                   |                        1.9|0.2 ± 0.2                  |              37.5|

## Patch-level metrics 

Functions will become increasingly analytical. 
First, simple identification of patches and their area, within land cover classes. 
Second, distinguish and quantify core areas from patch margins. 
Third, quantify shape metrics and distances to neighbors. 

### Summarize patch number, area

Function `lsm_p_area` is the first step in identifying patches and calculating their area. 
Note the function automatically identifies land cover class for each patch (albeit by numerical code, not descriptive class name):


``` r
lsm_p_area(lc_sr) 
```

```
## # A tibble: 2,616 × 6
##    layer level class    id metric value
##    <int> <chr> <int> <int> <chr>  <dbl>
##  1     1 patch    11     1 area    0.18
##  2     1 patch    11     2 area    0.09
##  3     1 patch    11     3 area    0.27
##  4     1 patch    11     4 area    0.09
##  5     1 patch    11     5 area    0.81
##  6     1 patch    11     6 area    0.27
##  7     1 patch    11     7 area    0.09
##  8     1 patch    11     8 area    0.09
##  9     1 patch    21     9 area    0.63
## 10     1 patch    21    10 area    0.18
## # ℹ 2,606 more rows
```

The result has 2,616 rows, indicating that the function found 2,616 patches in the landscape using the Queen's case (8 matching neighbor pixels of the same class). 
Note the "id" column---each patch in the landscape is given a unique ID, which will prove useful later on, when we want to focus further analysis on specific patches. 

As one can see in the value column---which is area in hectares---many of the patches are quite small. 
And we know from above (Table \@ref(tab:AumCTab)) that several classes are small portions of the landscape, and that Mixed Forest and Evergreen Forest are the dominant land cover classes. 
So let's wrangle these data to get the classes identified clearly, and focus on patches of the two forest types: 


``` r
mef_p_stats <-    
  lsm_p_area(lc_sr) %>%
    rename(# wrangle to (a) make names match for join and (b) clarify units
           ID = class,      # a
           patchID = id,    # a
           PatchHa = value  # b
           ) %>%
    left_join(nlcd_codes, by = 'ID' ) %>%
    filter(Class %in% c("Mixed Forest", "Evergreen Forest")) %>%
    arrange(desc(PatchHa)) %>%
    select(ID, Class, patchID, PatchHa) # drop unnecessary columns
# NOTE: `Mixed Forest` and `Evergreen Forest` are unique to the example. 
# It is very likely you will want to investigate different land cover classes
mef_p_stats
```

```
## # A tibble: 519 × 4
##       ID Class            patchID PatchHa
##    <dbl> <chr>              <int>   <dbl>
##  1    43 Mixed Forest        2037   332. 
##  2    43 Mixed Forest        1958   172. 
##  3    43 Mixed Forest        2053   145. 
##  4    43 Mixed Forest        1891   126. 
##  5    43 Mixed Forest        1895   117. 
##  6    43 Mixed Forest        2040    84.3
##  7    42 Evergreen Forest    1739    74.2
##  8    43 Mixed Forest        2132    73.5
##  9    43 Mixed Forest        2094    67.5
## 10    42 Evergreen Forest    1689    63.1
## # ℹ 509 more rows
```

There are 519 patches of Mixed Forest and Evergreen Forest in the landscape. 
Further wrangling helps summarize these data: 


``` r
mef_p_stats %>%
  group_by(Class) %>%
  summarize(`N patches` = n(), 
            `Largest (ha)` = max(PatchHa) %>% round(0), 
            `Smallest (ha)` = min(PatchHa)%>% round(2),
            `Mean area (±SE)` = paste0(round(mean(PatchHa),1), ' ± ', 
                                       round(sd(PatchHa/sqrt(n()), 2))) ) %>%
  knitr::kable()
```



|Class            | N patches| Largest (ha)| Smallest (ha)|Mean area (±SE) |
|:----------------|---------:|------------:|-------------:|:---------------|
|Evergreen Forest |       248|           74|          0.09|4 ± 1           |
|Mixed Forest     |       271|          332|          0.09|8.3 ± 2         |

This tells us a little more about what is going on: These two forest types have a similar number of patches, but Mixed Forest patches are generally larger than those of Evergreen Forest. 
The smallest patch size for both is 0.09 ha, which is the smallest possible patch in this landscape given the resolution of the raster---30 m $\times$ 30 m pixel edges = 900m^2^, or 0.09 ha. 
These single-pixel patches qualify as patches because they have eight neighbors of the same forest type, but the neighboring cells do not meet the Queen's case---the other sides of neighboring pixels are not bordered by the same forest type.

To visualize the distributions of patch sizes, we can plot histograms: 


``` r
mef_p_stats %>%
  ggplot() + theme_bw(14) +
  geom_histogram(aes(x = PatchHa), 
                 stat = 'bin', binwidth = 10) +
  labs(x = "Patch area (Ha)", 
       y = "Number of patches") +
  facet_wrap(~Class)
```

<img src="06-LandscapeMetrics_files/figure-html/unnamed-chunk-23-1.png" alt="" width="672" />

Indeed, both forest types have many small patches. 
Neither have many patches larger than about 50 ha, and all Evergreen Forest patches are less than 100 ha while Mixed Forest has a few patches larger than 100 ha. 

`landscapemetrics` provides functions to visualize several of the calculated results. 
For example, when a specific class is given to the `get patches` function via the `class` argument, the result is a spatRaster that can be built to show the identified patches by land cover class:


``` r
p_sr <- get_patches(lc_sr, class = 43)[[1]][[1]]
names(p_sr) <- 'Mixed Forest'
p_sr$`Evergreen Forest` <- get_patches(lc_sr, class = 42)[[1]][[1]]
# NOTE: `Mixed Forest` and `Evergreen Forest` are unique to the example. 
# It is very likely you will want to investigate different land cover classes

ggplot() + theme_void(18) + 
  geom_spatraster(data = p_sr,
                  aes(fill = after_stat(value)), 
                  show.legend = F) +
  geom_sf(data = aoi_sf, fill = NA, size = 2) + 
  coord_sf(crs = 3857, 
# NOTE: unique values specific to this example!
       xlim = c(-7826022, -7816011), 
       ylim = c(5445845, 5455861)) +
  facet_wrap(~lyr) + 
  scale_fill_continuous( na.value = 'transparent')
```

<div class="figure">
<img src="06-LandscapeMetrics_files/figure-html/ViewPatches-1.png" alt="Patches of two forest types identified by the `lsm_p_area` function." width="672" />
<p class="caption">(\#fig:ViewPatches)Patches of two forest types identified by the `lsm_p_area` function.</p>
</div>

``` r
# NOTE: Values in coord_sf are unique to the example! 
# You cannot copy-paste this chunk without editing to complete your assignment.
# Your landscape will require different coordinates to set a map extent. 
# Run st_bbox(aoi_sf) to find them, using st_transform(3857) if necessary
```

### Evaluating patch configuration 

The large number of small patches raises the question about the potential quality of these patches---how to identify patches that are actually meaningful chunks of contiguous land cover?

The function `lsm_p_core` calculates *core areas*---the area of a patch that isn't on "the edge".
What's more, one can define how wide "the edge" is, in terms of number of pixels. 
Setting the edge count higher means area within the patch will only count as *core* if it is sufficently far away from the edge. 
This parameter can be very important when studying organisms that are more or less sensitive to edge effects in their habitat.

Let's quickly compare the effect of increasing the edge margin from 30 m (1 pixel) to 90 m (3 pixels):


``` r
# Edge margin = 30 m
  lsm_p_core(lc_sr, edge_depth = 1) %>%
  filter(class == 43, # NLCD code for Mixed Forest
         value > 0)   # return only non-zero core areas
```

```
## # A tibble: 125 × 6
##    layer level class    id metric value
##    <int> <chr> <int> <int> <chr>  <dbl>
##  1     1 patch    43  1891 core   66.8 
##  2     1 patch    43  1895 core   60.2 
##  3     1 patch    43  1896 core    1.98
##  4     1 patch    43  1897 core   13.0 
##  5     1 patch    43  1900 core    0.09
##  6     1 patch    43  1901 core    0.63
##  7     1 patch    43  1903 core   24.1 
##  8     1 patch    43  1907 core    6.03
##  9     1 patch    43  1909 core   22.0 
## 10     1 patch    43  1911 core    1.62
## # ℹ 115 more rows
```


``` r
# Edge margin = 90 m
  lsm_p_core(lc_sr, edge_depth = 3) %>%
  filter(class == 43, # NLCD code for Mixed Forest
         value > 0)   # return only non-zero core areas
```

```
## # A tibble: 36 × 6
##    layer level class    id metric value
##    <int> <chr> <int> <int> <chr>  <dbl>
##  1     1 patch    43  1891 core   15.7 
##  2     1 patch    43  1895 core   12.4 
##  3     1 patch    43  1897 core    2.7 
##  4     1 patch    43  1903 core    2.52
##  5     1 patch    43  1907 core    0.18
##  6     1 patch    43  1909 core    6.39
##  7     1 patch    43  1923 core    0.63
##  8     1 patch    43  1931 core    1.17
##  9     1 patch    43  1936 core    0.18
## 10     1 patch    43  1958 core   19.5 
## # ℹ 26 more rows
```

When the edge margin is set to 30 m, only 125 of those 271 Mixed Forest patches contain any core area. 
Increasing the edge margin to 90 m---effectively saying that a core area needs to be at least 3x farther away from the patch edge---reduces the number of Mixed Forest patches with core area to just 36. 

Before moving on, create a table summarizing core area properties for these two forest types in this landscape. 
We'll set the edge depth to 2 pixels, or 60 m:


``` r
mef_p_core <-
  lsm_p_core(lc_sr, edge_depth = 2) %>%
    rename(ID = class,    
           patchID = id, 
           CoreHa = value) %>%
    left_join(nlcd_codes, by = 'ID' ) %>%
    filter(Class %in% c("Mixed Forest", "Evergreen Forest"), 
           CoreHa > 0 ) %>%
    select(ID, Class, patchID, CoreHa)
mef_p_core %>%
 group_by(Class) %>%
  summarize(`N w/ core` = n(), 
            `Largest (ha)` = max(CoreHa) %>% round(0), 
            `Smallest (ha)` = min(CoreHa)%>% round(2),
            `Mean area (±SE)` = paste0(round(mean(CoreHa),1), ' ± ', 
                                       round(sd(CoreHa/sqrt(n()), 2))) ) %>%
  knitr::kable()
```



Table: (\#tab:unnamed-chunk-26)Summary statistics for core area (at least 60 m from patch edge) by forest type.

|Class            | N w/ core| Largest (ha)| Smallest (ha)|Mean area (±SE) |
|:----------------|---------:|------------:|-------------:|:---------------|
|Evergreen Forest |        49|           38|          0.09|3.5 ± 1         |
|Mixed Forest     |        68|          100|          0.09|6.4 ± 2         |

``` r
# NOTE: `Mixed Forest` and `Evergreen Forest` are unique to the example. 
# It is very likely you will want to investigate different land cover classes
```

The smallest core areas are still a single pixel (0.09 ha), but as configured here, they are in the center of patches that include the core pixel + two pixels in each direction.

These patch configurations can be visualized as well. 
The `get_boundaries` function returns not just the boundaries of patches, but distinguishes edges from core areas using the same `edge_depth` argument as above, using values of 1 and 0, respectively. 


``` r
b_sr <- get_boundaries(p_sr, edge_depth = 2)[[1]]
names(b_sr) <- 'Mixed Forest'
b_sr$`Evergreen Forest` <- get_boundaries(p_sr, edge_depth = 2)[[2]]
# NOTE: `Mixed Forest` is unique to the example. 
# It is very likely you will want to investigate a different land cover class

ggplot() + theme_void(18) + 
  geom_spatraster(data = b_sr,
                  aes(fill = after_stat(value)) ) +
  geom_sf(data = aoi_sf, fill = NA, size = 2) + 
  coord_sf(crs = 3857, 
           xlim = c(-7826022, -7816011), 
           ylim = c(5445845, 5455861)) +
  facet_wrap(~lyr) + 
  scale_fill_continuous(n.breaks = 2, 
                        breaks = c(0,1), 
                        labels = c("Core", "Edge"), 
                        na.value = 'transparent') +
  theme(legend.position = "bottom", 
        legend.direction = "horizontal",
        legend.title = element_blank())
```

<img src="06-LandscapeMetrics_files/figure-html/unnamed-chunk-27-1.png" alt="" width="672" />

``` r
# NOTE: Values in coord_sf are unique to the example! See above.
```

Getting to see core areas on the map naturally makes one wonder whether they fall into any of the conservation area features analysed previously. 
It is easy to overlay the PADUS vector data


``` r
ggplot() + theme_void(18) + 
  geom_spatraster(data = b_sr,
                  aes(fill = after_stat(value)) ) +
  geom_sf(data = aoi_sf, fill = NA, size = 2) + 
  geom_sf(data = padus_sf %>% sf_dissolve(), 
          fill = NA, size = 0.6, color = 'purple') + 
    coord_sf(crs = 3857, 
           xlim = c(-7826022, -7816011), 
           ylim = c(5445845, 5455861)) +
  facet_wrap(~lyr) + 
  scale_fill_continuous(n.breaks = 2, 
                        breaks = c(0,1),
                        labels = c("Core", "Edge"), 
                        na.value = 'transparent') +
  theme(legend.position = "bottom", 
        legend.direction = "horizontal",
        legend.title = element_blank())
```

<img src="06-LandscapeMetrics_files/figure-html/unnamed-chunk-28-1.png" alt="" width="672" />

``` r
# NOTE: Values in coord_sf are unique to the example! See above.
```


Several landscape metrics allow one to evaluate patch configuration. 
Three properties of patches we'll focus on here include


* Perimeter:Area Ratio, 

For the Contiguity Index, 

> values increase, therefore, as patch contiguity, or connectedness, increases.
