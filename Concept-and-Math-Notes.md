# Goal
Given a sufficient collection of (u,v) coordinates in several different images that correspond to matching (x,y,z) coordinates in a 3D space, we should be able to derive a description of the exact camera properties (position and rotation, or "pose", as well as intrinsic properties like focal length). With the camera properties derived, we can place reconstructed cameras into a 3D scene with the 2D images as background planes that can then be used as off-axis, non-orthographic references for 3D modeling.

**Dense mesh reconstruction is not the goal.** There are plenty of options that attempt dense mesh reconstruction using similar principles, including using automatic (and dense) feature extraction, but that is contrary the approach desired. We _want_ to specify common points manually. We _do not_ want an automatic reconstruction of the subject; we want to model the subject ourselves, with confidence that our references are posed to give us an accurate basis to do this.

# Concept
The fundamental concept of 3D projection is well-described on Wikipedia in [3D Projection](https://en.wikipedia.org/wiki/3D_projection#Perspective_projection) and [Camera resectionoing](https://en.wikipedia.org/wiki/Camera_resectioning#Projection), but reproduced here for reference:

* $\mbox{a}_\left(x,y,z\right)$ - the feature coordinate in 3D space
* $\mbox{c}_\left(x,y,z\right)$ - the camera coordinate in 3D space
* $\theta_\left(x,y,z\right)$ - the camera rotation as Tait-Bryan/Euler angles
* $\mbox{e}_\left(x,y,z\right)$ - the display surface relative to $c$
    * Convention usually treats $z$ as positive, though it being negative is more physically correct, but will flip the image
* $\mbox{b}_\left(u,v\right)$ - the feature coordinate in image space

Or:

$$z_c\begin{bmatrix}u\\
v\\
1\end{bmatrix} = \mbox{K} \begin{bmatrix} \mbox{R} & \mbox{T} \end{bmatrix}\begin{bmatrix}x_w\\
y_w\\
z_w\end{bmatrix}$$

Where:

* $z_c$ - the z-coordinate of the camera _relative to_ the world origin
* $\left(u, v\right)$ - the image coordinate
* $\left(x_w, y_w, z_w\right)$ - the feature coordinate in world space
* $\mbox{K}$ - the camera's intrinsic properties
    * $\alpha_x$ and $\alpha_y$ represent the focal length in terms of pixels and can be expressed instead as $f \cdot m_x$ and $f \cdot m_y$, where $m$ are the inverses of the width and height of a pixel on the projection plane and $f$ is the focal length in terms of distance
    * $\lambda$ is the skew coefficient between the x and y axis, usually 0
    * $u_o, v_o$ represent the principal point, ideally the center of the image

$$\begin{bmatrix}\alpha_x & \lambda & u_0 & 0\\
0 & \alpha_y & v_0 & 0\\
0 & 0 & 1 & 0\end{bmatrix}$$

* $\mbox{R}$ - the camera's 3x3 rotation matrix
* $\mbox{T}$ - the camera's position (translation) matrix
    * This is the position of _the origin of world coordinates_ expressed in coordinates of the camera-centered coordinate system, _not_ the coordinates of the camera in world space. The latter would be $C = -R^{-1}T$.

## Alternate formulation of matrices

To compute $\mbox{b}\_\left(x,y\right)$ using the first formulation,
we need to find $\mbox{d}\_\left(x,y,z\right)$,
which is the position of $\mbox{a}\_\left(x,y,z\right)$ with respect to the camera's coordinate system. 
We do this by subtracting $\mbox{c}$ from $\mbox{a}$ and then applying a rotation of $-\theta$ to the result
:

$$\begin{bmatrix}\mbox{d}_x\\
\mbox{d}_y\\
\mbox{d}_z\end{bmatrix} = \begin{bmatrix}1 & 0 & 0\\
0 & \cos\left(\theta_x\right) & \sin\left(\theta_x\right)\\
0 & -\sin\left(\theta_x\right) & \cos\left(\theta_x\right)\end{bmatrix} \begin{bmatrix}\cos\left(\theta_y\right) & 0 & -\sin\left(\theta_y\right)\\
0 & 1 & 0\\
\sin\left(\theta_y\right) & 0 & \cos\left(\theta_y\right)\end{bmatrix} \begin{bmatrix}\cos\left(\theta_z\right) & \sin\left(\theta_z\right) & 0\\
-\sin\left(\theta_z\right) & \cos\left(\theta_z\right) & 0\\
0 & 0 & 1\end{bmatrix} \left(\begin{bmatrix}\mbox{a}_x\\
\mbox{a}_y\\
\mbox{a}_z\\
\end{bmatrix} - \begin{bmatrix}\mbox{c}_x\\
\mbox{c}_y\\
\mbox{c}_z\end{bmatrix}\right)$$