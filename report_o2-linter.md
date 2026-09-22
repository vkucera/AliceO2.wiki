# Report from O2 linter

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `using-directive` | 205 |
| total             | 205 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`DataFormats`](#dataformats) | 2 | 0.0391 |
| [`Detectors`](#detectors)     | 197 | 0.314 |
| [`Framework`](#framework)     | 2 | 0.0184 |
| [`GPU`](#gpu)                 | 3 | 0.035 |
| [`Steer`](#steer)             | 1 | 0.122 |
| total                         | 205 | 0.214 |

## Issues

### DataFormats

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/DCS.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/DCS.h:35: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `DataFormats/MemoryResources/include/MemoryResources/MemoryResources.h`

```text
DataFormats/MemoryResources/include/MemoryResources/MemoryResources.h:50: error: Do not put using directives at global scope in headers. [using-directive]
```

### Detectors

#### `Detectors/AOD/include/AODProducerWorkflow/AODMcProducerWorkflowSpec.h`

```text
Detectors/AOD/include/AODProducerWorkflow/AODMcProducerWorkflowSpec.h:30: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/AOD/include/AODProducerWorkflow/AODProducerWorkflowSpec.h`

```text
Detectors/AOD/include/AODProducerWorkflow/AODProducerWorkflowSpec.h:44: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/Align/Workflow/include/AlignmentWorkflow/BarrelAlignmentSpec.h`

```text
Detectors/Align/Workflow/include/AlignmentWorkflow/BarrelAlignmentSpec.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVBadMapCalibDevice.h`

```text
Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVBadMapCalibDevice.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVGainCalibDevice.h`

```text
Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVGainCalibDevice.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVPedestalCalibDevice.h`

```text
Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVPedestalCalibDevice.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/CPV/calib/testWorkflow/GainCalibratorSpec.h`

```text
Detectors/CPV/calib/testWorkflow/GainCalibratorSpec.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/CPV/calib/testWorkflow/NoiseCalibratorSpec.h`

```text
Detectors/CPV/calib/testWorkflow/NoiseCalibratorSpec.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/CPV/calib/testWorkflow/PedestalCalibratorSpec.h`

```text
Detectors/CPV/calib/testWorkflow/PedestalCalibratorSpec.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/CTP/workflowIO/include/CTPWorkflowIO/DigitWriterSpec.h`

```text
Detectors/CTP/workflowIO/include/CTPWorkflowIO/DigitWriterSpec.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/CTP/workflowScalers/include/CTPWorkflowScalers/RunManager.h`

```text
Detectors/CTP/workflowScalers/include/CTPWorkflowScalers/RunManager.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/Calibration/workflow/include/DetectorsCalibrationWorkflow/MeanVertexCalibratorSpec.h`

```text
Detectors/Calibration/workflow/include/DetectorsCalibrationWorkflow/MeanVertexCalibratorSpec.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/DCS/testWorkflow/src/DCSConsumerSpec.h`

```text
Detectors/DCS/testWorkflow/src/DCSConsumerSpec.h:29: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/EMCAL/calibration/testWorkflow/EMCALChannelCalibratorSpec.h`

```text
Detectors/EMCAL/calibration/testWorkflow/EMCALChannelCalibratorSpec.h:44: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/EMCAL/workflow/include/EMCALWorkflow/EMCALDCSDataProcessorSpec.h`

```text
Detectors/EMCAL/workflow/include/EMCALWorkflow/EMCALDCSDataProcessorSpec.h:40: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/EMCAL/workflow/include/EMCALWorkflow/EMCALDCSDataProcessorSpec.h:50: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FDD/workflow/include/FDDWorkflow/DigitReaderSpec.h`

```text
Detectors/FIT/FDD/workflow/include/FDDWorkflow/DigitReaderSpec.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FDD/workflow/include/FDDWorkflow/RecPointReaderSpec.h`

```text
Detectors/FIT/FDD/workflow/include/FDDWorkflow/RecPointReaderSpec.h:24: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FDD/workflow/include/FDDWorkflow/RecPointWriterSpec.h`

```text
Detectors/FIT/FDD/workflow/include/FDDWorkflow/RecPointWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FDD/workflow/include/FDDWorkflow/ReconstructorSpec.h`

```text
Detectors/FIT/FDD/workflow/include/FDDWorkflow/ReconstructorSpec.h:24: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/FT0DataDecoderDPLSpec.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/FT0DataDecoderDPLSpec.h:42: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/FT0DigitWriterSpec.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/FT0DigitWriterSpec.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/RecPointReaderSpec.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecPointReaderSpec.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/RecPointWriterSpec.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecPointWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h:39: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/ReconstructionSpec.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/ReconstructionSpec.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FV0/workflow/include/FV0Workflow/FV0DigitWriterSpec.h`

```text
Detectors/FIT/FV0/workflow/include/FV0Workflow/FV0DigitWriterSpec.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FV0/workflow/include/FV0Workflow/RecPointReaderSpec.h`

```text
Detectors/FIT/FV0/workflow/include/FV0Workflow/RecPointReaderSpec.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FV0/workflow/include/FV0Workflow/RecPointWriterSpec.h`

```text
Detectors/FIT/FV0/workflow/include/FV0Workflow/RecPointWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/FV0/workflow/include/FV0Workflow/ReconstructionSpec.h`

```text
Detectors/FIT/FV0/workflow/include/FV0Workflow/ReconstructionSpec.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/common/dcsmonitoring/include/FITDCSMonitoring/FITDCSConfigProcessorSpec.h`

```text
Detectors/FIT/common/dcsmonitoring/include/FITDCSMonitoring/FITDCSConfigProcessorSpec.h:33: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/workflow/include/FITWorkflow/FITDataReaderDPLSpec.h`

```text
Detectors/FIT/workflow/include/FITWorkflow/FITDataReaderDPLSpec.h:36: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/workflow/include/FITWorkflow/FITDigitWriterSpec.h`

```text
Detectors/FIT/workflow/include/FITWorkflow/FITDigitWriterSpec.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/workflow/include/FITWorkflow/FITIntegrateClusterReaderSpec.h`

```text
Detectors/FIT/workflow/include/FITWorkflow/FITIntegrateClusterReaderSpec.h:29: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/workflow/include/FITWorkflow/FITIntegrateClusterSpec.h`

```text
Detectors/FIT/workflow/include/FITWorkflow/FITIntegrateClusterSpec.h:23: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/workflow/include/FITWorkflow/FITIntegrateClusterWriterSpec.h`

```text
Detectors/FIT/workflow/include/FITWorkflow/FITIntegrateClusterWriterSpec.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/FIT/workflow/include/FITWorkflow/FITMergeIntegrateClusterSpec.h`

```text
Detectors/FIT/workflow/include/FITWorkflow/FITMergeIntegrateClusterSpec.h:27: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/Filtering/src/FilteredTFWriterSpec.h`

```text
Detectors/Filtering/src/FilteredTFWriterSpec.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/Filtering/src/FilteringSpec.h`

```text
Detectors/Filtering/src/FilteringSpec.h:52: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GRP/workflows/include/GRPWorkflows/GRPDCSDPsSpec.h`

```text
Detectors/GRP/workflows/include/GRPWorkflows/GRPDCSDPsSpec.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GRP/workflows/include/GRPWorkflows/GRPLHCIFfileSpec.h`

```text
Detectors/GRP/workflows/include/GRPWorkflows/GRPLHCIFfileSpec.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/helpers/include/GlobalTrackingWorkflowHelpers/NoInpDummyOutSpec.h`

```text
Detectors/GlobalTrackingWorkflow/helpers/include/GlobalTrackingWorkflowHelpers/NoInpDummyOutSpec.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/CosmicsMatchingSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/CosmicsMatchingSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/GlobalFwdMatchingAssessmentSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/GlobalFwdMatchingAssessmentSpec.h:23: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/GlobalFwdMatchingSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/GlobalFwdMatchingSpec.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/GlobalFwdTrackWriterSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/GlobalFwdTrackWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/HMPMatcherSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/HMPMatcherSpec.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/MatchedMFTMCHWriterSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/MatchedMFTMCHWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TOFEventTimeChecker.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TOFEventTimeChecker.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TOFMatchChecker.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TOFMatchChecker.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TOFMatcherSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TOFMatcherSpec.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TPCITSMatchingSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TPCITSMatchingSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TrackCosmicsWriterSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TrackCosmicsWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TrackWriterTPCITSSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/TrackWriterTPCITSSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/qc/include/GlobalTrackingWorkflowQC/ITSTPCMatchingQCSpec.h`

```text
Detectors/GlobalTrackingWorkflow/qc/include/GlobalTrackingWorkflowQC/ITSTPCMatchingQCSpec.h:23: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/GlobalFwdTrackReaderSpec.h`

```text
Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/GlobalFwdTrackReaderSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/MatchedMCHMIDReaderSpec.h`

```text
Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/MatchedMCHMIDReaderSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/MatchedMFTMCHReaderSpec.h`

```text
Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/MatchedMFTMCHReaderSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/TrackCosmicsReaderSpec.h`

```text
Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/TrackCosmicsReaderSpec.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/TrackTPCITSReaderSpec.h`

```text
Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/TrackTPCITSReaderSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCInterpolationSpec.h`

```text
Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCInterpolationSpec.h:27: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCResidualAggregatorSpec.h`

```text
Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCResidualAggregatorSpec.h:33: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCResidualReaderSpec.h`

```text
Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCResidualReaderSpec.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h`

```text
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:51: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/HMPID/calibration/testWorkflow/HMPIDDCSDataProcessorSpec.h`

```text
Detectors/HMPID/calibration/testWorkflow/HMPIDDCSDataProcessorSpec.h:44: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/HMPID/calibration/testWorkflow/HMPIDDCSDataProcessorSpec.h:49: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/HMPID/reconstruction/include/HMPIDReconstruction/HmpidDecoder.h`

```text
Detectors/HMPID/reconstruction/include/HMPIDReconstruction/HmpidDecoder.h:45: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/HMPID/reconstruction/include/HMPIDReconstruction/HmpidDecoder2.h`

```text
Detectors/HMPID/reconstruction/include/HMPIDReconstruction/HmpidDecoder2.h:51: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/HMPID/simulation/include/HMPIDSimulation/HmpidCoder2.h`

```text
Detectors/HMPID/simulation/include/HMPIDSimulation/HmpidCoder2.h:49: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/HMPMatchedWriterSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/HMPMatchedWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataGetter.h`

```text
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataGetter.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h`

```text
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:51: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/ITS/calibration/include/ITSCalibration/NoiseCalibratorSpec.h`

```text
Detectors/ITSMFT/ITS/calibration/include/ITSCalibration/NoiseCalibratorSpec.h:33: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSAdaposParserSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSAdaposParserSpec.h:43: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSAdaposParserSpec.h:44: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSGeneratorSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSGeneratorSpec.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSParserSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSParserSpec.h:68: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSParserSpec.h:69: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdAggregatorSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdAggregatorSpec.h:39: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdAggregatorSpec.h:40: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdCalibratorSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdCalibratorSpec.h:57: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdCalibratorSpec.h:58: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/MFT/calibration/include/MFTCalibration/NoiseCalibratorSpec.h`

```text
Detectors/ITSMFT/MFT/calibration/include/MFTCalibration/NoiseCalibratorSpec.h:33: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/MFT/condition/include/MFTCondition/DCSConfigReader.h`

```text
Detectors/ITSMFT/MFT/condition/include/MFTCondition/DCSConfigReader.h:30: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/MFT/condition/testWorkflow/MFTDCSConfigProcessorSpec.h`

```text
Detectors/ITSMFT/MFT/condition/testWorkflow/MFTDCSConfigProcessorSpec.h:34: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/MFT/condition/testWorkflow/MFTDCSDataProcessorSpec.h`

```text
Detectors/ITSMFT/MFT/condition/testWorkflow/MFTDCSDataProcessorSpec.h:38: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/ITSMFT/MFT/condition/testWorkflow/MFTDCSDataProcessorSpec.h:48: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/MFT/tracking/include/MFTTracking/TrackerConfig.h`

```text
Detectors/ITSMFT/MFT/tracking/include/MFTTracking/TrackerConfig.h:28: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/MFTAssessmentSpec.h`

```text
Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/MFTAssessmentSpec.h:23: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/TracksToRecordsSpec.h`

```text
Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/TracksToRecordsSpec.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/ClusterReaderSpec.h`

```text
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/ClusterReaderSpec.h:32: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/ClustererSpec.h`

```text
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/ClustererSpec.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DeadMapBuilderSpec.h`

```text
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DeadMapBuilderSpec.h:60: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DeadMapBuilderSpec.h:61: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DigitReaderSpec.h`

```text
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DigitReaderSpec.h:34: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/STFDecoderSpec.h`

```text
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/STFDecoderSpec.h:31: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/MUON/MCH/Raw/Decoder/src/BareGBTDecoder.h`

```text
Detectors/MUON/MCH/Raw/Decoder/src/BareGBTDecoder.h:82: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/MUON/MCH/Raw/Decoder/src/UserLogicEndpointDecoder.h`

```text
Detectors/MUON/MCH/Raw/Decoder/src/UserLogicEndpointDecoder.h:79: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/MUON/MCH/Raw/Decoder/src/UserLogicEndpointDecoder.h:80: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSBadMapCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSBadMapCalibDevice.h:24: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSEnergyCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSEnergyCalibDevice.h:32: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSEnergyCalibrator.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSEnergyCalibrator.h:33: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSHGLGRatioCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSHGLGRatioCalibDevice.h:24: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSL1phaseCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSL1phaseCalibDevice.h:24: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSL1phaseCalibrator.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSL1phaseCalibrator.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSPedestalCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSPedestalCalibDevice.h:24: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSRunbyrunCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSRunbyrunCalibDevice.h:27: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSRunbyrunCalibrator.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSRunbyrunCalibrator.h:29: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSTurnonCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSTurnonCalibDevice.h:27: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSTurnonCalibrator.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSTurnonCalibrator.h:27: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/calibration/include/TOFCalibration/TOFFEElightConfig.h`

```text
Detectors/TOF/calibration/include/TOFCalibration/TOFFEElightConfig.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/calibration/include/TOFCalibration/TOFFEElightReader.h`

```text
Detectors/TOF/calibration/include/TOFCalibration/TOFFEElightReader.h:29: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/calibration/testWorkflow/LHCClockCalibratorSpec.h`

```text
Detectors/TOF/calibration/testWorkflow/LHCClockCalibratorSpec.h:34: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/calibration/testWorkflow/TOFCalibCollectorSpec.h`

```text
Detectors/TOF/calibration/testWorkflow/TOFCalibCollectorSpec.h:33: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/calibration/testWorkflow/TOFCalibCollectorWriterSpec.h`

```text
Detectors/TOF/calibration/testWorkflow/TOFCalibCollectorWriterSpec.h:23: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/calibration/testWorkflow/TOFChannelCalibratorSpec.h`

```text
Detectors/TOF/calibration/testWorkflow/TOFChannelCalibratorSpec.h:37: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/calibration/testWorkflow/TOFDCSConfigProcessorSpec.h`

```text
Detectors/TOF/calibration/testWorkflow/TOFDCSConfigProcessorSpec.h:31: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/calibration/testWorkflow/TOFDCSDataProcessorSpec.h`

```text
Detectors/TOF/calibration/testWorkflow/TOFDCSDataProcessorSpec.h:37: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TOF/calibration/testWorkflow/TOFDCSDataProcessorSpec.h:47: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/calibration/testWorkflow/TOFDiagnosticCalibratorSpec.h`

```text
Detectors/TOF/calibration/testWorkflow/TOFDiagnosticCalibratorSpec.h:30: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/compression/include/TOFCompression/CompressorTask.h`

```text
Detectors/TOF/compression/include/TOFCompression/CompressorTask.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedAnalysis.h`

```text
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedAnalysis.h:24: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedAnalysisTask.h`

```text
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedAnalysisTask.h:30: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedDecodingTask.h`

```text
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedDecodingTask.h:29: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedDecodingTask.h:36: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedInspectorTask.h`

```text
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedInspectorTask.h:30: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedInspectorTask.h:37: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/CalibClusReaderSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/CalibClusReaderSpec.h:27: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/CalibInfoReaderSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/CalibInfoReaderSpec.h:27: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/CcdbRequestSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/CcdbRequestSpec.h:21: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/ClusterReaderSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/ClusterReaderSpec.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/DigitReaderSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/DigitReaderSpec.h:27: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFCalClusInfoWriterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFCalClusInfoWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFCalibWriterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFCalibWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFClusterWriterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFClusterWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFClusterWriterSplitterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFClusterWriterSplitterSpec.h:28: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFDigitWriterSplitterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFDigitWriterSplitterSpec.h:29: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFMatchableWriterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFMatchableWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFMatchedWriterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFMatchedWriterSpec.h:19: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFRawWriterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFRawWriterSpec.h:24: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/TPCFastSpaceChargeCorrectionHelper.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/TPCFastSpaceChargeCorrectionHelper.h:40: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/TrackDump.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/TrackDump.h:32: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/dcs/include/TPCdcs/DCSConfigSpec.h`

```text
Detectors/TPC/dcs/include/TPCdcs/DCSConfigSpec.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/dcs/include/TPCdcs/DCSSpec.h`

```text
Detectors/TPC/dcs/include/TPCdcs/DCSSpec.h:23: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/reconstruction/include/TPCReconstruction/TPCFastTransformHelperO2.h`

```text
Detectors/TPC/reconstruction/include/TPCReconstruction/TPCFastTransformHelperO2.h:32: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/CalibLaserTracksSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/CalibLaserTracksSpec.h:33: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/CalibdEdxSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/CalibdEdxSpec.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/CalibratorPadGainTracksSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/CalibratorPadGainTracksSpec.h:30: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/CalibratordEdxSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/CalibratordEdxSpec.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/ClusterQCSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/ClusterQCSpec.h:21: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/LaserTrackFilterSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/LaserTrackFilterSpec.h:20: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/LaserTracksCalibratorSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/LaserTracksCalibratorSpec.h:29: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/MIPTrackFilterSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/MIPTrackFilterSpec.h:23: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCCalibPadGainTracksSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCCalibPadGainTracksSpec.h:35: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TPC/workflow/include/TPCWorkflow/TPCCalibPadGainTracksSpec.h:37: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCCalibPadRawSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCCalibPadRawSpec.h:44: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TPC/workflow/include/TPCWorkflow/TPCCalibPadRawSpec.h:46: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCDistributeIDCSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCDistributeIDCSpec.h:35: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TPC/workflow/include/TPCWorkflow/TPCDistributeIDCSpec.h:37: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCDistributeSACSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCDistributeSACSpec.h:30: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TPC/workflow/include/TPCWorkflow/TPCDistributeSACSpec.h:32: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCFLPIDCSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCFLPIDCSpec.h:36: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TPC/workflow/include/TPCWorkflow/TPCFLPIDCSpec.h:38: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCFactorizeIDCSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCFactorizeIDCSpec.h:42: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TPC/workflow/include/TPCWorkflow/TPCFactorizeIDCSpec.h:44: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCFactorizeSACSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCFactorizeSACSpec.h:36: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TPC/workflow/include/TPCWorkflow/TPCFactorizeSACSpec.h:38: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCFourierTransformAggregatorSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCFourierTransformAggregatorSpec.h:35: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TPC/workflow/include/TPCWorkflow/TPCFourierTransformAggregatorSpec.h:37: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCFourierTransformEPNSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCFourierTransformEPNSpec.h:33: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TPC/workflow/include/TPCWorkflow/TPCFourierTransformEPNSpec.h:35: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCIntegrateIDCSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCIntegrateIDCSpec.h:32: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TPC/workflow/include/TPCWorkflow/TPCIntegrateIDCSpec.h:34: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/readers/include/TPCReaderWorkflow/TrackReaderSpec.h`

```text
Detectors/TPC/workflow/readers/include/TPCReaderWorkflow/TrackReaderSpec.h:27: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TPC/workflow/readers/include/TPCReaderWorkflow/TriggerReaderSpec.h`

```text
Detectors/TPC/workflow/readers/include/TPCReaderWorkflow/TriggerReaderSpec.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/calibration/workflow/TRDDCSDataProcessorSpec.h`

```text
Detectors/TRD/calibration/workflow/TRDDCSDataProcessorSpec.h:37: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/reconstruction/include/TRDReconstruction/DataReaderTask.h`

```text
Detectors/TRD/reconstruction/include/TRDReconstruction/DataReaderTask.h:28: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/GainCalibSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/GainCalibSpec.h:33: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/KrClustererSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/KrClustererSpec.h:30: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/NoiseCalibSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/NoiseCalibSpec.h:26: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/T0FitSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/T0FitSpec.h:34: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/TRDGlobalTrackingQCSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/TRDGlobalTrackingQCSpec.h:40: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/TRD/workflow/include/TRDWorkflow/TRDGlobalTrackingQCSpec.h:41: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/TRDPulseHeightSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/TRDPulseHeightSpec.h:28: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/TrackBasedCalibSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/TrackBasedCalibSpec.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/VdAndExBCalibSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/VdAndExBCalibSpec.h:33: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDTrackReaderSpec.h`

```text
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDTrackReaderSpec.h:31: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/common/workflow/include/TRKWorkflow/DigitReaderSpec.h`

```text
Detectors/Upgrades/ALICE3/TRKFT3/common/workflow/include/TRKWorkflow/DigitReaderSpec.h:29: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/Upgrades/ITS3/workflow/include/ITS3Workflow/ClustererSpec.h`

```text
Detectors/Upgrades/ITS3/workflow/include/ITS3Workflow/ClustererSpec.h:23: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/Upgrades/ITS3/workflow/include/ITS3Workflow/DigitReaderSpec.h`

```text
Detectors/Upgrades/ITS3/workflow/include/ITS3Workflow/DigitReaderSpec.h:31: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ZDC/calib/testWorkflow/ZDCDCSConfigProcessorSpec.h`

```text
Detectors/ZDC/calib/testWorkflow/ZDCDCSConfigProcessorSpec.h:32: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ZDC/calib/testWorkflow/ZDCDCSDataProcessorSpec.h`

```text
Detectors/ZDC/calib/testWorkflow/ZDCDCSDataProcessorSpec.h:37: error: Do not put using directives at global scope in headers. [using-directive]
Detectors/ZDC/calib/testWorkflow/ZDCDCSDataProcessorSpec.h:47: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ZDC/workflow/include/ZDCWorkflow/RecEventReaderSpec.h`

```text
Detectors/ZDC/workflow/include/ZDCWorkflow/RecEventReaderSpec.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ZDC/workflow/include/ZDCWorkflow/ZDCDataReaderDPLSpec.h`

```text
Detectors/ZDC/workflow/include/ZDCWorkflow/ZDCDataReaderDPLSpec.h:40: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ZDC/workflow/include/ZDCWorkflow/ZDCDigitWriterDPLSpec.h`

```text
Detectors/ZDC/workflow/include/ZDCWorkflow/ZDCDigitWriterDPLSpec.h:21: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Detectors/ZDC/workflow/include/ZDCWorkflow/ZDCRecoWriterDPLSpec.h`

```text
Detectors/ZDC/workflow/include/ZDCWorkflow/ZDCRecoWriterDPLSpec.h:22: error: Do not put using directives at global scope in headers. [using-directive]
```

### Framework

#### `Framework/Core/include/Framework/DataOutputDirector.h`

```text
Framework/Core/include/Framework/DataOutputDirector.h:25: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `Framework/Core/test/Mocking.h`

```text
Framework/Core/test/Mocking.h:44: error: Do not put using directives at global scope in headers. [using-directive]
```

### GPU

#### `GPU/GPUTracking/Base/GPUReconstructionIncludesDeviceAll.template.h`

```text
GPU/GPUTracking/Base/GPUReconstructionIncludesDeviceAll.template.h:23: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `GPU/GPUTracking/Base/opencl/GPUReconstructionOCLIncludesHost.h`

```text
GPU/GPUTracking/Base/opencl/GPUReconstructionOCLIncludesHost.h:36: error: Do not put using directives at global scope in headers. [using-directive]
```

#### `GPU/GPUTracking/Definitions/GPUSettingsList.h`

```text
GPU/GPUTracking/Definitions/GPUSettingsList.h:30: error: Do not put using directives at global scope in headers. [using-directive]
```

### Steer

#### `Steer/DigitizerWorkflow/src/MCTruthReaderSpec.h`

```text
Steer/DigitizerWorkflow/src/MCTruthReaderSpec.h:30: error: Do not put using directives at global scope in headers. [using-directive]
```
