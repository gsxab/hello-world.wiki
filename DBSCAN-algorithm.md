<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=default"></script>
# Reference

[Wikipedia page for DBSCAN](https://en.wikipedia.org/wiki/DBSCAN) <br/>
[Blog by Shi Yanjun](http://shiyanjun.cn/archives/1288.html?utm_source=tuicool&utm_medium=referral)

# Abstract Description

DBSCAN is short for <b>d</b>ensity-<b>b</b>ased <b>s</b>patial <b>c</b>lustering of <b>a</b>pplications with <b>n</b>oise.

The algorithm depends on two parameters, \\( \epsilon \\) and \\( minPts \\) (for minimal points)

The data are considered points scattered in space. In the process, points are divided into three categories: core points, density-reachable points, outliers.

Two points are:
- Directly reachable: Point $ A $ is directly reachable from point $ B $ means that $ A $ is within distance $ \epsilon $ from $ B $.
- Density-reachable (reachable): Point $ A $ is (density-)reachable from point $ B $ means there exists a path $ BC_1C_2C_3...C_nA $, where <strong> $ B $ and all of $ C_i (i=1,2,...,n) $ must be core points</strong> and $ C_1 $ from $ B $, $ A $ from $ C_n $, $ C_i $ from $ C_{i+1} $ $ (i=1,2,...,n-1) $ are all directly reachable. Note that the origin $ B $ must be a core point while $ A $ may not, so it is not symmetric.
- Density-connected: Point $ A $ and $B$ are density-connected when there exists a point $ O $ such that $ A $ and $ B $ are both density-reachable from $ O $.

A point is:
- A core point, if at least $minPts$ points are directly reachable from it (including itself). 
- A density-reachable point, alias reachable point, when density-reachable from a core point. 
- An outlier, if not reachable from any.

A cluster then satisfies two properties:
- All points within the cluster are mutually density-connected.
- If a point is density-reachable from any point of the cluster, it is part of the cluster as well.
So a cluster includes at least one core points and all points connected with them. Non-core points can be part of it, but they form its "edge", since they cannot be used to reach more points.

# Algorithm

## For known $ \epsilon $ and $ minPts $

``` pseudo
//global grouping mark, NOISE for noise, zero for not in any clusters yet, positive cluster id for cluster
cluster = New Array<Vector->Integer>
visited = New Array<Vector->Boolean>

// Function: return collection of neighbors in eps-neighborhood of given datum 
Function datumNeighbors(datum As Vector, eps As Numeric) As Collection<Vector>
    For Each Vector datum2 In data
        If distance(datum, datum2) < eps Then
            neighbors.add(datum2)
        End If
    Next datum2
End Function

Sub DBScan(data As Collection<Vector>, eps As Numeric, minpts As Integer)
    //prepare data
    clusterId% = 0

    //mark groups
    For Each Vector datum In data
        If visited(datum) Then Next datum
        Mark visited(datum) = True
        Set neighbors = datumNeighbors(datum, eps)
        If neighbors.size() < minPts Then
            cluster(c) = NOISE
        Else
            cluster(c) = ++clusterId
            expandCluster(datum, neighbors, clusterId, eps, minpts)
        End If
    Next datum
End Sub

Sub expandCluster(datum As Vector, datumNeighbors As Collection:Vector, clusterId As Integer, eps As Numeric, minpts As Integer)
    group(datum) = groupId
    For Each Vector datum2 In neighbors
        If Not visited(datum2) Then
            Mark visited(datum2) = True
            Set datum2Neighbors = datumNeighbors(datum2)
            If datum2Neighbors.size >= minpts Then
                Set datumNeighbors Union_= datum2Neighbors
            End If
        End If
        If cluster(datum2) = NO_CLUSTER_YET Then
            cluster(datum2) = clusterId 
        End If
    Next datum2
End Sub
```

Wikipedia says, 
"Note that the algorithm can be simplified by merging the per-point 'has been visited' and 'belongs to cluster C' logic, as well as by inlining the contents of the 'expandCluster' subroutine, which is only called from one place."
"Additionally, the regionQuery function need not return P in the list of points to be visited, as long as it is otherwise still counted in the local density estimate."

## Estimation for eps and minpts

(To be continued...)