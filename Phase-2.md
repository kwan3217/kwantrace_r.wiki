## Vectors
In [[Phase 1|phase 1]], we used `ndarray` as our linear algebra library. In this phase, we are going to implement vectors ourselves -- not because we think we can do better, but because we want to understand struct and traits.

### Position and Direction
Looking ahead, we are often going to be using 4x4 matrices for transformation, and [homogeneous coordinates](https://en.wikipedia.org/wiki/Homogeneous_coordinates) to allow translation to be performed exactly as all
other transformations.

In the math then, each vector representing a point in 3D space actually has 4 components -- the normal $x$, $y$, $z$
and the homogeneous coordinate $w$. This $w$ component is multiplied by the translation components of the matrix
which are then added on to the result vector. If $w$ is 1, then the result vector will be translated 1:1 since the
translation components are scaled by 1. If $w$ is 0 on the other hand, the result vector will *not* get translated.

We call these two different cases `Position` ($w=1$) and `Direction` ($w=0$). Think of a position vector as defining
a definite position in space, like where an object is. A direction vector on the other hand points from any position
in space into the same direction. Think of it as the direction to a distant star or something else infinitely far away.
The position vector of a star would have infinity for all three components, and yet there is more than one position
that a star can be at. There is more than one infinitely long vector.

In a way, a direction vector is infinitely long. As such, if you try to translate it by any finite amount, you are just
adding a finite number to each infinite component, which swallows it up without changing. You can't translate an infinite
vector. We divide by infinity and represent the vector as a unit vector, and represent this by giving the direction
vector a homogeneous coordinate $w=0$. You can rotate and shear a direction, but not translate it.

In Rust, we will represent Position and Direction as two different types, both with the same elements, IE named x, y, and z.
Any commonality between them will be represented by the trait `Vector`.

Since `Position` and `Direction` are different types, we have to think carefully about what it means to perform operations on each. A lot of times, it helps to think about what happens if you do the operation as a 4-element vector, and see what would happen "naturally" to the homogeneous coordinate.

#### Scale
If you multiply a position by a scalar $t$, you end up with $w=t$ which doesn't make a lot of sense. If you really want to scale a position, for instance as part of a transformation, then use a proper scaling transformation matrix.

If you multiply a direction by a scalar you end up with $w=0t=0$, so it's still a direction. This makes sense, because we often normalize directions. For instance, a normal vector is calculated in body space, and then transformed back to reference space, then forced to unit length so that things like Snell's law will work.

Further, this means that in the ray equation $\vec{r}(t)=\vec{r}_0+\vec{v}t$, the term $\vec{v}t$ is a scaled direction.

#### Add
If you add two position vectors, you end up with $w=2$, which doesn't make sense. This suggests that adding position vectors doesn't make sense, and I haven't come across a use case for this yet.

Adding two direction vectors leaves $w=0$, suggesting that this makes sense.

Adding a position and direction (the operation is associative, so direction and position is the same) ends up with $w=1$, suggesting that the operation makes sense and that the result is a position. The obvious use case is evaluating the parametric ray equation $\vec{r}(t)=\vec{r}_0+\vec{v}t$. The term $\vec{v}t$ is a direction (see below) and the result of the sum $\vec{r}(t)$ makes sense as a position.

#### Subtract
The difference between two positions seems to be a direction, as the result naturally has $w=0$. This kind of makes sense, but I don't recall coming across this yet in use.

#### Dot product
The dot between two directions is the same as the dot between the two vectors, since $w=0$ for both and therefore the $w$ component doesn't contribute anything to the dot product.

The dot between a position and direction similarly ends up with $w$ not contributing, even though one of the vectors starts with $w=1$, since the other has $w=0$.

The dot between a position and position will be corrupted since it will add 1 because of the $w$ component. Even so, it is useful to compute
a dot product for positions, specifically a dot with a position and itself to get the length squared of the position. So, in this case
our $w$ component guidance fails and we implement dot as ignoring the $w$ component.

#### Cross product
There is no meaningful 4-dimensional cross product, so we always ignore the $w$ component. We can freely operate between either same or mixed combinations of position and direction.

## Iterating over pixels
As in C/C++, a native Rust two-dimensional array is an array of arrays. As in Python, we can iterate over arrays using a for-loop, and
can get the index of each iteration using the `enumerate()` function. In order to get a row and a pixel that we can write to, we use
`iter_mut()` to get a mutable reference to the current item. So, looping over pixels is then like this:

```rust
for (i_row,row) in img.iter_mut().enumerate() {
    for (i_col,pix) in row.iter_mut().enumerate() {
        // calculate ray from i_row and i_col
        // intersect ray with scene
        // store calculated color in pixel
        *pix=color as u8;
    }
}

```

The types of the iterator and iteration count are deduced, but the IDE can show us what they are, and it turns out that we have:

* `i_row` and `i_col` are both `usize`, which is appropriate for indexing an array.
* `row` is `&mut [u8;n_cols]`, a mutable reference to the row array
* `pix` is `&mut u8`, a mutable reference to the pixel in the row.

Since pix is a reference, we need to dereference it in order to write to it. Also since it is a reference, this means that the value written
to it will actually fall into the correct slot in the row.


