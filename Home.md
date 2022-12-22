Welcome to the simple_ndt wiki! **<u>simple + multiple</u>**

This package's goal is to let everyone use the slam package which means it should be running at any equipments <u>which can have ROS on it</u>.



The package usage:

- Localization, Mapping [simple-ndt]
- <u>Back-end process</u> which means it won't run in run time when `simple_ndt` running.
  - Dynamics points remove, Kin's fork for directly on this package also: [Kin-Zhang/ERASOR](https://github.com/Kin-Zhang/ERASOR/tree/simple_ndt_slam) from [LimHyungTae/ERASOR](https://github.com/LimHyungTae/ERASOR)
  - Loop closure, use Ceres solver, origin from KTH OBLAM course assignment [Kin-Zhang/oblam_pgo](https://github.com/Kin-Zhang/oblam_pgo)



CHANGE LOG:

- 2022/12/2: For more people to use this package, Change README to English version. Here is a [chinese readme before](README_CN.md)
- 2022/10/19: Update: download test Kitti dataset bag: [onedrive link: kitti_sequence11_half.bag](https://hkustconnect-my.sharepoint.com/:u:/g/personal/qzhangcb_connect_ust_hk/EXqmutFjAbpPsYVe5r91KXEBhLlqP7anlNBJqTMHIOkfqw?e=RoRVgF) and follow building steps, modify the bag path in `ndt_mapping_kitti.launch` and roslaunch it.

## Install

```bash
mkdir -p ~/workspace/mapping_ws/src
cd ~/workspace/mapping_ws/src
# please remember to --recurse-submodules !!!!
git clone --recurse-submodules https://github.com/Kin-Zhang/simple_ndt_slam
```

### Dependencies

glog, gflag quickly install:

```bash
cd simple_ndt_slam
sudo chmod +x ./assets/scripts/setup_lib.sh
sudo ./assets/scripts/setup_lib.sh
```



## RUN

after modified the topic name and bag path if you are running a bag.

```bash
cd ~/workspace/mapping_ws
catkin build -DCMAKE_BUILD_TYPE=Release
source devel/setup.zsh # or source devel/setup.bash
roslaunch lidar_localizer ndt_mapping.launch
```



### SAVE MAP

```bash
# open another terminal
source devel/setup.zsh # or source devel/setup.bash
rosservice call /save_map '/home/kin/bags/autoware/cones_people.pcd' 0.0
rosservice call /save_map '/home/kin/ri_dog.pcd' 0.2 # save around 20cm filter voxel
```



## Demo Effects

<details>
  <summary>Effects shown here [**remember modify the topic name on config**]</summary>


   Simple_ndt_slam:

   https://user-images.githubusercontent.com/35365764/205377663-ba10b9db-400a-4330-8249-f7abd69247b1.mp4

   Simple_ndt_slam data to ERASOR:

   https://user-images.githubusercontent.com/35365764/205382532-4a6b89b3-f639-4685-bca0-d5867b4f9ea3.mp4

   Simple_ndt_slam data to loop closure:

   TODO

</details>