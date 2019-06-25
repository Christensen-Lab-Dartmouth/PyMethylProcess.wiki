We now need to format this cumbersome clinical CSV file so that it is easy to interpret from downstream steps, used easily. To do this, only requires two commands and the creation of a file that maps the column names from the table we just saw to pretty looking names:
```
nano include_col.txt
pymethyl-preprocess create_sample_sheet -is ./geo_idats/GSE87571_clinical_info.csv -s geo -i geo_idats/ -os geo_idats/samplesheet.csv -d "disease state:ch1" -c include_col.txt
mkdir backup_clinical && mv ./geo_idats/GSE87571_clinical_info.csv backup_clinical
```

```
pymethyl-preprocess meffil_encode -is geo_idats/samplesheet.csv -os geo_idats/samplesheet.csv

```

Still a Work In Progress!!