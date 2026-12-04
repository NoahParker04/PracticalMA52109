# Explanation for Task 2:

## Description of the changes made
The line numbers given below refer to the original script.
- In the old version, line 46 was running the PCA on the wrong data. We computed `X_std` above, but we used `X` instead. Without the standardisation, the PCA will be dominated by the features with the largest scale, so now `X_std` is used in line 46.
- In lines 45, 49 and 50, the old version was keeping the wrong two components, since `np.argsort` sorts in ascending order, `indices[:2]` would keep the two components that explained the least variance. I have changed line 45 so that `n_components = 2`, and not 4. I subsequently deleted lines 48-50, since scikit-learn already orders components from most to least variance, so the sorting lines arent necessary.
- Line 53 ran the K-means clustering with the wrong data. It used `X_std`, when it should have used the reduced data, `Z_reduced`. Before, the centroids ended up in a different space from the plotted points.
- Line 57 was colouring the points wrong. It was colouring them by row number, and not by cluster, it has now been changed from `c=range(len(labels))` to `c=labels`.
- I also added a legend, since the centroids had `label='Centroids'` but we never called `plt.legend()`.

## What the script does
The script reads a dataset with 4 numerical features from the csv file `data/demo_data.csv` by default. It standardises the features so that each has mean 0 and variance 1. It then applies PCA, using scikit-learn, to the standardised data and keeps the first two principal components, which explain the most of the variance. This reduces the data from 4D to 2D. It then runs K-means clustering with K = 3 clusters to this 2D data, using our `cluster_maker` package. Finally, the script produces a scatter plot of PC1 against PC2 in which each point is coloured by its cluster, and the three cluster centroids are marked with red crosses. When you run the demo, the plot shows three clearly separated clusters, with each centroid lying at the centre of its group.
