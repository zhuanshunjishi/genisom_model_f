<div align="center">
  <h1>GENISOM AI URDF Models</h1>
  <p>URDF files and STL meshes for the GENISOM AI L1, L2, and M1 series.</p>
  <p>
    <a href="LICENSE"><img alt="BSD 3-Clause License" src="https://img.shields.io/badge/license-BSD%203--Clause-blue?style=flat-square"></a>
  </p>
  <p>
    <strong>English</strong> · <a href="README_CN.md">简体中文</a>
  </p>
</div>

## URDF previews

The images show each model’s initial pose in MuJoCo with collision geometry hidden. Click an image to enlarge it.

| L1 | L1 EDU | L1-W | L1-W EDU |
| :---: | :---: | :---: | :---: |
| [![Genisom L1][l1]][l1] | [![Genisom L1 EDU][l1-edu]][l1-edu] | [![Genisom L1-W][l1-w]][l1-w] | [![Genisom L1-W EDU][l1-w-edu]][l1-w-edu] |
| [URDF](genisom_l1/urdf/genisom_l1.urdf) · [STL](genisom_l1/meshes/) | [URDF](genisom_l1_edu/urdf/genisom_l1_edu.urdf) · [STL](genisom_l1_edu/meshes/) | [URDF](genisom_l1_w/urdf/genisom_l1_w.urdf) · [STL](genisom_l1_w/meshes/) | [URDF](genisom_l1_w_edu/urdf/genisom_l1_w_edu.urdf) · [STL](genisom_l1_w_edu/meshes/) |

| L2 | L2-W | L2-W Ultra | M1 |
| :---: | :---: | :---: | :---: |
| [![Genisom L2][l2]][l2] | [![Genisom L2-W][l2-w]][l2-w] | [![Genisom L2-W Ultra][l2-w-ultra]][l2-w-ultra] | [![Genisom M1][m1]][m1] |
| [URDF](genisom_l2/urdf/genisom_l2.urdf) · [STL](genisom_l2/meshes/) | [URDF](genisom_l2_w/urdf/genisom_l2_w.urdf) · [STL](genisom_l2_w/meshes/) | [URDF](genisom_l2_w_ultra/urdf/genisom_l2_w_ultra.urdf) · [STL](genisom_l2_w_ultra/meshes/) | [URDF](genisom_m1/urdf/genisom_m1.urdf) · [STL](genisom_m1/meshes/) |

Keep each model’s `urdf/` and `meshes/` directories side by side so the URDF can find the STL files in `../meshes/`.

## License

Released under the [BSD 3-Clause License](LICENSE).

[l1]: docs/images/genisom_l1.png
[l1-edu]: docs/images/genisom_l1_edu.png
[l1-w]: docs/images/genisom_l1_w.png
[l1-w-edu]: docs/images/genisom_l1_w_edu.png
[l2]: docs/images/genisom_l2.png
[l2-w]: docs/images/genisom_l2_w.png
[l2-w-ultra]: docs/images/genisom_l2_w_ultra.png
[m1]: docs/images/genisom_m1.png
