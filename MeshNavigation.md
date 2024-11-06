# Mesh Navigation

Inputs:
- Mesh Geometry
- Cost Layers for Navigation
- Localization
- Target Pose

Output: Control Signals

## Parameters


```yaml
move_base_flex:
  ros__parameters:
    use_sim_time: true
    global_frame: 'map'
    odom_topic: 'odom'
    robot_frame: 'base_footprint'

    force_stop_at_goal: true
    force_stop_on_cancel: true

    controller_patience: 2.0
    controller_max_retries: 4
    dist_tolerance: 0.2
    angle_tolerance: 0.8
    cmd_vel_ignored_tolerance: 10.0

    planner_patience: 10.0
    planner_max_retries: 2
    project_path_onto_mesh: false


    planners: ['mesh_planner']
    mesh_planner:
      type: 'cvp_mesh_planner/CVPMeshPlanner'
      cost_limit: 0.8
      publish_vector_field: true

    controllers: ['mesh_controller']
    mesh_controller:
      type: 'mesh_controller/MeshController'
      ang_vel_factor: 7.0
      lin_vel_factor: 1.0

    mesh_map:
      mesh_file: 'path/to/my_layered_mesh_map.h5'
      mesh_part: 'mesh' # reference to hdf5 mesh

      layers: ['border', 'height_diff', 'roughness', 'inflation']

      height_diff:
        type: 'mesh_layers/HeightDiffLayer'
        factor: 1.0
        threshold: 0.8

      border:
        type: 'mesh_layers/BorderLayer'
        factor: 1.0
        border_cost: 1.0
        threshold: 0.2

      roughness:
        type: 'mesh_layers/RoughnessLayer'
        factor: 1.0
        threshold: 0.8

      inflation:
        type: 'mesh_layers/InflationLayer'
        factor: 1.0
        inflation_radius: 0.4
        inscribed_radius: 0.2
        lethal_value: 1.0
        inscribed_value: 0.8
        repulsive_field: false
```

### General Parameters (MBF)

The following parameters are related to [Move Base Flex](https://github.com/naturerobots/move_base_flex).
If you miss some information here, we refer to MBFs documentation.

```yaml
global_frame: 'map'
robot_frame: 'base_footprint'
odom_topic: 'odom'

force_stop_at_goal: true
force_stop_on_cancel: true

controller_patience: 2.0
controller_max_retries: 4
dist_tolerance: 0.2
angle_tolerance: 0.8
cmd_vel_ignored_tolerance: 10.0

planner_patience: 10.0
planner_max_retries: 2
```

The frame `global_frame` gives the frame where the map is located in.
The frame `robot_frame` describes the frame of the robot base.
A [localization](./Localization.md) estimates the connection between the `global_frame` and the `robot_frame`, so make sure you have one running.
You can check this by visualizing the tf-tree and searching for a path from the `global_frame` to the `robot_frame`. 

`odom_topic` points to a topic where an odometry estimation of your robot is published to.
The published messages have to be of type `nav_msgs/Odometry`.
This `odom_topic` may provide motion parameter in higher frequency and is internally used to extrapolate from the last map localization.
This becomes especially relevant if you have a low frequency localization in your map as it ensures short state estimation cycles for the controller.

The other parameters are related to [Move Base Flex](https://github.com/naturerobots/move_base_flex).
If you need more information about them, we refer to MBFs documentation.



### Mesh Planners and Controllers

The following parameters are describing what planners and controllers are loaded and how they are parameterized.

```yaml
# planner
planners: ['mesh_planner']
mesh_planner:
  type: 'cvp_mesh_planner/CVPMeshPlanner'
  cost_limit: 0.8
  publish_vector_field: true
# controller
controllers: ['mesh_controller']
mesh_controller:
  type: 'mesh_controller/MeshController'
  ang_vel_factor: 7.0
  lin_vel_factor: 1.0
```

In general, they are described the exact same way you would do it for the 2d costmap navigation implementation of Move Base Flex.
The only difference is that now we are only allowed to load planners and controllers that can handle to move the robot over a triangle mesh's surface.


The `planners` list contains the planners names, the `controllers` list contains the controllers names.
All names in `planners` and `controllers` point to certain key-value pairs in the parameter file.
In this example one mesh planner of type `cvp_mesh_planner/CVPMeshPlanner` is loaded and one controller of type `mesh_controller/MeshController` is used.

One core feature that of MBF is to let the user switch different planner or controller at runtime.
For example, we want to switch the robot's driving mode from a risky behavior to more careful behavior dependent on a certain situation.
This can be simply achieved by renaming the existing controller and giving them different parameters as follows:

```yaml
# planner
planners: ['mesh_planner']
mesh_planner:
  type: 'cvp_mesh_planner/CVPMeshPlanner'
  cost_limit: 0.8
  publish_vector_field: true
# controller
controllers: ['mesh_controller_careful', 'mesh_controller_risky']
mesh_controller_careful:
  type: 'mesh_controller/MeshController'
  ang_vel_factor: 7.0
  lin_vel_factor: 1.0
mesh_controller_risky:
  type: 'mesh_controller/MeshController'
  ang_vel_factor: 20.0
  lin_vel_factor: 10.0
```

You can then use e.g. a behavior tree to select a pre-parameterized controller depending on the situation.

### Mesh Map

The following parameters are used to describe general map information, the way the cost-layers are computed, and which cost-layers are considered for navigation.


```yaml
mesh_map:
  mesh_file: 'path/to/my_layered_mesh_map.h5'
  mesh_part: 'mesh' # reference to hdf5 mesh

  # list of available layers
  layers: ['border', 'height_diff', 'roughness', 'inflation']

  height_diff:
    type: 'mesh_layers/HeightDiffLayer'
    factor: 1.0
    threshold: 0.8

  border:
    type: 'mesh_layers/BorderLayer'
    factor: 1.0
    border_cost: 1.0
    threshold: 0.2

  roughness:
    type: 'mesh_layers/RoughnessLayer'
    factor: 1.0
    threshold: 0.8

  inflation:
    type: 'mesh_layers/InflationLayer'
    factor: 1.0
    inflation_radius: 0.4
    inscribed_radius: 0.2
    lethal_value: 1.0
    inscribed_value: 0.8
    repulsive_field: false
```

`mesh_file` points to the map file. In the tutorials we set this parameter dynamically in the launch file [`mesh_navigation_tutorial_launch.py`](https://github.com/naturerobots/mesh_navigation_tutorials/blob/main/mesh_navigation_tutorials/launch/mesh_navigation_tutorial_launch.py).
`mesh_part` points to the group of the HDF5 file that contains the layered mesh map.
Our `my_layered_mesh_map.h5` has only one mesh group, as you can see by inspecting the file using HDFCompass:

![HDFCompass](./media/hdfcompass1.png)

(raw is not a mesh group).

You can use this feature to store many layered meshes in one file. This can for example get useful for large-scale environments where you have to start to split your map into chunks.

`layers` is a list of all the used layer keys. This parameter is mainly existing because in ROS 2 it is harder to get all the keys of a yaml map.
This list also defines the order a cost-layer is computed.
This matters e.g. for the inflation layer as it inflates all the layers that a loaded before, but not after.
Below `layers` is a list of cost-layer parameter maps.
You can find an explanation on the specific parameters for each cost layer in their documentation.

## 

TODO