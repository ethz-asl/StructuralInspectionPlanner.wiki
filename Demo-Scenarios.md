Three demo scenarios are provided in order to familiarize with the algorithm.

#Hoa Hakanaia
![alt text](https://github.com/ethz-asl/StructuralInspectionPlanner/blob/master/koptplanner/doc/HoaHakanaia.png "Hoa Hakanaia")
A downsampled mesh (using [ACVD](http://www.creatis.insa-lyon.fr/site/en/acvd)) of the hoa hakanaia statue is used to plan an inspection path for the original object. To run the first demo, make sure you set up rviz correctly and type the following two commands in your shell:

```sh
roslaunch koptplanner hoaHakanaia.launch
```
```sh
rosrun request hoaHakanaia
```

After some seconds of execution, rviz should look similar to this:
![alt text](https://github.com/ethz-asl/StructuralInspectionPlanner/blob/master/koptplanner/doc/HoaHakanaiaRviz.png "Hoa Hakanaia in rviz")

#Big Ben
![alt text](https://github.com/ethz-asl/StructuralInspectionPlanner/blob/master/koptplanner/doc/BigBen.png "Big Ben")
The second demo scenario is the Big Ben tower. Also for this object a downsampled mesh (using [ACVD](http://www.creatis.insa-lyon.fr/site/en/acvd)) is used for planning. To run the demo, execute

```sh
roslaunch koptplanner bigBen.launch
```
```sh
rosrun request bigBen
```
in your shell. The planning result should be similar to this:
![alt text](https://github.com/ethz-asl/StructuralInspectionPlanner/blob/master/koptplanner/doc/BigBenRviz.png "Big Ben in rviz")

The video below presents the rviz visualization of the solution of the algorithm to this problem executed in an Intel i7 2.8GHz processor:

<a href="http://www.youtube.com/watch?feature=player_embedded&v=hOfvpS33Cc0
" target="_blank"><img src="http://img.youtube.com/vi/hOfvpS33Cc0/0.jpg" 
alt="Big Ben demo video" width="560" height="315" border="10" /></a>

#Solar Power Plant Inspection
The goal in the third scenario is, to inspect the mirror surfaces in a solar power plant that are used to concentrate the sun light. This can be very useful to find mirrors that need cleaning in order to keep up a good reflection efficiency. You can run the scenario by typing:

```sh
roslaunch koptplanner solarPlant.launch
```
```sh
rosrun request solarPlant
```
and the result should look like this:

![alt text](https://github.com/ethz-asl/StructuralInspectionPlanner/blob/master/koptplanner/doc/solarPlantRviz.png "Solar Power Plant Inspection in Rviz")
![alt text](https://github.com/ethz-asl/StructuralInspectionPlanner/blob/master/koptplanner/doc/solarPlantFig.png "Solar Power Plant Inspection Figure")