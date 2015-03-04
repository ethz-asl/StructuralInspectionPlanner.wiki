Two demo scenarios are provided in order to familiarize with the algorithm.

Hoa Hakanaia
============

To run the first demo, make sure you set up rviz correctly and type the following two commands in your shell:

```sh
roslaunch koptplanner hoaHakanaia.launch
```
```sh
rosrun request hoaHakanaia
```

After some seconds of execution, rviz should look similar to this:
![alt text](https://github.com/ethz-asl/StructuralInspectionPlanner/blob/master/koptplanner/doc/HoaHakanaiaRviz.png "Hoa Hakanaia in rviz")

Big Ben
=======

The second demo scenario is the Big Ben tower. To run this demo execute

```sh
roslaunch koptplanner hoaHakanaia.launch
```
```sh
rosrun request hoaHakanaia
```
in your shell. The planning result should be similar to this:
![alt text](https://github.com/ethz-asl/StructuralInspectionPlanner/blob/master/koptplanner/doc/BigBenRviz.png "Big Ben in rviz")
