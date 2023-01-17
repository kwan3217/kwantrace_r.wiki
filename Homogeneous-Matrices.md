A homogeneous matrix is one of the form:

$$\begin{bmatrix}
m_{xx} & m_{xy} & m_{xz} & t_x \\
m_{xx} & m_{xy} & m_{xz} & t_x \\
m_{xx} & m_{xy} & m_{xz} & t_x \\
    0  &    0   &    0   &  1  \\
\end{bmatrix}$$

We refer to the upper-left 3x3 block of this matrix (`m__`) as the upper corner, and the upper-right column vector (`t_`) as the translate.

We wish to check whether certain properties of homogeneous matrices keep the homogeneous property.

## Multiplication operation count
We say that matrix multiplication is an $O(n^3)$ operation. What is the exact number of multiplications and additions required? Each cell of the result of an $(m\times n)$ by $(n\times p)$ multiplication is the dot product of two $n$-element vectors, which takes $n$ multiplications and $n-1$ additions. Since there are $mp$ cells in the final result, there are $mnp$ multiplications and $m(n-1)p$ additions in a full matrix multiplication. For a 4x4 matrix, this is 64 multiplies and 48 adds. Maybe we can use the properties of homogeneous matrices to do better?

## Blocking
We will break the matrix up into blocks, to see if we can get the [block operations](https://en.wikipedia.org/wiki/Block_matrix) to work.

The obvious blocking is:

$$\begin{bmatrix}
\left[{M}\right]_{3\times 3} & \vec{t}_{3\times 1} \\
\vec{0}^T_{1\times 3} & \left[ \mathbf{1} \right]_{1\times 1} \\
\end{bmatrix}$$

We will have to check compatibility of all the formulas we use. The notation helps this -- if we have two matrices that are compatible under multiplication, the product is: 

$$\left[\mathbf{C}\right]_{m\times p}=\left[\mathbf{A}\right]_{m \times n}\left[\mathbf{B}\right]_{n \times p}$$

We visually verify compatibility by noting that the inner sizes (right size on left matrix and left size on right matrix) are equal.

## Product of homogeneous matrices

We basically do this as a matrix multiplication by block, where each cell of the result is the (dot product) of the block row of the left side and the block column of the right. The blocks have to be compatible with multiplication and addition. We'll just do this exhaustively. We call the left matrix:

$$
\left[\mathbf{A}\right]=\begin{bmatrix}
\left[\mathbf{M}_a\right] & \vec{t}_a \\
\vec{0}^T_{1\times 3} & \left[ \mathbf{1} \right]_{1\times 1} \\
\end{bmatrix}$$

And correspondingly the right matrix is:

$$
\left[\mathbf{B}\right]=\begin{bmatrix}
\left[\mathbf{M}_b\right] & \vec{t}_b \\
\vec{0}^T_{1\times 3} & \left[ \mathbf{1} \right]_{1\times 1} \\
\end{bmatrix}$$

The product is then:

$$
\left[\mathbf{C}\right]=\begin{bmatrix}
\left[\mathbf{M}_c\right] & \vec{t}_c \\
\vec{z}^T_c & w_c \\
\end{bmatrix}
$$

and if the matrix is still homogeneous, then $\vec{z}_c=\vec{0}$ and $w_c=1$. We have:

$$
\begin{eqnarray*}
\left[\mathbf{M}\right]_c&=&\left[\mathbf{M}_a\right]_{3\times 3}\left[\mathbf{M}_b\right]_{3\times 3}+(\vec{t}_a)_{3\times 1}(\vec{0}^T)_{1\times 3} \\
 &=&\left[\mathbf{M}_a\right]_{3\times 3}\left[\mathbf{M}_b\right]_{3\times 3}+\left[\mathbf{0}\right]_{3\times 3}\\
 &=&\left[\mathbf{M}_a\right]_{3\times 3}\left[\mathbf{M}_b\right]_{3\times 3}\\
\end{eqnarray*}$$

$$
\begin{eqnarray*}
(\vec{t}_c)_{3\times 1}&=&\left[\mathbf{M}_a\right]_{3\times 3}(\vec{t}_b)_{3\times 1}+(\vec{t}_a)_{3\times 1}\left[\mathbf{1}\right]_{1\times 1} \\
                       &=&\left[\mathbf{M}_a\right]_{3\times 3}(\vec{t}_b)_{3\times 1}+(\vec{t}_a)_{3\times 1} \\
\end{eqnarray*}$$

$$
\begin{eqnarray*}
(\vec{z}^T_c)_{1\times 3}&=&(\vec{0}^T)_{1\times 3}\left[\mathbf{M}_b\right]_{3\times 3}+\left[\mathbf{1}\right]_{1\times 1}(\vec{0}^T)_{1\times 3}\\
 &=&(\vec{0}^T)_{1\times 3}\\
\end{eqnarray*}$$

$$
\begin{eqnarray*}
\left[\mathbf{w}_c\right]_{1\times 1}=w_c&=&(\vec{0}^T)_{1\times 3}(\vec{t}_b)_{3\times 3}+\left[\mathbf{1}\right]_{1\times 1}\left[\mathbf{1}\right]_{1\times 1}\\
 &=&\left[\mathbf{1}\right]_{1\times 1}\\
\end{eqnarray*}$$

so it checks out. The fact that the product is decomposed this way may help, since matrix multiplication is an $O(n^3)$ problem, we like to keep $n$ as small as possible. The upper corner is just the product of the two upper corners, and the translation vector is the translation vector of the right side transformed by the upper corner of the left, then with the translation vector of the left added on. We think about it like the right translation vector skewed by the left matrix into left space, then added to the existing left vector which is already in left space.

### Operation count
Remember that we are comparing against a 4x4 matrix multiply, with its 64 multiplies and 48 adds. All previous implementations I have done, have used the full 4x4 multiply, so this is in fact the proper compare point.

Doing the operation in this decomposed way, we have a 3x3x3 multiply to get the new upper corner, then a 3x3x1 multiply and a vector add to get the new translation. The 3x3x3 takes 27 multiplies and 18 adds, the 3x3x1 multiply takes 9 multiplies and 6 adds, and the vector add takes 3 more adds, for a total of 36 multiplies and 27 adds.

## Inverse of homogeneous matrix
Hold on tight -- if a matrix can be blocked such that both the upper corner $\mathbf{A}$ and lower corner $\mathbf{D}$ are invertible, then the inverse can be expressed as :

$$
  \begin{bmatrix}
    \mathbf{A} & \mathbf{B} \\
    \mathbf{C} & \mathbf{D}
  \end{bmatrix}^{-1} = \begin{bmatrix}
    \left(\mathbf{A} - \mathbf{B} \mathbf{D}^{-1} \mathbf{C}\right)^{-1} & \mathbf{0} \\
    \mathbf{0} & \left(\mathbf{D} - \mathbf{C} \mathbf{A}^{-1} \mathbf{B}\right)^{-1}
  \end{bmatrix} \begin{bmatrix}
                     \mathbf{1} & -\mathbf{B} \mathbf{D}^{-1} \\
    -\mathbf{C} \mathbf{A}^{-1} &                  \mathbf{1}
  \end{bmatrix}$$

This might not look too promising to begin with, but a couple of things are true:
 * $\left[\mathbf{A}\right]$ is the upper corner, and is silently expected to be invertible. Weird things like scaling by zero would result in a singular matrix, but if you do that, you deserve what you get.
 * $\left[\mathbf{D}\right]=\left[\mathbf{1}_{1\times 1}\right]$ for us, so it is trivially invertible.
 * $\left[\mathbf{C}\right]=\vec{0}^T_{1\times 3}$ so any terms where this appears automatically go to zero (presuming the vector is compatible).

So, we are left with:

$$
\begin{eqnarray*}
  \begin{bmatrix}
    \mathbf{A}_{3\times 3} & \mathbf{B}_{3\times 1} \\
    \mathbf{C}_{1\times 3} & \mathbf{D}_{1\times 1}
  \end{bmatrix}^{-1} &=& \begin{bmatrix}
    \left(\mathbf{A}_{3\times 3} - \mathbf{B}_{3\times 1} \mathbf{D}_{1\times 1}^{-1} \mathbf{C}_{1\times 3}\right)^{-1} & \mathbf{0}_{3\times 1} \\
    \mathbf{0}_{1\times 3} & \left(\mathbf{D}_{1\times 1} - \mathbf{C}_{1\times 3} \mathbf{A}_{3\times 3}^{-1} \mathbf{B}_{3\times 1}\right)^{-1}
  \end{bmatrix} \begin{bmatrix}
                     \mathbf{1}_{3\times 3} & -\mathbf{B}_{3\times 1} \mathbf{D}_{1\times 1}^{-1} \\
    -\mathbf{C}_{1\times 3} \mathbf{A}_{3\times 3}^{-1} &                  \mathbf{1}_{1\times 1}
  \end{bmatrix}\end{eqnarray*}$$

All of the compatibility checks out, so we won't include them from now on. So, substitute in $\mathbf{D}^{-1}=\mathbf{1}$ and $\mathbf{C}=\vec{0}^T$, let's see what else shakes out.

$$
\begin{eqnarray*}
  \begin{bmatrix}
    \mathbf{A} & \mathbf{B} \\
    \mathbf{0} & \mathbf{1}
  \end{bmatrix}^{-1} &=& \begin{bmatrix}
    \left(\mathbf{A} - \mathbf{B}(\mathbf{1})\mathbf{0}\right)^{-1} & \mathbf{0} \\
    \mathbf{0} & \left(\mathbf{1} - \mathbf{0}\mathbf{A}^{-1} \mathbf{B}\right)^{-1}
  \end{bmatrix} \begin{bmatrix}
                     \mathbf{1} & -\mathbf{B} \mathbf{1}^{-1} \\
    -\mathbf{0} \mathbf{A}^{-1} &                  \mathbf{1}
  \end{bmatrix}\\
&=& \begin{bmatrix}
    \left(\mathbf{A}\right)^{-1} & \mathbf{0} \\
    \mathbf{0} & \left(\mathbf{1} \right)^{-1}
  \end{bmatrix} \begin{bmatrix}
                     \mathbf{1} & -\mathbf{B} \\
    \mathbf{0}  &                  \mathbf{1}
  \end{bmatrix}\\
&=& \begin{bmatrix}
    \mathbf{A}^{-1} & \mathbf{0} \\
    \mathbf{0} & \mathbf{1}
  \end{bmatrix} \begin{bmatrix}
                     \mathbf{1} & -\mathbf{B} \\
    \mathbf{0}  &                  \mathbf{1}
  \end{bmatrix}\\
\end{eqnarray*}$$

See, I knew it would simplify a lot. Now we have to do the block matrix mulitplication:

$$
\begin{eqnarray*}
  \begin{bmatrix}
    \mathbf{A} & \mathbf{B} \\
    \mathbf{0} & \mathbf{1}
  \end{bmatrix}^{-1} 
&=& \begin{bmatrix}
    \mathbf{A}^{-1} & \mathbf{0} \\
    \mathbf{0} & \mathbf{1}
  \end{bmatrix} \begin{bmatrix}
                     \mathbf{1} & -\mathbf{B} \\
    \mathbf{0}  &                  \mathbf{1}
  \end{bmatrix}\\
&=&\begin{bmatrix}
\mathbf{A}^{-1}\mathbf{I}+\mathbf{0}(\mathbf{0}) & -\mathbf{A}^{-1}\mathbf{B}+\mathbf{0}(\mathbf{1}) \\
\mathbf{0}(\mathbf{1})+\mathbf{1}(\mathbf{0}) &     -\mathbf{0}\mathbf{B}+\mathbf{1}(\mathbf{1})
\end{bmatrix}\\
&=&\begin{bmatrix}
\mathbf{A}^{-1} & -\mathbf{A}^{-1}\mathbf{B} \\
\mathbf{0} &     \mathbf{1}
\end{bmatrix}\\
\end{eqnarray*}$$

So the inverse of a homogeneous matrix has as its upper corner the inverse of the upper corner of the original, and as its translate, the negative of the translate of the old matrix, transformed by the inverse of the upper corner. There is a relatively efficient explicit [formula for the inverse](https://en.wikipedia.org/wiki/Invertible_matrix#Inversion_of_3_%C3%97_3_matrices) of a 3x3 matrix. Between that and this formula, we can invert a homogeneous matrix.


