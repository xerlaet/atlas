# k-Means Clustering
---

![TikZ Diagram](/attachments/tikz-1e8d4d970aa075382fbf6448ebbe83ee.svg)

Partitions unlabeled points $x_1,\ldots,x_n\in\mathbb{R}^d$ into $k$ clusters with centroids $\mu_1,\ldots,\mu_k$.

## Objective & Algorithm
Minimize the **within-cluster sum of squares** (inertia):
$$
\min_{C_1,\ldots,C_k}\; J
=\sum_{j=1}^{k}\sum_{i\in C_j}\lVert x_i-\mu_j\rVert_2^2,
\qquad
\mu_j=\frac{1}{|C_j|}\sum_{i\in C_j}x_i,
$$
where $C_j$ contains the indices assigned to cluster $j$.

**Lloyd's algorithm:**
1. Initialize $k$ centroids
2. **Assign** each point to its nearest centroid:
$$
z_i=\underset{j\in\{1,\ldots,k\}}{\arg\min}\;\lVert x_i-\mu_j\rVert_2^2,
\qquad C_j=\{i:z_i=j\}.
$$
3. **Update** each centroid to the mean above; reinitialize any empty cluster
4. Repeat until assignments stabilize or improvement is negligible

## Practical Notes
- Scale features when units/ranges differ
- Use the **elbow method** to determine optimal number of clusters (plot inertia vs number of clusters and the "elbow point" is the optimal $k$)
- The **Silhouette score** measures how well separated clusters are
$$
\begin{align}
a(i)&=\text{avg intra-cluster distance}\\
a(i)&=\text{avg nearest-cluster distance}\\
S(i)&=\frac{b(i)-a(i)}{\max(a(i),b(i))}
\end{align}
$$
- Best for compact, roughly spherical clusters of comparable spread; sensitive to outliers and poor for curved or unequal-density clusters.

## Hierarchical Clustering
Builds a **dendrogram** (nested cluster tree), rather than one flat partition.
- **Agglomerative:** start with individual points; repeatedly merge the closest clusters.
- **Divisive:** start with one cluster; recursively split it.
- **Linkage** defines closeness: **single** = nearest pair, **complete** = farthest pair, **average** = mean pairwise distance; **Ward** minimizes the increase in within-cluster sum of squares (Euclidean distance).
- Cut the dendrogram at a chosen height or cluster count; $k$ need not be fixed beforehand. Merges are irreversible; results depend on scaling, distance, and linkage, and are typically costlier than $k$-means.
