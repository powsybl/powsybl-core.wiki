# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## IIDM
### IIDM 1.19

### In-memory implementation

#### Reactive capability shape: renaming of the coefficients of the planes

| Before | After | Quantity |
|---|---|---|
| `alpha` / `getAlpha()` | `coeffU` / `getCoeffU()` | voltage U |
| `beta` / `getBeta()` | `coeffP` / `getCoeffP()` | active power P |
| `delta` / `getDelta()` | `coeffQ` / `getCoeffQ()` | reactive power Q |
| `gamma` / `getGamma()` | `rhs` / `getRhs()` | right hand side of the inequality |

These coefficients have no setter. They are given to `ReactiveCapabilityShapeAdder.addPlane` and to `ReactiveCapabilityShapePlane.lessOrEqual` / `greaterOrEqual`, whose parameters are renamed accordingly:

```java
// before
addPlane(double alpha, double beta, double delta, boolean isGreaterOrEqual, double gamma)
// after
addPlane(double coeffU, double coeffP, double coeffQ, boolean isGreaterOrEqual, double rhs)
```


<br/>

# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers


## IIDM

<br/>


# ![Deprecated](https://img.shields.io/badge/-Deprecated-blue.svg) Deprecated methods

## IIDM

