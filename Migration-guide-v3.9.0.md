# Sensitivity Analysis API has changed

`ContingenciesProvider` usage was replaced by `List<Contingency>` in the PR #1553.

Several methods of the Sensitivity Analysis interface have been changed. You must change your code to use the new API, and avoid compilation issue. 
Respectively use:
```
CompletableFuture<SensitivityAnalysisResult> run(Network network,
                                                 String workingStateId,
                                                 SensitivityFactorsProvider factorsProvider,
                                                 List<Contingency> contingencies,
                                                 SensitivityAnalysisParameters parameters,
                                                 ComputationManager computationManager);
```
instead of
```
CompletableFuture<SensitivityAnalysisResult> run(Network network,
                                                 String workingStateId,
                                                 SensitivityFactorsProvider factorsProvider,
                                                 ContingenciesProvider contingenciesProvider,
                                                 SensitivityAnalysisParameters parameters,
                                                 ComputationManager computationManager);
```

If you were using `EmptyContingenciesProvider`, you can use `Collections.emptyList()` instead
