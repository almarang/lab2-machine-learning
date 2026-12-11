# lab2-machine-learning

# /alex waas here >:D
# alma showed up mf :D, here's some shit explaining k-means

## K-means
K-means repeats two steps, assign and update, until nothing changes. Witten, Frank & Hall describe this loop on p. 139.
1.  Initialise: Pick k starting centroids. The simple way is to pick k of the data points at random.
2.  Assign: For every point, compute the distance to each centroid and give the point the number of the closest one.
3.  Update: For each cluster, move its centroid to the mean of the points now assigned to it (mean of x, mean of y).
4.  Measure: Add up the distance from every point to its own centroid. This is the total distance.
5.  Stop or repeat: If the total distance barely changed since the last round, or you hit max_iter, stop. Otherwise go back to step 2.

## K-means pseudocode:
1. copy data_points so you don't change the caller's DataFrame
2. pick num_clusters random rows as the starting centroids
3. previous_total = infinity
4. repeat up to max_iter times:
    for each point: find the index of the nearest centroid, store it in 'cluster'
    for each cluster c: new centroid = mean of x and mean of y of points with cluster == c
    total = sum of distance(point, its centroid) over all points
    if |previous_total - total| < termination_tol: stop
    previous_total = total
return centroids, data_points, total
## Useful building blocks:
 - data_points.sample(n=num_clusters) or rd.sample(range(len data_points)), num_clusters) for the start, 
 - .itertuples() to loop over points
 - data_points.groupby('cluster')[['x', 'y']].mean() for the update step.