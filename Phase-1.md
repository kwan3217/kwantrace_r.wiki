Since we are learning Rust, we will use the most basic data types to begin
with, lots of bare functions, and in general simple stuff. We will not be
implementing a full ray-tracer in phase 1. To begin with, we will however
implement the intersection between a ray and a sphere.

## `main.rs`
We aren't going to use any fancy modules, etc. We aren't going to define
our own linear algebra stuff. It looks like there are two competing linear
algebra packages which are suitable for us:

* `ndarray`, a library which attempts to fill the same space as Numpy in Python.
     This tends to deal with large multi-dimensional matrices. It doesn't have 
     any special handling for small cases like 3-or-4-element vectors, 3x3 or
     4x4 matrices, etc. It uses the same code for these as it would use for
     a 5-dimensional tensor with a million elements.
* `cgmath`, a library which is designed for *computer graphics* math. This
     is advertised as being optimized towards the use case of small matrices
     and vectors.
* The third option is to roll our own. I started to do that with `vector.rs`,
     `matrix.rs`, and `hmatrix.rs` but I don't know enough about new Rust
     concepts to feel like I could do a good job at designing the library
     using the native Rust concepts.

We will use `ndarray` first, because I found it first, and because it appears
to still be actively developed.

One notable thing about `ndarray` is that vectors are really 1-dimensional
arrays, neither row nor column vectors. It almost never really matters, and
when it does, it is almost always clear from context which is a row and which
is a column. This is handled in `ndarray` in the `dot()` function, which
calculates the dot product of two vectors, the matrix product of two compatible
matrices, the matrix product of a matrix and column vector, and the matrix product
of a row vector and matrix. In all cases, the vector is treated as having a
single index, never something like `[0,i]` or `[i,0]` where the vector is treated
as a matrix with a single row or column.

### `ray_sphere()`
The actual math is really straightforward. As with any ray-tracing math,
we are trying to find the ray parameter value where the ray hits any particular
primitive. 

* $\vec{r}(t)=\vec{r}_0+\vec{v}t$ Ray parametric equation
* $\left|\vec{r}(t)\right|=1$ Definition of sphere

The algebra is in the code comments for `ray_sphere()`. 

The Rust parts are where things get interesting. We calculate
the intersection, and return an `Option<f64>` which is `None` if the ray
doesn't hit the sphere, and `Some(closest valid t)` if it does.

Just by looking through the `ndarray` section of the Rust cookbook,
it looks like we should use `ArrayView` to pass the initial point and
direction of the ray. I would have guessed a non-mutable borrow of
the actual array. Instead, we create the ray vectors elsewhere using
the `array![]` macro and pass `ArrayView`s by calling the `.view()`
method on the vectors. ArrayView is some kind of type alias that is
doing something complicated.

### Ray generation
We set up another `ndarray` for the pixel results. We use `usize`
constants for the size of the image, which sets the array size
and loop limits for iterating over each pixel. We construct the
result array with `zeros()`.

For the test case, we are going to generate a bunch of parallel rays.
The difference for each pixel will be the initial point, simulating
an orthographic camera. Therefore we create `v` once using the 
`array![]` macro, and create `r0` once for each pixel. We use two
nested loops, using the Rust idiom for fixed-count iteration.
Inside the inner loop, we calculate the initial ray point from
the row and column indices, and do the ray-sphere intersect check.
We use the Rust `match` statement to distinguish between the case
of no intersection and intersection, and to extract the actual value
from Some when appropriate. When there is an intersection, we scale
the returned ray parameter by an appropriate amount, convert to `u8`,
and then store the result in the result array. When there is no
intersection, we do nothing, which leaves the result pixel at 0.

### File Output
File access is done normally. We use `print` methods to print strings
to the file, as needed for a NetPBM header, and then we use `write`
methods to write the array out one pixel at a time.

## Next Steps
We need to impose some structure on this, if we are going to have
more than a couple of primitives. Eventually there is going to have
to be some code and data describing each kind of primitive, and a
way to check the ray intersection against a bunch of different primitives.

To gain experience with doing structs and traits, I will implement the Ray
type as a struct, implement vectors myself, and add a Position and Direction trait.
I am doing this because it will be simpler than doing different primitives
as structs and traits.

See you in [[Phase 2]]!

