The purpose of this project is to reformat data from analytical data warehouses and organize it for multivariate analysis.

## Inputs

Input data from the [business.json](https://github.com/Chicago/sdp-business.json), [OpenGrid service layer](http://docs.opengrid.io/en/latest/OpenGrid%20API/), [Plenario](http://plenar.io/), or other sources.

The software will impute calculated values and create new columns based on the raw data from the aforementioned systems.

## Outputs

The software will produce a "flat" CSV file that includes computed columns that can be used by in analytics projects, namely, by Argonne's [ml-city](https://xgitlab.cels.anl.gov/uda/ml-city) software.

## Calculated fields

As an initial minimum viable product, the software will compute the following columns based on raw data:

 * A boolean column to denote an initial inspection for a given type of inspection (e.g., food inspection).
 * A boolean column to denote a business failed the most recent inspection.
 * Weather data associated with the last inspection for the business.
   * Temperature
   * Precipitation(?)
 * Calculate a kernel density estimate (KDE, or, "heat map value") for burglaries (from Crimes data) at the business at the time of the most recent inspection.
 * Calculate a kernel density estimate (KDE, or, "heat map value") for sanitation complaints (from 311 data) at the business at the time of the most recent inspection.
 * Show licenses associated with the business at the time of the last inspection
 * Oldest date observed for any license start date
 * Latest date observed for any license expiration date
 * Business age

## Test data set

The initial concept will be based on the few records in [ResultSet.json](https://github.com/Chicago/sdp-business.json/blob/master/ResultSet.json)


