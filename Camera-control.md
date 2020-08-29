This page explains how to navigate within the OIP's viewport in order to see the model from different perspectives.

### Predetermined views

**Home**

The *house icon* above the right corner of the viewport moves the model to the centre of the viewport and zooms to show the whole model.

**View cube**

The *view cube* in the right corner of the viewport enables to change the perspective. 
There are 6 (faces) + 12 (edges) + 8 (vertices) = 26 different possibilities.

**View menu**

The *view menu* above the left corner of the viewport allows to change the perspective to these preset values.

| View     | Explanation |
|----------|-------------|
| Top      |  |
| Top      |  |
| Top      |  |
| Top      |  || Top      |  |

### Free navigation

There are two possible ways of free navigation, as explained below.

*NOTE:* 
Most of the code responsible for the listed actions is part of `void Viewport::mouseMoveEvent(QMouseEvent* event)`, should you wish to tweak anything.

**Option 1: Mouse mode (default)** 

| Key combination  | Effect      |
|------------------|-------------|
| Alt + LMB + move | rotation    | 
| turn MMB         | zoom in/out |
| MMB + move       | zoom in/out |
| RMB + move       | translation |

Legend: LMB, MMB, RMB = left, middle, and right mouse button, respectively.

**Option 2: Spectator mode**

You need to select the *ghost icon* above the right corner of the viewport to enable/disable spectator mode.


