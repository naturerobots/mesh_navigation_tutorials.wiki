
# Mesh Maps: Meshes as Environmental Representation for Robotics Tasks

Navigation is the task of going from A to B. Or in other words changing the state of A as long as it reaches B. It historically includes:

- Knowing the state of A: Localization
- Planning a path to B: Path Planning / Global Planning
- Planning and executing commands along the path, i.e. changing A: Controlling / Local Planning

Maps are used to achieve this.
Your vacuum cleaner is probably using a 2D occupancy grid for localization and for planning paths to B.
It is also possible those grids for 3D navigation by applying steepness information to them.
However, there will always be a situation which is not representable since it is simply not possible to represent a 3D environment by a 2D map.
I promise you that I will find a situation where any "enriched" 2D map will break.

Therefore, we tried to find a 3D representation for a map that is computationally efficient for all the operations we need, has a low memory footprint, and is capable of representing even challenging environments.
For this guide we reduce the choice to three potential data structures: point clouds, voxel-based maps, triangle meshes.

## Memory-efficiency

In the following guide we create simple but realistic examples to show how mapping is done using those three representations.
We start by creating the following world which resembles a cross-section of a hill next to a valley.

![Alps](media/alps.png)

We call this world "Alps-world". Now we make a little mind game for finding a memory-friendly data structure: Represent the surface by 7 primitives.
A primitive of a 
- point cloud is simply a point.
- voxel-based map is a voxel or in 2D a square.
- triangle mesh is a triangle or in 2D a line.

### PCL

Representing the Alps-world's surface by a point cloud using 7 primitives, i.e. points, could result in the following map:


![AlpsPcl](media/alps_pcl.png)


This representation is the most raw form of building a map from range sensor data coming from range sensors, e.g. from a LiDAR, as every point can be an unchanged range measurement.
It doesn't contain any interpolation error in between those points, since we are not interpolating inside the map itself.

However, for navigation the problem is that we don't know what is between those points.
For example there can be another world represented by the same point cloud map:

| Alps 1 | Alps 2 |
|:--:|:--:|
| ![AlpsPcl](media/alps_pcl.png) | ![AlpsPcl](media/alps_pcl_2.png) |


### Voxel-based

Representing the Alps world's surface by a voxel-based map using 7 primitives, i.e. squares, could result in the following map:

![AlpsVoxel](media/alps_voxel.png)

In contrast to the point cloud map you see there are no gaps anymore; this representation describes the surface completely.
It also means we cannot generate many other worlds anymore that would result in the same map.
It also means we cannot generate many other worlds anymore that would result in the same map. # TODO what does that mean?
On the other hand, we have to be more careful in placing such voxels, since they are interpolating the space by design.
When we place a 10cm voxel it means 10cm of place is completly occupied by some solid material.
So we have to measure this 10cm good enough to be sure about this.
Imagine there was a 7cm hole, which we want to avoid since we can get stuck with our small wheels.
If not beeing careful enough, this would be interpolated by a 10cm voxel.


### Meshes

Representing the Alps world's surface by a triangle mesh using 7 primitives, i.e. lines, could result in the following map:

![AlpsMesh](media/alps_mesh.png)

(Red: Vertices, Black: Triangles)

Before giving any explanations: Which of the presented representation would you chose?

In contrast to PCLs, and same as voxel-based maps we can describe the surface completely.
Similar to voxel-based approaches we also have to carefully place primitives.
An advantage over voxel-based approaches is that we can describe the world more accurately with the same number of primitives.
You can see this by the quality the map resembles the real world.
We can also do again the mind game of how many different worlds we could generate that would result in this map.
Not proven, but I guess it's less than for the voxel-based data structure.



## Accuracy

The more primitives you "invest", the more accurate a PCL can describe the measured world.
Voxel-based maps accuracy are bound to the minimum voxel size.
Normally you choose the voxel resolution application-dependent.
The best way of getting the feeling for that is playing Minecraft.
Using triangle meshes on the other hand, we can describe planar regions by only a few triangles, e.g. a flat rectangular wall can be described by two triangles.
But we can also describe certain objects in greater detail.


## Traversal Properties

You can traverse PCLs with some effort.
Let's say we want to compute the curvature at a point based on its k-nearest neighbors.
Without any prior computation we would first have to figure out all pairwise distances, second sort the points by distance.
A smarter option is to construct an additional search structure, e.g. a kd-tree, to accelerate spatial searches.
Even after those "smart" changes, the runtimes will be not feasible on any robots hardware.
Or in simpler words: When you start to compute the curvature properties for each point of your PCL you will not be able to compute something else during that time.
And do not forget: For the additional acceleration structure additional RAM is required.
The third option would be to precompute a certain neighborhood for each point.
Dependent on the neighborhood size, the required RAM increases exponentially.
For the worst-case formula search for "fully-connected graph".
In simpler words: If you want to use your RAM for something else, don't do that.

Given a voxel-based map you can traverse over the neighborhood just by increasing spatial indices which has a constant runtime or in big-O notation: $O(1)$.
And that is possible without any additional search structure on top of it.

Given the same resoltion/density, triangle meshes have the same optimal runtime properties as voxel-based maps for neighborhood traversal.
However, since in triangle meshes one can skip larger distances over flat regions, you can traverse larger distance in less number of operations.

## Simplicity

PCL maps are simpler to handle than voxel-based maps which are simpler to handle than mesh maps.
To handle mesh maps effectively, more knowledge is required.
Or in other words, it is easier to handle meshes wrong.

## Further Remarks

Using triangle meshes we gain more potential advantages:
- We can draw on decades of development in computer graphics; both software and hardware, e.g. RTX units for raycasting or hardware for rendering.
- Textures! We can apply fine-granular information, such as colors, to low-resolution geometries.


# How to generate maps?

Building such maps can be done by many different precedures ranging from hand-modelling, e.g. using CAD programs, to more automatic approaches such as simultaneous localization and mapping (SLAM), photogrammetry, bundle adjustment, ....
The next guides give a brief overview how we use software from those categories.
However, all methods are very interesting and I strongly recommend to gain deeper knowledge of the actual implementations and the related math.

