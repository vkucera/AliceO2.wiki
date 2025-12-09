# Report from Cppcheck

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `arrayIndexOutOfBounds`          | 2 |
| `bufferAccessOutOfBounds`        | 4 |
| `comparePointers`                | 4 |
| `containerOutOfBounds`           | 35 |
| `ctunullpointer`                 | 1 |
| `danglingLifetime`               | 2 |
| `danglingTempReference`          | 3 |
| `deallocuse`                     | 1 |
| `doubleFree`                     | 1 |
| `internalAstError`               | 11 |
| `invalidContainer`               | 2 |
| `leakReturnValNotUsed`           | 5 |
| `legacyUninitvar`                | 11 |
| `memleak`                        | 1 |
| `memleakOnRealloc`               | 3 |
| `mismatchAllocDealloc`           | 1 |
| `mismatchingContainerExpression` | 4 |
| `missingReturn`                  | 1 |
| `negativeIndex`                  | 1 |
| `nullPointer`                    | 9 |
| `preprocessorErrorDirective`     | 4 |
| `resourceLeak`                   | 1 |
| `sameIteratorExpression`         | 1 |
| `throwInNoexceptFunction`        | 4 |
| `uninitvar`                      | 26 |
| `wrongPrintfScanfArgNum`         | 3 |
| total                            | 141 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`Common`](#common)                         | 5 | 0.226 |
| [`DataFormats`](#dataformats)               | 9 | 0.177 |
| [`Detectors`](#detectors)                   | 80 | 0.139 |
| [`EventVisualisation`](#eventvisualisation) | 4 | 0.534 |
| [`Framework`](#framework)                   | 26 | 0.25 |
| [`GPU`](#gpu)                               | 7 | 0.0833 |
| [`Utilities`](#utilities)                   | 9 | 0.401 |
| [`macro`](#macro)                           | 1 | 0.235 |
| total                                       | 141 | 0.157 |

## Issues

### Common

#### `Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h`

```text
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:841:22: warning: Uninitialized variable: finalZ [uninitvar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:986:9: warning: Uninitialized variable: posX [uninitvar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:994:9: warning: Uninitialized variable: posY [uninitvar]
```

#### `Common/Utils/include/CommonUtils/RootSerializableKeyValueStore.h`

```text
Common/Utils/include/CommonUtils/RootSerializableKeyValueStore.h:46:7: error: Non-local variable 'bufferptr' will use pointer to local variable 'buffer'. [danglingLifetime]
Common/Utils/include/CommonUtils/RootSerializableKeyValueStore.h:68:7: error: Mismatching allocation and deallocation: SerializedInfo::bufferptr [mismatchAllocDealloc]
```

### DataFormats

#### `DataFormats/Detectors/Common/test/testCTFEntropyCoder.cxx`

```text
DataFormats/Detectors/Common/test/testCTFEntropyCoder.cxx:252:7: error: Exception thrown in function declared not to throw exceptions. [throwInNoexceptFunction]
DataFormats/Detectors/Common/test/testCTFEntropyCoder.cxx:272:7: error: Exception thrown in function declared not to throw exceptions. [throwInNoexceptFunction]
DataFormats/Detectors/Common/test/testCTFEntropyCoder.cxx:94:7: error: Exception thrown in function declared not to throw exceptions. [throwInNoexceptFunction]
```

#### `DataFormats/Detectors/HMPID/src/Cluster.cxx`

```text
DataFormats/Detectors/HMPID/src/Cluster.cxx:249:17: warning: Uninitialized variable: i [uninitvar]
```

#### `DataFormats/Headers/include/Headers/NameHeader.h`

```text
DataFormats/Headers/include/Headers/NameHeader.h:65:9: error: Array 'name[2147483648]' accessed at index -1, which is out of bounds. [negativeIndex]
```

#### `DataFormats/MemoryResources/test/test_observer_ptr.cxx`

```text
DataFormats/MemoryResources/test/test_observer_ptr.cxx:120:22: error: Comparing pointers that point to different objects [comparePointers]
DataFormats/MemoryResources/test/test_observer_ptr.cxx:121:22: error: Comparing pointers that point to different objects [comparePointers]
DataFormats/MemoryResources/test/test_observer_ptr.cxx:122:22: error: Comparing pointers that point to different objects [comparePointers]
DataFormats/MemoryResources/test/test_observer_ptr.cxx:123:22: error: Comparing pointers that point to different objects [comparePointers]
```

### Detectors

#### `Detectors/CTF/workflow/src/CTFReaderSpec.cxx`

```text
Detectors/CTF/workflow/src/CTFReaderSpec.cxx:573:23: error: Using reference to dangling temporary. [danglingTempReference]
```

#### `Detectors/DCS/include/DetectorsDCS/Clock.h`

```text
Detectors/DCS/include/DetectorsDCS/Clock.h:88:17: error: Buffer is accessed out of bounds: buffer [bufferAccessOutOfBounds]
Detectors/DCS/include/DetectorsDCS/Clock.h:105:17: error: Buffer is accessed out of bounds: buffer [bufferAccessOutOfBounds]
Detectors/DCS/include/DetectorsDCS/Clock.h:124:17: error: Buffer is accessed out of bounds: buffer [bufferAccessOutOfBounds]
```

#### `Detectors/DCS/include/DetectorsDCS/DataPointCompositeObject.h`

```text
Detectors/DCS/include/DetectorsDCS/DataPointCompositeObject.h:263:23: error: Buffer is accessed out of bounds: buffer [bufferAccessOutOfBounds]
```

#### `Detectors/GlobalTracking/src/MatchTOF.cxx`

```text
Detectors/GlobalTracking/src/MatchTOF.cxx:1276:30: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1278:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1322:61: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1333:34: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1334:19: error: Out of bounds access in expression 'trkLTInt[ibc]' because 'trkLTInt' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1359:32: error: Out of bounds access in expression 'trkLTInt[ibc]' because 'trkLTInt' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1372:28: error: Out of bounds access in expression 'trkLTInt[ibc]' because 'trkLTInt' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1374:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1375:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1376:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1377:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1378:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1379:19: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1380:19: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1381:19: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1383:17: error: Out of bounds access in expression 'Zshift[ibc]' because 'Zshift' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1385:32: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1403:17: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1403:58: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1404:17: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1404:58: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1405:17: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1405:58: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty and 'ibc' may be non-zero. [containerOutOfBounds]
```

#### `Detectors/GlobalTrackingWorkflow/study/src/TrackMCStudy.cxx`

```text
Detectors/GlobalTrackingWorkflow/study/src/TrackMCStudy.cxx:683:20: warning: Uninitialized variable: svID [uninitvar]
```

#### `Detectors/HMPID/workflow/src/ReadRawFileSpec.cxx`

```text
Detectors/HMPID/workflow/src/ReadRawFileSpec.cxx:108:5: error: Common realloc mistake: 'outBuffer' nulled but not freed upon failure [memleakOnRealloc]
```

#### `Detectors/ITSMFT/ITS/macros/test/CheckClusterShape.C`

```text
Detectors/ITSMFT/ITS/macros/test/CheckClusterShape.C:128:9: error: inconclusive: Using iterator to local container 'v' that may be invalid. [invalidContainer]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:2480:51: warning: Uninitialized variable: totNClusters [uninitvar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:2481:56: warning: Uninitialized variable: nDuplClusters [uninitvar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:2472:7: error: Uninitialized variable: totNClusters [legacyUninitvar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:2431:9: error: Uninitialized variable: nDuplClusters [legacyUninitvar]
```

#### `Detectors/ITSMFT/ITS/tracking/src/Tracker.cxx`

```text
Detectors/ITSMFT/ITS/tracking/src/Tracker.cxx:265:43: error: Out of bounds access in expression 'occurrences[0]' because 'occurrences' is empty. [containerOutOfBounds]
Detectors/ITSMFT/ITS/tracking/src/Tracker.cxx:305:45: error: Out of bounds access in expression 'occurrences[0]' because 'occurrences' is empty. [containerOutOfBounds]
```

#### `Detectors/ITSMFT/MFT/base/src/HalfSegmentation.cxx`

```text
Detectors/ITSMFT/MFT/base/src/HalfSegmentation.cxx:73:31: error: Dereferencing 'geomFile' after it is deallocated / released [deallocuse]
Detectors/ITSMFT/MFT/base/src/HalfSegmentation.cxx:84:10: error: Memory pointed to by 'geomFile' is freed twice. [doubleFree]
```

#### `Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C`

```text
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:458:61: error: Array 'ZoneLadderIDmin[4][10]' accessed at index ZoneLadderIDmin[4][*], which is out of bounds. [arrayIndexOutOfBounds]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:458:91: error: Array 'ZoneLadderIDmax[4][10]' accessed at index ZoneLadderIDmax[4][*], which is out of bounds. [arrayIndexOutOfBounds]
```

#### `Detectors/MUON/Common/src/subsysname.h`

```text
Detectors/MUON/Common/src/subsysname.h:24:2: error: #error "Must define one and only one of MUON_SUBSYSTEM_MCH or MUON_SUBSYSTEM_MID" [preprocessorErrorDirective]
```

#### `Detectors/MUON/MCH/Clustering/src/mathiesonFit.cxx`

```text
Detectors/MUON/MCH/Clustering/src/mathiesonFit.cxx:200:23: error: Uninitialized variable: sumNormalizedZ[0] [legacyUninitvar]
```

#### `Detectors/MUON/MCH/Clustering/src/poissonEM.cxx`

```text
Detectors/MUON/MCH/Clustering/src/poissonEM.cxx:399:7: warning: Uninitialized variable: qPixCut [uninitvar]
```

#### `Detectors/MUON/MCH/Contour/include/MCHContour/ContourCreator.inl`

```text
Detectors/MUON/MCH/Contour/include/MCHContour/ContourCreator.inl:239:20: warning: Iterators to containers from different expressions 'horizontals[i]' and 'verticals[i]' are used together. [mismatchingContainerExpression]
Detectors/MUON/MCH/Contour/include/MCHContour/ContourCreator.inl:267:9: warning: Iterators to containers from different expressions 'currentSegment' and 'startSegment' are used together. [mismatchingContainerExpression]
Detectors/MUON/MCH/Contour/include/MCHContour/ContourCreator.inl:288:13: warning: Iterators to containers from different expressions 'currentSegment' and 'all[i]' are used together. [mismatchingContainerExpression]
```

#### `Detectors/MUON/MCH/Contour/include/MCHContour/Edge.h`

```text
Detectors/MUON/MCH/Contour/include/MCHContour/Edge.h:175:10: warning: Iterators to containers from different expressions 'lhs' and 'rhs' are used together. [mismatchingContainerExpression]
```

#### `Detectors/MUON/MCH/Geometry/Transformer/src/ClusterTransformerSpec.cxx`

```text
Detectors/MUON/MCH/Geometry/Transformer/src/ClusterTransformerSpec.cxx:80:29: style: Same iterators expression are used for algorithm. [sameIteratorExpression]
```

#### `Detectors/MUON/MCH/Workflow/src/cru-page-reader-workflow.cxx`

```text
Detectors/MUON/MCH/Workflow/src/cru-page-reader-workflow.cxx:305:9: error: Common realloc mistake: 'outBuf' nulled but not freed upon failure [memleakOnRealloc]
Detectors/MUON/MCH/Workflow/src/cru-page-reader-workflow.cxx:552:7: error: Common realloc mistake: 'buf' nulled but not freed upon failure [memleakOnRealloc]
```

#### `Detectors/PHOS/workflow/src/EventBuilderSpec.cxx`

```text
Detectors/PHOS/workflow/src/EventBuilderSpec.cxx:86:26: error: Out of bounds access in expression 'subspecs[0]' because 'subspecs' is empty. [containerOutOfBounds]
Detectors/PHOS/workflow/src/EventBuilderSpec.cxx:87:26: error: Out of bounds access in expression 'subspecs[1]' because 'subspecs' is empty. [containerOutOfBounds]
Detectors/PHOS/workflow/src/EventBuilderSpec.cxx:88:29: error: Out of bounds access in expression 'subspecs[0]' because 'subspecs' is empty. [containerOutOfBounds]
```

#### `Detectors/Passive/src/Pipe.cxx`

```text
Detectors/Passive/src/Pipe.cxx:2931:25: error: Uninitialized variable: zlast [uninitvar]
Detectors/Passive/src/Pipe.cxx:2931:42: error: Uninitialized variable: rminlast [uninitvar]
Detectors/Passive/src/Pipe.cxx:2931:62: error: Uninitialized variable: rmaxlast [uninitvar]
```

#### `Detectors/Passive/src/PipeRun4.cxx`

```text
Detectors/Passive/src/PipeRun4.cxx:2790:25: error: Uninitialized variable: zlast [uninitvar]
Detectors/Passive/src/PipeRun4.cxx:2790:42: error: Uninitialized variable: rminlast [uninitvar]
Detectors/Passive/src/PipeRun4.cxx:2790:62: error: Uninitialized variable: rmaxlast [uninitvar]
```

#### `Detectors/TOF/reconstruction/src/Encoder.cxx`

```text
Detectors/TOF/reconstruction/src/Encoder.cxx:396:12: warning: Uninitialized variable: bcFirstWin [uninitvar]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFDigitWriterSplitterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFDigitWriterSplitterSpec.h:84:5: error: Non-local variable 'mPHeader' will use pointer to local variable 'header'. [danglingLifetime]
```

#### `Detectors/TPC/base/src/ModelGEM.cxx`

```text
Detectors/TPC/base/src/ModelGEM.cxx:136:15: error: Out of bounds access in 'NumElectrons[NumOfGEMs]', if 'NumElectrons' size is 4 and 'NumOfGEMs' is 4 [containerOutOfBounds]
Detectors/TPC/base/src/ModelGEM.cxx:151:37: error: Out of bounds access in 'NumElectrons[NumOfGEMs]', if 'NumElectrons' size is 4 and 'NumOfGEMs' is 4 [containerOutOfBounds]
```

#### `Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h`

```text
Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h:147:78: warning: Either the condition 'mEvents.size()==0' is redundant or expression 'mEvents.begin()' cause access out of bounds. [containerOutOfBounds]
```

#### `Detectors/TPC/simworkflow/src/ChunkedDigitPublisher.cxx`

```text
Detectors/TPC/simworkflow/src/ChunkedDigitPublisher.cxx:200:19: warning: Possible null pointer dereference: chunk [nullPointer]
```

#### `Detectors/TRD/macros/CheckNoiseRun.C`

```text
Detectors/TRD/macros/CheckNoiseRun.C:466:3: error: Return value of allocation function 'MakeRunSummary' is not stored. [leakReturnValNotUsed]
Detectors/TRD/macros/CheckNoiseRun.C:471:7: error: Return value of allocation function 'MakeClassSummary' is not stored. [leakReturnValNotUsed]
Detectors/TRD/macros/CheckNoiseRun.C:473:5: error: Return value of allocation function 'MakeClassSummary' is not stored. [leakReturnValNotUsed]
Detectors/TRD/macros/CheckNoiseRun.C:474:5: error: Return value of allocation function 'MakeClassSummary' is not stored. [leakReturnValNotUsed]
Detectors/TRD/macros/CheckNoiseRun.C:475:5: error: Return value of allocation function 'MakeClassSummary' is not stored. [leakReturnValNotUsed]
```

#### `Detectors/Upgrades/ALICE3/TRK/simulation/src/TRKLayer.cxx`

```text
Detectors/Upgrades/ALICE3/TRK/simulation/src/TRKLayer.cxx:260:10: error: Uninitialized variable: halfStaveVol [legacyUninitvar]
```

#### `Detectors/Upgrades/ALICE3/macros/plotHits.C`

```text
Detectors/Upgrades/ALICE3/macros/plotHits.C:58:3: warning: Possible null pointer dereference: tf3Tree [nullPointer]
```

#### `Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h`

```text
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:841:22: warning: Uninitialized variable: finalZ [uninitvar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:986:9: warning: Uninitialized variable: posX [uninitvar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:994:9: warning: Uninitialized variable: posY [uninitvar]
```

#### `Detectors/ZDC/calib/src/NoiseCalibEPN.cxx`

```text
Detectors/ZDC/calib/src/NoiseCalibEPN.cxx:202:11: error: printf format string requires 11 parameters but only 9 are given. [wrongPrintfScanfArgNum]
```

#### `Detectors/ZDC/reconstruction/src/DigiReco.cxx`

```text
Detectors/ZDC/reconstruction/src/DigiReco.cxx:2025:35: error: Using iterator to local container 'tdc' that may be invalid. [invalidContainer]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:1244:11: error: printf format string requires 19 parameters but only 11 are given. [wrongPrintfScanfArgNum]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:1359:11: error: printf format string requires 19 parameters but only 11 are given. [wrongPrintfScanfArgNum]
```

### EventVisualisation

#### `EventVisualisation/DataConverter/src/converter.cxx`

```text
EventVisualisation/DataConverter/src/converter.cxx:164:77: error: Uninitialized variable: port [uninitvar]
EventVisualisation/DataConverter/src/converter.cxx:164:250: error: Uninitialized variable: limit [uninitvar]
EventVisualisation/DataConverter/src/converter.cxx:164:334: error: Uninitialized variable: folderMode [uninitvar]
EventVisualisation/DataConverter/src/converter.cxx:164:421: error: Uninitialized variable: continuousMode [uninitvar]
```

### Framework

#### `Framework/AODMerger/src/aodMerger.cxx`

```text
Framework/AODMerger/src/aodMerger.cxx:425:5: warning: Possible null pointer dereference: outputDir [nullPointer]
```

#### `Framework/AnalysisSupport/src/RNTuplePlugin.cxx`

```text
Framework/AnalysisSupport/src/RNTuplePlugin.cxx:747:29: error: Out of bounds access in expression 'offsets[readEntries+readLast]' because 'offsets' is empty and 'readEntries+readLast' may be non-zero. [containerOutOfBounds]
Framework/AnalysisSupport/src/RNTuplePlugin.cxx:747:63: error: Out of bounds access in expression 'offsets[readEntries]' because 'offsets' is empty and 'readEntries' may be non-zero. [containerOutOfBounds]
```

#### `Framework/Core/include/Framework/ASoA.h`

```text
Framework/Core/include/Framework/ASoA.h:1729:1: error: Found an exit path from function with non-void return type that has missing return statement [missingReturn]
```

#### `Framework/Core/src/DPLWebSocket.cxx`

```text
Framework/Core/src/DPLWebSocket.cxx:559:9: error: Uninitialized variable: context [legacyUninitvar]
Framework/Core/src/DPLWebSocket.cxx:572:9: error: Uninitialized variable: context [legacyUninitvar]
```

#### `Framework/Core/src/DataDescriptorQueryBuilder.cxx`

```text
Framework/Core/src/DataDescriptorQueryBuilder.cxx:130:13: error: Uninitialized variable: currentNumber [uninitvar]
```

#### `Framework/Core/src/DataProcessingDevice.cxx`

```text
Framework/Core/src/DataProcessingDevice.cxx:2282:21: error: Uninitialized variable: pi [legacyUninitvar]
```

#### `Framework/Core/src/WSDriverClient.cxx`

```text
Framework/Core/src/WSDriverClient.cxx:260:9: error: Uninitialized variable: context [legacyUninitvar]
```

#### `Framework/Core/test/test_Parallel.cxx`

```text
Framework/Core/test/test_Parallel.cxx:87:66: error: Syntax error. Unexpected tokens in initializer. [internalAstError]
```

#### `Framework/Core/test/test_Task.cxx`

```text
Framework/Core/test/test_Task.cxx:37:5: error: Using reference to dangling temporary. [danglingTempReference]
Framework/Core/test/test_Task.cxx:38:59: error: Using reference to dangling temporary. [danglingTempReference]
```

#### `Framework/Core/test/test_TimePipeline.cxx`

```text
Framework/Core/test/test_TimePipeline.cxx:60:68: error: Syntax error. Unexpected tokens in initializer. [internalAstError]
```

#### `Framework/Core/test/test_WorkflowHelpers.cxx`

```text
Framework/Core/test/test_WorkflowHelpers.cxx:73:59: error: Out of bounds access in expression 'edges0[0]' because 'edges0' is empty. [containerOutOfBounds]
Framework/Core/test/test_WorkflowHelpers.cxx:74:59: error: Out of bounds access in expression 'edges0[0]' because 'edges0' is empty. [containerOutOfBounds]
```

#### `Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx`

```text
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:630:42: error: Null pointer dereference: bazelShardIndex [nullPointer]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:637:42: error: Null pointer dereference: bazelShardTotal [nullPointer]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:789:41: error: Null pointer dereference: bazelOutputFile [nullPointer]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:630:42: error: Null pointer dereference [nullPointer]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:637:42: error: Null pointer dereference [nullPointer]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:4621:30: error: Null pointer dereference: input [ctunullpointer]
```

#### `Framework/Foundation/include/Framework/Pack.h`

```text
Framework/Foundation/include/Framework/Pack.h:108:29: error: Syntax Error: AST broken, binary operator '>' doesn't have two operands. [internalAstError]
```

#### `Framework/Foundation/src/BacktraceHelpers.cxx`

```text
Framework/Foundation/src/BacktraceHelpers.cxx:104:111: error: Uninitialized variable: exe [uninitvar]
```

#### `Framework/Foundation/src/o2Log.cxx`

```text
Framework/Foundation/src/o2Log.cxx:50:5: error: Memory leak: ptxt [memleak]
Framework/Foundation/src/o2Log.cxx:121:18: warning: Uninitialized variable: addr [uninitvar]
```

#### `Framework/Foundation/test/test_CompilerBuiltins.cxx`

```text
Framework/Foundation/test/test_CompilerBuiltins.cxx:33:20: error: Uninitialized variable: b[i] [legacyUninitvar]
```

### GPU

#### `GPU/Common/GPUCommonMath.h`

```text
GPU/Common/GPUCommonMath.h:300:0: error: failed to expand 'GPUCA_DETERMINISTIC_CODE', it is invalid to use a preprocessor directive as macro parameter [preprocessorErrorDirective]
```

#### `GPU/GPUTracking/DataCompression/standalone-cluster-dump-entropy-analysed.cxx`

```text
GPU/GPUTracking/DataCompression/standalone-cluster-dump-entropy-analysed.cxx:269:5: error: Resource leak: fp [resourceLeak]
```

#### `GPU/GPUTracking/Definitions/GPUDefConstantsAndSettings.h`

```text
GPU/GPUTracking/Definitions/GPUDefConstantsAndSettings.h:26:4: error: #error You are using the CA GPU tracking without defining the build type (O2/Standalone). If you are running an O2 ROOT macro, please include GPUO2ExternalUser.h first! [preprocessorErrorDirective]
```

#### `GPU/GPUTracking/Standalone/tools/dumpGPUDefParam.C`

```text
GPU/GPUTracking/Standalone/tools/dumpGPUDefParam.C:25:0: error: No header in #include [preprocessorErrorDirective]
```

#### `GPU/GPUTracking/display/3rdparty/HandMadeMath.h`

```text
GPU/GPUTracking/display/3rdparty/HandMadeMath.h:562:3: error: Uninitialized variable: Result [uninitvar]
```

#### `GPU/TPCFastTransformation/BandMatrixSolver.h`

```text
GPU/TPCFastTransformation/BandMatrixSolver.h:127:17: error: Uninitialized variable: m [legacyUninitvar]
GPU/TPCFastTransformation/BandMatrixSolver.h:147:17: error: Uninitialized variable: m [legacyUninitvar]
```

### Utilities

#### `Utilities/DataSampling/test/dataSamplingBenchmark.cxx`

```text
Utilities/DataSampling/test/dataSamplingBenchmark.cxx:98:62: error: Syntax error. Unexpected tokens in initializer. [internalAstError]
```

#### `Utilities/DataSampling/test/dataSamplingParallel.cxx`

```text
Utilities/DataSampling/test/dataSamplingParallel.cxx:108:66: error: Syntax error. Unexpected tokens in initializer. [internalAstError]
```

#### `Utilities/DataSampling/test/dataSamplingPodAndRoot.cxx`

```text
Utilities/DataSampling/test/dataSamplingPodAndRoot.cxx:97:66: error: Syntax error. Unexpected tokens in initializer. [internalAstError]
```

#### `Utilities/DataSampling/test/dataSamplingTimePipeline.cxx`

```text
Utilities/DataSampling/test/dataSamplingTimePipeline.cxx:95:67: error: Syntax error. Unexpected tokens in initializer. [internalAstError]
```

#### `Utilities/Mergers/test/emptyLoopBenchmark.cxx`

```text
Utilities/Mergers/test/emptyLoopBenchmark.cxx:71:71: error: Syntax error. Unexpected tokens in initializer. [internalAstError]
```

#### `Utilities/Mergers/test/mergersBenchmarkTopology.cxx`

```text
Utilities/Mergers/test/mergersBenchmarkTopology.cxx:84:51: error: Syntax error. Unexpected tokens in initializer. [internalAstError]
```

#### `Utilities/Mergers/test/multinodeBenchmarkMergers.cxx`

```text
Utilities/Mergers/test/multinodeBenchmarkMergers.cxx:111:91: error: Syntax error. Unexpected tokens in initializer. [internalAstError]
```

#### `Utilities/Mergers/test/multinodeBenchmarkProducers.cxx`

```text
Utilities/Mergers/test/multinodeBenchmarkProducers.cxx:61:61: error: Syntax error. Unexpected tokens in initializer. [internalAstError]
```

#### `Utilities/rANS/test/test_ransSerialize.cxx`

```text
Utilities/rANS/test/test_ransSerialize.cxx:157:7: error: Exception thrown in function declared not to throw exceptions. [throwInNoexceptFunction]
```

### macro

#### `macro/readITSDigits.C`

```text
macro/readITSDigits.C:71:5: warning: Possible null pointer dereference: labelROOTbuffer [nullPointer]
```
