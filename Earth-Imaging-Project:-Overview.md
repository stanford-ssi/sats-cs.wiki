One of the QuickSat project's goals is to determine information about its orbit- which can be accomplished by observing the earth itself to decide where and how fast the cubesat is moving. 

### 1.  Cloud Segmentation
Clouds, fog, and other weather are not useful to earth-feature matching. This will require us to identify clouds in an image and segment them out.
* This will also be useful for when we wish to determine which pictures to send back to earth. This will avoid wasting precious downlink time on occluded pictures. 

### 2.  Image stitching 
Given the overlap between images, we can feature match to stitch together a larger panorama of the earth's surface. 
* As the satellite takes many images, these panoramic images will resemble long strips, which will include a larger variety of features that will be used to detect where on earth the observation is taking place. 
* this image capture-and-stitch process may be repeated until a certain threshold of confidence is reached for positional determination. 
* If the strip takes too long to build and does not give a good matching response, the strip overtime will become distorted from one end to the other, which will make it harder to feature match. This extended strip problem could occur from extended occlusion due to weather. When this occurs, we can discard the strip and begin anew.

### 3.  Feature matching
The most important part is matching the found features in a panoramic image with the dataset of the map. Potentially use Neural Networks here to match all these features together.

### 4.  Determine Altitude
Once position around the planet is determined, we can derive information on altitude given the camera specifications and sizing of the images we've taken.

### 5.  Determine orbit
Given the altitude and timing between images, information about our orbit such as speed can be determined. Once we calculate our first statistics on this, we can hold a running estimate of our orbit based on the clock.

### 6. Transmission of Images 
Some images we wouldn't sent back to us would be those that are heavily occluded by weather or clouds. We will have to build a classifier that will let us trash such images. 
* Build classifier that will categorize image into sets such as cities, mountains, oceans, ports, etc. 
    * use of multiple NNs
* Inquire into on-board memory requirement for storing all such images
    * research SSDs



