# Urban Timeprint: Learning the Age of Cities Through Satellite History

**3rd place, Hack4Dev SPU Data Science Hackathon, 2026**

## The challenge
Estimate how old the buildings in a small patch of a city are (one of four age groups) from Landsat satellite measurements. The harder goal was to transfer what a model learns in Madrid to Amsterdam using very few local labels.

## Our approach
Rather than looking only at how a place appears today, we used its satellite history and surroundings.

- **Data:** 76,263 Madrid pixels, 25,992 Amsterdam pixels, 231 engineered features
- **Features:** historical spectral fingerprints, temporal trends, seasonal and persistent signals, neighbourhood context, indices such as NDVI, NDBI and BSI
- **Models:** Random Forest (comparison), LightGBM (main Madrid model), metric learning, and a three-model ensemble for Amsterdam

## Validation
- Madrid: 3-fold spatial GroupKFold, keeping geographic blocks apart
- Amsterdam: 5 to 200 labels per class, six seeded trials each, support examples excluded from their own evaluation
- Main metric: macro F1

## Results

| Madrid model  | Macro F1      |
|---------------|---------------|
| Random Forest | 0.560 ± 0.022 |
| LightGBM      | 0.584 ± 0.021 |

| Amsterdam labels per class | Ensemble macro F1 |
|----------------------------|-------------------|
| 5                          | 0.638 ± 0.024     |
| 25                         | 0.696 ± 0.007     |
| 50                         | 0.716 ± 0.002     |
| 100                        | 0.728 ± 0.008     |
| 200                        | 0.752 ± 0.003     |

At 25 labels per class the ensemble scored 0.696, against about 0.584 for a prototype baseline.

## Limitations
- The Amsterdam setup is transductive: preprocessing used unlabelled Amsterdam data.
- The two cities define historical age-class boundaries differently.
- Predictions are estimated classes, not measured construction dates.
- Feature importance does not show physical causation.

## Future work
More cities, richer building records, better per-class performance, spatially independent testing and active learning.

## Team


## My contribution
I came up with the features presented in this project, covering how the satellite history and surroundings of each pixel could help estimate building age.
