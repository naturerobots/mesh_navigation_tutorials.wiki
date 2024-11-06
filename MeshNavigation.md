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
    global_frame: 'map'
    robot_frame: 'base_footprint'
    odom_topic: 'odom'

    use_sim_time: true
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

### General Parameters

```yaml
global_frame: 'map'
robot_frame: 'base_footprint'
odom_topic: 'odom'

use_sim_time: true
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
```

### Mesh Planners and Controllers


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


### Mesh Map

```yaml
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

`mesh_file` points to the map file. In the tutorials we set this parameter dynamically in the launch file [`mesh_navigation_tutorial_launch.py`](https://github.com/naturerobots/mesh_navigation_tutorials/blob/main/mesh_navigation_tutorials/launch/mesh_navigation_tutorial_launch.py).
`mesh_part` points to the group of the HDF5 file that contains the layered mesh map.
Our `my_layered_mesh_map.h5` has only one mesh group, as you can see by inspecting the file using HDFCompass:

![HDFCompass](./media/hdfcompass1.png)

(raw is not a mesh group).

You can use this feature to store many layered meshes in one file. This can for example get useful for large-scale environments where you have to start to split your map into chunks.

`layers` is a list of all the used layer keys. This parameter is mainly existing because in ROS 2 it is harder to get all the keys of a yaml map.
Below `layers` is a list of cost-layer parameter maps.
You can find an explanation on the specific parameters for each cost layer in their documentation.








## 

TODO