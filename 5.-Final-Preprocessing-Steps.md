Finally, once the data is in a MethylationArray object, you can remove sex probes as such:
```
pymethyl-utils remove_sex -i preprocess_outputs/methyl_array.pkl
```
See the help docs for more information, but it takes a list of sex probes supplied by meffil and removes them from the beta attribute of the MethylationArray object. Unless the output is specified, it will store the new MethylationArray in the "autosomal/" directory.

Here, in preparation for imputation, you can report on the degree of missingness overall, and in the rows and columns of the beta matrix through this command:
```
pymethyl-preprocess na_report -i autosomal/methyl_array.pkl -o na_report/
```
It will output a few plots in na_report/ and output text directly in terminal.

Now, we are ready to impute the missing data.
```
pymethyl-preprocess imputation_pipeline -i ./autosomal/methyl_array.pkl -s fancyimpute -m KNN -k 15 -st 0.05 -ct 0.05
```
This imputation pipeline will first remove samples (-st) and cpgs (-ct) that have at least 5% missingness. Then it will impute any remaining missing values using k-nearest neighbors (-m KNN) using package (-s) fancyimpute, using 15 neighbors (-k). It is an additional option to use feature selection at this stage, but we save this for a downstream step. Results are stored in "imputed_outputs/"

Then, we can perform feature selection on the data using mean absolute deviation. That is, choosing the CpGs with the highest amount of mean absolute deviation from the mean methylation from the set of CpGs.
```
pymethyl-preprocess feature_select -n 300000
```
By default, the algorithm assumes the MethylationArray to be in "imputed_outputs/" and it will output a MethylationArray with 300k CpGs to a pickle file in "final_outputs/". Other feature selection methods are being developed. Alternatively, one could run:
```
pymethyl-utils train_test_val_split -tp .8 -vp .125
```
Once the data are in training, testing and validation sets to ensure the top CpGs from the training set are being selected in case there is any dataset bias. We assumed there is not.

With the preprocessing out of the way, we can perform additional analyses. Please note that you can perform some of the more classical analyses with a MethylationArray from the "imputed_outputs/" folder if not seeking to feature select.