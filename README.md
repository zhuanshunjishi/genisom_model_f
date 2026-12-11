<div align="center">
  <h1>GENISOM AI URDF Models</h1>
  <p>URDF descriptions and STL meshes for simulation and visualization.</p>
  <p>
    <a href="LICENSE"><img alt="BSD 3-Clause License" src="https://img.shields.io/badge/license-BSD%203--Clause-blue?style=flat-square"></a>
  </p>
  <p>
    <a href="#models">Models</a> ·
    <a href="#quick-start">Quick start</a> ·
    <a href="README_CN.md">简体中文</a>
  </p>
</div>

## Models

| Robot | URDF | STL meshes |
| :--- | :--- | :--- |
| **Genisom L1** | [genisom_l1.urdf](genisom_l1/urdf/genisom_l1.urdf) | [Browse meshes](genisom_l1/meshes/) |
| **Genisom L1 EDU** | [genisom_l1_edu.urdf](genisom_l1_edu/urdf/genisom_l1_edu.urdf) | [Browse meshes](genisom_l1_edu/meshes/) |
| **Genisom L1-W** | [genisom_l1_w.urdf](genisom_l1_w/urdf/genisom_l1_w.urdf) | [Browse meshes](genisom_l1_w/meshes/) |
| **Genisom L1-W EDU** | [genisom_l1_w_edu.urdf](genisom_l1_w_edu/urdf/genisom_l1_w_edu.urdf) | [Browse meshes](genisom_l1_w_edu/meshes/) |
| **Genisom L2** | [genisom_l2.urdf](genisom_l2/urdf/genisom_l2.urdf) | [Browse meshes](genisom_l2/meshes/) |
| **Genisom L2-W** | [genisom_l2_w.urdf](genisom_l2_w/urdf/genisom_l2_w.urdf) | [Browse meshes](genisom_l2_w/meshes/) |
| **Genisom L2-W Ultra** | [xg2_wheel_ultra.urdf](genisom_l2_w_ultra/urdf/xg2_wheel_ultra.urdf) | [Browse meshes](genisom_l2_w_ultra/meshes/) |
| **Genisom M1** | [genisom_m1.urdf](genisom_m1/urdf/genisom_m1.urdf) | [Browse meshes](genisom_m1/meshes/) |

## Quick start

1. Copy the directory for your robot. Keep `urdf/` and `meshes/` side by side so the URDF's `../meshes/` references resolve.
2. Load the URDF in your simulator or visualization project. For ROS-based RViz or Gazebo projects that use `package://` URIs, update the mesh paths to point to your ROS package.

### Load a model in MuJoCo

With the `mujoco` Python package installed, run this example from the repository root. Use a URDF path from the table to load a different robot.

```bash
python3 - <<'PY'
import mujoco

model = mujoco.MjModel.from_xml_path("genisom_l1/urdf/genisom_l1.urdf")
print(f"Loaded {model.njnt} joints")
PY
```

## License

Released under the [BSD 3-Clause License](LICENSE).
