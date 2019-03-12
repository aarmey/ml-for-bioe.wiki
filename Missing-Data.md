## Overall Situations

- Missing completely at random (MCAR)
- Missing at random (MAR)
- Missing not at random (MNAR)

## Strategies

- Throw out data: ok for MCAR + MAR
  - Destroys data when MNAR
- Imputation—process of filling in blanks
  - Lots of options for MCAR/MAR
  - Average fill, random, nearest-neighbor, most common
  - When should imputation be performed? (e.g., w.r.t. to CV)
  - `sklearn.impute.SimpleImputer`
  - How well do you think this will do vs. full data? Throwing out?

## MNAR

Have to directly model the missing data process.

E.g. failure process: $$f(x, \lambda) = \lambda e^{-\lambda x}$$

Direction of experiment means some devices do not fail. Maximize likelihood for all times greater than experiment period. Censoring.

