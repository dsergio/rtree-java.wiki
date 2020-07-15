# RTree

## N-Dimensional R-Tree in Java with Configurable Storage and Configurable Split Algorithms

An R-Tree is a data structure used primarily for spatial data, such as latitude and longitude, grouped in a minimum bounding rectangle. The structure allows for fast O(log<sub>M</sub>n) querying by boundaries. For example, one might want to query all landmarks on a map that fall within a geographical region. This structure is designed for such queries.

* N-Dimensional R-Tree structure which can store spatial data in an R-Tree structure with configurable storage, such as Amazon AWS DynamoDB, MySQL, Sqlite, In-Memory, etc., using Java.
* The split algorithm as well as the storage type can be configured. New algorithms and storage types can be easily added.
* Possible extensions of this project: The data type (spatial in this case) could be changed, either in number of dimensions or in type of data. This structure could be used to calculate clusters of sets of binary attribute data, or other data types. I hope to use binary attribute data for dissimilarity measurements. Instead of using an "x" or "y" label, a binary attribute might be "Medical Test 1", "Medical Test 2", ..., "Medical Test 100" each of which could be positive or negative. These attributes then could be measured against another set of attributes to calculate "distance" or dissimilarity. 
* In Progress: RESTful HTTP API using Spring MVC, Generics, Web Application using three.js, custom compareTo and distanceTo methods
* Future: Front-end using ReactJS or similar framework.
* This project uses Maven for build and project dependencies, such as JSON, JDBC and AWS DynamoDB.

### Properties of RTree:
* Depth-balanced
* Max number of children, and max number of leaf node Items
* Each branch node contains a rectangle and a set of children nodes
* Each leaf node contains a rectangle and a set of point data.
* Split Algorithm: The split algorithm determines how to split up the overflow of items or children when a node exceeds the max, which occurs recursively from the leaf node up to the root if required. This implementation uses quadradic split. The quadradic split in the leaf node calculates the worst combination of two items (largest combined rectangle). These two items are the seeds, and the other items are distributed to either of the two seeds in a way that minimizes the enlargement area. There are other flavors of split algorithms that could be explored in order to optimize performance.

![](https://dsergio.co/portfolio/site/images/rtree_example_uscitiesN5000.png)

*A large (5k) 2D dataset of US Cities. The colors are rainbow-sorted by depth*
<br /><br /><br />

![](https://dsergio.co/portfolio/site/images/rtree_3d.png)

*A small 3D dataset rendered using Three.js*
<br /><br /><br />

![](https://dsergio.co/portfolio/site/images/example_us_cities_search1.png)

*A 2D dataset of US Cities with labels. The red dashed line and list are query result.*
<br /><br /><br />

![](https://dsergio.co/portfolio/site/images/rtree_example_uscities2.png)

*A 2D dataset of US Cities without labels. The red dashed line and list are query result.*
<br /><br /><br />