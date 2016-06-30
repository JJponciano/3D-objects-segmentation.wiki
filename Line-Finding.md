## Description
Line finding is the process of finding lines in a point cloud. This is used to define objects thanks to lines. This can also be used to remove points that are not part of lines, making the point clouds smaller. It uses PCL's RANSAC implementation and is very costly (even more than the plane finding), so it should not be used on bigger point clouds.
***
```c++
 void colorLines(pcl::PointCloud<pcl::PointXYZRGB>::Ptr cloud,double distanceThreshold=0.01,int pointsPerLine=1000);
```
***
## Example
Here is an example has to how to use the method:
***
```c++
#include <cos/io/cloud_io.h>
#include <cos/ModelDetection.h>

#include <pcl/point_cloud.h>
#include <pcl/point_types.h>

using namespace cloud_object_segmentation;

int main(int argc, char *argv[])
{
    pcl::PointCloud<pcl::PointXYZRGB>::Ptr base_cloud_ptr;

    // reading cloud from a file
    base_cloud_ptr = io::import_cloud("C:/Documents/Clouds/sample_cloud.txt");

    // the second parameter determines how far a point can be from the modelled plane before being an outlier
    // the third parameter is the minimum number of points for a plane to be valid
    modelDetection::colorLines(base_cloud_ptr, 0.01, 1000);

    // writing cloud to file
    io::export_cloud("C:/Documents/Clouds/homogenized_cloud.txt", base_cloud_ptr);

    return 0;
}
```
***

##Results
Before the application of the algorithm:
![](https://s31.postimg.org/7ofkikbm3/before.png)

After:

![](https://s31.postimg.org/mvvk2x3gr/after.png)

