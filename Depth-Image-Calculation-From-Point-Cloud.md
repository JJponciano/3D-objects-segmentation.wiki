## Description
Given a point cloud, the objective is to get an image "from above". We have created two functions for that:

**Function Header**
```c++
namespace cloud_object_segmentation
{
    namespace image_processing
    {
        /**
         * @brief cloud_to_depth creates a depth image based on a point cloud
         * @param cloud_ptr is a pointer to our point cloud
         * @param x_epsilon is used for delimiting the x cases of the image
         * @return the depth image
         */
        image_greyscale cloud_to_depth_image(pcl::PointCloud<pcl::PointXYZRGB>::Ptr cloud_ptr, float x_epsilon);
    }
}
  
```
## How-To
Here is how we can extract a depth image from a point cloud stored in a `.txt` file:

```c++
#include <cos/normal_segmentation/image_processing.h>
#include <cos/io/cloud_io.h>
#include <cos/io/image_io.h>

#include <pcl/point_cloud.h>
#include <pcl/point_types.h>

using namespace cloud_object_segmentation;

int main(int argc, char *argv[])
{
    pcl::PointCloud<pcl::PointXYZRGB>::Ptr base_cloud_ptr;

    // reading cloud from .txt file
    
    base_cloud_ptr = io::import_cloud("C:/Documents/Clouds/sample_cloud.txt");

    // extracting depth image;
    // the second parameter is used for delimiting the x cases of the image
    image_greyscale gs_img = image_processing::cloud_to_depth_image(base_cloud_ptr, 1);

    // writing image to file
    io::export_greyscale_image("C:/Documents/Depth_Images/gs_img_sample.pgm", gs_img);

    return 0;
}
```