# GeoElements
GeoElement is a **IComponentData** struct that contains the following:
* int **ElementId**
  * This is the element id assigned to that element by GGB.
* DateTime **Updated**
  * This is the last time that the element was sent updated information from GGB.
* NativeString64 **ElementName**
  * This is the name assigned to that element by GGB.
  * Max 30 Characters.
* int4 **Deps**
  * This is a list of up to 4 of the ids of the dependent objects. For example, a line would have `deps[0]` and `deps[1]` be populated with the id's of the two points used to define the line.
  * These dependencies will have differing meanings based on the type of element it is within GGB.
* float3 **F0**
  * This would be a float3 used to define the element. This could be a normal direction or a position value.

# Element Types Implemented
* Point
  * defined by the position which is mapped to `F0`
* Line
  * defined by two points which are identified in `Deps[0]` and `Deps[1]`.
* Plane
  * A) defined by three points: `Deps[0]`, `Deps[1]`, and `Deps[2]`.
  * B) defined by a point, `Deps[0]`, and a normal direction stored in `F0`.
* Sphere
  * defined by two points `Deps[0]`, the center point, and `Deps[1]`, the edge point.
* Circle
  * defined by two points `Deps[0]`,the center point, and `Deps[1]`, the edge point, and a normal direction stored in `F0`