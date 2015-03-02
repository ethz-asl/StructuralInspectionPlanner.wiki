To chose the used model (rotorcraft or fixed-wing) make the corresponding definition in the file “plan.hpp” that can be found in the package koptplanner in the folder include/koptplanner/

For the rotorcraft model:
```
#define USE_ROTORCRAFT_MODEL
```

And for the fixed-wing model
```
#define USE_FIXEDWING_MODEL
```

Below, available parameters are listed. For both systems fixed-wing and rotorcraft, default values are given if applicable. The parameters have to be loaded before the call to the service. A sample parameter file is given as “koptplanner/koptParam.yaml”.

# Sensor Parameters
The sensor is modeled as a camera with a rectangular field of view. The parameters of that model are the angular opening of the field of view in horizontal and vertical direction, as well as the pitch angle of the centre of the field of view.

| Parameter         | Rotorcraft | Fixed-wing | Optional | Description                       |
|-------------------|------------|------------|----------|-----------------------------------|
| camera/horizontal | -          | -          | No       | Horizontal angle of field of view |
| camera/vertical   | -          | -          | No       | Vertical angle of field of view   |
| camera/pitch      | -          | -          | No       | Sensor front down pitch           |

