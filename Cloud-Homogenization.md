## Description
Cloud homogenization is the process by which the number of colors in a point cloud resulted from a normal estimation operation is reduced. This is needed so that the objects with many small angle variations (_e.g._ the ground) can still be identified as one surface. 

**Function Header**
```c++
namespace cloud_object_segmentation
{
    namespace cloud_manip
    {
        /**
         * @brief homogenize_cloud homogenizes the similar colors within a cloud
         * @details if two points have similar but not identical colors they will be attributed the same color
         * @param cloud a pointer to the point cloud to be homogenized
         * @param epsilon defines the 3 dimensions of the cube used to regroup colors
         * @throw std::invalid_argument if cloud_ptr is equal to nullptr or if epsilon is null
         */
        homogenize_cloud(pcl::PointCloud<pcl::PointXYZRGB>::Ptr cloud_ptr, short epsilon);
    }
}
```

## How-To
Homogenizing a colored cloud imported from a `.txt` file is done like this:

```c++
#include <cos/io/cloud_io.h>
#include <cos/tools/cloud_manip.h>

#include <pcl/point_cloud.h>
#include <pcl/point_types.h>

using namespace cloud_object_segmentation;

int main(int argc, char *argv[])
{
    pcl::PointCloud<pcl::PointXYZRGB>::Ptr base_cloud_ptr;
    pcl::PointCloud<pcl::PointXYZRGB>::Ptr homogenized_cloud_ptr;
 
    // reading cloud from a file
    base_cloud_ptr = io::import_cloud("C:/Documents/Clouds/sample_cloud.txt");

    // the second parameter (epsilon) determines the number of colors in the end cloud;
    // the bigger the value, the smaller the number of colors;
    // with a value of 200 (as seen below), there are 3-4 colors in the end cloud
    homogenized_cloud_ptr = cloud_manip::homogenize_cloud(base_cloud_ptr, 200);

    // writing cloud to file
    io::export_cloud("C:/Documents/Clouds/homogenized_cloud.txt", homogenized_cloud_ptr);
   
    return 0;
}
```

## Results

**Before Cloud Homogenization**
<img src="https://uq9pwq-ch3301.files.1drv.com/y3mCdIj36xCRbMcreTXK2mASAYrPFukUi8JWtP4AJeIGGQvWuuUxL5Pl21t1iZ64lYT249GxgFA8twnnpaekcS5PrwMNZGSNLykuwdBq1S-7eCaLwNRibWAw_6xjxkVZUxRKfVXUHie4ZPgbjlt3uCnVg?width=1024&height=517&cropmode=none" />

**After Cloud Homogenization**
<img src="https://uq9qwq-ch3301.files.1drv.com/y3mZBFhwimD4PZ9_osqB5KQ23WsNBwxLM3-CyI-7R1PjU9nZwXTUg-p-AUb_uDZLofGNzrjAAylmpfGrS_agtXALunlnZUbjEIm2ImRxhZirX0BDg3m87eTRuuJFRqiwW1xaNo-IHQsEa2KqXb21d6NdA?width=1024&height=518&cropmode=none" />

## Explanation
Reducing the number of colors in a point cloudmeans attributing one same color to the points having normal vectors with similar values within a certain range. For this, the `RGB` component values of a point need to be discretized; this is done by establishing the maximum number of classes for all components (e.g. dividing 255 by 10 will give us 25 classes for each component) and then distributing the points in their respective classes as can be seen in the following image.
<img src="https://vp9qwq-ch3301.files.1drv.com/y3m0LqktgMtSgkAuv693qdYZiADuO3jxM6vDaRbLFY-pb5-nDB5kkuyfFqp8LV68v1SgykiJYU_vA2yZVVHZ8fOB1PO2P__iRQ5iylGU2ulIVS8OE0bliD98MWPvCuJO6EUO8GFQyAHED2FzlP2QZfZ_w?width=1024&height=536&cropmode=none" />


***
**Previous Section:** [Cloud Normal Estimation](https://github.com/JJponciano/3D-objects-segmentation/wiki/Cloud-Normal-Estimation)  
**Next Section:** _Currently Unavailable_