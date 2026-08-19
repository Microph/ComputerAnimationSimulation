# Computer Animation & Simulation (USC CSCI 520)

Three graphics and simulation programs written in C++ and OpenGL for USC's graduate Computer Animation course. Each one implements the underlying math directly (physically-based simulation, quaternion interpolation, and inverse kinematics) instead of relying on a game engine.

**Author:** Chanatip Kriengkraipetch

> **Note:** This is a showcase edition of the project. It contains the write-ups, rendered results, and precompiled Windows demos. Source is available on request.

## What's covered

| Area | Details |
|------|---------|
| Languages | C++, fixed-function OpenGL, MATLAB |
| Math & numerics | Mass-spring physics, Euler and RK4 integration, quaternions and SLERP, Bezier splines, Jacobian inverse kinematics, Tikhonov regularization |
| Libraries | Eigen, ADOL-C, FLTK, freeGLUT, Vega FEM |

## HW1: Jello Cube

<p align="center">
  <img src="assets/hw1-jello.gif" width="480" alt="Textured jello cube moving inside a bounding box">
</p>

A deformable 8x8x8 mass-spring lattice simulated in real time. Mass points are connected by structural, shear, and bend springs. Forces are integrated each frame with a choice of Euler or Runge-Kutta (RK4) integrators, with collision response against the bounding box and support for an external force field.

Beyond the base requirements:

- A generated tornado-like force field that moves the cube in a clockwise orbit around the origin.
- Texture mapping on the jello surface.

**Try it:** from [`demos/jello/`](demos/jello/), run

```
jello.exe world\jello.w
```

Other scenes (`gravity.w`, `moveLeft.w`, `rotate.w`, `skewedCorner.w`) are in [`demos/jello/world/`](demos/jello/world/).

## HW2: Motion Capture Interpolation

Reconstructs character motion from sparse keyframes and compares four interpolation methods against the original mocap data. Each clip below overlays the interpolated motion on the input so the differences are visible.

| Bezier Euler | SLERP Quaternion | Bezier + SLERP Quaternion |
|:---:|:---:|:---:|
| ![Bezier Euler](assets/hw2-bezier-euler.gif) | ![SLERP quaternion](assets/hw2-slerp.gif) | ![Bezier SLERP quaternion](assets/hw2-bezier-slerp.gif) |

Four interpolators were implemented and compared:

- Linear interpolation in Euler angles (baseline)
- Bezier interpolation in Euler angles for C1 continuity
- SLERP on unit quaternions
- Bezier plus SLERP on quaternions

The front end is an FLTK and OpenGL mocap player that loads ASF/AMC skeleton and motion files. Joint-angle error for each method is analyzed with MATLAB plots in the [full report](reports/HW2-Motion-Capture-Interpolation-Report.pdf), and higher-quality side-by-side comparison videos are in [`videos/`](videos/).

## HW3: Inverse Kinematics with Skinning

<p align="center">
  <img src="assets/hw3-armadillo.gif" width="300" alt="Armadillo mesh posed with IK">
  &nbsp;&nbsp;
  <img src="assets/hw3-dragon.gif" width="300" alt="Dragon mesh posed with IK">
  &nbsp;&nbsp;
  <img src="assets/hw3-hand.gif" width="300" alt="Hand mesh with IK joint handles">
</p>

Drag an end-effector handle and the articulated character follows. This is real-time inverse kinematics driving a linear blend skinned mesh:

- Forward kinematics computes global joint transforms from local Euler angles down the skeleton hierarchy.
- ADOL-C automatic differentiation traces the FK function to produce the Jacobian matrix, so no derivatives are hand-coded.
- Tikhonov-regularized IK solves the damped least-squares system with Eigen for a stable pose update each frame.
- Linear blend skinning deforms the surface mesh from the driven skeleton.

**Try it:** from [`demos/ik/armadillo/`](demos/ik/armadillo/), [`demos/ik/dragon/`](demos/ik/dragon/), or [`demos/ik/hand/`](demos/ik/hand/), run

```
IK.exe skin.config
```

then drag the red joint handles with the mouse.

## Layout

```
assets/    Animation previews (GIFs) used in this README
demos/     Precompiled Windows demos: jello cube and IK (armadillo, dragon, hand)
reports/   HW2 report with MATLAB error analysis of the four interpolators
videos/    HW2 side-by-side interpolation comparison videos (MP4)
```

The demos are 64-bit Windows builds; each folder ships the runtime DLLs (freeGLUT, ADOL-C) it needs.
