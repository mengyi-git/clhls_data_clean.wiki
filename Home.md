# Introduction
This page is to document the data cleaning procedure. 

# Method
To create a single data set in the wide format, I created a subset of each of the raw data. The subset criterion is that the earliest year of records in the data corresponds to the year when the selected individuals joined the survey. For instance, the records of those who joined the survey in 1998 are selected from DS1 1998-2014 Longitudinal Data. The records of those who joined the survey in 2002 are selected from DS1 2002-2014 Longitudinal Data. This can be achieved by the `merge` statement in SAS. The number of observations in the raw and the new data sets is shown below.

| Data Name                                    | No. of Obs.        | No. of New Subjects                     |
|----------------------------------------------|-------------------:|----------------------------------------:|
| DS1 1998-2014 Longitudinal Data, Version   1 |             9,093  |                                  9,093  |
| DS2 2000-2014 Longitudinal Data, Version   1 |          11,199    |                                  6,368  |
| DS3 2002-2014 Longitudinal Data, Version   1 |          16,064    |                                  9,749  |
| DS4 2005-2014 Longitudinal Data, Version   1 |          15,638    |                                  7,463  |
| DS5 2008-2014 Longitudinal Data, Version   1 |          16,954    |                                  9,482  |
| DS6 2011-2014 Longitudinal Data, Version   1 |             9,765  |                                  1,340  |
| DS7 2014 Cross-Sectional Data, Version 1     |             7,192  |                                  1,125  |
| Total                                        |          85,905    |                                44,620   |

Before concatenating the selected data sets, some of the variables need to be renamed to avoid confusion in the final data set. The details can be found in the renaming code. Below is an overview of the naming convention.

# Variable names
I only looked at variables that were relevant to my research projects. Having said that, the naming conventions of other variables might be similar.

The overall naming convention in the raw data is a name followed by an underscore and one or two digits denoting the year of the interview (see the table below). For example, `MONTH_0` means interview month in the year 2000. 
| Interview   year | Suffix |
|------------------|-------:|
| 1998-99          | 9899   |
| 2000             | _0     |
| 2002             | _2     |
| 2005             | _5     |
| 2008-09          | _8     |
| 2011-12          | _11    |
| 2014             | _14    |

If there is no year digit suffix, the variable corresponds to the earliest interview wave in that particular data set. For example, `E1` (whether one needed assistance in bathing) in DS2 2000-2014 Longitudinal Data was recorded in 2000, whereas `E1` in DS3 2002-2014 Longitudinal Data was recorded in 2002. 
|               |         E1         |        E1_0        |        E1_2        |        E1_5        |        E1_8        |        E1_11       |        E1_14       |
|---------------|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|:------------------:|
| DS1 1998-2014 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS2 2000-2014 | :heavy_check_mark: |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS3 2002-2014 | :heavy_check_mark: |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS4 2005-2014 | :heavy_check_mark: |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS5 2008-2014 | :heavy_check_mark: |                    |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS6 2011-2014 | :heavy_check_mark: |                    |                    |                    |                    |                    | :heavy_check_mark: |
| DS7 2014      | :heavy_check_mark: |                    |                    |                    |                    |                    |                    |

There are some **exceptions** to the general rule. Below is an incomplete list. 

## Interview day, month, year
If the interview occurred in 2000, 2002, 2005, or 2008, there is no variable that records the interview year. Additional variables need to be created if the interview year information is relevant to you. If the interview occurred in 1998-99, there is no underscore in the variable name. 

The list of variables in each data set can be found below.

|               | DATE98             | DAY_0              | DAY_2              | DAY_5              | DAY_8              | DAY00              | DAY02              | DAYIN              | DAYIN_11           | DAYIN_14           |
|---------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|
| DS1 1998-2014 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS2 2000-2014 |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS3 2002-2014 |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: |                    | :heavy_check_mark: |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS4 2005-2014 |                    |                    |                    |                    | :heavy_check_mark: |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS5 2008-2014 |                    |                    |                    |                    |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS6 2011-2014 |                    |                    |                    |                    |                    |                    |                    | :heavy_check_mark: |                    | :heavy_check_mark: |
| DS7 2014      |                    |                    |                    |                    |                    |                    |                    | :heavy_check_mark: |                    |                    |

|               | MONTH_0            | MONTH_2            | MONTH_5            | MONTH_8            | MONTH00            | MONTH02            | MONTH98            | MONTHIN            | MONTHIN_11         | MONTHIN_14         |
|---------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|
| DS1 1998-2014 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |                    |                    | :heavy_check_mark: |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS2 2000-2014 |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS3 2002-2014 |                    |                    | :heavy_check_mark: | :heavy_check_mark: |                    | :heavy_check_mark: |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS4 2005-2014 |                    |                    |                    | :heavy_check_mark: |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS5 2008-2014 |                    |                    |                    |                    |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS6 2011-2014 |                    |                    |                    |                    |                    |                    |                    | :heavy_check_mark: |                    | :heavy_check_mark: |
| DS7 2014      |                    |                    |                    |                    |                    |                    |                    | :heavy_check_mark: |                    |                    |

|               | YEAR_8             | YEAR9899           | YEARIN             | YEARIN_11          | YEARIN_14          |
|---------------|--------------------|--------------------|--------------------|--------------------|--------------------|
| DS1 1998-2014 | :heavy_check_mark: | :heavy_check_mark: |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS2 2000-2014 | :heavy_check_mark: |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS3 2002-2014 | :heavy_check_mark: |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS4 2005-2014 | :heavy_check_mark: |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS5 2008-2014 |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS6 2011-2014 |                    |                    | :heavy_check_mark: |                    | :heavy_check_mark: |
| DS7 2014      |                    |                    | :heavy_check_mark: |                    |                    |

## Residence
The residence variable is usually RESID_XX, but `RESIC_11` appears in DS1 1998-2014 Longitudinal Data to DS4 2005-2014 Longitudinal Data.
|               | RESIC_11           | RESID_0            | RESID_11           | RESID_2            | RESID_5            | RESID_8            | RESIDENC           | RESIDENC_14        |
|---------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|
| DS1 1998-2014 | :heavy_check_mark: | :heavy_check_mark: |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS2 2000-2014 | :heavy_check_mark: |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS3 2002-2014 | :heavy_check_mark: |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS4 2005-2014 | :heavy_check_mark: |                    |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS5 2008-2014 |                    |                    | :heavy_check_mark: |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS6 2011-2014 |                    |                    |                    |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS7 2014      |                    |                    |                    |                    |                    |                    | :heavy_check_mark: |                    |                 |   |

## Birth year and month
Both birth year and birth month have two variables, `V_BTHYR` (`V_BTHMON`) and `V_BTHYR_14` (`V_BTHMON_14`). I used `V_BTHYR` and `V_BTHMON` as they have far fewer missing values. When `V_BTHYR` (`V_BTHMON`) is missing, I use `V_BTHYR_14` (`V_BTHMON_14`) to fill in. 

## Survival status
The survey provides the following status variables with the naming convention `DTHxx_yy`, where `xx` and `yy` represent the two consecutive interview waves. 

| Variable |                                  Definition                                  |
|:--------:|:----------------------------------------------------------------------------:|
| DTH00_02 | Status of survival, death, or lost to follow-up from 2000 to 2002 waves      |
| DTH02_05 | Status of survival, death, or lost to follow-up from the 2002 to 2005 waves  |
| DTH05_08 | Status of survival, death, or lost to follow-up from the 2005 to 2008 waves  |
| DTH08_11 | Status of survival, death, or lost to follow-up from 2008 to 2011 waves      |
| DTH11_14 | Status of survival, death, or lost to follow-up from 2011/2012 to 2014 waves |
| DTH98_00 | Status of survival, death, or lost to follow-up from 1998 to 2000 waves      |


Note that the last file `DS7 2014` does not contain any of the survival status variables.
|               | DTH98_00           | DTH00_02           | DTH02_05           | DTH05_08           | DTH08_11           | DTH11_14           |
|---------------|--------------------|--------------------|--------------------|--------------------|--------------------|--------------------|
| DS1 1998-2014 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS2 2000-2014 |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS3 2002-2014 |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS4 2005-2014 |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| DS5 2008-2014 |                    |                    |                    |                    | :heavy_check_mark: | :heavy_check_mark: |
| DS6 2011-2014 |                    |                    |                    |                    |                    | :heavy_check_mark: |
| DS7 2014      |                    |                    |                    |                    |                    |                    |
