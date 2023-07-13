# Breaking changes

## `IIDM`: Delete Merging View implementation

**TODO: explain the changes and add an example**

# Quality

## Deprecated methods clean-up

The following methods have been deleted:

* `AbstractScalable.listGenerators()`
* `BranchTripping.getBranchId()`
* `Bus.getTwoWindingTransformers()`
* `Bus.getTwoWindingTransformerStream()`
* `Bus.getThreeWindingTransformers()`
* `Bus.getThreeWindingTransformerStream()`
* `CgmesBoundary.addEquipmentAtNode()`
* `CgmesBoundary.equipmentAtNode()`
* `CgmesModel.terminalForEquipment()`
* `CgmesModel.ratioTapChangerForPowerTransformer()`
* `CgmesModel.phaseTapChangerForPowerTransformer()`
* `Identifiable.getName()`
* `Identifiable.getProperties()`
* `InMemoryCgmesModel.ratioTapChangerForPowerTransformer()`
* `InMemoryCgmesModel.phaseTapChangerForPowerTransformer()`
* `LimitViolationUtils.Branch.Overload checkTemporaryLimits()`
* `LimitViolationUtils.checkPermanentLimit()`
* `LoadFlowParameters.isSpecificCompatibility()`
* `LoadFlowParameters.isT2wtSplitShuntAdmittance()`
* `LoadFlowParameters.setSpecificCompatibility()`
* `LoadFlowParameters.setT2wtSplitShuntAdmittance()`
* `Networks.printBalanceSummary()`
* `NodBreakerVoltageLevel.getNodeCount()`
* `Scalable.listGenerators()`
* `Scalable.gen()`
* `StaticVarCompensator.getVoltageSetPoint()`
* `StaticVarCompensator.setVoltageSetPoint()`
* `StaticVarCompensator.getReactivePowerSetpoint()`
* `StaticVarCompensator.setReactivePowerSetPoint()`
* `StaticVarCompensatorAdder.setVoltageSetPoint()`
* `StaticVarCompensatorAdder.setReactivePowerSetPoint()`
* `ValidationUtil.checkActivePowerLimits()`
* `VoltageLevel.getNodeCount()`