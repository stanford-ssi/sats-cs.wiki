###  Welcome to the Sats Software Wiki! 

Welcome to Sats Software! We're working on a lot of exciting things for QuickSat, including orbit determination from images of the earth, classification of pictures taken, and star tracking algorithms. There are tons of cool projects to work on, and a lot of awesome skills to learn from them. 

Feel free to message `@Natalie Cygan` on Slack with any questions or interest in the projects!


# Image Classification & Segmentation 
We can take some pretty cool pictures of the planet from a low-earth orbit and receive them back down Earth. However, because downlink time is limited, we don't want to waste our time by transmitting images that just contain a bunch of clouds. Luckily we can build image classifiers to inform us which images won't be ruined by weather. Additionally, we can further classify images depending on what specifically we want to see, which can include rain forests, glaciers, deserts, coastlines, or oceans.

Some of the tasks to make this possible include:
* [Image database construction]()
     * We need a sample database we can use to classify images from. This data set should include images that are take at altitude of about 300-500km.
     * There is some pre-processing involved with this step, but we can also use this data set for training the orbit determination part of the project as well. 
* [Image labeling]()
     * We need to decide upon our labels, or the things we would want to exclude or look at. For instance, "occluded by clouds" would be a great label for images that are hidden by weather.
     * Labeling software: currently looking at using [LabelBox](https://github.com/Labelbox/Labelbox#getting-started) to do so.

# Earth Imaging & Orbit Determination
Given a picture of the earth, we should be able to determine exactly where on the globe we are from matching that image to the map. Recording this information over time along with data on what distance the photo was taken from, we can resolve information on our orbit, including the speed, direction, and eccentricity. This is heavily a visual pattern matching problem.

[Readings & Research about pattern matching from images](https://github.com/stanford-ssi/sats-cs/wiki/Orbit-Determination:-Pattern-Matching)

# Star-tracking 
We are aiming to navigate autonomously via star-recognition. Below are papers off which we're basing our math and algorithm design:
[Star-Tracker Design for Cubesats (UT Austin)](https://github.com/stanford-ssi/sats-cs) 
[Building a Star-Tracker using Search Tree Implementation](http://www.ntu.edu.sg/home/eechenss/Papers/conf-2012-A%20Star%20Pattern%20Recognition%20Algorithm%20for%20Satellite%20Attitude%20Determination.pdf)

# Simulations 
We are building a simulation engine to test our cubesat and ultimately for greater use as a testing suite for all SSI projects. Check out the simulations page for more specific information if interested. 

# Learn Github
If you want to join the team, but don't know GitHub, check out [this guide ](https://github.com/stanford-ssi/sats-cs/wiki/Getting-Started:-Gitty-up-%F0%9F%A4%A0-%F0%9F%92%BB) to get started.
