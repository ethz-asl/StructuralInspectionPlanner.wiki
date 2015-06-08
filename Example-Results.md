# Simulation studies
To-be-updated soon

# Experimental results
The algorithm is actively used within the framework of inspection operations using both rotorcraft-type as well as fixed-wing aerial robots. More specifically, the [Firefly](http://www.asctec.de/en/) MAV platform and the [AtlantikSolar](http://www.atlantiksolar.ethz.ch/) UAV were used - both equipped with the [VI-Sensor](http://www.skybotix.com/). The platforms are shown in the image below:

![](http://projects.asl.ethz.ch/datasets/lib/exe/fetch.php?media=koptinspection:front_image_datasets.png)

The following datasets are available:

* **Fixed-Wing UAV:**
  * [AtlantikSolar Inspection of the Marche-en-Famenne area using a Sony HDR-AS100VW GPS-tagged camera](http://robotics.ethz.ch/~asl-datasets/FastIterativeInspectionPlanner/Marche_en_Famenne/Sony%20HDR-AS100VW/)
  * [AtlantikSolar Inspection of the Marche-en-Famenne area using the VI-Sensor system](http://robotics.ethz.ch/~asl-datasets/FastIterativeInspectionPlanner/Marche_en_Famenne/VISensor/) 
  * [AtlantikSolar Inspection of the Rothenthrum Moor area using a Sony HDR-AS100VW GPS-tagged camera](http://robotics.ethz.ch/~asl-datasets/AtlantikSolar_Rothenthurm_RGBcamera/) 
  * [AtlantikSolar Inspection of the Rothenthrum Moor area using the VI-Sensor system](http://robotics.ethz.ch/~asl-datasets/AtlantikSolar_Rothenthurm_GRAYSCALEcamera/) 

* **Rotorcraft UAV:**
  * [Firefly Hexarotor UAV Inspection of a Trolley at the ETH Zurich LEE building](http://robotics.ethz.ch/~asl-datasets/FastIterativeInspectionPlanner/Cart_Inspection/)
  * [Firefly Hexarotor UAV Inspection of the ETH Polyterrasse](http://robotics.ethz.ch/~asl-datasets/Firefly_Polyterrasse_ReleasedDataset/)

The video below presents the recorded flight regarding the inspection of the ETH Polyterrasse:

<a href="https://www.youtube.com/watch?feature=player_embedded&v=5kI5ppGTcIQ
" target="_blank"><img src="http://img.youtube.com/vi/5kI5ppGTcIQ/0.jpg" 
alt="Inspection of the ETH Polyterrasse" width="560" height="315" border="10" /></a>

All datasets contain dense point clouds derived using the proposed autonomous inspection planner for the flight path, a camera system and the Pix4D software for post-processing of the pose-annotated images. The point clouds are saved in *.ply format and you may load them with any relevant software (e.g. MeshLab). Furthermore, for the case of the Marche-en-Famenne inspection using the AtlantikSolar UAV equipped with the Sony HDR-AS100VW camera orthophoto data along with Google Earth KML files are provided.

**The employed UAVs:** 

* AtlantikSolar, a solar-powered long-endurance aerial vehicle designed by our lab and equipped with a monocoluar version of the VI-Sensor. [Find more info here.](http://www.atlantiksolar.ethz.ch/)
* Firefly, a hexacopter vehicle from Ascending Technologies and equipeed with advanced functionalities by our lab along with a VI-Sensor module. [Find more info here.](http://wiki.asctec.de/display/AR/AscTec+Research+Home)

![](http://projects.asl.ethz.ch/datasets/lib/exe/fetch.php?w=500&media=koptinspection:both_uavs_inspection.png)

**The Camera systems used:**

* The Visual Inertial Sensor (VI-Sensor) developed by ASL and Skybotix that provides tightly aligned Visual frames with IMU information. Find more info here.
* A modified version of the VI-Sensor onboard AtlantikSolar
* A Sony HDR-AS100VW GPS-tagged action cam

![](http://projects.asl.ethz.ch/datasets/lib/exe/fetch.php?w=500&media=koptinspection:all_sensors_insp.png)

**Example images**

* Below you find example images from the monocular version of the VI-Sensor on-board AtlantikSolar, o f the Sony HDR-AS100VW on-board the same UAV and of the VI-Sensor on-board Firefly.

![](http://projects.asl.ethz.ch/datasets/lib/exe/fetch.php?w=500&media=koptinspection:example_frames.png)

**How to load the Point-clouds:**

Loading the point-clouds provided here is a meaningful way to assess the quality of the inspection data. Indeed there exist multiple software solutions that allow processing point-clouds. Among them, [Meshlab](http://meshlab.sourceforge.net/) is a free-of-charge software available for all major operating systems. Download this software and use the File>Import Mesh functionality to load the point-clouds provided here in ASCII-formatted *.PLY form. Below indicative images from the point-clouds.

![](http://projects.asl.ethz.ch/datasets/lib/exe/fetch.php?w=500&media=koptinspection:example_pcls.png)

**How to load the Google-tiles:**

For the case of the fixed-wing UAV inspection using the Sony HDR-AS100VW nadir-looking camera, google tiles are provided that can be loaded using Google Earth. Run the software and then use the File>Open functionality to load the “Marche_en_Famenne_AtlantikSolar_SonyHDRAS100VW_Google.kml” file. Note that close to the edges, accuracy is lost due to lack of information. Below an example with the google tiles loaded and an inspection path plotted on-top.

![](http://projects.asl.ethz.ch/datasets/lib/exe/fetch.php?w=300&media=koptinspection:example_orthophoto_inspection.jpg)