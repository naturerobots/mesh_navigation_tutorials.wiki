# Mesh Mapping


## List of Helpful Open-Source Software


### PCL SLAM

A lot. 


| Name | Link | MeshNav-proved? |
|:----:|:----:|:----:|
| | |

The resulting PCL can be used to generate a mesh. See conversion tools.

### Voxel-based SLAM

| Name | Link | MeshNav-proved? |
|:----:|:----:|:----:|
| voxblox | https://github.com/ethz-asl/voxblox | unknown | 
| nvblox | https://github.com/nvidia-isaac/nvblox | unknown |

### Mesh SLAM

| Name | Link | MeshNav-proved? |
|:----:|:----:|:--------:|
| Kinect Fusion | https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/ismar2011.pdf | unknown |
| PUMA | https://github.com/PRBonn/puma | unknown. unconnected mesh? |
| SLAMesh | https://github.com/lab-sun/SLAMesh | unknown |
| Warpsense | https://github.com/juliangaal/warpsense | unknown |
| Kimera | https://github.com/MIT-SPARK/Kimera-VIO | unknown |

### Other SLAM

| Name | Link | MeshNav-proved? |
|:----:|:----:|:--------:|
| PIN SLAM | https://github.com/PRBonn/PIN_SLAM | unknown. In first test, mesh was corrupted so I couldn't traverse with the lvr2 half-edge mesh. |

### Conversion Tools

It is also possible to convert certain data structures to others. Here a list:

- https://github.com/uos/lvr2
    - for example the lvr2_reconstruct executable
- https://www.open3d.org/
    - Some scripts: https://github.com/naturerobots/open3d_scripts
- https://www.meshlab.net/
