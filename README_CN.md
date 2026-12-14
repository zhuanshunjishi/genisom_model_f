<div align="center">
  <h1>智身机器人 URDF 模型</h1>
  <p>GENISOM AI L1、L2 和 M1 系列机器人的 URDF 文件和 STL 网格。</p>
  <p>
    <a href="LICENSE"><img alt="BSD 3-Clause 许可证" src="https://img.shields.io/badge/license-BSD%203--Clause-blue?style=flat-square"></a>
  </p>
  <p>
    <a href="README.md">English</a> · <strong>简体中文</strong>
  </p>
</div>

## URDF 示意图

下图为各型号在 MuJoCo 中的初始姿态，已隐藏碰撞几何体。点击图片可查看大图。

| L1 | L1 EDU | L1-W | L1-W EDU |
| :---: | :---: | :---: | :---: |
| [![Genisom L1][l1]][l1] | [![Genisom L1 EDU][l1-edu]][l1-edu] | [![Genisom L1-W][l1-w]][l1-w] | [![Genisom L1-W EDU][l1-w-edu]][l1-w-edu] |
| [URDF](genisom_l1/urdf/genisom_l1.urdf) · [STL](genisom_l1/meshes/) | [URDF](genisom_l1_edu/urdf/genisom_l1_edu.urdf) · [STL](genisom_l1_edu/meshes/) | [URDF](genisom_l1_w/urdf/genisom_l1_w.urdf) · [STL](genisom_l1_w/meshes/) | [URDF](genisom_l1_w_edu/urdf/genisom_l1_w_edu.urdf) · [STL](genisom_l1_w_edu/meshes/) |

| L2 | L2-W | L2-W Ultra | M1 |
| :---: | :---: | :---: | :---: |
| [![Genisom L2][l2]][l2] | [![Genisom L2-W][l2-w]][l2-w] | [![Genisom L2-W Ultra][l2-w-ultra]][l2-w-ultra] | [![Genisom M1][m1]][m1] |
| [URDF](genisom_l2/urdf/genisom_l2.urdf) · [STL](genisom_l2/meshes/) | [URDF](genisom_l2_w/urdf/genisom_l2_w.urdf) · [STL](genisom_l2_w/meshes/) | [URDF](genisom_l2_w_ultra/urdf/genisom_l2_w_ultra.urdf) · [STL](genisom_l2_w_ultra/meshes/) | [URDF](genisom_m1/urdf/genisom_m1.urdf) · [STL](genisom_m1/meshes/) |

URDF 通过 `../meshes/` 引用 STL 文件。请将同一型号的 `urdf/` 和 `meshes/` 目录放在同一级。

## 许可证

本仓库采用 [BSD 3-Clause 许可证](LICENSE)。

[l1]: docs/images/genisom_l1.png
[l1-edu]: docs/images/genisom_l1_edu.png
[l1-w]: docs/images/genisom_l1_w.png
[l1-w-edu]: docs/images/genisom_l1_w_edu.png
[l2]: docs/images/genisom_l2.png
[l2-w]: docs/images/genisom_l2_w.png
[l2-w-ultra]: docs/images/genisom_l2_w_ultra.png
[m1]: docs/images/genisom_m1.png
