Here, we will run a quick machine learning analysis on this age dataset. Particularly, we're going to focus on two applications, clustering and age prediction. As examples, we're going to show that similar ages cluster together, and demonstrate that we can make a model that predicts someone's age.

First, if you want this analysis to run faster, but have lower accuracy, prune some of the CpGs, in this case I'm saving 25000 of them while retaining only 35% of the samples:
```
>>> from pymethylprocess.MethylationDataTypes import MethylationArray
>>> sample_p = 0.35
>>> methyl_array=MethylationArray.from_pickle("train_methyl_array.pkl")
>>> methyl_array.subsample("Age",frac=None,n_samples=int(methyl_array.pheno.shape[0]*sample_p)).write_pickle("train_methyl_array_subsampled.pkl")
>>> methyl_array=MethylationArray.from_pickle("val_methyl_array.pkl")
>>> methyl_array.subsample("Age",frac=None,n_samples=int(methyl_array.pheno.shape[0]*sample_p)).write_pickle("val_methyl_array_subsampled.pkl")
>>> methyl_array=MethylationArray.from_pickle("test_methyl_array.pkl")
>>> methyl_array.subsample("Age",frac=None,n_samples=int(methyl_array.pheno.shape[0]*sample_p)).write_pickle("test_methyl_array_subsampled.pkl")
>>> pymethyl-utils feature_select_train_val_test -n 25000
```

The previous step is not necessary but is a neat trick, enacted via the .subsample() method of MethylationArray.

Then, we'd want to UMAP transform the data using (make sure to load the saved MethylationArrays again as train_methyl_array, val_methyl_array, and test_methyl_array respectively):
```
from umap import UMAP
umap = UMAP(n_components=100)
umap.fit(train_methyl_array.beta)
train_methyl_array.beta = pd.DataFrame(umap.transform(train_methyl_array.beta.values),index=train_methyl_array.return_idx())
val_methyl_array.beta = pd.DataFrame(umap.transform(val_methyl_array.beta),index=val_methyl_array.return_idx())
test_methyl_array.beta = pd.DataFrame(umap.transform(test_methyl_array.beta),index=test_methyl_array.return_idx())
```
We just replaced the CpGs of the beta values with 100 UMAP components, the dimensionality reduction model trained on the training data.

UMAP works well with HDBScan in conjunction https://umap-learn.readthedocs.io/en/latest/clustering.html, so let's cluster using HDBScan if it is installed, if not you can get it here: https://hdbscan.readthedocs.io/en/latest/how_hdbscan_works.html.
We'll just run this on our training data:
```
from sklearn.decomposition import PCA
import matplotlib, matplotlib.pyplot as plt
import seaborn as sns
from seaborn import cubehelix_palette
sns.set()
def reduce_plot(data, labels, legend_title):
    np.random.seed(42)
    plt.figure(figsize=(8,8))
    t_data=pd.DataFrame(PCA(n_components=2).fit_transform(data),columns=['z1','z2'])
    t_data[legend_title]=labels
    sns.scatterplot('z1','z2',hue=legend_title, cmap=cubehelix_palette(as_cmap=True),data=t_data)

model = HDBSCAN(algorithm='best')
train_predicted_clusters = model.fit_predict(train_methyl_array.beta.astype(np.float64))
reduce_plot(train_methyl_array.beta, train_methyl_array.pheno['Age'].values,'Age')
reduce_plot(train_methyl_array.beta, train_predicted_clusters,'Cluster')
```

