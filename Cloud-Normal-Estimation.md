## Description
Normal Estimation is the process by which a point cloud is colored by the angles that the different planes in that cloud make with the ground. Our function for performing this operation is: 

**Function Header**
```c++ 
namespace cloud_object_segmentation
{
    namespace normal_segmentation
    {
        /**
         * @brief estimate_normals is a function that estimates the normal vectors of a point cloud
         * @param cloud_ptr is a pointer to the point cloud to estimates the normal vectors of
         * @param radius defines the range in which the k-d tree of cloud will look for the closest neighbours of a given point of the cloud
         * @param max_neighbs is the maximum number of neighbours the kd-tree search function should return
         */
        estimate_normals(pcl::PointCloud<pcl::PointXYZRGB>::Ptr cloud_ptr, float radius, int max_neighbs);
    }
}
```
## How-To
Here is an example of how to use normal estimation when given a point cloud stored in a `.txt` file:
```c++
#include <cos/normal_segmentation/normal_estimation.h>
#include <cos/io/cloud_io.h>

#include <pcl/point_cloud.h>
#include <pcl/point_types.h>

using namespace cloud_object_segmentation;

int main(int argc, char *argv[])
{
    // cloud variables (source and result)
    pcl::PointCloud<pcl::PointXYZRGB>::Ptr base_cloud_ptr;
    pcl::PointCloud<pcl::PointXYZRGB>::Ptr result_cloud_ptr;

    // reading cloud from .txt file
    base_cloud_ptr = io::import_cloud("C:/Documents/Clouds/sample_cloud.txt");

    /* both parameters are used for pcl's kd-tree radius search function
       the first parameter is the radius and defines the area in which we search for each point's neighbors
       the second parameter is max_neighbs and defines the maximum number of neighbors returned 
       by the kd-tree radius search */
    result_cloud_ptr = normal_segmentation::estimate_normals(base_cloud_ptr, 0.5, 50);

    // exporting the colored cloud to a file
    io::export_cloud("C:/Documents/Clouds/normal_estimation_test.txt", result_cloud_ptr);

    return 0;
}
```

## Results
The above code should color every similarly angled plane in your cloud with the same color, as can be seen in the following pictures:

**Before Normal Estimation**
<img src="https://s32.postimg.org/xskwsok91/sample_cloud_1.png">

**After Normal Estimation**
<img src="https://s32.postimg.org/5082a9cat/result_cloud_1.png">

## Explanation
### Calculating the Normal Vector to the Plane
In this algorithm, the point cloud is represented as a k-d tree and for each point of the cloud we find its n closest neighbors (given by the `max_neighbs` parameter) within a certain radius (the radius search function of the k-d tree returns all of the points’ neighbors, including the point itself). We then calculate the absolute coordinates of the normal vector having its origin in our point to each of the planes that our point forms with its neighbors taken two by two. Finally, we average all of these normal vectors to obtain an accurate normal in our point to the larger plane.

### Coloring the Point
After the normal vector has been calculated we color its origin in 2 steps:

**Step 1:** normalize the normal (mapping its 3 coordinates from `]-INF, +INF[` to `[0, 1]`);  
**Step 2:** calculate each of the RGB components of the point as such:

```c++
point.red <- normalized_normal.x * 255 
point.green <- normalized_normal.y * 255
point.blue <- normalized_normal.z * 255
```


