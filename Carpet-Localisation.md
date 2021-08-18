The aim of this project was to develop a carpet-based localisation system for an office robot. Specifically, the localisation system tracks position over time by comparing the color of the carpet beneath the robot to a map of the global color pattern. In this way the robot can keep track of where it is at all times, which is essential to successful navigation around the office.

Note the carpet-based approach is expected to be of extremely limited use to anyone else, but the carpet in my office is so well suited to localisation, I had to give it a shot!

## Target environment

Here's the robot in its natural environment:

![roomba on carpet](https://raw.githubusercontent.com/tim-fan/carpet_color_classification/main/notebooks/images/roomba_on_carpet.jpg)

Some characteristics of the carpet observable from this image:
* The carpet consists of a grid of 0.5m x 0.5m colored tiles
* There are four colors (dark blue, light blue, black and beige)
* The colors are distributed pseudo-randomly throughout the office 

Overall the carpet reminds me of a giant multi-color QR code, which is what led me to believe this could be a basis for reliable location tracking.

The following full office carpet map was produced by (laboriously!) recording carpet colors in [an excel spreadsheet](https://github.com/tim-fan/carpet_localisation_ros/blob/main/cfg/office_map.xlsx), which was then [converted to a .png image file](https://github.com/tim-fan/carpet_localisation/blob/master/cbl_particle_filter/bin/carpet_map_csv_to_png.py):

![office map](https://raw.githubusercontent.com/tim-fan/carpet_localisation_ros/main/cfg/office_map.png)

Some observations of the map as a whole:
* The map covers a roughly 20m by 55m area.
* The color pattern shows little in the way of distinctive patterns or repetition - global localisation should be achievable after observing only a small sub-patch of carpet.
* Whoever can tell me where the above photo was taken with reference to the above carpet map gets 50 points.

## Color detection

With the goal of localising based on carpet color, a means of sensing carpet color was required. I figured a camera should be suitable for this, so I fixed a basic USB camera along with an LED for illumination to the underside of the robot, as shown:

![carpet camera](https://raw.githubusercontent.com/tim-fan/carpet_localisation/master/docs/source/_static/carpet_camera.jpg)

This camera produces images of the carpet under the robot that look like the following:

![unclassified images](https://raw.githubusercontent.com/tim-fan/carpet_color_classification/main/notebooks/images/unclassified_images.png)

**Figure:** 100 sample images from the robot's carpet camera.

Note the colors here look much greener than in real life (for instance as shown in the 'target environment' photo above). This was deemed of little consequence as long as the color values are consistent and distinguishable, which turned out to be the case.

The next task was to determine which of the four colors (dark blue, light blue, black or beige) are dominant in a given image. To this end I recorded a training log of images while driving over the four carpet colors. I took average HSV values for each image, and then fit a Gaussian Mixture Model with four classes to the HSV values, which captured the distinct clusters associated with the four carpet colors.

The following shows the four clusters associated with the four carpet colors in HSV space:

![hsv clusters](https://raw.githubusercontent.com/tim-fan/carpet_color_classification/main/notebooks/images/hsv_clusters.png)

The following shows the results of applying this model to determine carpet color over the training set images:

![classified images](https://raw.githubusercontent.com/tim-fan/carpet_color_classification/main/notebooks/images/classified_images.png)

From visual inspection the assigned colors appeared to match ground truth well, so this is the model I went with. Color detection has turned out to be a well performing, reliable component in the carpet localisation system, and hasn't required much tuning beyond initial training. I'm happy with it!


## Particle filtering


