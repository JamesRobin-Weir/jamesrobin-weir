---
{"dg-publish":true,"permalink":"/stress-and-deformation-of-materials/","dg-note-properties":{}}
---

## Stress and deformation of materials

In the field of [[ESPCI Triboelectricite/Soft matter\|soft matter]] stress can be described using various methods :

- lateral (= transverse) strain -> 
- Poisson ratio -> 

## Linear Continuum mechanics
Varying shape and varying volume take wildly different energies. For example water, which is easily deformable, is nigh incompressible. Thus : 
$$\varepsilon=\text{vol}(\varepsilon)+\text{dev}(\varepsilon) \space \space \text{and}\space \space \sigma=\text{vol}(\sigma)+\text{dev}(\sigma)$$ For small deformations : 
$$\varepsilon = 
\begin{pmatrix}
e_{11} & e_{12} & e_{13} \\
e_{21} & e_{22} & e_{23} \\
e_{31} & e_{32} & e_{33}
\end{pmatrix} =
\begin{pmatrix}
e_{11} & 0 & 0 \\
0 & e_{22} & 0 \\
0 & 0 & e_{33}
\end{pmatrix} +
\begin{pmatrix}
0 & e_{12} & e_{13} \\
e_{21} & 0 & e_{23} \\
e_{31} & e_{32} & 0
\end{pmatrix}
$$
- A purely **volumetric** (= dilatational) deformation has a diagonal deformation matrix
- A purely **deviatoric** deformation is isovolumetric such that $\text{Tr}(\epsilon)=0$
- The stress and strain tensors are symmetrical, by balance of angular momentum and definition respectively
- The non diagonal elements, for instance $e_{12}$ and $e_{21}$  do not change the volume, but simply deform it. Thus the second matrix is **purely deviatoric**. The contrary is not generally true for the first matrix. 

For the first matrix : $L^*=(1+e_{11})L$, $W^*=(1+e_{22})W$ and $H^*=(1+e_{33})H$ so the deformation is purely volumetric if $e_{11}=e_{22}=e_{33}$. It is purely deviatoric if $LWH=L^*W^*H^*$ so injecting expressions with first order approximation (small deformations) gives $e_{11}+e_{22}+e_{33}=0=\text{Tr}(\varepsilon)$. 

Thus we can split matrix one into a diagonal and a trace zero matrix : $A=\frac13 \text{Tr}(A) I_3 + (A-\frac13 \text{Tr}(A) I_3)$. Thus finally $\varepsilon=\text{vol}(\varepsilon)+\text{dev}(\varepsilon)$ with :
$$\text{vol}(\varepsilon) = 
\frac13 \text{Tr}(\varepsilon) \begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{pmatrix} = \frac13 \text{Tr}(\varepsilon) I_3$$ 
$$\text{dev}(\varepsilon)=\varepsilon - \frac13 \text{Tr}(\varepsilon) \begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 1
\end{pmatrix}= \varepsilon - \frac13 \text{Tr}(\varepsilon) I_3$$
The $\frac13 \text{Tr}(\varepsilon)$ term is interpreted as pressure p, a scalar quantity, acting equally in all directions. The same formula applies to the constraint matrix $\sigma$. 

Since resistance to volumetric and deviatoric deformation is not the same for 3D materials, $\sigma=E\varepsilon$. Thus we introduce $E_{vol}$ and $E_{dev}$ : in mechanics they use the bulk modulus $K=\frac13 E_{vol}$ and the sheer modulus $G=\frac12 E_{dev}$. Thus $\sigma=3K \text{vol}(\varepsilon)+2G \text{dev}(\varepsilon)$. 

### Voigt notation
If we develop the matrix relationship between $\sigma$ and $\varepsilon$, a system of 9 equations can be reduced to 6 by symmetry of the matrices. Thus the component column vectors of  $\sigma$ and $\varepsilon$ can be written as : 
$$\begin{bmatrix}
\sigma_{11} \\
\sigma_{22} \\
\sigma_{33} \\
\sigma_{12} \\
\sigma_{13} \\
\sigma_{23}
\end{bmatrix}
=
\begin{bmatrix}
\left(K + \frac{4}{3}G\right) & \left(K - \frac{2}{3}G\right) & \left(K - \frac{2}{3}G\right) & 0 & 0 & 0 \\[6pt]
\left(K - \frac{2}{3}G\right) & \left(K + \frac{4}{3}G\right) & \left(K - \frac{2}{3}G\right) & 0 & 0 & 0 \\[6pt]
\left(K - \frac{2}{3}G\right) & \left(K - \frac{2}{3}G\right) & \left(K + \frac{4}{3}G\right) & 0 & 0 & 0 \\[6pt]
0 & 0 & 0 & 2G & 0 & 0 \\
0 & 0 & 0 & 0 & 2G & 0 \\
0 & 0 & 0 & 0 & 0 & 2G
\end{bmatrix}
\begin{bmatrix}
\varepsilon_{11} \\
\varepsilon_{22} \\
\varepsilon_{33} \\
\varepsilon_{12} \\
\varepsilon_{13} \\
\varepsilon_{23}
\end{bmatrix}$$
This proportionality matrix is called the stiffness matrix C. This allows computation of stress based on strain. Conversely, $\varepsilon=\frac{1}{3K} \text{vol}(\sigma)+\frac{1}{2G} \text{dev}(\sigma)$ give the contrary relationship, which matrix $S=C^{-1}$ (compliance matrix). For isotropic materials, many symmetrical matrix components are equal, which isn't the case for anisotropic materials. 

Source:
- Continuum Mechanics Series : https://www.youtube.com/watch?v=XrF9wXntIgM