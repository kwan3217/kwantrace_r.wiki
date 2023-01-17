This phase focuses on project organization. According to the Rust book, we have:

* Path - A way of naming an item, such as a struct, function, or module
* Module - Control the organization, scope, and privacy of paths
* Crate - a tree of modules that produces a library or executable
* Package - a Cargo feature that facilitates building, testing, and sharing crates

I have re-ordered these from small to large. As of phase 2, I have the following tree of objects that I want to represent

* Vector trait
  * Position vector
  * Direction vector
* Matrix3x3
* HMatrix - Homogeneous Matrix, consisting of a Matrix3x3 "upper left" and Direction "translate"
* Transform trait - generate a HMatrix on demand from a set of transformation parameters
  * Translate
  * UniformScale
  * Scale
  * RotateX
  * RotateY
  * RotateZ
  * Vec<Box\<dyn Transform>> -- attach the Transform trait to a pre-existing struct

We will add the following traits and structs soon:

* Render trait - An object which can be rendered. It can transform a ray into local space, intersect a ray in local space, and calculate surface properties such as surface normal, color, etc.
  * Sphere
  * Plane
  * Other objects
* Camera trait - An object which can spawn rays. It can generate a ray in local space, transform it to world space.
  * Pinhole camera
* Light trait - an object which can cast shadows
  * Point light
* Scene - contains a list of Render objects, a list of lights, a camera
 
It seems like it makes sense for Vector, Position, Direction, Matrix3x3, HMatrix to be in a module together.

Eventually, all of this stuff will be in a library crate, and each scene will be a binary that uses this library. For now, it's still one kwantrace_r crate, with one binary and no libraries.