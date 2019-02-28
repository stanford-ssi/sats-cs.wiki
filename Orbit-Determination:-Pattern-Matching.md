The most challenging part of this project is the idea of determining our exact position on the globe from the pixels in an image. 

Based on [this article](http://oresat.org/field-of-view/) about the FOV in cubesats, images will be contain 325 km x 450 km of area (about the size of Iowa). 510,064,472 km^2 / (325 km x 450 km)  = ~ 3488 images to capture the whole planet. 
 

### Readings & Research
[Google PlaNet: Photo Geolocation with Convolutional Neural Networks](https://ai.google/research/pubs/pub45488)
* This seems to be more about classification of images to their geographic region based upon landmarks, climate, vegetation, road markings, and other visual cues. 
* Issues with NNs for our problem is that NNs are primarily used for classification of objects, not necessarily exact pattern matching to a geographic location.

[GeoVisual Search from Descartes Labs](https://www.fastcompany.com/3068768/ever-want-image-search-for-google-earth-this-ai-driven-tool-does-that)
* The [GeoVisual](https://search.descarteslabs.com/?layer=naip_v2_rgb_2014-2015#lat=39.2322531&lng=-100.8544922&skipTut=true&zoom=5) tool allow you to find similar objects in satellite imagery, currently just for the mainland US.
* "The answer is by breaking the map of the U.S., China, or the world into a large number of tiles, employing a number of neural nets to evaluate a similarity score across each tile, and then quickly providing the tiles that are judged by the system to be most similar to the one originally searched."
    * This idea of assigning similarity scores would be most useful for determining our location. In addition to just visual cues, our search algorithm could factor in the probabilities of different locations based upon previous locations. For example, if our last location determined was in Santiago, Chile under a minute ago, a location in China would be extremely unlikely. This will help filter out results, and we could potentially use this is trim our search each time. 

[Reverse Image Search](https://en.wikipedia.org/wiki/Reverse_image_search)
* Reverse Image Search is most similar to the type of problem that we're trying to solve. Given an image of some object, we wish to be presented with identifying information of such object, which is accomplished through a visual pattern matching search. 
    * [Scale-invariant feature transform (SIFT)](https://en.wikipedia.org/wiki/Scale-invariant_feature_transform) 
    * [Maximally stable extremal regions](https://en.wikipedia.org/wiki/Maximally_stable_extremal_regions)
        * Used as a blob-detection algorithm in images to find correspondences between image elements from two images with different viewpoints. 
        * [More info & how to](http://www.micc.unifi.it/delbimbo/wp-content/uploads/2011/03/slide_corso/A34%20MSER.pdf)

[AUTOMATIC GEOLOCATION OF TARGETS TRACKED BY AERIAL IMAGING 
PLATFORMS USING SATELLITE IMAGERY](https://pdfs.semanticscholar.org/abfd/d43e54685fbfead8ecadcf36d7defc737a93.pdf)
* "SURF computes integral image, detects blobs, interest points 
and orientation vector in both images separately."

[LetSat Cubesat](http://www.letsat.org/)
* This project has a similar mission to ours. They don't specify the vision algorithms they use, but they do treat this as a face recognition problem. 

