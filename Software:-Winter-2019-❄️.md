## Software meeting 2/15
Overview:
- look into policy concerns --> no hard law against what we're doing! 
- Huge US gov satellite image database: https://earthexplorer.usgs.gov/
- set up labeling party! look into what labeling software to use 
- build NN
     - tensorflow, tree hacks workshop
     - talk to chandler 
- on raspberry pi?
- downlink time?
- metric for "interesting"
- camera??
- knowing what to look at: camera fov, orbit spec 
To-do:
- labeling
     - decide labels (tomorrow) 
     - determining labeling software (tomorrow)
     - 400 images / per person / per hour
- dataset processing 


## Software meeting 1/25
Todo tasks:
* Databases/star catalog
  * Build collection of stars to use, determine which stars to include
  * Talk to Grant for 1 hour on star catalogs/gaia database
* Progress on search tree
  * Rafael building tree construction & search code
* CV tasks
  * Centroiding
  * Filtering/de-noising
* Finding distances
  * Using search tree algorithm
    * Can store distances as pixels -> angular distance
    * Can store distances as angular distance: extrapolate pixels -> angular distance in detection 
* Testing
  * Generate sample images using McBryde paper method
  * need database inputs for testing

**End of Quarter Goal**: 
get primary startracker built & tested before PDR

**Future Plans**: 
* communications project?
  * Priscilla contacting Cal Poly guy 
* imaging?

***

## Software meeting 2/1
Conversation on how parts fit together and what our large-picture algorithm looks like:
![meeting flowchart](https://raw.githubusercontent.com/stanford-ssi/sats-cs/master/documentation/wiki/images/Image%20from%20iOS.jpg)
