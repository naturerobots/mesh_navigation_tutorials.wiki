# Localization

While navigating a robot to a target on the map, the robot's location has to constantly be known relative to the used map.
This is called localization (on a prior map).
There are again many different approaches to that.
Monte Carlo Localization (MCL) is well known and has proven to be exceptionally robust for 2D navigation.
However, it is rather computationally demanding.
In 3D it requires carefully desgined software or special hardware to run online on the robot.
Therefore implementations of 3D MCL are rarely seen right now.

However, other computationally more lightweight approaches exist.
For example, tracking in meshes using MICP-L.
It assumes that the robot pose is roughly known in advance.

TODO: Show MICP-L teaser

## Localization in other maps

If the original PCL is still available and is in the same reference frame as the mesh, it can be used for localization instead. 
For localization on prior PCL maps, there is some software existing:

TODO: list of software

But beware: Using this approach for large-scale maps could cause your RAM to suffer.

## Localization using GPS

If your mesh map is geo-referenced, you can use a GPS localization.
However, GPS often lacks of accuracy at altitude / z-axis which has to be compensated.
Furthermore, if the map is slightly wrong, GPS would give wrong results *relative* to the used map; even though its signal is optimal (!).
Then, localization approaches based on matching sensor data to the map would produce more reliable results. 

