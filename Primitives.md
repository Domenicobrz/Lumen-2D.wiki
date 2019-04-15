Currently Lumen-2D supports two types of primitives: Edges and Circles

### Edge
```javascript
import  { Edge }  from  "./geometry/Edge.js";

...

let edge = new Edge(x1, y1, x2, y2,   
                    nx, /* normal of the line -- optional */,
                    ny, /* normal of the line -- optional */,
                    blur /* used for DOF effects -- optional, 
                            beware high values of this parameter are very costly */ );
```
### Circle
```javascript
import  { Circle }  from  "./geometry/Circle.js";

...

let circle = new Circle(x1, y1, /* center of the circle */
                        radius, /* length of its radius */ 
                        blur /* used for DOF effects -- optional, 
                                beware high values of this parameter are very costly */ );
```

---
The additional `blur` parameter is used to recreate blur like effects by randomly translating the primitive inside a circle whose radius depends on the value of `blur`

Please note that this effectively "expands" the AABB of the primitive which means that high values of the blur parameter may totally defeat the purpose of having a BVH structure to accellerate ray-primitive intersections, if you need to create strong DOF-like effects it's highly recommended to exploit the motion blur parameter of the `createScene` function