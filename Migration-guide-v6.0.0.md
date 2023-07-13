# Breaking changes

## `IIDM`: Delete Merging View implementation

**TODO: explain the changes and add an example**

# Quality

## Deprecated methods clean-up

The following methods have been deleted:

**TODO: list the deleted methods**

* `CgmesBoundary.addEquipmentAtNode()`
* `CgmesBoundary.equipmentAtNode()`
* `CgmesModel.terminalForEquipment()`
* `CgmesModel.ratioTapChangerForPowerTransformer()`
* `CgmesModel.phaseTapChangerForPowerTransformer()`
* `InMemoryCgmesModel.ratioTapChangerForPowerTransformer()`
* `InMemoryCgmesModel.phaseTapChangerForPowerTransformer()`
* `Bus.getTwoWindingTransformers()`
* `Bus.getTwoWindingTransformerStream()`
* `Bus.getThreeWindingTransformers()`
* `Bus.getThreeWindingTransformerStream()`
* `Identifiable.getName()`
* `Identifiable.getProperties()`
* `StaticVarCompensator.getVoltageSetPoint()`
* `StaticVarCompensator.setVoltageSetPoint()`
* `StaticVarCompensator.getReactivePowerSetpoint()`
* `StaticVarCompensator.setReactivePowerSetPoint()`
* `StaticVarCompensatorAdder.setVoltageSetPoint()`
* `StaticVarCompensatorAdder.setReactivePowerSetPoint()`
* `ValidationUtil.checkActivePowerLimits()`
* `VoltageLevel.getNodeCount()`
* `LimitViolationUtils.Branch.Overload checkTemporaryLimits()`
* `LimitViolationUtils.checkPermanentLimit()`
* `Networks.printBalanceSummary()`
* `NodBreakerVoltageLevel.getNodeCount()`
* `AbstractScalable.listGenerators()`
* `Scalable.listGenerators()`
* `Scalable.gen()`
* `BranchTripping.getBranchId()`
* `LoadFlowParameters.isSpecificCompatibility()`
* `LoadFlowParameters.isT2wtSplitShuntAdmittance()`
* `LoadFlowParameters.setSpecificCompatibility()`
* `LoadFlowParameters.setT2wtSplitShuntAdmittance()`