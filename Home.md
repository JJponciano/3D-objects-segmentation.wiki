# Cloud Normal Estimation
Normal Estimation is the process by which a point cloud is colored by the angles that the different planes in that cloud make with the ground. Our function for performing this operation is: 

`cloud_object_segmentation::normal_segmentation::estimate_normals`

Here is an example of how to use it when given a point cloud stored in a `.txt` file:

~~~~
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
    base_cloud_ptr = io::import_cloud(cloud_import_path);

    /* both parameters are used for pcl's kd-tree radius search function
       the first parameter is the radius and defines the area in which we search for each point's neighbors
       the second parameter is max_neighbs and defines the maximum number of neighbors returned 
       by the kd-tree radius search
       result_cloud_ptr = normal_segmentation::estimate_normals(0.5, 50); */

    // exporting the colored cloud to a file
    io::export_cloud("C:Documents/Clouds/normal_estimation_test.txt", result_cloud_ptr);

    return 0;
}
~~~~
This code should color every similarly angled plane in your cloud with the same color.

**NOTE:** For more information on the optimal values of the `radius` and `max_neighbs` as well as result images please refer to the report.