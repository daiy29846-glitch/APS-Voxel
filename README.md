# APS-Voxel

APS-Voxel verifies cross-session loop closure candidates for multi-session LiDAR-inertial mapping. Download and extract [APS-Voxel-source.zip](APS-Voxel-source.zip) for the source code, ROS launch files, sensor configurations, tests, and evaluation tools.

## Guide to the Chapter 4 experiments

| Section | Experiment | Experimental materials |
| --- | --- | --- |
| 4.1 | Experimental setup | Table 1 lists the algorithm parameters. Single RMSE describes one trajectory after independent alignment; Multi RMSE uses a common alignment for all sessions. |
| 4.2 | MS-Dataset | Tables 2-4 and Figs. 2-3 cover the PK01/RB02 two-session task and the PK01/RB02/RB03 three-session task. The records identify the selected runs and report trajectory errors and map quality. |
| 4.3 | HILTI | Tables 5-6 report single-session and joint trajectory errors on Site1 and Site3. Figure 4 plots errors at 22 Site3 control points. The APS-Voxel run in Fig. 4 has a joint RMSE of 3.39 cm; the run in Table 6 has a joint RMSE of 3.38 cm. |
| 4.4 | Boreas | Table 7 compares the drives of 26 November and 1 December 2020. With loop closure enabled, both methods use repeat 3. With loop closure disabled, the maps remain separate; the selected runs are repeat 3 for Voxel and repeat 2 for APS-Voxel. |
| 4.5 | Site3 ablation | Table 8 compares eight module configurations. Five runs per configuration provide trajectory errors, graph connectivity, loop candidate events, and module counts. |
| 4.6 | Real buildings | Table 9 summarizes trajectory errors relative to the device trajectory. Figure 5 shows the five-session LHDS-19F map, a wall junction, and a horizontal point-cloud slice before and after global mapping. |

## Selected indoor example

The selected example is the LHDS-19F wall junction in Fig. 5. Panels (c) and (d) show points from the same height interval (0.45-0.75 m), first after pose graph optimization and then after global mapping. Comparing the two slices shows how the mapped wall geometry changes between stages.
