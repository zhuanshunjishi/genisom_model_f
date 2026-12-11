<div align="center">
  <h1>智身机器人 URDF 模型</h1>
  <p>用于仿真与可视化的 GENISOM AI 机器人 URDF 描述和 STL 网格。</p>
  <p>
    <a href="LICENSE"><img alt="BSD 3-Clause 许可证" src="https://img.shields.io/badge/license-BSD%203--Clause-blue?style=flat-square"></a>
  </p>
  <p>
    <a href="#模型列表">模型列表</a> ·
    <a href="#快速开始">快速开始</a> ·
    <a href="README.md">English</a>
  </p>
</div>

## 模型列表

| 机器人型号 | URDF | STL 网格 |
| :--- | :--- | :--- |
| **Genisom L1** | [genisom_l1.urdf](genisom_l1/urdf/genisom_l1.urdf) | [查看网格](genisom_l1/meshes/) |
| **Genisom L1 EDU** | [genisom_l1_edu.urdf](genisom_l1_edu/urdf/genisom_l1_edu.urdf) | [查看网格](genisom_l1_edu/meshes/) |
| **Genisom L1-W** | [genisom_l1_w.urdf](genisom_l1_w/urdf/genisom_l1_w.urdf) | [查看网格](genisom_l1_w/meshes/) |
| **Genisom L1-W EDU** | [genisom_l1_w_edu.urdf](genisom_l1_w_edu/urdf/genisom_l1_w_edu.urdf) | [查看网格](genisom_l1_w_edu/meshes/) |
| **Genisom L2** | [genisom_l2.urdf](genisom_l2/urdf/genisom_l2.urdf) | [查看网格](genisom_l2/meshes/) |
| **Genisom L2-W** | [genisom_l2_w.urdf](genisom_l2_w/urdf/genisom_l2_w.urdf) | [查看网格](genisom_l2_w/meshes/) |
| **Genisom L2-W Ultra** | [xg2_wheel_ultra.urdf](genisom_l2_w_ultra/urdf/xg2_wheel_ultra.urdf) | [查看网格](genisom_l2_w_ultra/meshes/) |
| **Genisom M1** | [genisom_m1.urdf](genisom_m1/urdf/genisom_m1.urdf) | [查看网格](genisom_m1/meshes/) |

## 快速开始

1. 复制所需型号的目录。让 `urdf/` 和 `meshes/` 保持在同一层级，以便 URDF 通过 `../meshes/` 找到网格文件。
2. 在仿真或可视化工程中加载 URDF。若基于 ROS 的 RViz 或 Gazebo 工程使用 `package://` URI，请将网格路径改为指向你的 ROS 功能包。

### 在 MuJoCo 中加载模型

安装 `mujoco` Python 包后，在仓库根目录运行下面的示例。要加载其他型号，将示例中的 URDF 路径换成表格里的对应路径即可。

```bash
python3 - <<'PY'
import mujoco

model = mujoco.MjModel.from_xml_path("genisom_l1/urdf/genisom_l1.urdf")
print(f"Loaded {model.njnt} joints")
PY
```

## 许可证

本仓库采用 [BSD 3-Clause 许可证](LICENSE)。
