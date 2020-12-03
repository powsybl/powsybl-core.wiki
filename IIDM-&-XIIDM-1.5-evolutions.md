# Changes and fixes

## Introduce concept of `Boundary` for `DanglingLine` and `TieLine` and delete `TieLine.HalfLine.xnodeP/Q`

We can now have the p, q, v and angle from the boundary side of `DanglingLine` and `TieLine` with the object `Boundary`. Node that `xnodeP` and `xnodeQ` of `TieLine.HalfLine` have been deprecated and are not serialized anymore.

```java
Boundary b1 = danglingLine.getBoundary();
double p = b1.getP(); // p of the boundary side of the dangling line

Boundary b2 = tieLine.getHalf1().getBoundary();
double p2 = b2.getP(); // p of the boundary side of the half1 of the tie line
```