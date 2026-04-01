# Lab-4
This lab focuses on data preprocessing and analysis using the House Prices dataset. First, data quality issues were identified, where missing values were found in the LotFrontage column. These were handled using median imputation (Strategy 3) since the data contains outliers and the median is more robust than the mean.

Outliers were detected using the IQR (Interquartile Range) method and handled using capping (winsorization) at the 5th and 95th percentiles to reduce the impact of extreme values while preserving the data.

Next, numerical features such as SalePrice and LotArea were normalized using both Min-Max scaling and Z-score normalization.

Finally, Principal Component Analysis (PCA) was applied to reduce dimensionality. The explained variance ratio showed that most of the variance is retained in the principal components, and a scatter plot was used to visualize the PCA projection.

This lab demonstrates how preprocessing techniques improve data quality and prepare data for further analysis.
