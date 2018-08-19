# Framework
#The Home Credit Datasets are characterized with high dimensionality, where attributes reach up to 120 features in application #training (excl. target and ID) and testing datasets (excl. ID). Therefore, we exclude decision trees method from the machine #learning model as Lender needs to merge these data from different sources together and explore how different attributes #correlate or help predicting the target label. An easy way to perform data integration is through SQL where joins can connect #primary keys to foreign ones and, thus, link datasets together and perform a process on . Thereafter, an integrated dataset may #be grouped by target where summary statistics are described around 0's (loan repayments) and 1's (loan defaults).

# Exploratory Analysis
#Eye-balling the distribution and linearity of the pairs of features
application_train.pairplot()
#To remove any noise or outliers by checking the 5 summary statistics, we would need to see the description of each attribute
Target_tabulated = application_train.groupby(application_train['Target'])
Target_tabulated.describe()

# Model

## Preprocessing

### Cleaning
#Removing duplicated and any missed observations where observations have missing values:
training_data = application_train.drop_duplicates()
training_data1 = training_data.dropna()

### Transformation
#All nominal and categorical data to be encoded with a numeric discrete value. E.g in Bureau.csv dataset, transform CREDIT_ACTIVE to Binomial variable 

### Slicing
#bureau Dataset needs to be aggregated by the SK_ID_CURR identifier with the other attributes being aggregated either by SUM (for DAYS_CREDIT attribute for example) or by creating an IF statement to derive a value. E.g CREDIT_ACTIVE to show 1 if, at least, one loan is still active under the same SK_ID_CURR attribute.

## Merging Datasets (Using SQL)
#creating Global.csv where datasets are linked through ERD
SELECT *
FROM training_data1 t
JOIN bureau b
ON t.SK_ID_CURR = b.SK_ID_CURR
JOIN bureau_balance bb
ON b.SK_ID_BUREAU = bb.SK_ID_BUREAU
JOIN previous_application pa
ON t.SK_ID_CURR = pa.SK_ID_CURR
JOIN POS_CASH_balance pos
ON pa.SK_ID_PREV = pos.SK_ID_PREV
JOIN instalments_payments ip
ON pa.SK_ID_PREV = ip.SK_ID_PREV

## Dimensionality and Features Reduction
#selecting principle components to use main principles as inputs in machine learning model
pc = decomposition.PCA()
Global_pc = pc.fit(Global)
pc.explained_variance_ratio_
components = pd.DataFrame(pc.components_, columns= Global_pc)

# Results
#We propose the use of the accuracy of the classifier to test if the future data can be correctly-classified. In doing so, we #calculate the number of observations correctly classified (scored) / the number of observations covered
