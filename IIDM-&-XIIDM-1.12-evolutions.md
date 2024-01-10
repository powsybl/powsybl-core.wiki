# Features

## Ratio tap changers in reactive power control mode
Reactive power control mode was added to ratio tap changers:
- RTC `regulationMode` was introduced (with methods `getRegulationMode` / `setRegulationMode`). The possible values are `VOLTAGE` or `REACTIVE_POWER`;
- `targetV` becomes `regulationValue`(with methods `getRegulationValue` / `setRegulationValue`);
- Backward compatibility is ensured by keeping `getTargetV` and `setTargetV`, acting as shortcuts as follows:
  - `setTargetV` automatically switches mode to VOLTAGE (if new targetV is not NaN);
  - `getTargetV` returns NaN if mode is not VOLTAGE.


# Changes
TODO or delete