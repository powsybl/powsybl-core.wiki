# ![Breaking Change](https://img.shields.io/badge/-Breaking%20Change-red.svg) Breaking changes for all users 

## IIDM
### IIDM 1.19
#### Adaptations for IIDM 1.19
Downstream projects should:

- Check in their versionable extensions' serializers/deserializers (classes extending `AbstractVersionableNetworkExtensionSerDe`) that a `SerDeVersion` value support the new version (1.19) (usually, at least a `SerDeVersion` has its `maxIidmVersionExcluded` attribute set to `null`);

- Upgrade the version in their XIIDM / JIIDM unit test files corresponding to the current version:
    - For ".xiidm" or ".xml" files: replace:
        - `xmlns:iidm="http://www.powsybl.org/schema/iidm/1_18"` with `xmlns:iidm="http://www.powsybl.org/schema/iidm/1_19"`;
        - `xmlns:iidm="http://www.powsybl.org/schema/iidm/equipment/1_18"` with `xmlns:iidm="http://www.powsybl.org/schema/iidm/equipment/1_19"`;

    - For ".json" or ".jiidm" files: replace `"version" : "1.18"` with `"version" : "1.19"`.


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

## UCTE
### Access to transformers' nominal power

This version changes the way the nominal power is stored in transformers. Unfortunately, `TwoWindingTransformer` doesn't define a `getNominalPower` method that we could modify.

A breaking change is indeed to be considered for all downstream applications that do _both_ of the following:
- Work on older serialized IIDM networks imported from UCTE sources and having nominal power stored in the `nomimalPower` transformer property.
- Use the nominal power of two-winding transformers, retrieving it with the property `nomimalPower` (sic).

Users retrieving the nominal power of a two-winding transformer imported from an UCTE source via its `nomimalPower` property shoud now retrieve it via the `twoWindingsTransformer.getRatedS()` method.


<br/>

# ![Custom IIDM Impl](https://img.shields.io/badge/Custom%20IIDM%20Impl-8A2BE2.svg) Notice for custom IIDM implementations maintainers


## IIDM

<br/>


# ![Deprecated](https://img.shields.io/badge/-Deprecated-blue.svg) Deprecated methods

## IIDM

