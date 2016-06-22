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
         * @param width is the width of the image
         * @param height is the height of the image
         * @return the depth image
         */
        image_greyscale cloud_to_depth_image(pcl::PointCloud<pcl::PointXYZRGB>::Ptr cloud_ptr, 
                                             size_t width, size_t height);
    }
}
  
```
## How-To
Here is how we can extract a depth image from a point cloud stored in a `.txt` file:

```c++
#include <cos/tools/image_processing.h>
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
    // the second and third parameters are width and height of the image respectively
    image_greyscale gs_img = image_processing::cloud_to_depth_image(base_cloud_ptr, 500, 1200);

    // writing image to a pgm file
    io::export_greyscale_image("C:/Documents/Depth_Images/gs_img_sample.pgm", gs_img);

    return 0;
}
```
## Results
**Source Cloud**
<img src="https://uq9pwq-ch3301.files.1drv.com/y3mCdIj36xCRbMcreTXK2mASAYrPFukUi8JWtP4AJeIGGQvWuuUxL5Pl21t1iZ64lYT249GxgFA8twnnpaekcS5PrwMNZGSNLykuwdBq1S-7eCaLwNRibWAw_6xjxkVZUxRKfVXUHie4ZPgbjlt3uCnVg?width=1024&height=517&cropmode=none">

**Resulting Image**
<img src="https://uq9owq-ch3301.files.1drv.com/y3mioc9vyc8FHhtojyilUK27Cl1NFrYM3DuwmrzOadiX02EpBtqnnHxmp7E0iGx-HjJGwrots2kGv71KO9MNGVO2PgIBdpeFQznYUglHh3n4dtK02zFghgvVIuTupqHj4mDsQpLuZf4RHxS95ZZZFOsZg?width=1900&height=901&cropmode=none" />

## Explanation
The algorithm coverts each 3D point in the point cloud into a 2D grey scale point, meaning that the latter keeps the former's original x and y coordinates, but the z coordinate is turned into a grey scale value (mapped from `[min_z, max_z]` to `[0, 255]`). The resulting points are then placed on a grey scale image by the values of their coordinates (if two points correspond to the same pixel on the image then the one with the biggest grey scale value will take the place).


***
**Related Page:** [Contour Detection on Depth Images](https://github.com/JJponciano/3D-objects-segmentation/wiki/Contour-Detection-on-Grey-Scale-Images)