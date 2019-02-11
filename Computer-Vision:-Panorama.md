This is an introduction to image panoramas and stitching. For this example, we're going to stitch together a couple satellite images.

### Detecting Keypoints
The first step in building a panorama is to find some distinguishable characteristics that can be used to build [features](https://en.wikipedia.org/wiki/Feature_(computer_vision)) that allow us to identify matching parts of other images. Given an image, there are all sorts of things we may recognize as important, but one type of characteristic that is generally easy to localize is a corner. For this, we're going to use a technique called the **Harris Corner Detector**.

The Harris Corner detector will output a response map, where a strong response indicated a region likely to contain a corner.

We'll get some type of response map output that looks something like this:
![response map](https://raw.githubusercontent.com/stanford-ssi/sats-cs/master/documentation/wiki/images/response.png)

You'll see many white spots around things that resemble corners. We can now identify the exact corners using non-maximum suppression, which is a way to eliminate points that do not lie in important edges. `skimage` has a super cool function called `corner_peaks` that will perform this for us, localizing the keypoints:

`keypoints = corner_peaks(response, threshold_rel=0.01`

And here are the corners it found:
![corner localization](https://raw.githubusercontent.com/stanford-ssi/sats-cs/master/documentation/wiki/images/corners.png)


### Matching Features
Now that we know how find keypoints, we can locate keypoints in the two images we're trying to stitch together:
<img src="https://raw.githubusercontent.com/stanford-ssi/sats-cs/master/documentation/wiki/images/img1_corners.png" alt="drawing" width="400"/>
<img src="https://raw.githubusercontent.com/stanford-ssi/sats-cs/master/documentation/wiki/images/img2_corners.png" alt="drawing" width="400"/>


Once we find these points, we need to determine which parts match well to each other. To do this, we can use the RANSAC (RANdom SAmple Consensus) algorithm to find some robust matches between the keypoints. We get something like this: 
<img src="https://raw.githubusercontent.com/stanford-ssi/sats-cs/master/documentation/wiki/images/robust_matches.png" alt="matches"/>

### Stitching Images
Once the matches are found, we can warp the image onto the output space:
![warped](https://raw.githubusercontent.com/stanford-ssi/sats-cs/master/documentation/wiki/images/warped.png)

Then we can linearly blend them together:
![blended](https://raw.githubusercontent.com/stanford-ssi/sats-cs/master/documentation/wiki/images/blended.png)