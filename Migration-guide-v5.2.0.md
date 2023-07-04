# Breaking changes

## XML serialization of network model

TODO

## IIDM Adders

TODO

## Scalable

We have introduced `ScalingParameters` to be used in the `scale` method. The parameters are the scaling convention (generator or load), a boolean that says if we have te reconnect a disconnected injection involves in a scalable, a boolean that says if the power constant must remain constant during scaling and another boolean to precise if the scale or proportional scalable should be iterative or not. If the iterative mode is activated, the residues due to scalable saturation is divided between the other scalable composing the proportional scalable.

## Security analysis API

The useless `identifiableType` from `IdentifierContingencyList` has been removed totally. 

## Short-circuit API



 
