# Report from Include analyser

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `explicit-relative-path`   | 111 |
| `incomplete-absolute-path` | 1395 |
| `incomplete-relative-path` | 113 |
| `suspicious-suffix`        | 9 |
| `unused`                   | 11 |
| `wrong-format-external`    | 3168 |
| `wrong-format-local`       | 763 |
| `wrong-relative-path`      | 4 |
| total                      | 5574 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`Algorithm`](#algorithm)                   | 4 | 6.77 |
| [`CCDB`](#ccdb)                             | 19 | 3.21 |
| [`Common`](#common)                         | 133 | 5.19 |
| [`DataFormats`](#dataformats)               | 283 | 5.49 |
| [`Detectors`](#detectors)                   | 2932 | 4.45 |
| [`EventVisualisation`](#eventvisualisation) | 43 | 5.74 |
| [`Examples`](#examples)                     | 3 | 13.6 |
| [`Framework`](#framework)                   | 189 | 1.64 |
| [`GPU`](#gpu)                               | 1433 | 16.3 |
| [`Generators`](#generators)                 | 154 | 15.5 |
| [`Steer`](#steer)                           | 94 | 11.3 |
| [`Utilities`](#utilities)                   | 50 | 2.33 |
| [`build`](#build)                           | 1 | 62.5 |
| [`macro`](#macro)                           | 103 | 25.4 |
| [`run`](#run)                               | 133 | 23.2 |
| total                                       | 5574 | 5.56 |

## Issues

### Algorithm

#### `Algorithm/test/headerstack.cxx`

```text
Algorithm/test/headerstack.cxx:27: Explicit relative path ../include/Algorithm/HeaderStack.h [explicit-relative-path]
```

#### `Algorithm/test/test_FlattenRestore.cxx`

```text
Algorithm/test/test_FlattenRestore.cxx:21: Explicit relative path ../include/Algorithm/FlattenRestore.h [explicit-relative-path]
```

#### `Algorithm/test/test_RangeTokenizer.cxx`

```text
Algorithm/test/test_RangeTokenizer.cxx:21: Explicit relative path ../include/Algorithm/RangeTokenizer.h [explicit-relative-path]
```

#### `Algorithm/test/test_mpl_tools.cxx`

```text
Algorithm/test/test_mpl_tools.cxx:21: Explicit relative path ../include/Algorithm/mpl_tools.h [explicit-relative-path]
```

### CCDB

#### `CCDB/include/CCDB/CCDBQuery.h`

```text
CCDB/include/CCDB/CCDBQuery.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `CCDB/include/CCDB/CcdbApi.h`

```text
CCDB/include/CCDB/CcdbApi.h:27: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
```

#### `CCDB/include/CCDB/IdPath.h`

```text
CCDB/include/CCDB/IdPath.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `CCDB/src/CCDBDownloader.cxx`

```text
CCDB/src/CCDBDownloader.cxx:12: Wrong include format for project header CCDB/CCDBDownloader.h [wrong-format-local]
```

#### `CCDB/src/CCDBQuery.cxx`

```text
CCDB/src/CCDBQuery.cxx:12: Wrong include format for project header CCDB/CCDBQuery.h [wrong-format-local]
```

#### `CCDB/src/CcdbApi.cxx`

```text
CCDB/src/CcdbApi.cxx:41: Wrong include format for project header CCDB/CCDBTimeStampUtils.h [wrong-format-local]
CCDB/src/CcdbApi.cxx:55: Wrong include format for external header rapidjson/document.h [wrong-format-external]
CCDB/src/CcdbApi.cxx:56: Wrong include format for external header rapidjson/writer.h [wrong-format-external]
CCDB/src/CcdbApi.cxx:57: Wrong include format for external header rapidjson/stringbuffer.h [wrong-format-external]
```

#### `CCDB/src/DownloadCCDBFile.cxx`

```text
CCDB/src/DownloadCCDBFile.cxx:16: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `CCDB/src/InspectCCDBFile.cxx`

```text
CCDB/src/InspectCCDBFile.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
CCDB/src/InspectCCDBFile.cxx:16: Wrong include format for external header TKey.h [wrong-format-external]
```

#### `CCDB/src/UploadTool.cxx`

```text
CCDB/src/UploadTool.cxx:17: Wrong include format for external header TFile.h [wrong-format-external]
CCDB/src/UploadTool.cxx:18: Wrong include format for external header TTree.h [wrong-format-external]
CCDB/src/UploadTool.cxx:19: Wrong include format for external header TClass.h [wrong-format-external]
CCDB/src/UploadTool.cxx:20: Wrong include format for external header TKey.h [wrong-format-external]
```

#### `CCDB/test/testCcdbApi.cxx`

```text
CCDB/test/testCcdbApi.cxx:32: Wrong include format for project header CommonUtils/StringUtils.h [wrong-format-local]
```

#### `CCDB/test/testCcdbApiDownloader.cxx`

```text
CCDB/test/testCcdbApiDownloader.cxx:18: Wrong include format for project header CCDB/CCDBDownloader.h [wrong-format-local]
```

#### `CCDB/test/testCcdbApi_ConfigParam.cxx`

```text
CCDB/test/testCcdbApi_ConfigParam.cxx:36: Wrong include format for project header CommonUtils/StringUtils.h [wrong-format-local]
```

### Common

#### `Common/Constants/include/CommonConstants/LHCConstants.h`

```text
Common/Constants/include/CommonConstants/LHCConstants.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Common/Constants/include/CommonConstants/MathConstants.h`

```text
Common/Constants/include/CommonConstants/MathConstants.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Common/Constants/include/CommonConstants/PhysicsConstants.h`

```text
Common/Constants/include/CommonConstants/PhysicsConstants.h:21: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Common/DCAFitter/GPU/cuda/DCAFitterN.cu`

```text
Common/DCAFitter/GPU/cuda/DCAFitterN.cu:13: Wrong include format for external header hip/hip_runtime.h [wrong-format-external]
Common/DCAFitter/GPU/cuda/DCAFitterN.cu:21: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Common/DCAFitter/GPU/cuda/DCAFitterN.cu:23: Incomplete relative path DeviceInterface/GPUInterface.h to Common/DCAFitter/GPU/DeviceInterface/GPUInterface.h [incomplete-relative-path]
```

#### `Common/DCAFitter/GPU/cuda/GPUInterface.cu`

```text
Common/DCAFitter/GPU/cuda/GPUInterface.cu:16: Wrong include format for external header hip/hip_runtime.h [wrong-format-external]
Common/DCAFitter/GPU/cuda/GPUInterface.cu:24: Incomplete relative path DeviceInterface/GPUInterface.h to Common/DCAFitter/GPU/DeviceInterface/GPUInterface.h [incomplete-relative-path]
```

#### `Common/Field/include/Field/ALICE3MagneticField.h`

```text
Common/Field/include/Field/ALICE3MagneticField.h:19: Wrong include format for external header FairField.h [wrong-format-external]
Common/Field/include/Field/ALICE3MagneticField.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Common/Field/include/Field/MagFieldContFact.h`

```text
Common/Field/include/Field/MagFieldContFact.h:19: Wrong include format for external header FairContFact.h [wrong-format-external]
Common/Field/include/Field/MagFieldContFact.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Common/Field/include/Field/MagFieldFact.h`

```text
Common/Field/include/Field/MagFieldFact.h:19: Wrong include format for external header FairFieldFactory.h [wrong-format-external]
```

#### `Common/Field/include/Field/MagFieldFast.h`

```text
Common/Field/include/Field/MagFieldFast.h:18: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
Common/Field/include/Field/MagFieldFast.h:18: Wrong include format for project header GPUCommonRtypes.h [wrong-format-local]
```

#### `Common/Field/include/Field/MagFieldParam.h`

```text
Common/Field/include/Field/MagFieldParam.h:19: Wrong include format for external header FairParGenericSet.h [wrong-format-external]
```

#### `Common/Field/include/Field/MagneticField.h`

```text
Common/Field/include/Field/MagneticField.h:19: Wrong include format for external header FairField.h [wrong-format-external]
Common/Field/include/Field/MagneticField.h:23: Wrong include format for external header TSystem.h [wrong-format-external]
Common/Field/include/Field/MagneticField.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
Common/Field/include/Field/MagneticField.h:25: Wrong include format for external header TNamed.h [wrong-format-external]
```

#### `Common/Field/include/Field/MagneticWrapperChebyshev.h`

```text
Common/Field/include/Field/MagneticWrapperChebyshev.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Common/Field/src/ALICE3MagneticField.cxx`

```text
Common/Field/src/ALICE3MagneticField.cxx:16: Wrong include format for project header Field/ALICE3MagneticField.h [wrong-format-local]
Common/Field/src/ALICE3MagneticField.cxx:18: Wrong include format for project header CommonUtils/ConfigurationMacroHelper.h [wrong-format-local]
```

#### `Common/Field/src/MagFieldContFact.cxx`

```text
Common/Field/src/MagFieldContFact.cxx:18: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Common/Field/src/MagFieldContFact.cxx:19: Wrong include format for external header FairParSet.h [wrong-format-external]
```

#### `Common/Field/src/MagFieldFact.cxx`

```text
Common/Field/src/MagFieldFact.cxx:13: Wrong include format for external header FairField.h [wrong-format-external]
Common/Field/src/MagFieldFact.cxx:15: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
```

#### `Common/Field/src/MagFieldFast.cxx`

```text
Common/Field/src/MagFieldFast.cxx:17: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
Common/Field/src/MagFieldFast.cxx:17: Wrong include format for project header GPUCommonLogger.h [wrong-format-local]
```

#### `Common/Field/src/MagFieldParam.cxx`

```text
Common/Field/src/MagFieldParam.cxx:18: Wrong include format for external header FairParamList.h [wrong-format-external]
Common/Field/src/MagFieldParam.cxx:19: Wrong include format for external header FairRun.h [wrong-format-external]
Common/Field/src/MagFieldParam.cxx:20: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
```

#### `Common/Field/src/MagneticField.cxx`

```text
Common/Field/src/MagneticField.cxx:23: Wrong include format for external header FairParamList.h [wrong-format-external]
Common/Field/src/MagneticField.cxx:24: Wrong include format for external header FairRun.h [wrong-format-external]
Common/Field/src/MagneticField.cxx:25: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
```

#### `Common/Field/src/MagneticWrapperChebyshev.cxx`

```text
Common/Field/src/MagneticWrapperChebyshev.cxx:23: Wrong include format for external header TMath.h [wrong-format-external]
Common/Field/src/MagneticWrapperChebyshev.cxx:24: Wrong include format for external header TMathBase.h [wrong-format-external]
Common/Field/src/MagneticWrapperChebyshev.cxx:25: Wrong include format for external header TNamed.h [wrong-format-external]
Common/Field/src/MagneticWrapperChebyshev.cxx:26: Wrong include format for external header TObjArray.h [wrong-format-external]
Common/Field/src/MagneticWrapperChebyshev.cxx:27: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Common/ML/include/ML/3rdparty/GPUORTFloat16.h`

```text
Common/ML/include/ML/3rdparty/GPUORTFloat16.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Common/ML/include/ML/3rdparty/GPUORTFloat16.h:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Common/ML/include/ML/OrtInterface.h`

```text
Common/ML/include/ML/OrtInterface.h:28: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/BetheBlochAleph.h`

```text
Common/MathUtils/include/MathUtils/BetheBlochAleph.h:15: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/BetheBlochAleph.h:16: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/Cartesian.h`

```text
Common/MathUtils/include/MathUtils/Cartesian.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/Cartesian.h:20: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/Cartesian.h:34: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/Cartesian.h:39: Incomplete absolute path GPUROOTCartesianFwd.h to GPU/Common/GPUROOTCartesianFwd.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/Cartesian.h:40: Incomplete absolute path GPUROOTSMatrixFwd.h to GPU/Common/GPUROOTSMatrixFwd.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/CartesianGPU.h`

```text
Common/MathUtils/include/MathUtils/CartesianGPU.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/Chebyshev3D.h`

```text
Common/MathUtils/include/MathUtils/Chebyshev3D.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
Common/MathUtils/include/MathUtils/Chebyshev3D.h:24: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Common/MathUtils/include/MathUtils/Chebyshev3DCalc.h`

```text
Common/MathUtils/include/MathUtils/Chebyshev3DCalc.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Common/MathUtils/include/MathUtils/LegendrePols.h`

```text
Common/MathUtils/include/MathUtils/LegendrePols.h:19: Wrong include format for external header TNamed.h [wrong-format-external]
Common/MathUtils/include/MathUtils/LegendrePols.h:20: Wrong include format for external header Math/IParamFunction.h [wrong-format-external]
Common/MathUtils/include/MathUtils/LegendrePols.h:21: Wrong include format for external header TMatrixD.h [wrong-format-external]
```

#### `Common/MathUtils/include/MathUtils/Primitive2D.h`

```text
Common/MathUtils/include/MathUtils/Primitive2D.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/RandomRing.h`

```text
Common/MathUtils/include/MathUtils/RandomRing.h:34: Wrong include format for external header TF1.h [wrong-format-external]
Common/MathUtils/include/MathUtils/RandomRing.h:35: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Common/MathUtils/include/MathUtils/SMatrixGPU.h`

```text
Common/MathUtils/include/MathUtils/SMatrixGPU.h:27: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/SMatrixGPU.h:28: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/SMatrixGPU.h:29: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/SMatrixGPU.h:30: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/SymMatrixSolver.h`

```text
Common/MathUtils/include/MathUtils/SymMatrixSolver.h:21: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/detail/Bracket.h`

```text
Common/MathUtils/include/MathUtils/detail/Bracket.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/detail/Bracket.h:21: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/detail/Bracket.h:21: Wrong include format for project header GPUCommonRtypes.h [wrong-format-local]
```

#### `Common/MathUtils/include/MathUtils/detail/CircleXY.h`

```text
Common/MathUtils/include/MathUtils/detail/CircleXY.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/detail/CircleXY.h:21: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/detail/IntervalXY.h`

```text
Common/MathUtils/include/MathUtils/detail/IntervalXY.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/detail/IntervalXY.h:21: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/detail/IntervalXY.h:22: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/detail/basicMath.h`

```text
Common/MathUtils/include/MathUtils/detail/basicMath.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/detail/basicMath.h:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/detail/trigonometric.h`

```text
Common/MathUtils/include/MathUtils/detail/trigonometric.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Common/MathUtils/include/MathUtils/detail/trigonometric.h:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Common/MathUtils/include/MathUtils/fit.h`

```text
Common/MathUtils/include/MathUtils/fit.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:26: Wrong include format for external header TLinearFitter.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:27: Wrong include format for external header TVectorD.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:28: Wrong include format for external header TMath.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:29: Wrong include format for external header TF1.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:30: Wrong include format for external header Foption.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:31: Wrong include format for external header HFitInterface.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:32: Wrong include format for external header TFitResultPtr.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:33: Wrong include format for external header TFitResult.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:34: Wrong include format for external header Fit/Fitter.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:35: Wrong include format for external header Fit/BinData.h [wrong-format-external]
Common/MathUtils/include/MathUtils/fit.h:36: Wrong include format for external header Math/WrappedMultiTF1.h [wrong-format-external]
```

#### `Common/MathUtils/src/Chebyshev3D.cxx`

```text
Common/MathUtils/src/Chebyshev3D.cxx:26: Wrong include format for external header TMathBase.h [wrong-format-external]
Common/MathUtils/src/Chebyshev3D.cxx:27: Wrong include format for external header TNamed.h [wrong-format-external]
Common/MathUtils/src/Chebyshev3D.cxx:28: Wrong include format for external header TObjArray.h [wrong-format-external]
```

#### `Common/MathUtils/src/Chebyshev3DCalc.cxx`

```text
Common/MathUtils/src/Chebyshev3DCalc.cxx:18: Wrong include format for external header TNamed.h [wrong-format-external]
Common/MathUtils/src/Chebyshev3DCalc.cxx:19: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Common/SimConfig/include/SimConfig/FluenceWeightCalculator.h`

```text
Common/SimConfig/include/SimConfig/FluenceWeightCalculator.h:17: Wrong include format for external header TGraph.h [wrong-format-external]
```

#### `Common/SimConfig/src/SimConfig.cxx`

```text
Common/SimConfig/src/SimConfig.cxx:13: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
Common/SimConfig/src/SimConfig.cxx:14: Wrong include format for project header SimConfig/DetectorLists.h [wrong-format-local]
Common/SimConfig/src/SimConfig.cxx:15: Wrong include format for project header DetectorsCommonDataFormats/DetID.h [wrong-format-local]
Common/SimConfig/src/SimConfig.cxx:16: Wrong include format for project header SimulationDataFormat/DigitizationContext.h [wrong-format-local]
```

#### `Common/SimConfig/test/TestConfig.cxx`

```text
Common/SimConfig/test/TestConfig.cxx:12: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
```

#### `Common/SimConfig/test/TestConfigurableParam.cxx`

```text
Common/SimConfig/test/TestConfigurableParam.cxx:12: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
Common/SimConfig/test/TestConfigurableParam.cxx:13: Wrong include format for project header CommonUtils/ConfigurableParamHelper.h [wrong-format-local]
Common/SimConfig/test/TestConfigurableParam.cxx:14: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
```

#### `Common/TrackTools/include/TrackTools/TrackGeometry.h`

```text
Common/TrackTools/include/TrackTools/TrackGeometry.h:0: Unused header [unused]
```

#### `Common/Utils/include/CommonUtils/BoostHistogramUtils.h`

```text
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:28: Wrong include format for external header Rtypes.h [wrong-format-external]
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:29: Wrong include format for external header TLinearFitter.h [wrong-format-external]
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:30: Wrong include format for external header TVectorD.h [wrong-format-external]
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:31: Wrong include format for external header TF1.h [wrong-format-external]
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:32: Wrong include format for external header Foption.h [wrong-format-external]
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:33: Wrong include format for external header HFitInterface.h [wrong-format-external]
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:34: Wrong include format for external header TFitResultPtr.h [wrong-format-external]
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:35: Wrong include format for external header TFitResult.h [wrong-format-external]
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:36: Wrong include format for external header Fit/Fitter.h [wrong-format-external]
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:37: Wrong include format for external header Fit/BinData.h [wrong-format-external]
Common/Utils/include/CommonUtils/BoostHistogramUtils.h:38: Wrong include format for external header Math/WrappedMultiTF1.h [wrong-format-external]
```

#### `Common/Utils/include/CommonUtils/ConfigurationMacroHelper.h`

```text
Common/Utils/include/CommonUtils/ConfigurationMacroHelper.h:17: Wrong include format for external header TROOT.h [wrong-format-external]
Common/Utils/include/CommonUtils/ConfigurationMacroHelper.h:18: Wrong include format for external header TSystem.h [wrong-format-external]
Common/Utils/include/CommonUtils/ConfigurationMacroHelper.h:19: Wrong include format for external header TGlobal.h [wrong-format-external]
Common/Utils/include/CommonUtils/ConfigurationMacroHelper.h:20: Wrong include format for external header TFunction.h [wrong-format-external]
```

#### `Common/Utils/include/CommonUtils/DLLoaderBase.h`

```text
Common/Utils/include/CommonUtils/DLLoaderBase.h:24: Wrong include format for external header dlfcn.h [wrong-format-external]
```

#### `Common/Utils/include/CommonUtils/DebugStreamer.h`

```text
Common/Utils/include/CommonUtils/DebugStreamer.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Common/Utils/include/CommonUtils/StringUtils.h`

```text
Common/Utils/include/CommonUtils/StringUtils.h:23: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `Common/Utils/include/CommonUtils/TreeStream.h`

```text
Common/Utils/include/CommonUtils/TreeStream.h:24: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Common/Utils/include/CommonUtils/ValueMonitor.h`

```text
Common/Utils/include/CommonUtils/ValueMonitor.h:15: Wrong include format for external header TH1.h [wrong-format-external]
```

#### `Common/Utils/src/ConfigurableParam.cxx`

```text
Common/Utils/src/ConfigurableParam.cxx:45: Wrong include format for external header TDataMember.h [wrong-format-external]
Common/Utils/src/ConfigurableParam.cxx:46: Wrong include format for external header TDataType.h [wrong-format-external]
Common/Utils/src/ConfigurableParam.cxx:47: Wrong include format for external header TFile.h [wrong-format-external]
Common/Utils/src/ConfigurableParam.cxx:48: Wrong include format for external header TEnum.h [wrong-format-external]
Common/Utils/src/ConfigurableParam.cxx:49: Wrong include format for external header TEnumConstant.h [wrong-format-external]
```

#### `Common/Utils/src/DebugStreamer.cxx`

```text
Common/Utils/src/DebugStreamer.cxx:15: Wrong include format for external header TROOT.h [wrong-format-external]
Common/Utils/src/DebugStreamer.cxx:16: Wrong include format for external header TKey.h [wrong-format-external]
```

#### `Common/Utils/src/FileSystemUtils.cxx`

```text
Common/Utils/src/FileSystemUtils.cxx:16: Wrong include format for project header CommonUtils/FileSystemUtils.h [wrong-format-local]
```

#### `Common/Utils/src/ValueMonitor.cxx`

```text
Common/Utils/src/ValueMonitor.cxx:13: Wrong include format for external header TFile.h [wrong-format-external]
```

### DataFormats

#### `DataFormats/Calibration/src/MeanVertexObject.cxx`

```text
DataFormats/Calibration/src/MeanVertexObject.cxx:13: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `DataFormats/Detectors/CPV/include/DataFormatsCPV/BadChannelMap.h`

```text
DataFormats/Detectors/CPV/include/DataFormatsCPV/BadChannelMap.h:17: Wrong include format for project header CCDB/TObjectWrapper.h [wrong-format-local]
```

#### `DataFormats/Detectors/CPV/include/DataFormatsCPV/CalibParams.h`

```text
DataFormats/Detectors/CPV/include/DataFormatsCPV/CalibParams.h:23: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `DataFormats/Detectors/CPV/include/DataFormatsCPV/Pedestals.h`

```text
DataFormats/Detectors/CPV/include/DataFormatsCPV/Pedestals.h:23: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `DataFormats/Detectors/CPV/include/DataFormatsCPV/TriggerRecord.h`

```text
DataFormats/Detectors/CPV/include/DataFormatsCPV/TriggerRecord.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/CTFIOSize.h`

```text
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/CTFIOSize.h:17: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetID.h`

```text
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetID.h:31: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetID.h:33: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetID.h:34: Incomplete absolute path GPUCommonBitSet.h to GPU/Utils/GPUCommonBitSet.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetMatrixCache.h`

```text
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetMatrixCache.h:15: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetMatrixCache.h:16: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/EncodedBlocks.h`

```text
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/EncodedBlocks.h:26: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `DataFormats/Detectors/Common/src/CTFHeader.cxx`

```text
DataFormats/Detectors/Common/src/CTFHeader.cxx:13: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/Common/src/FileMetaData.cxx`

```text
DataFormats/Detectors/Common/src/FileMetaData.cxx:17: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/EMCAL/doxymodules.h`

```text
DataFormats/Detectors/EMCAL/doxymodules.h:0: Unused header [unused]
```

#### `DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/Digit.h`

```text
DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/Digit.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/ErrorTypeFEE.h`

```text
DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/ErrorTypeFEE.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/EventHandler.h`

```text
DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/EventHandler.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/EventHandler.h:20: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/TriggerRecord.h`

```text
DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/TriggerRecord.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FDD/include/DataFormatsFDD/ChannelData.h`

```text
DataFormats/Detectors/FIT/FDD/include/DataFormatsFDD/ChannelData.h:15: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/FIT/FDD/include/DataFormatsFDD/Hit.h`

```text
DataFormats/Detectors/FIT/FDD/include/DataFormatsFDD/Hit.h:20: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FDD/include/DataFormatsFDD/RawEventData.h`

```text
DataFormats/Detectors/FIT/FDD/include/DataFormatsFDD/RawEventData.h:22: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
DataFormats/Detectors/FIT/FDD/include/DataFormatsFDD/RawEventData.h:23: Wrong include format for project header Framework/Logger.h [wrong-format-local]
DataFormats/Detectors/FIT/FDD/include/DataFormatsFDD/RawEventData.h:26: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FDD/src/FDDRecoConfig.cxx`

```text
DataFormats/Detectors/FIT/FDD/src/FDDRecoConfig.cxx:12: Wrong include format for project header DataFormatsFDD/FDDRecoConfig.h [wrong-format-local]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/FT0CalibrationInfoObject.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/FT0CalibrationInfoObject.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/FT0ChannelTimeCalibrationObject.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/FT0ChannelTimeCalibrationObject.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/GlobalOffsetsCalibrationObject.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/GlobalOffsetsCalibrationObject.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/GlobalOffsetsInfoObject.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/GlobalOffsetsInfoObject.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RawEventData.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RawEventData.h:20: Wrong include format for external header TList.h [wrong-format-external]
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RawEventData.h:24: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RawEventData.h:25: Wrong include format for project header Framework/Logger.h [wrong-format-local]
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RawEventData.h:29: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RecPoints.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RecPoints.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RecoCalibInfoObject.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RecoCalibInfoObject.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/SlewingCoef.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/SlewingCoef.h:17: Wrong include format for external header TGraph.h [wrong-format-external]
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/SlewingCoef.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/SpectraInfoObject.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/SpectraInfoObject.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FT0/src/ChannelData.cxx`

```text
DataFormats/Detectors/FIT/FT0/src/ChannelData.cxx:13: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/FIT/FT0/src/Digit.cxx`

```text
DataFormats/Detectors/FIT/FT0/src/Digit.cxx:14: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/FIT/FT0/src/RecPoints.cxx`

```text
DataFormats/Detectors/FIT/FT0/src/RecPoints.cxx:14: Wrong include format for project header DataFormatsFT0/ChannelData.h [wrong-format-local]
DataFormats/Detectors/FIT/FT0/src/RecPoints.cxx:15: Wrong include format for project header DataFormatsFT0/Digit.h [wrong-format-local]
DataFormats/Detectors/FIT/FT0/src/RecPoints.cxx:19: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
DataFormats/Detectors/FIT/FT0/src/RecPoints.cxx:20: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/FV0CalibrationInfoObject.h`

```text
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/FV0CalibrationInfoObject.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/FV0ChannelTimeCalibrationObject.h`

```text
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/FV0ChannelTimeCalibrationObject.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/Hit.h`

```text
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/Hit.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/Hit.h:21: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/RawEventData.h`

```text
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/RawEventData.h:21: Wrong include format for project header Framework/Logger.h [wrong-format-local]
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/RawEventData.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FIT/FV0/src/ChannelData.cxx`

```text
DataFormats/Detectors/FIT/FV0/src/ChannelData.cxx:13: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/FIT/FV0/src/Digit.cxx`

```text
DataFormats/Detectors/FIT/FV0/src/Digit.cxx:14: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/FIT/FV0/src/RecPoints.cxx`

```text
DataFormats/Detectors/FIT/FV0/src/RecPoints.cxx:13: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
```

#### `DataFormats/Detectors/FIT/common/include/DataFormatsFIT/RawEventData.h`

```text
DataFormats/Detectors/FIT/common/include/DataFormatsFIT/RawEventData.h:19: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
DataFormats/Detectors/FIT/common/include/DataFormatsFIT/RawEventData.h:20: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/FIT/common/src/RawDataMetric.cxx`

```text
DataFormats/Detectors/FIT/common/src/RawDataMetric.cxx:13: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/FIT/common/src/Triggers.cxx`

```text
DataFormats/Detectors/FIT/common/src/Triggers.cxx:13: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/Event.h`

```text
DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/Event.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/PixelChip.h`

```text
DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/PixelChip.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/PixelChip.h:18: Wrong include format for project header DataFormatsFOCAL/PixelHit.h [wrong-format-local]
```

#### `DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/PixelChipRecord.h`

```text
DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/PixelChipRecord.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/PixelHit.h`

```text
DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/PixelHit.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/TriggerRecord.h`

```text
DataFormats/Detectors/FOCAL/include/DataFormatsFOCAL/TriggerRecord.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/FOCAL/src/Event.cxx`

```text
DataFormats/Detectors/FOCAL/src/Event.cxx:12: Wrong include format for project header DataFormatsFOCAL/ErrorHandling.h [wrong-format-local]
DataFormats/Detectors/FOCAL/src/Event.cxx:13: Wrong include format for project header DataFormatsFOCAL/Event.h [wrong-format-local]
```

#### `DataFormats/Detectors/FOCAL/src/PixelChip.cxx`

```text
DataFormats/Detectors/FOCAL/src/PixelChip.cxx:13: Wrong include format for project header DataFormatsFOCAL/PixelChip.h [wrong-format-local]
```

#### `DataFormats/Detectors/FOCAL/src/PixelHit.cxx`

```text
DataFormats/Detectors/FOCAL/src/PixelHit.cxx:13: Wrong include format for project header DataFormatsFOCAL/PixelHit.h [wrong-format-local]
```

#### `DataFormats/Detectors/ITSMFT/ITS/include/DataFormatsITS/TimeEstBC.h`

```text
DataFormats/Detectors/ITSMFT/ITS/include/DataFormatsITS/TimeEstBC.h:18: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
DataFormats/Detectors/ITSMFT/ITS/include/DataFormatsITS/TimeEstBC.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Detectors/ITSMFT/ITS/include/DataFormatsITS/TimeEstBC.h:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/ITSMFT/ITS/include/DataFormatsITS/TrackITS.h`

```text
DataFormats/Detectors/ITSMFT/ITS/include/DataFormatsITS/TrackITS.h:21: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/ITSMFT/ITS/include/DataFormatsITS/Vertex.h`

```text
DataFormats/Detectors/ITSMFT/ITS/include/DataFormatsITS/Vertex.h:15: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/ITSMFT/MFT/include/DataFormatsMFT/TrackMFT.h`

```text
DataFormats/Detectors/ITSMFT/MFT/include/DataFormatsMFT/TrackMFT.h:22: Wrong include format for external header Math/SMatrix.h [wrong-format-external]
```

#### `DataFormats/Detectors/ITSMFT/common/include/DataFormatsITSMFT/Digit.h`

```text
DataFormats/Detectors/ITSMFT/common/include/DataFormatsITSMFT/Digit.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/ITSMFT/common/include/DataFormatsITSMFT/NoiseMap.h`

```text
DataFormats/Detectors/ITSMFT/common/include/DataFormatsITSMFT/NoiseMap.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/Detectors/ITSMFT/common/include/DataFormatsITSMFT/NoiseMap.h:24: Wrong include format for external header gsl/span [wrong-format-external]
```

#### `DataFormats/Detectors/ITSMFT/common/include/DataFormatsITSMFT/TopologyDictionary.h`

```text
DataFormats/Detectors/ITSMFT/common/include/DataFormatsITSMFT/TopologyDictionary.h:40: Wrong include format for external header TH1F.h [wrong-format-external]
```

#### `DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/Digit.h`

```text
DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/Digit.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/DsChannelId.h`

```text
DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/DsChannelId.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/MUON/MID/include/DataFormatsMID/Cluster.h`

```text
DataFormats/Detectors/MUON/MID/include/DataFormatsMID/Cluster.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/MUON/MID/include/DataFormatsMID/Track.h`

```text
DataFormats/Detectors/MUON/MID/include/DataFormatsMID/Track.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/MUON/MID/src/ROBoard.cxx`

```text
DataFormats/Detectors/MUON/MID/src/ROBoard.cxx:20: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `DataFormats/Detectors/PHOS/include/DataFormatsPHOS/CalibParams.h`

```text
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/CalibParams.h:23: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `DataFormats/Detectors/PHOS/include/DataFormatsPHOS/Cell.h`

```text
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/Cell.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/PHOS/include/DataFormatsPHOS/EventHandler.h`

```text
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/EventHandler.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/EventHandler.h:20: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `DataFormats/Detectors/PHOS/include/DataFormatsPHOS/Pedestals.h`

```text
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/Pedestals.h:23: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `DataFormats/Detectors/PHOS/include/DataFormatsPHOS/TriggerMap.h`

```text
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/TriggerMap.h:24: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `DataFormats/Detectors/PHOS/include/DataFormatsPHOS/TriggerRecord.h`

```text
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/TriggerRecord.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoCluster.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoCluster.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOF.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOF.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOFshort.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOFshort.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibLHCphaseTOF.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibLHCphaseTOF.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibTimeSlewingParamTOF.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibTimeSlewingParamTOF.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/Cluster.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/Cluster.h:18: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
DataFormats/Detectors/TOF/include/DataFormatsTOF/Cluster.h:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/CosmicInfo.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/CosmicInfo.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/ParameterContainers.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/ParameterContainers.h:23: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/TOFFEElightInfo.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/TOFFEElightInfo.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/AltroSyncSignal.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/AltroSyncSignal.h:15: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:20: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/ClusterNative.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/ClusterNative.h:24: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/CompressedClusters.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/CompressedClusters.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CompressedClusters.h:20: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/Constants.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/Constants.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/DCS.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/DCS.h:29: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/Defs.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/Defs.h:22: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Detectors/TPC/include/DataFormatsTPC/Defs.h:28: Incomplete absolute path GPUROOTCartesianFwd.h to GPU/Common/GPUROOTCartesianFwd.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/Digit.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/Digit.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
DataFormats/Detectors/TPC/include/DataFormatsTPC/Digit.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/KrCluster.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/KrCluster.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/PIDResponse.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/PIDResponse.h:21: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Detectors/TPC/include/DataFormatsTPC/PIDResponse.h:22: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
DataFormats/Detectors/TPC/include/DataFormatsTPC/PIDResponse.h:23: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/TrackCuts.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/TrackCuts.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/TrackTPC.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/TrackTPC.h:15: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/VDriftCorrFact.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/VDriftCorrFact.h:22: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/WorkflowHelper.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/WorkflowHelper.h:22: Wrong include format for project header Framework/InputRecord.h [wrong-format-local]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/ZeroSuppression.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/ZeroSuppression.h:21: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Detectors/TPC/include/DataFormatsTPC/ZeroSuppression.h:22: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/ZeroSuppressionLinkBased.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/ZeroSuppressionLinkBased.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/dEdxInfo.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/dEdxInfo.h:18: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TPC/src/CalibdEdxCorrection.cxx`

```text
DataFormats/Detectors/TPC/src/CalibdEdxCorrection.cxx:24: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `DataFormats/Detectors/TPC/src/CompressedClusters.cxx`

```text
DataFormats/Detectors/TPC/src/CompressedClusters.cxx:16: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
DataFormats/Detectors/TPC/src/CompressedClusters.cxx:20: Wrong include format for external header TBuffer.h [wrong-format-external]
```

#### `DataFormats/Detectors/TPC/src/DCS.cxx`

```text
DataFormats/Detectors/TPC/src/DCS.cxx:19: Wrong include format for external header TLinearFitter.h [wrong-format-external]
DataFormats/Detectors/TPC/src/DCS.cxx:20: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `DataFormats/Detectors/TPC/src/LaserTrack.cxx`

```text
DataFormats/Detectors/TPC/src/LaserTrack.cxx:23: Wrong include format for external header TFile.h [wrong-format-external]
DataFormats/Detectors/TPC/src/LaserTrack.cxx:24: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `DataFormats/Detectors/TPC/test/testClusterHardware.cxx`

```text
DataFormats/Detectors/TPC/test/testClusterHardware.cxx:19: Explicit relative path ../include/DataFormatsTPC/ClusterHardware.h [explicit-relative-path]
```

#### `DataFormats/Detectors/TPC/test/testClusterNative.cxx`

```text
DataFormats/Detectors/TPC/test/testClusterNative.cxx:19: Explicit relative path ../include/DataFormatsTPC/ClusterNative.h [explicit-relative-path]
```

#### `DataFormats/Detectors/TPC/test/testCompressedClusters.cxx`

```text
DataFormats/Detectors/TPC/test/testCompressedClusters.cxx:19: Explicit relative path ../include/DataFormatsTPC/CompressedClusters.h [explicit-relative-path]
DataFormats/Detectors/TPC/test/testCompressedClusters.cxx:20: Explicit relative path ../include/DataFormatsTPC/CompressedClustersHelpers.h [explicit-relative-path]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/AngularResidHistos.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/AngularResidHistos.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/CalGain.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/CalGain.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/CalT0.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/CalT0.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/CalVdriftExB.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/CalVdriftExB.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/CalibratedTracklet.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/CalibratedTracklet.h:15: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Detectors/TRD/include/DataFormatsTRD/CalibratedTracklet.h:16: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/CompressedDigit.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/CompressedDigit.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/Detectors/TRD/include/DataFormatsTRD/CompressedDigit.h:19: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
DataFormats/Detectors/TRD/include/DataFormatsTRD/CompressedDigit.h:20: Wrong include format for external header gsl/span [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/CompressedHeader.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/CompressedHeader.h:28: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/Detectors/TRD/include/DataFormatsTRD/CompressedHeader.h:29: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/Constants.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/Constants.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/DcsCcdbObjects.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/DcsCcdbObjects.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/Digit.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/Digit.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/GainCalibHistos.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/GainCalibHistos.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/KrClusterTriggerRecord.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrClusterTriggerRecord.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/LinkRecord.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/LinkRecord.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/NoiseCalibration.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/NoiseCalibration.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/PHData.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/PHData.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/RawData.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/RawData.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/RawDataStats.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/RawDataStats.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/RecoInputContainer.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/RecoInputContainer.h:30: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/T0FitHistos.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/T0FitHistos.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/TrackTRD.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/TrackTRD.h:18: Incomplete absolute path GPUTRDTrack.h to GPU/GPUTracking/DataTypes/GPUTRDTrack.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/TrackTriggerRecord.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/TrackTriggerRecord.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/Tracklet64.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/Tracklet64.h:33: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Detectors/TRD/include/DataFormatsTRD/Tracklet64.h:34: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
DataFormats/Detectors/TRD/include/DataFormatsTRD/Tracklet64.h:35: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/TriggerRecord.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/TriggerRecord.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/src/Digit.cxx`

```text
DataFormats/Detectors/TRD/src/Digit.cxx:15: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/src/LinkRecord.cxx`

```text
DataFormats/Detectors/TRD/src/LinkRecord.cxx:13: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/src/RawData.cxx`

```text
DataFormats/Detectors/TRD/src/RawData.cxx:15: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `DataFormats/Detectors/TRD/src/Tracklet64.cxx`

```text
DataFormats/Detectors/TRD/src/Tracklet64.cxx:14: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `DataFormats/Detectors/Upgrades/ALICE3/FD3/include/DataFormatsFD3/Hit.h`

```text
DataFormats/Detectors/Upgrades/ALICE3/FD3/include/DataFormatsFD3/Hit.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/Detectors/Upgrades/ALICE3/FD3/include/DataFormatsFD3/Hit.h:21: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `DataFormats/Detectors/Upgrades/ALICE3/TRKFT3/common/include/DataFormatsTRKFT3/Digit.h`

```text
DataFormats/Detectors/Upgrades/ALICE3/TRKFT3/common/include/DataFormatsTRKFT3/Digit.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/Detectors/Upgrades/ALICE3/TRKFT3/common/include/DataFormatsTRKFT3/Hit.h`

```text
DataFormats/Detectors/Upgrades/ALICE3/TRKFT3/common/include/DataFormatsTRKFT3/Hit.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/Detectors/Upgrades/ALICE3/TRKFT3/common/include/DataFormatsTRKFT3/Hit.h:21: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `DataFormats/Detectors/ZDC/src/RecEventFlat.cxx`

```text
DataFormats/Detectors/ZDC/src/RecEventFlat.cxx:12: Wrong include format for external header TString.h [wrong-format-external]
```

#### `DataFormats/Headers/include/Headers/RDHAny.h`

```text
DataFormats/Headers/include/Headers/RDHAny.h:17: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/Parameters/src/GRPLHCIFData.cxx`

```text
DataFormats/Parameters/src/GRPLHCIFData.cxx:22: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Parameters/src/GRPMagField.cxx`

```text
DataFormats/Parameters/src/GRPMagField.cxx:16: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/Parameters/src/GRPTool.cxx`

```text
DataFormats/Parameters/src/GRPTool.cxx:21: Wrong include format for project header CommonUtils/NameConf.h [wrong-format-local]
DataFormats/Parameters/src/GRPTool.cxx:22: Wrong include format for project header DetectorsCommonDataFormats/DetID.h [wrong-format-local]
DataFormats/Parameters/src/GRPTool.cxx:23: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
DataFormats/Parameters/src/GRPTool.cxx:24: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
```

#### `DataFormats/QualityControl/include/DataFormatsQualityControl/QualityControlFlag.h`

```text
DataFormats/QualityControl/include/DataFormatsQualityControl/QualityControlFlag.h:27: Wrong include format for project header MathUtils/detail/Bracket.h [wrong-format-local]
DataFormats/QualityControl/include/DataFormatsQualityControl/QualityControlFlag.h:30: Wrong include format for external header DataFormatsQualityControl/FlagTypeFactory.h [wrong-format-external]
```

#### `DataFormats/QualityControl/include/DataFormatsQualityControl/QualityControlFlagCollection.h`

```text
DataFormats/QualityControl/include/DataFormatsQualityControl/QualityControlFlagCollection.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/QualityControl/src/FlagType.cxx`

```text
DataFormats/QualityControl/src/FlagType.cxx:13: Wrong include format for external header DataFormatsQualityControl/FlagTypeFactory.h [wrong-format-external]
```

#### `DataFormats/QualityControl/src/QualityControlFlagCollection.cxx`

```text
DataFormats/QualityControl/src/QualityControlFlagCollection.cxx:14: Wrong include format for external header DataFormatsQualityControl/FlagTypeFactory.h [wrong-format-external]
```

#### `DataFormats/QualityControl/test/testFlagTypes.cxx`

```text
DataFormats/QualityControl/test/testFlagTypes.cxx:23: Wrong include format for external header DataFormatsQualityControl/FlagTypeFactory.h [wrong-format-external]
```

#### `DataFormats/QualityControl/test/testQualityControlFlagCollection.cxx`

```text
DataFormats/QualityControl/test/testQualityControlFlagCollection.cxx:23: Wrong include format for external header DataFormatsQualityControl/FlagTypeFactory.h [wrong-format-external]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/BaseCluster.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/BaseCluster.h:15: Wrong include format for project header MathUtils/Cartesian.h [wrong-format-local]
DataFormats/Reconstruction/include/ReconstructionDataFormats/BaseCluster.h:16: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/DCA.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/DCA.h:15: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Reconstruction/include/ReconstructionDataFormats/DCA.h:16: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/GlobalFwdTrack.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/GlobalFwdTrack.h:20: Wrong include format for external header Math/SMatrix.h [wrong-format-external]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/GlobalTrackID.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/GlobalTrackID.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Reconstruction/include/ReconstructionDataFormats/GlobalTrackID.h:21: Incomplete absolute path GPUCommonBitSet.h to GPU/Utils/GPUCommonBitSet.h [incomplete-absolute-path]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/PID.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/PID.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Reconstruction/include/ReconstructionDataFormats/PID.h:24: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackFwd.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackFwd.h:22: Wrong include format for external header Math/SMatrix.h [wrong-format-external]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackHMP.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackHMP.h:15: Wrong include format for external header TMath.h [wrong-format-external]
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackHMP.h:16: Wrong include format for external header TVector2.h [wrong-format-external]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackLTIntegral.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackLTIntegral.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackLTIntegral.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackParametrization.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackParametrization.h:29: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackParametrization.h:30: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackParametrization.h:31: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackParametrization.h:32: Incomplete absolute path GPUROOTCartesianFwd.h to GPU/Common/GPUROOTCartesianFwd.h [incomplete-absolute-path]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackParametrizationWithError.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackParametrizationWithError.h:21: Wrong include format for project header MathUtils/Cartesian.h [wrong-format-local]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackUtils.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/TrackUtils.h:20: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/Vertex.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/Vertex.h:15: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/Reconstruction/include/ReconstructionDataFormats/Vertex.h:16: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
DataFormats/Reconstruction/include/ReconstructionDataFormats/Vertex.h:17: Wrong include format for project header MathUtils/Cartesian.h [wrong-format-local]
```

#### `DataFormats/Reconstruction/src/DCA.cxx`

```text
DataFormats/Reconstruction/src/DCA.cxx:12: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `DataFormats/Reconstruction/src/TrackFwd.cxx`

```text
DataFormats/Reconstruction/src/TrackFwd.cxx:15: Wrong include format for external header Math/MatrixFunctions.h [wrong-format-external]
DataFormats/Reconstruction/src/TrackFwd.cxx:16: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
DataFormats/Reconstruction/src/TrackFwd.cxx:16: Wrong include format for project header GPUCommonLogger.h [wrong-format-local]
```

#### `DataFormats/Reconstruction/src/TrackParametrization.cxx`

```text
DataFormats/Reconstruction/src/TrackParametrization.cxx:20: Wrong include format for project header MathUtils/Cartesian.h [wrong-format-local]
DataFormats/Reconstruction/src/TrackParametrization.cxx:21: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
DataFormats/Reconstruction/src/TrackParametrization.cxx:21: Wrong include format for project header GPUCommonLogger.h [wrong-format-local]
```

#### `DataFormats/Reconstruction/src/TrackParametrizationWithError.cxx`

```text
DataFormats/Reconstruction/src/TrackParametrizationWithError.cxx:16: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
DataFormats/Reconstruction/src/TrackParametrizationWithError.cxx:16: Wrong include format for project header GPUCommonLogger.h [wrong-format-local]
```

#### `DataFormats/TimeFrame/include/TimeFrame/TimeFrame.h`

```text
DataFormats/TimeFrame/include/TimeFrame/TimeFrame.h:16: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `DataFormats/TimeFrame/test/TimeFrameTest.cxx`

```text
DataFormats/TimeFrame/test/TimeFrameTest.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `DataFormats/common/include/CommonDataFormat/AbstractRef.h`

```text
DataFormats/common/include/CommonDataFormat/AbstractRef.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
DataFormats/common/include/CommonDataFormat/AbstractRef.h:20: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/common/include/CommonDataFormat/InteractionRecord.h`

```text
DataFormats/common/include/CommonDataFormat/InteractionRecord.h:17: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/common/include/CommonDataFormat/Pair.h`

```text
DataFormats/common/include/CommonDataFormat/Pair.h:15: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/common/include/CommonDataFormat/RangeReference.h`

```text
DataFormats/common/include/CommonDataFormat/RangeReference.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
DataFormats/common/include/CommonDataFormat/RangeReference.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/common/include/CommonDataFormat/TimeStamp.h`

```text
DataFormats/common/include/CommonDataFormat/TimeStamp.h:15: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
DataFormats/common/include/CommonDataFormat/TimeStamp.h:16: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `DataFormats/common/include/CommonDataFormat/Triplet.h`

```text
DataFormats/common/include/CommonDataFormat/Triplet.h:15: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/simulation/include/SimulationDataFormat/ConstMCTruthContainer.h`

```text
DataFormats/simulation/include/SimulationDataFormat/ConstMCTruthContainer.h:19: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
DataFormats/simulation/include/SimulationDataFormat/ConstMCTruthContainer.h:21: Wrong include format for project header Framework/Traits.h [wrong-format-local]
```

#### `DataFormats/simulation/include/SimulationDataFormat/DigitizationContext.h`

```text
DataFormats/simulation/include/SimulationDataFormat/DigitizationContext.h:22: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
DataFormats/simulation/include/SimulationDataFormat/DigitizationContext.h:22: Wrong include format for project header GPUCommonLogger.h [wrong-format-local]
DataFormats/simulation/include/SimulationDataFormat/DigitizationContext.h:24: Wrong include format for project header MathUtils/Cartesian.h [wrong-format-local]
DataFormats/simulation/include/SimulationDataFormat/DigitizationContext.h:25: Wrong include format for project header DataFormatsCalibration/MeanVertexObject.h [wrong-format-local]
DataFormats/simulation/include/SimulationDataFormat/DigitizationContext.h:26: Wrong include format for project header DataFormatsCTP/Digits.h [wrong-format-local]
```

#### `DataFormats/simulation/include/SimulationDataFormat/IOMCTruthContainerView.h`

```text
DataFormats/simulation/include/SimulationDataFormat/IOMCTruthContainerView.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/simulation/include/SimulationDataFormat/MCCompLabel.h`

```text
DataFormats/simulation/include/SimulationDataFormat/MCCompLabel.h:16: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/simulation/include/SimulationDataFormat/MCEventHeader.h`

```text
DataFormats/simulation/include/SimulationDataFormat/MCEventHeader.h:17: Wrong include format for external header FairMCEventHeader.h [wrong-format-external]
DataFormats/simulation/include/SimulationDataFormat/MCEventHeader.h:21: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `DataFormats/simulation/include/SimulationDataFormat/MCEventLabel.h`

```text
DataFormats/simulation/include/SimulationDataFormat/MCEventLabel.h:15: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/simulation/include/SimulationDataFormat/MCEventStats.h`

```text
DataFormats/simulation/include/SimulationDataFormat/MCEventStats.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `DataFormats/simulation/include/SimulationDataFormat/MCTrack.h`

```text
DataFormats/simulation/include/SimulationDataFormat/MCTrack.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/simulation/include/SimulationDataFormat/MCTrack.h:24: Wrong include format for external header TLorentzVector.h [wrong-format-external]
DataFormats/simulation/include/SimulationDataFormat/MCTrack.h:25: Wrong include format for external header TMCProcess.h [wrong-format-external]
DataFormats/simulation/include/SimulationDataFormat/MCTrack.h:26: Wrong include format for external header TMath.h [wrong-format-external]
DataFormats/simulation/include/SimulationDataFormat/MCTrack.h:27: Wrong include format for external header TParticle.h [wrong-format-external]
DataFormats/simulation/include/SimulationDataFormat/MCTrack.h:28: Wrong include format for external header TParticlePDG.h [wrong-format-external]
DataFormats/simulation/include/SimulationDataFormat/MCTrack.h:29: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `DataFormats/simulation/include/SimulationDataFormat/MCTruthContainer.h`

```text
DataFormats/simulation/include/SimulationDataFormat/MCTruthContainer.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `DataFormats/simulation/include/SimulationDataFormat/MCUtils.h`

```text
DataFormats/simulation/include/SimulationDataFormat/MCUtils.h:20: Wrong include format for project header SimulationDataFormat/MCTrack.h [wrong-format-local]
DataFormats/simulation/include/SimulationDataFormat/MCUtils.h:21: Wrong include format for project header SimulationDataFormat/ParticleStatus.h [wrong-format-local]
DataFormats/simulation/include/SimulationDataFormat/MCUtils.h:22: Wrong include format for external header TPDGCode.h [wrong-format-external]
DataFormats/simulation/include/SimulationDataFormat/MCUtils.h:23: Wrong include format for external header TParticle.h [wrong-format-external]
```

#### `DataFormats/simulation/include/SimulationDataFormat/O2DatabasePDG.h`

```text
DataFormats/simulation/include/SimulationDataFormat/O2DatabasePDG.h:21: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
DataFormats/simulation/include/SimulationDataFormat/O2DatabasePDG.h:22: Wrong include format for external header TParticlePDG.h [wrong-format-external]
```

#### `DataFormats/simulation/include/SimulationDataFormat/ParticleStatus.h`

```text
DataFormats/simulation/include/SimulationDataFormat/ParticleStatus.h:15: Wrong include format for external header TParticle.h [wrong-format-external]
```

#### `DataFormats/simulation/include/SimulationDataFormat/PrimaryChunk.h`

```text
DataFormats/simulation/include/SimulationDataFormat/PrimaryChunk.h:16: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
```

#### `DataFormats/simulation/include/SimulationDataFormat/TrackReference.h`

```text
DataFormats/simulation/include/SimulationDataFormat/TrackReference.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
DataFormats/simulation/include/SimulationDataFormat/TrackReference.h:18: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `DataFormats/simulation/src/ConstMCTruthContainer.cxx`

```text
DataFormats/simulation/src/ConstMCTruthContainer.cxx:12: Wrong include format for project header SimulationDataFormat/ConstMCTruthContainer.h [wrong-format-local]
DataFormats/simulation/src/ConstMCTruthContainer.cxx:13: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
DataFormats/simulation/src/ConstMCTruthContainer.cxx:14: Wrong include format for project header SimulationDataFormat/IOMCTruthContainerView.h [wrong-format-local]
DataFormats/simulation/src/ConstMCTruthContainer.cxx:15: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
```

#### `DataFormats/simulation/src/CustomStreamers.cxx`

```text
DataFormats/simulation/src/CustomStreamers.cxx:19: Wrong include format for external header TBuffer.h [wrong-format-external]
```

#### `DataFormats/simulation/src/DigitizationContext.cxx`

```text
DataFormats/simulation/src/DigitizationContext.cxx:20: Wrong include format for project header MathUtils/Cartesian.h [wrong-format-local]
DataFormats/simulation/src/DigitizationContext.cxx:21: Wrong include format for project header DataFormatsCalibration/MeanVertexObject.h [wrong-format-local]
```

#### `DataFormats/simulation/src/MCEventHeader.cxx`

```text
DataFormats/simulation/src/MCEventHeader.cxx:15: Wrong include format for external header FairRootManager.h [wrong-format-external]
```

#### `DataFormats/simulation/src/MCUtils.cxx`

```text
DataFormats/simulation/src/MCUtils.cxx:16: Wrong include format for project header SimulationDataFormat/MCUtils.h [wrong-format-local]
DataFormats/simulation/src/MCUtils.cxx:17: Wrong include format for project header SimulationDataFormat/MCGenProperties.h [wrong-format-local]
```

#### `DataFormats/simulation/test/MCTrack.cxx`

```text
DataFormats/simulation/test/MCTrack.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
DataFormats/simulation/test/MCTrack.cxx:19: Wrong include format for external header TParticle.h [wrong-format-external]
DataFormats/simulation/test/MCTrack.cxx:20: Wrong include format for external header TMCProcess.h [wrong-format-external]
```

#### `DataFormats/simulation/test/testBasicHits.cxx`

```text
DataFormats/simulation/test/testBasicHits.cxx:16: Wrong include format for external header Math/GenVector/Transform3D.h [wrong-format-external]
DataFormats/simulation/test/testBasicHits.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `DataFormats/simulation/test/testInteractionSampler.cxx`

```text
DataFormats/simulation/test/testInteractionSampler.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
DataFormats/simulation/test/testInteractionSampler.cxx:22: Wrong include format for external header TGrid.h [wrong-format-external]
```

#### `DataFormats/simulation/test/testMCGenStatus.cxx`

```text
DataFormats/simulation/test/testMCGenStatus.cxx:20: Wrong include format for external header TFile.h [wrong-format-external]
DataFormats/simulation/test/testMCGenStatus.cxx:21: Wrong include format for external header TParticle.h [wrong-format-external]
```

### Detectors

#### `Detectors/AOD/include/AODProducerWorkflow/AODMcProducerHelpers.h`

```text
Detectors/AOD/include/AODProducerWorkflow/AODMcProducerHelpers.h:18: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
Detectors/AOD/include/AODProducerWorkflow/AODMcProducerHelpers.h:19: Wrong include format for project header SimulationDataFormat/MCTrack.h [wrong-format-local]
Detectors/AOD/include/AODProducerWorkflow/AODMcProducerHelpers.h:20: Wrong include format for project header Framework/AnalysisDataModel.h [wrong-format-local]
Detectors/AOD/include/AODProducerWorkflow/AODMcProducerHelpers.h:21: Wrong include format for project header Framework/FunctionalHelpers.h [wrong-format-local]
Detectors/AOD/include/AODProducerWorkflow/AODMcProducerHelpers.h:22: Wrong include format for project header Framework/TableBuilder.h [wrong-format-local]
```

#### `Detectors/AOD/include/AODProducerWorkflow/AODProducerHelpers.h`

```text
Detectors/AOD/include/AODProducerWorkflow/AODProducerHelpers.h:21: Wrong include format for project header Framework/AnalysisHelpers.h [wrong-format-local]
```

#### `Detectors/AOD/include/AODProducerWorkflow/AODProducerWorkflowSpec.h`

```text
Detectors/AOD/include/AODProducerWorkflow/AODProducerWorkflowSpec.h:33: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/AOD/src/AODMcProducerHelpers.cxx`

```text
Detectors/AOD/src/AODMcProducerHelpers.cxx:16: Wrong include format for project header SimulationDataFormat/MCUtils.h [wrong-format-local]
Detectors/AOD/src/AODMcProducerHelpers.cxx:17: Wrong include format for project header Framework/AnalysisDataModel.h [wrong-format-local]
Detectors/AOD/src/AODMcProducerHelpers.cxx:18: Wrong include format for project header MathUtils/Utils.h [wrong-format-local]
```

#### `Detectors/AOD/src/AODMcProducerWorkflowSpec.cxx`

```text
Detectors/AOD/src/AODMcProducerWorkflowSpec.cxx:19: Incomplete absolute path O2Version.h to version/O2Version.h [incomplete-absolute-path]
Detectors/AOD/src/AODMcProducerWorkflowSpec.cxx:20: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/AOD/src/AODProducerWorkflowSpec.cxx`

```text
Detectors/AOD/src/AODProducerWorkflowSpec.cxx:86: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
Detectors/AOD/src/AODProducerWorkflowSpec.cxx:88: Incomplete absolute path O2Version.h to version/O2Version.h [incomplete-absolute-path]
Detectors/AOD/src/AODProducerWorkflowSpec.cxx:89: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/AOD/src/AODProducerWorkflowSpec.cxx:91: Wrong include format for external header Math/SMatrix.h [wrong-format-external]
Detectors/AOD/src/AODProducerWorkflowSpec.cxx:92: Wrong include format for external header TString.h [wrong-format-external]
Detectors/AOD/src/AODProducerWorkflowSpec.cxx:103: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Detectors/AOD/src/AODProducerWorkflowSpec.cxx:104: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `Detectors/AOD/src/StandaloneAODProducer.cxx`

```text
Detectors/AOD/src/StandaloneAODProducer.cxx:23: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/Align/Workflow/src/BarrelAlignmentSpec.cxx`

```text
Detectors/Align/Workflow/src/BarrelAlignmentSpec.cxx:21: Wrong include format for external header TMethodCall.h [wrong-format-external]
Detectors/Align/Workflow/src/BarrelAlignmentSpec.cxx:39: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
Detectors/Align/Workflow/src/BarrelAlignmentSpec.cxx:40: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
Detectors/Align/Workflow/src/BarrelAlignmentSpec.cxx:41: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
Detectors/Align/Workflow/src/BarrelAlignmentSpec.cxx:42: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
```

#### `Detectors/Align/include/Align/AlignableDetectorTRD.h`

```text
Detectors/Align/include/Align/AlignableDetectorTRD.h:21: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
```

#### `Detectors/Align/include/Align/Controller.h`

```text
Detectors/Align/include/Align/Controller.h:33: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/Align/src/AlignableDetectorTPC.cxx`

```text
Detectors/Align/src/AlignableDetectorTPC.cxx:27: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
Detectors/Align/src/AlignableDetectorTPC.cxx:29: Wrong include format for external header GPUParam.inc [wrong-format-external]
```

#### `Detectors/Align/src/AlignableDetectorTRD.cxx`

```text
Detectors/Align/src/AlignableDetectorTRD.cxx:29: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
```

#### `Detectors/Align/src/Controller.cxx`

```text
Detectors/Align/src/Controller.cxx:47: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
Detectors/Align/src/Controller.cxx:53: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
```

#### `Detectors/Base/include/DetectorsBase/BaseDPLDigitizer.h`

```text
Detectors/Base/include/DetectorsBase/BaseDPLDigitizer.h:18: Wrong include format for project header Framework/InitContext.h [wrong-format-local]
```

#### `Detectors/Base/include/DetectorsBase/DPLWorkflowUtils.h`

```text
Detectors/Base/include/DetectorsBase/DPLWorkflowUtils.h:35: Wrong include format for external header TROOT.h [wrong-format-external]
```

#### `Detectors/Base/include/DetectorsBase/Detector.h`

```text
Detectors/Base/include/DetectorsBase/Detector.h:24: Wrong include format for external header FairDetector.h [wrong-format-external]
Detectors/Base/include/DetectorsBase/Detector.h:25: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/Base/include/DetectorsBase/Detector.h:27: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Base/include/DetectorsBase/GeometryManager.h`

```text
Detectors/Base/include/DetectorsBase/GeometryManager.h:26: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `Detectors/Base/include/DetectorsBase/MatCell.h`

```text
Detectors/Base/include/DetectorsBase/MatCell.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/Base/include/DetectorsBase/MatCell.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `Detectors/Base/include/DetectorsBase/MatLayerCyl.h`

```text
Detectors/Base/include/DetectorsBase/MatLayerCyl.h:22: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/Base/include/DetectorsBase/MatLayerCyl.h:26: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
Detectors/Base/include/DetectorsBase/MatLayerCyl.h:27: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
Detectors/Base/include/DetectorsBase/MatLayerCyl.h:28: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/Base/include/DetectorsBase/MatLayerCylSet.h`

```text
Detectors/Base/include/DetectorsBase/MatLayerCylSet.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/Base/include/DetectorsBase/MatLayerCylSet.h:21: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
```

#### `Detectors/Base/include/DetectorsBase/MaterialManager.h`

```text
Detectors/Base/include/DetectorsBase/MaterialManager.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Base/include/DetectorsBase/O2Tessellated.h`

```text
Detectors/Base/include/DetectorsBase/O2Tessellated.h:15: Wrong include format for external header TGeoShape.h [wrong-format-external]
Detectors/Base/include/DetectorsBase/O2Tessellated.h:16: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/Base/include/DetectorsBase/O2Tessellated.h:17: Wrong include format for external header TGeoVector3.h [wrong-format-external]
Detectors/Base/include/DetectorsBase/O2Tessellated.h:18: Wrong include format for external header TGeoTypedefs.h [wrong-format-external]
Detectors/Base/include/DetectorsBase/O2Tessellated.h:19: Wrong include format for external header TGeoTessellated.h [wrong-format-external]
```

#### `Detectors/Base/include/DetectorsBase/Propagator.h`

```text
Detectors/Base/include/DetectorsBase/Propagator.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/Base/include/DetectorsBase/Propagator.h:21: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `Detectors/Base/include/DetectorsBase/Ray.h`

```text
Detectors/Base/include/DetectorsBase/Ray.h:18: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
Detectors/Base/include/DetectorsBase/Ray.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/Base/include/DetectorsBase/Ray.h:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/Base/include/DetectorsBase/Stack.h`

```text
Detectors/Base/include/DetectorsBase/Stack.h:20: Wrong include format for external header FairGenericStack.h [wrong-format-external]
Detectors/Base/include/DetectorsBase/Stack.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/Base/include/DetectorsBase/Stack.h:26: Wrong include format for external header TParticle.h [wrong-format-external]
```

#### `Detectors/Base/src/BaseDPLDigitizer.cxx`

```text
Detectors/Base/src/BaseDPLDigitizer.cxx:12: Wrong include format for project header DetectorsBase/BaseDPLDigitizer.h [wrong-format-local]
Detectors/Base/src/BaseDPLDigitizer.cxx:13: Wrong include format for project header SimConfig/DigiParams.h [wrong-format-local]
Detectors/Base/src/BaseDPLDigitizer.cxx:14: Wrong include format for project header DetectorsBase/GeometryManager.h [wrong-format-local]
Detectors/Base/src/BaseDPLDigitizer.cxx:15: Wrong include format for project header DataFormatsParameters/GRPObject.h [wrong-format-local]
Detectors/Base/src/BaseDPLDigitizer.cxx:16: Wrong include format for project header DetectorsBase/Propagator.h [wrong-format-local]
```

#### `Detectors/Base/src/Detector.cxx`

```text
Detectors/Base/src/Detector.cxx:21: Wrong include format for external header TString.h [wrong-format-external]
Detectors/Base/src/Detector.cxx:22: Wrong include format for external header TGeoManager.h [wrong-format-external]
```

#### `Detectors/Base/src/GeometryManager.cxx`

```text
Detectors/Base/src/GeometryManager.cxx:34: Wrong include format for external header TGeo2VecGeom/RootGeoManager.h [wrong-format-external]
```

#### `Detectors/Base/src/MatLayerCyl.cxx`

```text
Detectors/Base/src/MatLayerCyl.cxx:20: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `Detectors/Base/src/MatLayerCylSet.cxx`

```text
Detectors/Base/src/MatLayerCylSet.cxx:18: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `Detectors/Base/src/MaterialManager.cxx`

```text
Detectors/Base/src/MaterialManager.cxx:17: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/Base/src/MaterialManager.cxx:18: Wrong include format for external header TString.h [wrong-format-external]
Detectors/Base/src/MaterialManager.cxx:30: Wrong include format for external header rapidjson/document.h [wrong-format-external]
Detectors/Base/src/MaterialManager.cxx:31: Wrong include format for external header rapidjson/istreamwrapper.h [wrong-format-external]
Detectors/Base/src/MaterialManager.cxx:32: Wrong include format for external header rapidjson/ostreamwrapper.h [wrong-format-external]
Detectors/Base/src/MaterialManager.cxx:33: Wrong include format for external header rapidjson/prettywriter.h [wrong-format-external]
Detectors/Base/src/MaterialManager.cxx:35: Wrong include format for project header SimConfig/SimParams.h [wrong-format-local]
```

#### `Detectors/Base/src/O2Tessellated.cxx`

```text
Detectors/Base/src/O2Tessellated.cxx:21: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Base/src/O2Tessellated.cxx:22: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/Base/src/O2Tessellated.cxx:23: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Base/src/O2Tessellated.cxx:24: Wrong include format for external header TVirtualGeoPainter.h [wrong-format-external]
Detectors/Base/src/O2Tessellated.cxx:26: Wrong include format for external header TBuffer3D.h [wrong-format-external]
Detectors/Base/src/O2Tessellated.cxx:27: Wrong include format for external header TBuffer3DTypes.h [wrong-format-external]
Detectors/Base/src/O2Tessellated.cxx:28: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/Base/src/O2Tessellated.cxx:29: Wrong include format for external header TBuffer.h [wrong-format-external]
```

#### `Detectors/Base/src/Propagator.cxx`

```text
Detectors/Base/src/Propagator.cxx:13: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
Detectors/Base/src/Propagator.cxx:14: Incomplete absolute path GPUCommonConstants.h to GPU/Common/GPUCommonConstants.h [incomplete-absolute-path]
Detectors/Base/src/Propagator.cxx:15: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
Detectors/Base/src/Propagator.cxx:16: Incomplete absolute path GPUTPCGMPolynomialField.h to GPU/GPUTracking/DataTypes/GPUTPCGMPolynomialField.h [incomplete-absolute-path]
```

#### `Detectors/Base/src/Ray.cxx`

```text
Detectors/Base/src/Ray.cxx:16: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/Base/src/SimFieldUtils.cxx`

```text
Detectors/Base/src/SimFieldUtils.cxx:12: Wrong include format for project header DetectorsBase/SimFieldUtils.h [wrong-format-local]
Detectors/Base/src/SimFieldUtils.cxx:13: Wrong include format for project header Field/MagneticField.h [wrong-format-local]
Detectors/Base/src/SimFieldUtils.cxx:14: Wrong include format for project header Field/ALICE3MagneticField.h [wrong-format-local]
Detectors/Base/src/SimFieldUtils.cxx:15: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
Detectors/Base/src/SimFieldUtils.cxx:16: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
Detectors/Base/src/SimFieldUtils.cxx:17: Wrong include format for project header DataFormatsParameters/GRPMagField.h [wrong-format-local]
```

#### `Detectors/Base/src/Stack.cxx`

```text
Detectors/Base/src/Stack.cxx:18: Wrong include format for project header DetectorsBase/VMCSeederService.h [wrong-format-local]
Detectors/Base/src/Stack.cxx:22: Wrong include format for external header FairDetector.h [wrong-format-external]
Detectors/Base/src/Stack.cxx:24: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/Base/src/Stack.cxx:29: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Detectors/Base/src/Stack.cxx:30: Wrong include format for external header TParticle.h [wrong-format-external]
Detectors/Base/src/Stack.cxx:31: Wrong include format for external header TRefArray.h [wrong-format-external]
Detectors/Base/src/Stack.cxx:32: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/Base/src/Stack.cxx:33: Wrong include format for external header TMCProcess.h [wrong-format-external]
```

#### `Detectors/Base/src/TGeoGeometryUtils.cxx`

```text
Detectors/Base/src/TGeoGeometryUtils.cxx:16: Wrong include format for project header DetectorsBase/TGeoGeometryUtils.h [wrong-format-local]
```

#### `Detectors/Base/src/VMCSeederService.cxx`

```text
Detectors/Base/src/VMCSeederService.cxx:13: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/Base/src/VMCSeederService.cxx:15: Wrong include format for project header CommonUtils/ConfigurationMacroHelper.h [wrong-format-local]
```

#### `Detectors/Base/test/compareMatBudLUT.C`

```text
Detectors/Base/test/compareMatBudLUT.C:23: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `Detectors/Base/test/testHalfSpaceBox.cxx`

```text
Detectors/Base/test/testHalfSpaceBox.cxx:22: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Base/test/testHalfSpaceBox.cxx:23: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/Base/test/testHalfSpaceBox.cxx:24: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/Base/test/testHalfSpaceBox.cxx:25: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/Base/test/testHalfSpaceBox.cxx:26: Wrong include format for external header TGeoHalfSpace.h [wrong-format-external]
Detectors/Base/test/testHalfSpaceBox.cxx:27: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/Base/test/testHalfSpaceBox.cxx:28: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/Base/test/testHalfSpaceBox.cxx:29: Wrong include format for external header TRandom3.h [wrong-format-external]
Detectors/Base/test/testHalfSpaceBox.cxx:30: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/Base/test/testMatBudLUT.cxx`

```text
Detectors/Base/test/testMatBudLUT.cxx:18: Wrong include format for external header buildMatBudLUT.C [wrong-format-external]
```

#### `Detectors/Base/test/testO2Tessellated.cxx`

```text
Detectors/Base/test/testO2Tessellated.cxx:21: Wrong include format for external header TGeoShape.h [wrong-format-external]
```

#### `Detectors/Base/test/testStack.cxx`

```text
Detectors/Base/test/testStack.cxx:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/Base/test/testStack.cxx:20: Wrong include format for external header TMCProcess.h [wrong-format-external]
Detectors/Base/test/testStack.cxx:21: Wrong include format for external header TRefArray.h [wrong-format-external]
```

#### `Detectors/CADSupport/include/CADSupport/O2BVHAssembly.h`

```text
Detectors/CADSupport/include/CADSupport/O2BVHAssembly.h:17: Wrong include format for external header TGeoShapeAssembly.h [wrong-format-external]
```

#### `Detectors/CADSupport/include/CADSupport/O2BVHSurfaceSolid.h`

```text
Detectors/CADSupport/include/CADSupport/O2BVHSurfaceSolid.h:17: Wrong include format for external header TGeoBBox.h [wrong-format-external]
```

#### `Detectors/CADSupport/include/CADSupport/O2FlatCSG.h`

```text
Detectors/CADSupport/include/CADSupport/O2FlatCSG.h:17: Wrong include format for external header TGeoBBox.h [wrong-format-external]
```

#### `Detectors/CADSupport/include/CADSupport/O2SolidHarness.h`

```text
Detectors/CADSupport/include/CADSupport/O2SolidHarness.h:20: Wrong include format for external header TGeoShape.h [wrong-format-external]
```

#### `Detectors/CADSupport/src/CADGeometryUtils.cxx`

```text
Detectors/CADSupport/src/CADGeometryUtils.cxx:16: Wrong include format for project header CommonUtils/FileSystemUtils.h [wrong-format-local]
```

#### `Detectors/CADSupport/src/O2BVHAssembly.cxx`

```text
Detectors/CADSupport/src/O2BVHAssembly.cxx:16: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/CADSupport/src/O2BVHAssembly.cxx:17: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/CADSupport/src/O2BVHAssembly.cxx:18: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/CADSupport/src/O2BVHAssembly.cxx:19: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/CADSupport/src/O2BVHAssembly.cxx:20: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/CADSupport/src/O2BVHAssembly.cxx:23: Incomplete absolute path bvh2_third_party.h to Detectors/Base/src/bvh2_third_party.h [incomplete-absolute-path]
Detectors/CADSupport/src/O2BVHAssembly.cxx:24: Incomplete absolute path bvh2_extra_kernels.h to Detectors/Base/src/bvh2_extra_kernels.h [incomplete-absolute-path]
```

#### `Detectors/CADSupport/src/O2BVHSurfaceSolid.cxx`

```text
Detectors/CADSupport/src/O2BVHSurfaceSolid.cxx:19: Incomplete absolute path bvh2_third_party.h to Detectors/Base/src/bvh2_third_party.h [incomplete-absolute-path]
Detectors/CADSupport/src/O2BVHSurfaceSolid.cxx:20: Incomplete absolute path bvh2_extra_kernels.h to Detectors/Base/src/bvh2_extra_kernels.h [incomplete-absolute-path]
Detectors/CADSupport/src/O2BVHSurfaceSolid.cxx:22: Wrong include format for external header TBuffer.h [wrong-format-external]
Detectors/CADSupport/src/O2BVHSurfaceSolid.cxx:23: Wrong include format for external header TBuffer3D.h [wrong-format-external]
Detectors/CADSupport/src/O2BVHSurfaceSolid.cxx:24: Wrong include format for external header TBuffer3DTypes.h [wrong-format-external]
```

#### `Detectors/CADSupport/src/O2FlatCSG.cxx`

```text
Detectors/CADSupport/src/O2FlatCSG.cxx:19: Incomplete absolute path bvh2_third_party.h to Detectors/Base/src/bvh2_third_party.h [incomplete-absolute-path]
Detectors/CADSupport/src/O2FlatCSG.cxx:20: Incomplete absolute path bvh2_extra_kernels.h to Detectors/Base/src/bvh2_extra_kernels.h [incomplete-absolute-path]
Detectors/CADSupport/src/O2FlatCSG.cxx:22: Wrong include format for external header TGeoShape.h [wrong-format-external]
```

#### `Detectors/CADSupport/src/O2OverlapCheck.cxx`

```text
Detectors/CADSupport/src/O2OverlapCheck.cxx:21: Wrong include format for external header TGeoShape.h [wrong-format-external]
Detectors/CADSupport/src/O2OverlapCheck.cxx:22: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/CADSupport/src/O2OverlapCheck.cxx:23: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/CADSupport/src/O2OverlapCheck.cxx:24: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/CADSupport/src/O2OverlapCheck.cxx:25: Wrong include format for external header TGeoNode.h [wrong-format-external]
```

#### `Detectors/CADSupport/src/O2SolidHarness.cxx`

```text
Detectors/CADSupport/src/O2SolidHarness.cxx:17: Wrong include format for external header TClass.h [wrong-format-external]
Detectors/CADSupport/src/O2SolidHarness.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CADSupport/src/O2SolidHarness.cxx:19: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/CADSupport/src/O2SolidHarness.cxx:20: Wrong include format for external header TKey.h [wrong-format-external]
```

#### `Detectors/CADSupport/test/RepresentationBench.h`

```text
Detectors/CADSupport/test/RepresentationBench.h:47: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/CADSupport/test/RepresentationBench.h:48: Wrong include format for external header TGeoBoolNode.h [wrong-format-external]
Detectors/CADSupport/test/RepresentationBench.h:49: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/CADSupport/test/RepresentationBench.h:50: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/CADSupport/test/RepresentationBench.h:51: Wrong include format for external header TGeoShape.h [wrong-format-external]
Detectors/CADSupport/test/RepresentationBench.h:52: Wrong include format for external header TGeoTube.h [wrong-format-external]
```

#### `Detectors/CADSupport/test/XRayTransport.h`

```text
Detectors/CADSupport/test/XRayTransport.h:32: Wrong include format for external header TGeoShape.h [wrong-format-external]
```

#### `Detectors/CADSupport/test/runOverlapCensus.cxx`

```text
Detectors/CADSupport/test/runOverlapCensus.cxx:29: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/CADSupport/test/runOverlapCensus.cxx:30: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/CADSupport/test/runOverlapCensus.cxx:31: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/CADSupport/test/runOverlapCensus.cxx:32: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/CADSupport/test/runOverlapCensus.cxx:33: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/CADSupport/test/runOverlapCensus.cxx:34: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/CADSupport/test/runOverlapCensus.cxx:35: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/CADSupport/test/runSolidHarness.cxx`

```text
Detectors/CADSupport/test/runSolidHarness.cxx:28: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/CADSupport/test/runSolidHarness.cxx:29: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/CADSupport/test/runSolidHarness.cxx:30: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/CADSupport/test/runSolidHarness.cxx:31: Wrong include format for external header TGeoScaledShape.h [wrong-format-external]
```

#### `Detectors/CADSupport/test/runXRayBenchmark.cxx`

```text
Detectors/CADSupport/test/runXRayBenchmark.cxx:60: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/CADSupport/test/runXRayBenchmark.cxx:61: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/CADSupport/test/runXRayBenchmark.cxx:62: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/CADSupport/test/runXRayBenchmark.cxx:63: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/CADSupport/test/runXRayBenchmark.cxx:64: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/CADSupport/test/runXRayBenchmark.cxx:65: Wrong include format for external header TGeoNavigator.h [wrong-format-external]
Detectors/CADSupport/test/runXRayBenchmark.cxx:66: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/CADSupport/test/runXRayBenchmark.cxx:67: Wrong include format for external header TGeoSphere.h [wrong-format-external]
Detectors/CADSupport/test/runXRayBenchmark.cxx:68: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/CADSupport/test/runXRayBenchmark.cxx:69: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/CADSupport/test/testBVHAssembly.cxx`

```text
Detectors/CADSupport/test/testBVHAssembly.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CADSupport/test/testBVHAssembly.cxx:22: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/CADSupport/test/testBVHAssembly.cxx:23: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/CADSupport/test/testBVHAssembly.cxx:24: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/CADSupport/test/testBVHAssembly.cxx:25: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/CADSupport/test/testBVHAssembly.cxx:26: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/CADSupport/test/testBVHAssembly.cxx:27: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/CADSupport/test/testBVHAssembly.cxx:28: Wrong include format for external header TGeoShapeAssembly.h [wrong-format-external]
Detectors/CADSupport/test/testBVHAssembly.cxx:29: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/CADSupport/test/testBVHSurfaceSolid.cxx`

```text
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:23: Explicit relative path ../src/BoundedSurface.h [explicit-relative-path]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:25: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:26: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:27: Wrong include format for external header TGeoBoolNode.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:28: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:29: Wrong include format for external header TGeoCone.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:30: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:31: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:32: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:33: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:34: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:35: Wrong include format for external header TGeoShape.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:36: Wrong include format for external header TGeoSphere.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:37: Wrong include format for external header TGeoTorus.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:38: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:39: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:40: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/CADSupport/test/testBVHSurfaceSolid.cxx:41: Wrong include format for external header TNamed.h [wrong-format-external]
```

#### `Detectors/CADSupport/test/testFlatCSG.cxx`

```text
Detectors/CADSupport/test/testFlatCSG.cxx:22: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CADSupport/test/testFlatCSG.cxx:23: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/CADSupport/test/testFlatCSG.cxx:24: Wrong include format for external header TGeoShape.h [wrong-format-external]
Detectors/CADSupport/test/testFlatCSG.cxx:25: Wrong include format for external header TGeoTorus.h [wrong-format-external]
Detectors/CADSupport/test/testFlatCSG.cxx:26: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/CADSupport/test/testFlatCSG.cxx:27: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/CADSupport/tools/g4_nist_database/nist_export_all.cxx`

```text
Detectors/CADSupport/tools/g4_nist_database/nist_export_all.cxx:22: Wrong include format for external header G4NistManager.hh [wrong-format-external]
Detectors/CADSupport/tools/g4_nist_database/nist_export_all.cxx:23: Wrong include format for external header G4Material.hh [wrong-format-external]
Detectors/CADSupport/tools/g4_nist_database/nist_export_all.cxx:24: Wrong include format for external header G4Element.hh [wrong-format-external]
Detectors/CADSupport/tools/g4_nist_database/nist_export_all.cxx:25: Wrong include format for external header G4SystemOfUnits.hh [wrong-format-external]
```

#### `Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVBadMapCalibDevice.h`

```text
Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVBadMapCalibDevice.h:24: Wrong include format for external header TH2.h [wrong-format-external]
```

#### `Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVGainCalibDevice.h`

```text
Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVGainCalibDevice.h:22: Wrong include format for external header TH2.h [wrong-format-external]
```

#### `Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVPedestalCalibDevice.h`

```text
Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVPedestalCalibDevice.h:24: Wrong include format for external header TH2.h [wrong-format-external]
```

#### `Detectors/CPV/calib/CPVCalibWorkflow/src/CPVGainCalibDevice.cxx`

```text
Detectors/CPV/calib/CPVCalibWorkflow/src/CPVGainCalibDevice.cxx:31: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `Detectors/CPV/calib/macros/PostBadMapCCDB.C`

```text
Detectors/CPV/calib/macros/PostBadMapCCDB.C:13: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/CPV/calib/macros/PostCalibCCDB.C`

```text
Detectors/CPV/calib/macros/PostCalibCCDB.C:13: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CPV/calib/macros/PostCalibCCDB.C:14: Wrong include format for external header TH2F.h [wrong-format-external]
```

#### `Detectors/CPV/calib/macros/makeBadMapFromPedestalRun.C`

```text
Detectors/CPV/calib/macros/makeBadMapFromPedestalRun.C:3: Wrong include format for external header TH2I.h [wrong-format-external]
Detectors/CPV/calib/macros/makeBadMapFromPedestalRun.C:4: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/CPV/calib/macros/readBadChannelMapFromCCDB.C`

```text
Detectors/CPV/calib/macros/readBadChannelMapFromCCDB.C:3: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/CPV/calib/macros/readBadChannelMapFromCCDB.C:4: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/CPV/calib/macros/readCalibParamsFromCCDB.C`

```text
Detectors/CPV/calib/macros/readCalibParamsFromCCDB.C:3: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/CPV/calib/macros/readCalibParamsFromCCDB.C:4: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/CPV/calib/macros/readGainCalibDataFromCCDB.C`

```text
Detectors/CPV/calib/macros/readGainCalibDataFromCCDB.C:3: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/CPV/calib/macros/readGainCalibDataFromCCDB.C:4: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/CPV/calib/macros/readPedEfficienciesFromCCDB.C`

```text
Detectors/CPV/calib/macros/readPedEfficienciesFromCCDB.C:3: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/CPV/calib/macros/readPedEfficienciesFromCCDB.C:4: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/CPV/calib/macros/readPedEfficienciesFromCCDB.C:5: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/CPV/calib/macros/readPedestalsFromCCDB.C`

```text
Detectors/CPV/calib/macros/readPedestalsFromCCDB.C:3: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/CPV/calib/macros/readPedestalsFromCCDB.C:4: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/CPV/calib/macros/readPedestalsFromCCDB.C:5: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/CPV/calib/macros/readThresholdsFEEFromCCDB.C`

```text
Detectors/CPV/calib/macros/readThresholdsFEEFromCCDB.C:3: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/CPV/calib/macros/readThresholdsFEEFromCCDB.C:4: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/CPV/calib/macros/readThresholdsFEEFromCCDB.C:5: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/CPV/reconstruction/src/RawDecoder.cxx`

```text
Detectors/CPV/reconstruction/src/RawDecoder.cxx:15: Wrong include format for external header InfoLogger/InfoLogger.hxx [wrong-format-external]
```

#### `Detectors/CPV/simulation/include/CPVSimulation/Detector.h`

```text
Detectors/CPV/simulation/include/CPVSimulation/Detector.h:18: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/CPV/simulation/include/CPVSimulation/Detector.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/CPV/simulation/include/CPVSimulation/RawWriter.h`

```text
Detectors/CPV/simulation/include/CPVSimulation/RawWriter.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/CPV/simulation/src/Detector.cxx`

```text
Detectors/CPV/simulation/src/Detector.cxx:16: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/CPV/simulation/src/Detector.cxx:17: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/CPV/simulation/src/Detector.cxx:18: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/CPV/simulation/src/Detector.cxx:19: Wrong include format for external header TGeoPhysicalNode.h [wrong-format-external]
Detectors/CPV/simulation/src/Detector.cxx:21: Wrong include format for external header FairGeoNode.h [wrong-format-external]
Detectors/CPV/simulation/src/Detector.cxx:22: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/CPV/simulation/src/Detector.cxx:23: Wrong include format for external header FairVolume.h [wrong-format-external]
```

#### `Detectors/CPV/simulation/src/GeometryParams.cxx`

```text
Detectors/CPV/simulation/src/GeometryParams.cxx:13: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/CPV/testsimulation/drawCPVgeometry.C`

```text
Detectors/CPV/testsimulation/drawCPVgeometry.C:5: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/CPV/testsimulation/drawCPVgeometry.C:9: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/CPV/testsimulation/drawCPVgeometry.C:10: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/CPV/testsimulation/drawCPVgeometry.C:11: Wrong include format for external header TString.h [wrong-format-external]
Detectors/CPV/testsimulation/drawCPVgeometry.C:12: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/CPV/testsimulation/plot_clu_cpv.C`

```text
Detectors/CPV/testsimulation/plot_clu_cpv.C:5: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_clu_cpv.C:7: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_clu_cpv.C:8: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_clu_cpv.C:10: Wrong include format for external header FairFileSource.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_clu_cpv.C:12: Wrong include format for external header FairRunAna.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_clu_cpv.C:14: Wrong include format for external header FairParRootFileIo.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_clu_cpv.C:15: Wrong include format for external header FairSystemInfo.h [wrong-format-external]
```

#### `Detectors/CPV/testsimulation/plot_dig_cpv.C`

```text
Detectors/CPV/testsimulation/plot_dig_cpv.C:5: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_dig_cpv.C:7: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_dig_cpv.C:8: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_dig_cpv.C:9: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_dig_cpv.C:11: Wrong include format for external header FairFileSource.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_dig_cpv.C:13: Wrong include format for external header FairRunAna.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_dig_cpv.C:15: Wrong include format for external header FairParRootFileIo.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_dig_cpv.C:16: Wrong include format for external header FairSystemInfo.h [wrong-format-external]
```

#### `Detectors/CPV/testsimulation/plot_hit_cpv.C`

```text
Detectors/CPV/testsimulation/plot_hit_cpv.C:4: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_hit_cpv.C:6: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_hit_cpv.C:7: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_hit_cpv.C:9: Wrong include format for external header FairFileSource.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_hit_cpv.C:11: Wrong include format for external header FairRunAna.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_hit_cpv.C:12: Wrong include format for external header FairParRootFileIo.h [wrong-format-external]
Detectors/CPV/testsimulation/plot_hit_cpv.C:13: Wrong include format for external header FairSystemInfo.h [wrong-format-external]
```

#### `Detectors/CPV/workflow/include/CPVWorkflow/ClusterReaderSpec.h`

```text
Detectors/CPV/workflow/include/CPVWorkflow/ClusterReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CPV/workflow/include/CPVWorkflow/ClusterReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/CPV/workflow/include/CPVWorkflow/DigitReaderSpec.h`

```text
Detectors/CPV/workflow/include/CPVWorkflow/DigitReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CPV/workflow/include/CPVWorkflow/DigitReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/CTF/utils/convCTFDict.C`

```text
Detectors/CTF/utils/convCTFDict.C:14: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
```

#### `Detectors/CTP/macro/CheckAOD2CTPDigits.C`

```text
Detectors/CTP/macro/CheckAOD2CTPDigits.C:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CTP/macro/CheckAOD2CTPDigits.C:20: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/CTP/macro/CheckAOD2CTPDigits.C:24: Wrong include format for external header TKey.h [wrong-format-external]
Detectors/CTP/macro/CheckAOD2CTPDigits.C:25: Wrong include format for external header TTreeReader.h [wrong-format-external]
Detectors/CTP/macro/CheckAOD2CTPDigits.C:26: Wrong include format for external header TTreeReaderValue.h [wrong-format-external]
```

#### `Detectors/CTP/macro/CheckAOD2CTPDigitsII.C`

```text
Detectors/CTP/macro/CheckAOD2CTPDigitsII.C:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CTP/macro/CheckAOD2CTPDigitsII.C:20: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/CTP/macro/CheckAOD2CTPDigitsII.C:24: Wrong include format for external header TKey.h [wrong-format-external]
Detectors/CTP/macro/CheckAOD2CTPDigitsII.C:25: Wrong include format for external header TTreeReader.h [wrong-format-external]
Detectors/CTP/macro/CheckAOD2CTPDigitsII.C:26: Wrong include format for external header TTreeReaderValue.h [wrong-format-external]
```

#### `Detectors/CTP/macro/CheckCTPDigits.C`

```text
Detectors/CTP/macro/CheckCTPDigits.C:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CTP/macro/CheckCTPDigits.C:20: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/CTP/macro/CheckCTPDigits.C:24: Wrong include format for external header TKey.h [wrong-format-external]
Detectors/CTP/macro/CheckCTPDigits.C:25: Wrong include format for external header TTreeReader.h [wrong-format-external]
Detectors/CTP/macro/CheckCTPDigits.C:26: Wrong include format for external header TTreeReaderValue.h [wrong-format-external]
```

#### `Detectors/CTP/macro/CreateBKForRun.C`

```text
Detectors/CTP/macro/CreateBKForRun.C:15: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
Detectors/CTP/macro/CreateBKForRun.C:16: Wrong include format for project header DataFormatsCTP/Configuration.h [wrong-format-local]
Detectors/CTP/macro/CreateBKForRun.C:17: Wrong include format for project header DataFormatsParameters/GRPLHCIFData.h [wrong-format-local]
```

#### `Detectors/CTP/macro/GetAndSave.C`

```text
Detectors/CTP/macro/GetAndSave.C:23: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CTP/macro/GetAndSave.C:24: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/CTP/macro/GetRates.C`

```text
Detectors/CTP/macro/GetRates.C:13: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
Detectors/CTP/macro/GetRates.C:14: Wrong include format for project header DataFormatsCTP/Configuration.h [wrong-format-local]
```

#### `Detectors/CTP/macro/GetScalersForRun.C`

```text
Detectors/CTP/macro/GetScalersForRun.C:14: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
Detectors/CTP/macro/GetScalersForRun.C:15: Wrong include format for project header DataFormatsCTP/Configuration.h [wrong-format-local]
Detectors/CTP/macro/GetScalersForRun.C:16: Wrong include format for project header DataFormatsParameters/GRPLHCIFData.h [wrong-format-local]
Detectors/CTP/macro/GetScalersForRun.C:17: Wrong include format for external header Common/CCDB/ctpRateFetcher.h [wrong-format-external]
```

#### `Detectors/CTP/macro/PlotPbLumi.C`

```text
Detectors/CTP/macro/PlotPbLumi.C:24: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/CTP/macro/PlotPbLumi.C:25: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/CTP/macro/PlotPbLumi.C:26: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/CTP/macro/PlotPbLumi.C:27: Wrong include format for external header TStyle.h [wrong-format-external]
```

#### `Detectors/CTP/macro/ReadCTPRunScalersFromFile.C`

```text
Detectors/CTP/macro/ReadCTPRunScalersFromFile.C:22: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CTP/macro/ReadCTPRunScalersFromFile.C:23: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/CTP/macro/TestConfig.C`

```text
Detectors/CTP/macro/TestConfig.C:13: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
Detectors/CTP/macro/TestConfig.C:14: Wrong include format for project header DataFormatsCTP/Configuration.h [wrong-format-local]
```

#### `Detectors/CTP/macro/TestFetcher.C`

```text
Detectors/CTP/macro/TestFetcher.C:13: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
Detectors/CTP/macro/TestFetcher.C:14: Wrong include format for project header DataFormatsCTP/Configuration.h [wrong-format-local]
Detectors/CTP/macro/TestFetcher.C:15: Wrong include format for project header DataFormatsCTP/CTPRateFetcher.h [wrong-format-local]
```

#### `Detectors/CTP/macro/TestGetRates.C`

```text
Detectors/CTP/macro/TestGetRates.C:13: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
Detectors/CTP/macro/TestGetRates.C:14: Wrong include format for project header DataFormatsCTP/Configuration.h [wrong-format-local]
Detectors/CTP/macro/TestGetRates.C:15: Wrong include format for project header DataFormatsCTP/CTPRateFetcher.h [wrong-format-local]
```

#### `Detectors/CTP/macro/dumpCTPRO.C`

```text
Detectors/CTP/macro/dumpCTPRO.C:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CTP/macro/dumpCTPRO.C:20: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/CTP/macro/dumpCTPRO.C:24: Wrong include format for external header TKey.h [wrong-format-external]
Detectors/CTP/macro/dumpCTPRO.C:25: Wrong include format for external header TTreeReader.h [wrong-format-external]
Detectors/CTP/macro/dumpCTPRO.C:26: Wrong include format for external header TTreeReaderValue.h [wrong-format-external]
```

#### `Detectors/CTP/simulation/include/CTPSimulation/Digits2Raw.h`

```text
Detectors/CTP/simulation/include/CTPSimulation/Digits2Raw.h:23: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/CTP/simulation/src/Digitizer.cxx`

```text
Detectors/CTP/simulation/src/Digitizer.cxx:16: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/CTP/workflowIO/src/DigitReaderSpec.cxx`

```text
Detectors/CTP/workflowIO/src/DigitReaderSpec.cxx:14: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/CTP/workflowIO/src/DigitReaderSpec.cxx:15: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/CTP/workflowLumi/src/RawDecoderSpec.cxx`

```text
Detectors/CTP/workflowLumi/src/RawDecoderSpec.cxx:25: Wrong include format for project header DataFormatsParameters/GRPLHCIFData.h [wrong-format-local]
```

#### `Detectors/CTP/workflowScalers/include/CTPWorkflowScalers/RunManager.h`

```text
Detectors/CTP/workflowScalers/include/CTPWorkflowScalers/RunManager.h:19: Wrong include format for external header BookkeepingApi/BkpClientFactory.h [wrong-format-external]
Detectors/CTP/workflowScalers/include/CTPWorkflowScalers/RunManager.h:20: Wrong include format for external header BookkeepingApi/BkpClient.h [wrong-format-external]
```

#### `Detectors/CTP/workflowScalers/src/ctp-bk-write.cxx`

```text
Detectors/CTP/workflowScalers/src/ctp-bk-write.cxx:30: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
Detectors/CTP/workflowScalers/src/ctp-bk-write.cxx:32: Wrong include format for external header BookkeepingApi/BkpClientFactory.h [wrong-format-external]
Detectors/CTP/workflowScalers/src/ctp-bk-write.cxx:33: Wrong include format for external header BookkeepingApi/BkpClient.h [wrong-format-external]
```

#### `Detectors/CTP/workflowScalers/src/ctp-ccdb-orbit.cxx`

```text
Detectors/CTP/workflowScalers/src/ctp-ccdb-orbit.cxx:30: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
```

#### `Detectors/CTP/workflowScalers/src/ctp-proxy.cxx`

```text
Detectors/CTP/workflowScalers/src/ctp-proxy.cxx:46: Wrong include format for external header BookkeepingApi/BkpClient.h [wrong-format-external]
```

#### `Detectors/Calibration/testMacros/populateCCDB.cxx`

```text
Detectors/Calibration/testMacros/populateCCDB.cxx:15: Wrong include format for external header populateCCDB.C [wrong-format-external]
```

#### `Detectors/Calibration/testMacros/retrieveFromCCDB.C`

```text
Detectors/Calibration/testMacros/retrieveFromCCDB.C:15: Wrong include format for external header populateCCDB.C [wrong-format-external]
```

#### `Detectors/Calibration/testMacros/retrieveFromCCDB.cxx`

```text
Detectors/Calibration/testMacros/retrieveFromCCDB.cxx:15: Wrong include format for external header retrieveFromCCDB.C [wrong-format-external]
```

#### `Detectors/DCS/include/DetectorsDCS/DataPointCompositeObject.h`

```text
Detectors/DCS/include/DetectorsDCS/DataPointCompositeObject.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h`

```text
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:29: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/DCS/include/DetectorsDCS/DataPointValue.h`

```text
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:32: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/DCS/testWorkflow/macros/makeCCDBEntryForDCS.C`

```text
Detectors/DCS/testWorkflow/macros/makeCCDBEntryForDCS.C:14: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/DCS/testWorkflow/src/DCSDataReplaySpec.cxx`

```text
Detectors/DCS/testWorkflow/src/DCSDataReplaySpec.cxx:21: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/EMCAL/base/include/EMCALBase/Geometry.h`

```text
Detectors/EMCAL/base/include/EMCALBase/Geometry.h:17: Incomplete absolute path GPUROOTCartesianFwd.h to GPU/Common/GPUROOTCartesianFwd.h [incomplete-absolute-path]
```

#### `Detectors/EMCAL/base/include/EMCALBase/Mapper.h`

```text
Detectors/EMCAL/base/include/EMCALBase/Mapper.h:24: Wrong include format for external header fmt/format.h [wrong-format-external]
Detectors/EMCAL/base/include/EMCALBase/Mapper.h:25: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/base/include/EMCALBase/Mapper.h:26: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/base/src/Geometry.cxx`

```text
Detectors/EMCAL/base/src/Geometry.cxx:17: Incomplete absolute path GPUROOTCartesianFwd.h to GPU/Common/GPUROOTCartesianFwd.h [incomplete-absolute-path]
```

#### `Detectors/EMCAL/base/src/ShishKebabTrd1Module.cxx`

```text
Detectors/EMCAL/base/src/ShishKebabTrd1Module.cxx:14: Wrong include format for external header RStringView.h [wrong-format-external]
```

#### `Detectors/EMCAL/base/test/testMapper.cxx`

```text
Detectors/EMCAL/base/test/testMapper.cxx:16: Wrong include format for project header DataFormatsEMCAL/Constants.h [wrong-format-local]
Detectors/EMCAL/base/test/testMapper.cxx:22: Wrong include format for external header RStringView.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/CalibDB.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/CalibDB.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/EMCAL/calib/include/EMCALCalib/CalibDB.h:19: Wrong include format for external header RStringView.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/CellRecalibrator.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/CellRecalibrator.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/EMCAL/calib/include/EMCALCalib/CellRecalibrator.h:23: Wrong include format for project header DataFormatsEMCAL/Constants.h [wrong-format-local]
Detectors/EMCAL/calib/include/EMCALCalib/CellRecalibrator.h:24: Wrong include format for project header EMCALCalib/BadChannelMap.h [wrong-format-local]
Detectors/EMCAL/calib/include/EMCALCalib/CellRecalibrator.h:25: Wrong include format for project header EMCALCalib/TimeCalibrationParams.h [wrong-format-local]
Detectors/EMCAL/calib/include/EMCALCalib/CellRecalibrator.h:26: Wrong include format for project header EMCALCalib/GainCalibrationFactors.h [wrong-format-local]
```

#### `Detectors/EMCAL/calib/macros/BadChannelMap_CCDBApitest.C`

```text
Detectors/EMCAL/calib/macros/BadChannelMap_CCDBApitest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/BadChannelMap_CalibDBtest.C`

```text
Detectors/EMCAL/calib/macros/BadChannelMap_CalibDBtest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/GainCalibrationFactors_CCDBApiTest.C`

```text
Detectors/EMCAL/calib/macros/GainCalibrationFactors_CCDBApiTest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/calib/macros/GainCalibrationFactors_CCDBApiTest.C:16: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/EMCAL/calib/macros/GainCalibrationFactors_CCDBApiTest.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/GainCalibrationFactors_CalibDBTest.C`

```text
Detectors/EMCAL/calib/macros/GainCalibrationFactors_CalibDBTest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/calib/macros/GainCalibrationFactors_CalibDBTest.C:16: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/EMCAL/calib/macros/GainCalibrationFactors_CalibDBTest.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/ReadTestBadChannelMap_CCDBApi.C`

```text
Detectors/EMCAL/calib/macros/ReadTestBadChannelMap_CCDBApi.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/TempCalibParamSM_CCDBApiTest.C`

```text
Detectors/EMCAL/calib/macros/TempCalibParamSM_CCDBApiTest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TempCalibParamSM_CCDBApiTest.C:16: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TempCalibParamSM_CCDBApiTest.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/TempCalibParamSM_CalibDBTest.C`

```text
Detectors/EMCAL/calib/macros/TempCalibParamSM_CalibDBTest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TempCalibParamSM_CalibDBTest.C:16: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TempCalibParamSM_CalibDBTest.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/TempCalibrationParams_CCDBApiTest.C`

```text
Detectors/EMCAL/calib/macros/TempCalibrationParams_CCDBApiTest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TempCalibrationParams_CCDBApiTest.C:16: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TempCalibrationParams_CCDBApiTest.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/TempCalibrationParams_CalibDBTest.C`

```text
Detectors/EMCAL/calib/macros/TempCalibrationParams_CalibDBTest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TempCalibrationParams_CalibDBTest.C:16: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TempCalibrationParams_CalibDBTest.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/TimeCalibParamsL1Phase_CCDBApiTest.C`

```text
Detectors/EMCAL/calib/macros/TimeCalibParamsL1Phase_CCDBApiTest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TimeCalibParamsL1Phase_CCDBApiTest.C:16: Wrong include format for external header TH1C.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TimeCalibParamsL1Phase_CCDBApiTest.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/TimeCalibParamsL1Phase_CalibDBTest.C`

```text
Detectors/EMCAL/calib/macros/TimeCalibParamsL1Phase_CalibDBTest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TimeCalibParamsL1Phase_CalibDBTest.C:16: Wrong include format for external header TH1C.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TimeCalibParamsL1Phase_CalibDBTest.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/TimeCalibrationParams_CCDBApiTest.C`

```text
Detectors/EMCAL/calib/macros/TimeCalibrationParams_CCDBApiTest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TimeCalibrationParams_CCDBApiTest.C:16: Wrong include format for external header TH1S.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TimeCalibrationParams_CCDBApiTest.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/macros/TimeCalibrationParams_CalibDBTest.C`

```text
Detectors/EMCAL/calib/macros/TimeCalibrationParams_CalibDBTest.C:15: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TimeCalibrationParams_CalibDBTest.C:16: Wrong include format for external header TH1S.h [wrong-format-external]
Detectors/EMCAL/calib/macros/TimeCalibrationParams_CalibDBTest.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/src/CellRecalibrator.cxx`

```text
Detectors/EMCAL/calib/src/CellRecalibrator.cxx:13: Wrong include format for project header EMCALCalib/CellRecalibrator.h [wrong-format-local]
```

#### `Detectors/EMCAL/calib/src/ElmbMeasurement.cxx`

```text
Detectors/EMCAL/calib/src/ElmbMeasurement.cxx:14: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/test/testTempCalibration.cxx`

```text
Detectors/EMCAL/calib/test/testTempCalibration.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/EMCAL/calib/test/testTempCalibration.cxx:19: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/EMCAL/calib/test/testTempCalibration.cxx:20: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calib/test/testTimeCalibration.cxx`

```text
Detectors/EMCAL/calib/test/testTimeCalibration.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/EMCAL/calib/test/testTimeCalibration.cxx:19: Wrong include format for external header TH1S.h [wrong-format-external]
Detectors/EMCAL/calib/test/testTimeCalibration.cxx:20: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/EMCAL/calibration/include/EMCALCalibration/PedestalProcessorData.h`

```text
Detectors/EMCAL/calibration/include/EMCALCalibration/PedestalProcessorData.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/calibration/macros/makeEMCALCCDBEntryForDCS.C`

```text
Detectors/EMCAL/calibration/macros/makeEMCALCCDBEntryForDCS.C:14: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/EMCAL/calibration/run/runCalibOffline.cxx`

```text
Detectors/EMCAL/calibration/run/runCalibOffline.cxx:27: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/EMCAL/calibration/run/runCalibOffline.cxx:28: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/EMCAL/calibration/run/runCalibOffline.cxx:29: Wrong include format for external header TH2.h [wrong-format-external]
```

#### `Detectors/EMCAL/doxymodules.h`

```text
Detectors/EMCAL/doxymodules.h:0: Unused header [unused]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/Bunch.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/Bunch.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/Channel.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/Channel.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/Clusterizer.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/Clusterizer.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/ClusterizerParameters.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/ClusterizerParameters.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/DigitReader.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/DigitReader.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/FastORTimeSeries.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/FastORTimeSeries.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RawPayload.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RawPayload.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RecoContainer.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RecoContainer.h:27: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RecoContainer.h:28: Wrong include format for project header DataFormatsEMCAL/Cell.h [wrong-format-local]
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RecoContainer.h:29: Wrong include format for project header EMCALBase/TriggerMappingV2.h [wrong-format-local]
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RecoContainer.h:30: Wrong include format for project header EMCALReconstruction/FastORTimeSeries.h [wrong-format-local]
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RecoContainer.h:31: Wrong include format for project header EMCALReconstruction/TRUDataHandler.h [wrong-format-local]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RecoParam.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RecoParam.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/TRUDataHandler.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/TRUDataHandler.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/macros/RawFitterTESTMulti.C`

```text
Detectors/EMCAL/reconstruction/macros/RawFitterTESTMulti.C:17: Wrong include format for external header RStringView.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/macros/RawFitterTESTs.C`

```text
Detectors/EMCAL/reconstruction/macros/RawFitterTESTs.C:17: Wrong include format for external header RStringView.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/src/CaloFitResults.cxx`

```text
Detectors/EMCAL/reconstruction/src/CaloFitResults.cxx:16: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/src/CaloRawFitter.cxx`

```text
Detectors/EMCAL/reconstruction/src/CaloRawFitter.cxx:19: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/src/CaloRawFitterGamma2.cxx`

```text
Detectors/EMCAL/reconstruction/src/CaloRawFitterGamma2.cxx:20: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/src/CaloRawFitterStandard.cxx`

```text
Detectors/EMCAL/reconstruction/src/CaloRawFitterStandard.cxx:19: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/EMCAL/reconstruction/src/CaloRawFitterStandard.cxx:20: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/EMCAL/reconstruction/src/CaloRawFitterStandard.cxx:21: Wrong include format for external header TGraph.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/src/ClusterizerTask.cxx`

```text
Detectors/EMCAL/reconstruction/src/ClusterizerTask.cxx:21: Wrong include format for external header FairRootManager.h [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/src/RawDecodingError.cxx`

```text
Detectors/EMCAL/reconstruction/src/RawDecodingError.cxx:13: Wrong include format for project header EMCALReconstruction/RawDecodingError.h [wrong-format-local]
```

#### `Detectors/EMCAL/reconstruction/src/RecoContainer.cxx`

```text
Detectors/EMCAL/reconstruction/src/RecoContainer.cxx:14: Wrong include format for project header DataFormatsEMCAL/Constants.h [wrong-format-local]
Detectors/EMCAL/reconstruction/src/RecoContainer.cxx:15: Wrong include format for project header EMCALReconstruction/RecoContainer.h [wrong-format-local]
```

#### `Detectors/EMCAL/reconstruction/src/StuDecoder.cxx`

```text
Detectors/EMCAL/reconstruction/src/StuDecoder.cxx:15: Wrong include format for external header InfoLogger/InfoLogger.hxx [wrong-format-external]
```

#### `Detectors/EMCAL/reconstruction/test/testAltroDecoderError.cxx`

```text
Detectors/EMCAL/reconstruction/test/testAltroDecoderError.cxx:17: Wrong include format for project header EMCALReconstruction/AltroDecoder.h [wrong-format-local]
```

#### `Detectors/EMCAL/reconstruction/test/testCaloRawFitterError.cxx`

```text
Detectors/EMCAL/reconstruction/test/testCaloRawFitterError.cxx:17: Wrong include format for project header EMCALReconstruction/CaloRawFitter.h [wrong-format-local]
```

#### `Detectors/EMCAL/reconstruction/test/testFastORTimeSeries.cxx`

```text
Detectors/EMCAL/reconstruction/test/testFastORTimeSeries.cxx:18: Wrong include format for project header EMCALReconstruction/FastORTimeSeries.h [wrong-format-local]
```

#### `Detectors/EMCAL/reconstruction/test/testMinorAltroDecodingError.cxx`

```text
Detectors/EMCAL/reconstruction/test/testMinorAltroDecodingError.cxx:17: Wrong include format for project header EMCALReconstruction/AltroDecoder.h [wrong-format-local]
```

#### `Detectors/EMCAL/reconstruction/test/testRawDecodingError.cxx`

```text
Detectors/EMCAL/reconstruction/test/testRawDecodingError.cxx:17: Wrong include format for project header EMCALReconstruction/RawDecodingError.h [wrong-format-local]
```

#### `Detectors/EMCAL/reconstruction/test/testRecoContainer.cxx`

```text
Detectors/EMCAL/reconstruction/test/testRecoContainer.cxx:19: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/EMCAL/reconstruction/test/testRecoContainer.cxx:20: Wrong include format for project header DataFormatsEMCAL/Cell.h [wrong-format-local]
Detectors/EMCAL/reconstruction/test/testRecoContainer.cxx:21: Wrong include format for project header EMCALReconstruction/RecoContainer.h [wrong-format-local]
```

#### `Detectors/EMCAL/reconstruction/test/testTRUDataHandler.cxx`

```text
Detectors/EMCAL/reconstruction/test/testTRUDataHandler.cxx:17: Wrong include format for project header EMCALBase/TriggerMappingV2.h [wrong-format-local]
Detectors/EMCAL/reconstruction/test/testTRUDataHandler.cxx:18: Wrong include format for project header EMCALReconstruction/TRUDataHandler.h [wrong-format-local]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/Detector.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/Detector.h:19: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/EMCAL/simulation/include/EMCALSimulation/Detector.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/Digitizer.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/Digitizer.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/EMCAL/simulation/include/EMCALSimulation/Digitizer.h:22: Wrong include format for external header TObject.h [wrong-format-external]
Detectors/EMCAL/simulation/include/EMCALSimulation/Digitizer.h:23: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/DigitizerTRU.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/DigitizerTRU.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/EMCAL/simulation/include/EMCALSimulation/DigitizerTRU.h:21: Wrong include format for external header TObject.h [wrong-format-external]
Detectors/EMCAL/simulation/include/EMCALSimulation/DigitizerTRU.h:22: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/DigitsVectorStream.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/DigitsVectorStream.h:22: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/LZEROElectronics.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/LZEROElectronics.h:22: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/LabeledDigit.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/LabeledDigit.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/RawWriter.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/RawWriter.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/SDigitizer.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/SDigitizer.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/EMCAL/simulation/include/EMCALSimulation/SDigitizer.h:21: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/SimParam.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/SimParam.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/TRUElectronics.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/TRUElectronics.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/src/Detector.cxx`

```text
Detectors/EMCAL/simulation/src/Detector.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/EMCAL/simulation/src/Detector.cxx:16: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/EMCAL/simulation/src/Detector.cxx:17: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/EMCAL/simulation/src/Detector.cxx:18: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/EMCAL/simulation/src/Detector.cxx:19: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/EMCAL/simulation/src/Detector.cxx:20: Wrong include format for external header TVector2.h [wrong-format-external]
Detectors/EMCAL/simulation/src/Detector.cxx:21: Wrong include format for external header TVector3.h [wrong-format-external]
Detectors/EMCAL/simulation/src/Detector.cxx:23: Wrong include format for external header FairGeoNode.h [wrong-format-external]
Detectors/EMCAL/simulation/src/Detector.cxx:24: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/EMCAL/simulation/src/Detector.cxx:25: Wrong include format for external header FairVolume.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/src/DigitsWriteoutBuffer.cxx`

```text
Detectors/EMCAL/simulation/src/DigitsWriteoutBuffer.cxx:21: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/EMCAL/simulation/src/LZEROElectronics.cxx`

```text
Detectors/EMCAL/simulation/src/LZEROElectronics.cxx:23: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/EMCAL/testsimulation/PutEmcalInTop.C`

```text
Detectors/EMCAL/testsimulation/PutEmcalInTop.C:2: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/EMCAL/testsimulation/PutEmcalInTop.C:3: Wrong include format for external header TString.h [wrong-format-external]
Detectors/EMCAL/testsimulation/PutEmcalInTop.C:4: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/EMCAL/testsimulation/PutEmcalInTop.C:10: Wrong include format for external header FairRunSim.h [wrong-format-external]
```

#### `Detectors/EMCAL/testsimulation/drawEMCALgeometry.C`

```text
Detectors/EMCAL/testsimulation/drawEMCALgeometry.C:5: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/EMCAL/testsimulation/drawEMCALgeometry.C:7: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/EMCAL/testsimulation/drawEMCALgeometry.C:8: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/EMCAL/testsimulation/drawEMCALgeometry.C:9: Wrong include format for external header TObjString.h [wrong-format-external]
Detectors/EMCAL/testsimulation/drawEMCALgeometry.C:10: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/EMCAL/testsimulation/drawEMCALgeometry.C:11: Wrong include format for external header TString.h [wrong-format-external]
Detectors/EMCAL/testsimulation/drawEMCALgeometry.C:12: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/EMCAL/testsimulation/fixedEnergyElectronGun.C`

```text
Detectors/EMCAL/testsimulation/fixedEnergyElectronGun.C:14: Wrong include format for external header FairBoxGenerator.h [wrong-format-external]
```

#### `Detectors/EMCAL/testsimulation/fixedEnergyMuonGun.C`

```text
Detectors/EMCAL/testsimulation/fixedEnergyMuonGun.C:14: Wrong include format for external header FairBoxGenerator.h [wrong-format-external]
```

#### `Detectors/EMCAL/testsimulation/fixedEnergyPhotonGun.C`

```text
Detectors/EMCAL/testsimulation/fixedEnergyPhotonGun.C:14: Wrong include format for external header FairBoxGenerator.h [wrong-format-external]
```

#### `Detectors/EMCAL/testsimulation/fixedEnergyPionGun.C`

```text
Detectors/EMCAL/testsimulation/fixedEnergyPionGun.C:14: Wrong include format for external header FairBoxGenerator.h [wrong-format-external]
```

#### `Detectors/EMCAL/testsimulation/run_sim_emcal.C`

```text
Detectors/EMCAL/testsimulation/run_sim_emcal.C:4: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:5: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:6: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:7: Wrong include format for external header TString.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:8: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:9: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:11: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:13: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:14: Wrong include format for external header FairPrimaryGenerator.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:15: Wrong include format for external header FairBoxGenerator.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:16: Wrong include format for external header FairParRootFileIo.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:17: Wrong include format for external header FairSystemInfo.h [wrong-format-external]
Detectors/EMCAL/testsimulation/run_sim_emcal.C:19: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/EMCAL/workflow/include/EMCALWorkflow/CalibLoader.h`

```text
Detectors/EMCAL/workflow/include/EMCALWorkflow/CalibLoader.h:17: Wrong include format for project header Framework/ProcessingContext.h [wrong-format-local]
```

#### `Detectors/EMCAL/workflow/include/EMCALWorkflow/ClusterizerSpec.h`

```text
Detectors/EMCAL/workflow/include/EMCALWorkflow/ClusterizerSpec.h:23: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/EMCAL/workflow/include/EMCALWorkflow/EMCALDigitizerSpec.h`

```text
Detectors/EMCAL/workflow/include/EMCALWorkflow/EMCALDigitizerSpec.h:25: Wrong include format for project header DetectorsBase/BaseDPLDigitizer.h [wrong-format-local]
```

#### `Detectors/EMCAL/workflow/include/EMCALWorkflow/OfflineCalibSpec.h`

```text
Detectors/EMCAL/workflow/include/EMCALWorkflow/OfflineCalibSpec.h:24: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/EMCAL/workflow/include/EMCALWorkflow/OfflineCalibSpec.h:25: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/EMCAL/workflow/include/EMCALWorkflow/OfflineCalibSpec.h:26: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/EMCAL/workflow/include/EMCALWorkflow/OfflineCalibSpec.h:27: Wrong include format for external header THnSparse.h [wrong-format-external]
```

#### `Detectors/EMCAL/workflow/src/CalibLoader.cxx`

```text
Detectors/EMCAL/workflow/src/CalibLoader.cxx:26: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/EMCAL/workflow/src/EMCALDigitWriterSpec.cxx`

```text
Detectors/EMCAL/workflow/src/EMCALDigitWriterSpec.cxx:16: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
Detectors/EMCAL/workflow/src/EMCALDigitWriterSpec.cxx:18: Wrong include format for project header DataFormatsEMCAL/MCLabel.h [wrong-format-local]
```

#### `Detectors/EMCAL/workflow/src/EMCALDigitizerSpec.cxx`

```text
Detectors/EMCAL/workflow/src/EMCALDigitizerSpec.cxx:22: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/EMCAL/workflow/src/EMCALDigitizerSpec.cxx:24: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/EMCAL/workflow/src/EMCALDigitizerSpec.cxx:35: Wrong include format for project header Steer/MCKinematicsReader.h [wrong-format-local]
```

#### `Detectors/EMCAL/workflow/src/emc-channel-data-producer.cxx`

```text
Detectors/EMCAL/workflow/src/emc-channel-data-producer.cxx:18: Wrong include format for project header Framework/DataProcessorSpec.h [wrong-format-local]
Detectors/EMCAL/workflow/src/emc-channel-data-producer.cxx:29: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/EMCAL/workflow/src/emc-channel-data-producer.cxx:30: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/EMCAL/workflow/src/emc-channel-data-producer.cxx:31: Wrong include format for external header TH1.h [wrong-format-external]
```

#### `Detectors/External/include/ExternalDetectors/ExternalDetector.h`

```text
Detectors/External/include/ExternalDetectors/ExternalDetector.h:39: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/External/include/ExternalDetectors/ExternalDetector.h:40: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `Detectors/External/include/ExternalDetectors/Hit.h`

```text
Detectors/External/include/ExternalDetectors/Hit.h:31: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/External/include/ExternalDetectors/Hit.h:32: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `Detectors/FIT/FDD/dcsmonitoring/macros/makeFDDCCDBEntryForDCS.C`

```text
Detectors/FIT/FDD/dcsmonitoring/macros/makeFDDCCDBEntryForDCS.C:22: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/FIT/FDD/raw/include/FDDRaw/DataBlockFDD.h`

```text
Detectors/FIT/FDD/raw/include/FDDRaw/DataBlockFDD.h:20: Wrong include format for project header DataFormatsFDD/RawEventData.h [wrong-format-local]
Detectors/FIT/FDD/raw/include/FDDRaw/DataBlockFDD.h:21: Wrong include format for project header FITRaw/DataBlockFIT.h [wrong-format-local]
```

#### `Detectors/FIT/FDD/reconstruction/src/Reconstructor.cxx`

```text
Detectors/FIT/FDD/reconstruction/src/Reconstructor.cxx:18: Wrong include format for project header DataFormatsFDD/ChannelData.h [wrong-format-local]
Detectors/FIT/FDD/reconstruction/src/Reconstructor.cxx:19: Wrong include format for project header DataFormatsFDD/Digit.h [wrong-format-local]
Detectors/FIT/FDD/reconstruction/src/Reconstructor.cxx:20: Wrong include format for project header DataFormatsFDD/FDDRecoConfig.h [wrong-format-local]
```

#### `Detectors/FIT/FDD/simulation/src/Detector.cxx`

```text
Detectors/FIT/FDD/simulation/src/Detector.cxx:26: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/FIT/FDD/simulation/src/Detector.cxx:27: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Detectors/FIT/FDD/simulation/src/Detector.cxx:28: Wrong include format for external header TVector3.h [wrong-format-external]
Detectors/FIT/FDD/simulation/src/Detector.cxx:29: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/FIT/FDD/simulation/src/Detector.cxx:30: Wrong include format for external header TRandom.h [wrong-format-external]
Detectors/FIT/FDD/simulation/src/Detector.cxx:33: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/FIT/FDD/simulation/src/Detector.cxx:34: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/FIT/FDD/simulation/src/Detector.cxx:35: Wrong include format for external header FairRootManager.h [wrong-format-external]
```

#### `Detectors/FIT/FDD/simulation/src/Digitizer.cxx`

```text
Detectors/FIT/FDD/simulation/src/Digitizer.cxx:18: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/FIT/FDD/simulation/src/Digitizer.cxx:19: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/FIT/FDD/workflow/include/FDDWorkflow/DigitReaderSpec.h`

```text
Detectors/FIT/FDD/workflow/include/FDDWorkflow/DigitReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/FIT/FDD/workflow/include/FDDWorkflow/DigitReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/FIT/FDD/workflow/include/FDDWorkflow/RecPointReaderSpec.h`

```text
Detectors/FIT/FDD/workflow/include/FDDWorkflow/RecPointReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/FIT/FDD/workflow/include/FDDWorkflow/RecPointReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/FIT/FDD/workflow/src/DigitReaderSpec.cxx`

```text
Detectors/FIT/FDD/workflow/src/DigitReaderSpec.cxx:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/base/src/Geometry.cxx`

```text
Detectors/FIT/FT0/base/src/Geometry.cxx:12: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/calibration/include/FT0Calibration/EventsPerBcCalibrator.h`

```text
Detectors/FIT/FT0/calibration/include/FT0Calibration/EventsPerBcCalibrator.h:28: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/FIT/FT0/calibration/include/FT0Calibration/EventsPerBcCalibrator.h:29: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/calibration/include/FT0Calibration/FT0TimeOffsetSlotContainer.h`

```text
Detectors/FIT/FT0/calibration/include/FT0Calibration/FT0TimeOffsetSlotContainer.h:23: Wrong include format for external header TList.h [wrong-format-external]
Detectors/FIT/FT0/calibration/include/FT0Calibration/FT0TimeOffsetSlotContainer.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/calibration/src/FT0TimeOffsetSlotContainer.cxx`

```text
Detectors/FIT/FT0/calibration/src/FT0TimeOffsetSlotContainer.cxx:16: Wrong include format for project header Framework/Logger.h [wrong-format-local]
Detectors/FIT/FT0/calibration/src/FT0TimeOffsetSlotContainer.cxx:18: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/FIT/FT0/calibration/src/FT0TimeOffsetSlotContainer.cxx:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/FIT/FT0/calibration/src/FT0TimeOffsetSlotContainer.cxx:20: Wrong include format for external header TFitResult.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/calibration/workflow/FT0EventsPerBcSpec.h`

```text
Detectors/FIT/FT0/calibration/workflow/FT0EventsPerBcSpec.h:18: Wrong include format for project header Framework/ConfigContext.h [wrong-format-local]
```

#### `Detectors/FIT/FT0/calibration/workflow/FT0TimeSpectraProcessor-Workflow.cxx`

```text
Detectors/FIT/FT0/calibration/workflow/FT0TimeSpectraProcessor-Workflow.cxx:14: Wrong include format for project header Framework/ConfigContext.h [wrong-format-local]
```

#### `Detectors/FIT/FT0/dcsmonitoring/include/FT0DCSMonitoring/FT0DCSConfigReader.h`

```text
Detectors/FIT/FT0/dcsmonitoring/include/FT0DCSMonitoring/FT0DCSConfigReader.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/dcsmonitoring/macros/makeFT0CCDBEntryForDCS.C`

```text
Detectors/FIT/FT0/dcsmonitoring/macros/makeFT0CCDBEntryForDCS.C:22: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/macros/FT0readEventsPerBc.C`

```text
Detectors/FIT/FT0/macros/FT0readEventsPerBc.C:19: Wrong include format for external header TH1F.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/raw/include/FT0Raw/DataBlockFT0.h`

```text
Detectors/FIT/FT0/raw/include/FT0Raw/DataBlockFT0.h:20: Wrong include format for project header DataFormatsFT0/RawEventData.h [wrong-format-local]
Detectors/FIT/FT0/raw/include/FT0Raw/DataBlockFT0.h:21: Wrong include format for project header FITRaw/DataBlockFIT.h [wrong-format-local]
```

#### `Detectors/FIT/FT0/reconstruction/src/CollisionTimeRecoTask.cxx`

```text
Detectors/FIT/FT0/reconstruction/src/CollisionTimeRecoTask.cxx:20: Wrong include format for project header DataFormatsFT0/ChannelData.h [wrong-format-local]
Detectors/FIT/FT0/reconstruction/src/CollisionTimeRecoTask.cxx:21: Wrong include format for project header DataFormatsFT0/Digit.h [wrong-format-local]
Detectors/FIT/FT0/reconstruction/src/CollisionTimeRecoTask.cxx:22: Wrong include format for project header DataFormatsFT0/DigitFilterParam.h [wrong-format-local]
Detectors/FIT/FT0/reconstruction/src/CollisionTimeRecoTask.cxx:23: Wrong include format for project header DataFormatsFT0/CalibParam.h [wrong-format-local]
Detectors/FIT/FT0/reconstruction/src/CollisionTimeRecoTask.cxx:28: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/FIT/FT0/reconstruction/src/CollisionTimeRecoTask.cxx:29: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/FIT/FT0/simulation/src/Detector.cxx`

```text
Detectors/FIT/FT0/simulation/src/Detector.cxx:20: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Detector.cxx:21: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Detector.cxx:22: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Detector.cxx:23: Wrong include format for external header TString.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Detector.cxx:24: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Detector.cxx:25: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Detector.cxx:26: Wrong include format for external header TVector3.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Detector.cxx:28: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Detector.cxx:30: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Detector.cxx:32: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Detector.cxx:33: Wrong include format for external header FairVolume.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/simulation/src/Digitizer.cxx`

```text
Detectors/FIT/FT0/simulation/src/Digitizer.cxx:27: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/FIT/FT0/simulation/src/Digitizer.cxx:28: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/DigitReaderSpec.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/DigitReaderSpec.h:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/FIT/FT0/workflow/include/FT0Workflow/DigitReaderSpec.h:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/RecPointReaderSpec.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecPointReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecPointReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h:20: Wrong include format for project header Framework/ConfigContext.h [wrong-format-local]
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h:32: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/ReconstructionSpec.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/ReconstructionSpec.h:22: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/FIT/FT0/workflow/src/RecoQCworkflow.cxx`

```text
Detectors/FIT/FT0/workflow/src/RecoQCworkflow.cxx:17: Wrong include format for project header Framework/ConfigContext.h [wrong-format-local]
Detectors/FIT/FT0/workflow/src/RecoQCworkflow.cxx:28: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/FIT/FV0/calibration/include/FV0Calibration/FV0ChannelTimeOffsetSlotContainer.h`

```text
Detectors/FIT/FV0/calibration/include/FV0Calibration/FV0ChannelTimeOffsetSlotContainer.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/FIT/FV0/calibration/macros/makeChannelTimeOffsetFV0CalibObjectInCCDB.C`

```text
Detectors/FIT/FV0/calibration/macros/makeChannelTimeOffsetFV0CalibObjectInCCDB.C:14: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/FIT/FV0/calibration/macros/readChannelTimeOffsetFV0CalibObjectFromCCDB.C`

```text
Detectors/FIT/FV0/calibration/macros/readChannelTimeOffsetFV0CalibObjectFromCCDB.C:14: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/FIT/FV0/calibration/workflow/FV0TFProcessor-Workflow.cxx`

```text
Detectors/FIT/FV0/calibration/workflow/FV0TFProcessor-Workflow.cxx:12: Wrong include format for project header Framework/ConfigContext.h [wrong-format-local]
```

#### `Detectors/FIT/FV0/dcsmonitoring/macros/makeFV0CCDBEntryForDCS.C`

```text
Detectors/FIT/FV0/dcsmonitoring/macros/makeFV0CCDBEntryForDCS.C:22: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/FIT/FV0/raw/include/FV0Raw/DataBlockFV0.h`

```text
Detectors/FIT/FV0/raw/include/FV0Raw/DataBlockFV0.h:20: Wrong include format for project header DataFormatsFV0/RawEventData.h [wrong-format-local]
Detectors/FIT/FV0/raw/include/FV0Raw/DataBlockFV0.h:21: Wrong include format for project header FITRaw/DataBlockFIT.h [wrong-format-local]
```

#### `Detectors/FIT/FV0/reconstruction/src/BaseRecoTask.cxx`

```text
Detectors/FIT/FV0/reconstruction/src/BaseRecoTask.cxx:20: Wrong include format for project header DataFormatsFV0/ChannelData.h [wrong-format-local]
Detectors/FIT/FV0/reconstruction/src/BaseRecoTask.cxx:21: Wrong include format for project header DataFormatsFV0/Digit.h [wrong-format-local]
Detectors/FIT/FV0/reconstruction/src/BaseRecoTask.cxx:22: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/FIT/FV0/reconstruction/src/BaseRecoTask.cxx:23: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/FIT/FV0/simulation/src/Digitizer.cxx`

```text
Detectors/FIT/FV0/simulation/src/Digitizer.cxx:19: Wrong include format for external header TF1Convolution.h [wrong-format-external]
```

#### `Detectors/FIT/FV0/workflow/include/FV0Workflow/DigitReaderSpec.h`

```text
Detectors/FIT/FV0/workflow/include/FV0Workflow/DigitReaderSpec.h:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/FIT/FV0/workflow/include/FV0Workflow/DigitReaderSpec.h:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/FIT/FV0/workflow/include/FV0Workflow/RecPointReaderSpec.h`

```text
Detectors/FIT/FV0/workflow/include/FV0Workflow/RecPointReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/FIT/FV0/workflow/include/FV0Workflow/RecPointReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/FIT/FV0/workflow/include/FV0Workflow/ReconstructionSpec.h`

```text
Detectors/FIT/FV0/workflow/include/FV0Workflow/ReconstructionSpec.h:22: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/FIT/common/calibration/include/FITCalibration/FITCalibrator.h`

```text
Detectors/FIT/common/calibration/include/FITCalibration/FITCalibrator.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/FIT/common/dcsmonitoring/include/FITDCSMonitoring/FITDCSDataReader.h`

```text
Detectors/FIT/common/dcsmonitoring/include/FITDCSMonitoring/FITDCSDataReader.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/FIT/common/dcsmonitoring/macros/makeDefaultDeadChannelMap.C`

```text
Detectors/FIT/common/dcsmonitoring/macros/makeDefaultDeadChannelMap.C:21: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/FIT/macros/compareRecPoints.C`

```text
Detectors/FIT/macros/compareRecPoints.C:22: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/FIT/macros/compareRecPoints.C:23: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/FIT/macros/readFITDCSdata.C`

```text
Detectors/FIT/macros/readFITDCSdata.C:24: Wrong include format for external header TAxis.h [wrong-format-external]
Detectors/FIT/macros/readFITDCSdata.C:25: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/FIT/macros/readFITDCSdata.C:26: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/FIT/macros/readFITDCSdata.C:27: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/FIT/macros/readFITDCSdata.C:28: Wrong include format for external header TLegend.h [wrong-format-external]
Detectors/FIT/macros/readFITDCSdata.C:29: Wrong include format for external header TMultiGraph.h [wrong-format-external]
Detectors/FIT/macros/readFITDCSdata.C:30: Wrong include format for external header TStyle.h [wrong-format-external]
```

#### `Detectors/FIT/raw/include/FITRaw/DataBlockBase.h`

```text
Detectors/FIT/raw/include/FITRaw/DataBlockBase.h:49: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/FIT/raw/include/FITRaw/DataBlockFIT.h`

```text
Detectors/FIT/raw/include/FITRaw/DataBlockFIT.h:22: Wrong include format for project header FITRaw/DataBlockBase.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/DataBlockFIT.h:23: Wrong include format for project header DataFormatsFIT/RawDataMetric.h [wrong-format-local]
```

#### `Detectors/FIT/raw/include/FITRaw/DigitBlockBase.h`

```text
Detectors/FIT/raw/include/FITRaw/DigitBlockBase.h:26: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/DigitBlockBase.h:27: Wrong include format for project header CommonDataFormat/RangeReference.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/DigitBlockBase.h:28: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/FIT/raw/include/FITRaw/DigitBlockFIT.h`

```text
Detectors/FIT/raw/include/FITRaw/DigitBlockFIT.h:26: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/DigitBlockFIT.h:27: Wrong include format for project header DataFormatsFIT/RawDataMetric.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/DigitBlockFIT.h:29: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/FIT/raw/include/FITRaw/RawReaderBase.h`

```text
Detectors/FIT/raw/include/FITRaw/RawReaderBase.h:34: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/RawReaderBase.h:36: Wrong include format for project header Framework/Logger.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/RawReaderBase.h:37: Wrong include format for project header FITRaw/DataBlockBase.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/RawReaderBase.h:38: Wrong include format for project header DataFormatsFIT/RawDataMetric.h [wrong-format-local]
```

#### `Detectors/FIT/raw/include/FITRaw/RawReaderBaseFIT.h`

```text
Detectors/FIT/raw/include/FITRaw/RawReaderBaseFIT.h:26: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/RawReaderBaseFIT.h:28: Wrong include format for project header DataFormatsFIT/RawDataMetric.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/RawReaderBaseFIT.h:29: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/FIT/raw/include/FITRaw/RawWriterFIT.h`

```text
Detectors/FIT/raw/include/FITRaw/RawWriterFIT.h:30: Wrong include format for project header DataFormatsFIT/RawDataMetric.h [wrong-format-local]
Detectors/FIT/raw/include/FITRaw/RawWriterFIT.h:31: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/FIT/workflow/include/FITWorkflow/FITDigitWriterSpec.h`

```text
Detectors/FIT/workflow/include/FITWorkflow/FITDigitWriterSpec.h:17: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/FIT/workflow/include/FITWorkflow/FITIntegrateClusterReaderSpec.h`

```text
Detectors/FIT/workflow/include/FITWorkflow/FITIntegrateClusterReaderSpec.h:26: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/FIT/workflow/include/FITWorkflow/FITIntegrateClusterReaderSpec.h:27: Wrong include format for external header TGrid.h [wrong-format-external]
```

#### `Detectors/FIT/workflow/include/FITWorkflow/RawReaderFIT.h`

```text
Detectors/FIT/workflow/include/FITWorkflow/RawReaderFIT.h:26: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/FOCAL/base/include/FOCALBase/EventReader.h`

```text
Detectors/FOCAL/base/include/FOCALBase/EventReader.h:17: Wrong include format for project header DataFormatsFOCAL/Event.h [wrong-format-local]
Detectors/FOCAL/base/include/FOCALBase/EventReader.h:18: Wrong include format for project header DataFormatsFOCAL/PixelHit.h [wrong-format-local]
Detectors/FOCAL/base/include/FOCALBase/EventReader.h:19: Wrong include format for project header DataFormatsFOCAL/PixelChipRecord.h [wrong-format-local]
Detectors/FOCAL/base/include/FOCALBase/EventReader.h:20: Wrong include format for project header DataFormatsFOCAL/TriggerRecord.h [wrong-format-local]
```

#### `Detectors/FOCAL/base/include/FOCALBase/TestbeamAnalysis.h`

```text
Detectors/FOCAL/base/include/FOCALBase/TestbeamAnalysis.h:18: Wrong include format for project header DataFormatsFOCAL/Event.h [wrong-format-local]
Detectors/FOCAL/base/include/FOCALBase/TestbeamAnalysis.h:19: Wrong include format for project header FOCALBase/EventReader.h [wrong-format-local]
```

#### `Detectors/FOCAL/base/src/EventReader.cxx`

```text
Detectors/FOCAL/base/src/EventReader.cxx:12: Wrong include format for project header FOCALBase/EventReader.h [wrong-format-local]
```

#### `Detectors/FOCAL/base/src/TestbeamAnalysis.cxx`

```text
Detectors/FOCAL/base/src/TestbeamAnalysis.cxx:14: Wrong include format for project header FOCALBase/TestbeamAnalysis.h [wrong-format-local]
```

#### `Detectors/FOCAL/calib/include/FOCALCalib/PadBadChannelMap.h`

```text
Detectors/FOCAL/calib/include/FOCALCalib/PadBadChannelMap.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/FOCAL/calib/include/FOCALCalib/PadPedestal.h`

```text
Detectors/FOCAL/calib/include/FOCALCalib/PadPedestal.h:21: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/FOCAL/calib/include/FOCALCalib/PadPedestal.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/FOCAL/calib/src/PadPedestal.cxx`

```text
Detectors/FOCAL/calib/src/PadPedestal.cxx:12: Wrong include format for project header DataFormatsFOCAL/Constants.h [wrong-format-local]
Detectors/FOCAL/calib/src/PadPedestal.cxx:13: Wrong include format for project header FOCALCalib/PadPedestal.h [wrong-format-local]
```

#### `Detectors/FOCAL/doxymodules.h`

```text
Detectors/FOCAL/doxymodules.h:0: Unused header [unused]
```

#### `Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PadData.h`

```text
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PadData.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PadDecoder.h`

```text
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PadDecoder.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PixelDecoder.h`

```text
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PixelDecoder.h:17: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PixelDecoder.h:18: Wrong include format for project header ITSMFTReconstruction/GBTWord.h [wrong-format-local]
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PixelDecoder.h:19: Wrong include format for project header DataFormatsFOCAL/PixelChip.h [wrong-format-local]
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PixelDecoder.h:20: Wrong include format for project header DataFormatsFOCAL/PixelHit.h [wrong-format-local]
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PixelDecoder.h:21: Wrong include format for project header FOCALReconstruction/PixelWords.h [wrong-format-local]
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PixelDecoder.h:22: Wrong include format for project header FOCALReconstruction/PixelLaneData.h [wrong-format-local]
```

#### `Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PixelMapper.h`

```text
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PixelMapper.h:21: Wrong include format for project header DataFormatsFOCAL/PixelChip.h [wrong-format-local]
```

#### `Detectors/FOCAL/reconstruction/src/PadMapper.cxx`

```text
Detectors/FOCAL/reconstruction/src/PadMapper.cxx:13: Wrong include format for project header FOCALReconstruction/PadMapper.h [wrong-format-local]
```

#### `Detectors/FOCAL/reconstruction/src/PixelDecoder.cxx`

```text
Detectors/FOCAL/reconstruction/src/PixelDecoder.cxx:13: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/FOCAL/reconstruction/src/PixelDecoder.cxx:14: Wrong include format for project header CommonConstants/Triggers.h [wrong-format-local]
Detectors/FOCAL/reconstruction/src/PixelDecoder.cxx:15: Wrong include format for project header FOCALReconstruction/PixelDecoder.h [wrong-format-local]
```

#### `Detectors/FOCAL/reconstruction/src/PixelLaneData.cxx`

```text
Detectors/FOCAL/reconstruction/src/PixelLaneData.cxx:11: Wrong include format for project header FOCALReconstruction/PixelLaneData.h [wrong-format-local]
```

#### `Detectors/FOCAL/reconstruction/src/PixelMapper.cxx`

```text
Detectors/FOCAL/reconstruction/src/PixelMapper.cxx:19: Wrong include format for project header FOCALReconstruction/PixelMapper.h [wrong-format-local]
```

#### `Detectors/FOCAL/simulation/include/FOCALSimulation/Detector.h`

```text
Detectors/FOCAL/simulation/include/FOCALSimulation/Detector.h:20: Wrong include format for external header TGeoManager.h [wrong-format-external]
```

#### `Detectors/FastSim/include/FastSim/FastSimModel.h`

```text
Detectors/FastSim/include/FastSim/FastSimModel.h:24: Wrong include format for external header G4VFastSimulationModel.hh [wrong-format-external]
```

#### `Detectors/FastSim/include/FastSim/FastSimRegions.h`

```text
Detectors/FastSim/include/FastSim/FastSimRegions.h:25: Wrong include format for external header TG4VUserPostDetConstruction.h [wrong-format-external]
```

#### `Detectors/FastSim/include/FastSim/G4FastSimulation.h`

```text
Detectors/FastSim/include/FastSim/G4FastSimulation.h:32: Wrong include format for external header TG4VUserFastSimulation.h [wrong-format-external]
Detectors/FastSim/include/FastSim/G4FastSimulation.h:33: Wrong include format for external header TG4VUserPostDetConstruction.h [wrong-format-external]
```

#### `Detectors/FastSim/src/FastSimRegions.cxx`

```text
Detectors/FastSim/src/FastSimRegions.cxx:14: Wrong include format for external header TG4GeometryManager.h [wrong-format-external]
Detectors/FastSim/src/FastSimRegions.cxx:15: Wrong include format for external header TG4ModelConfigurationManager.h [wrong-format-external]
```

#### `Detectors/Filtering/src/FilteringSpec.cxx`

```text
Detectors/Filtering/src/FilteringSpec.cxx:64: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
Detectors/Filtering/src/FilteringSpec.cxx:66: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/Filtering/src/FilteringSpec.h`

```text
Detectors/Filtering/src/FilteringSpec.h:41: Wrong include format for external header TMap.h [wrong-format-external]
Detectors/Filtering/src/FilteringSpec.h:42: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/ForwardAlign/include/ForwardAlign/RectMatrix.h`

```text
Detectors/ForwardAlign/include/ForwardAlign/RectMatrix.h:19: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Detectors/ForwardAlign/src/MatrixSq.cxx`

```text
Detectors/ForwardAlign/src/MatrixSq.cxx:16: Wrong include format for external header TClass.h [wrong-format-external]
Detectors/ForwardAlign/src/MatrixSq.cxx:17: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/ForwardAlign/src/SymBDMatrix.cxx`

```text
Detectors/ForwardAlign/src/SymBDMatrix.cxx:16: Wrong include format for external header TClass.h [wrong-format-external]
Detectors/ForwardAlign/src/SymBDMatrix.cxx:17: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/GLOQC/include/GLOQC/MatchITSTPCQC.h`

```text
Detectors/GLOQC/include/GLOQC/MatchITSTPCQC.h:31: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
Detectors/GLOQC/include/GLOQC/MatchITSTPCQC.h:32: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
Detectors/GLOQC/include/GLOQC/MatchITSTPCQC.h:33: Wrong include format for external header GPUParam.inc [wrong-format-external]
```

#### `Detectors/GLOQC/src/MatchITSTPCQC.cxx`

```text
Detectors/GLOQC/src/MatchITSTPCQC.cxx:22: Wrong include format for project header DetectorsBase/GRPGeomHelper.h [wrong-format-local]
Detectors/GLOQC/src/MatchITSTPCQC.cxx:29: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
Detectors/GLOQC/src/MatchITSTPCQC.cxx:32: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
```

#### `Detectors/GRP/calibration/include/GRPCalibration/LHCIFfileReader.h`

```text
Detectors/GRP/calibration/include/GRPCalibration/LHCIFfileReader.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/GRP/calibration/src/GRPDCSDPsProcessor.cxx`

```text
Detectors/GRP/calibration/src/GRPDCSDPsProcessor.cxx:12: Wrong include format for project header GRPCalibration/GRPDCSDPsProcessor.h [wrong-format-local]
Detectors/GRP/calibration/src/GRPDCSDPsProcessor.cxx:14: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/GRP/macros/makeGRPCCDBEntryForDCS.C`

```text
Detectors/GRP/macros/makeGRPCCDBEntryForDCS.C:14: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/GRP/macros/readGRPDCSConfigEntry.C`

```text
Detectors/GRP/macros/readGRPDCSConfigEntry.C:14: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/GlobalTracking/include/GlobalTracking/MatchCosmics.h`

```text
Detectors/GlobalTracking/include/GlobalTracking/MatchCosmics.h:22: Wrong include format for project header MathUtils/Primitive2D.h [wrong-format-local]
```

#### `Detectors/GlobalTracking/include/GlobalTracking/MatchGlobalFwd.h`

```text
Detectors/GlobalTracking/include/GlobalTracking/MatchGlobalFwd.h:46: Wrong include format for external header TGeoManager.h [wrong-format-external]
```

#### `Detectors/GlobalTracking/include/GlobalTracking/MatchGlobalFwdAssessment.h`

```text
Detectors/GlobalTracking/include/GlobalTracking/MatchGlobalFwdAssessment.h:30: Wrong include format for project header DataFormatsITSMFT/ROFRecord.h [wrong-format-local]
Detectors/GlobalTracking/include/GlobalTracking/MatchGlobalFwdAssessment.h:31: Wrong include format for project header DataFormatsITSMFT/CompCluster.h [wrong-format-local]
```

#### `Detectors/GlobalTracking/include/GlobalTracking/MatchTPCITS.h`

```text
Detectors/GlobalTracking/include/GlobalTracking/MatchTPCITS.h:37: Wrong include format for project header DetectorsCommonDataFormats/DetID.h [wrong-format-local]
Detectors/GlobalTracking/include/GlobalTracking/MatchTPCITS.h:53: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
Detectors/GlobalTracking/include/GlobalTracking/MatchTPCITS.h:54: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
Detectors/GlobalTracking/include/GlobalTracking/MatchTPCITS.h:60: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTracking/include/GlobalTracking/TrackCuts.h`

```text
Detectors/GlobalTracking/include/GlobalTracking/TrackCuts.h:46: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/GlobalTracking/include/GlobalTracking/TrackMethods.h`

```text
Detectors/GlobalTracking/include/GlobalTracking/TrackMethods.h:20: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTracking/src/MatchCosmics.cxx`

```text
Detectors/GlobalTracking/src/MatchCosmics.cxx:15: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
Detectors/GlobalTracking/src/MatchCosmics.cxx:39: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTracking/src/MatchGlobalFwdAssessment.cxx`

```text
Detectors/GlobalTracking/src/MatchGlobalFwdAssessment.cxx:15: Wrong include format for project header Framework/InputRecord.h [wrong-format-local]
```

#### `Detectors/GlobalTracking/src/MatchHMP.cxx`

```text
Detectors/GlobalTracking/src/MatchHMP.cxx:14: Wrong include format for external header FairLogger.h [wrong-format-external]
```

#### `Detectors/GlobalTracking/src/MatchITSTPCQC.cxx`

```text
Detectors/GlobalTracking/src/MatchITSTPCQC.cxx:20: Wrong include format for external header TGraphAsymmErrors.h [wrong-format-external]
Detectors/GlobalTracking/src/MatchITSTPCQC.cxx:22: Wrong include format for project header DetectorsBase/GRPGeomHelper.h [wrong-format-local]
```

#### `Detectors/GlobalTracking/src/MatchTPCITS.cxx`

```text
Detectors/GlobalTracking/src/MatchTPCITS.cxx:12: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
Detectors/GlobalTracking/src/MatchTPCITS.cxx:13: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
Detectors/GlobalTracking/src/MatchTPCITS.cxx:14: Wrong include format for external header GPUParam.inc [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/GlobalFwdMatchingAssessmentSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/GlobalFwdMatchingAssessmentSpec.h:21: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/StrangenessTrackingSpec.h`

```text
Detectors/GlobalTrackingWorkflow/include/GlobalTrackingWorkflow/StrangenessTrackingSpec.h:28: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/TrackCosmicsExtendedReaderSpec.h`

```text
Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/TrackCosmicsExtendedReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/TrackCosmicsExtendedReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/TrackCosmicsReaderSpec.h`

```text
Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/TrackCosmicsReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/readers/include/GlobalTrackingWorkflowReaders/TrackCosmicsReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/readers/src/GlobalFwdTrackReaderSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/readers/src/GlobalFwdTrackReaderSpec.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/readers/src/GlobalFwdTrackReaderSpec.cxx:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/readers/src/IRFrameReaderSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/readers/src/IRFrameReaderSpec.cxx:23: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/readers/src/IRFrameReaderSpec.cxx:24: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/readers/src/MatchedMCHMIDReaderSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/readers/src/MatchedMCHMIDReaderSpec.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/readers/src/MatchedMCHMIDReaderSpec.cxx:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/readers/src/MatchedMFTMCHReaderSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/readers/src/MatchedMFTMCHReaderSpec.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/readers/src/MatchedMFTMCHReaderSpec.cxx:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/readers/src/PrimaryVertexReaderSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/readers/src/PrimaryVertexReaderSpec.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/readers/src/PrimaryVertexReaderSpec.cxx:22: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/readers/src/SecondaryVertexReaderSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/readers/src/SecondaryVertexReaderSpec.cxx:25: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/readers/src/SecondaryVertexReaderSpec.cxx:26: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/readers/src/StrangenessTrackingReaderSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/readers/src/StrangenessTrackingReaderSpec.cxx:25: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/readers/src/StrangenessTrackingReaderSpec.cxx:26: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/readers/src/TrackTPCITSReaderSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/readers/src/TrackTPCITSReaderSpec.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/readers/src/TrackTPCITSReaderSpec.cxx:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/src/CosmicsClusterCollectorSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/CosmicsClusterCollectorSpec.cxx:62: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/CosmicsClusterCollectorSpec.cxx:94: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/src/CosmicsClusterCollectorSpec.cxx:102: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTrackingWorkflow/src/CosmicsMatchingSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/CosmicsMatchingSpec.cxx:18: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/CosmicsMatchingSpec.cxx:54: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTrackingWorkflow/src/GlobalFwdMatchingAssessmentSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/GlobalFwdMatchingAssessmentSpec.cxx:20: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/src/GlobalFwdMatchingSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/GlobalFwdMatchingSpec.cxx:16: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/GlobalFwdMatchingSpec.cxx:35: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/src/HMPMatcherSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/HMPMatcherSpec.cxx:16: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/src/ReaderDriverSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/ReaderDriverSpec.cxx:27: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/ReaderDriverSpec.cxx:28: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/src/SecondaryVertexingSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/SecondaryVertexingSpec.cxx:34: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/SecondaryVertexingSpec.cxx:36: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTrackingWorkflow/src/StrangenessTrackingSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/StrangenessTrackingSpec.cxx:16: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:16: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:42: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:43: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:44: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:45: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:46: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:47: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:48: Wrong include format for external header TString.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:49: Wrong include format for external header TProfile.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/src/TOFMatchChecker.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/TOFMatchChecker.cxx:16: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/src/TOFMatcherSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/TOFMatcherSpec.cxx:18: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/TOFMatcherSpec.cxx:29: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTrackingWorkflow/src/TPCITSMatchingSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/TPCITSMatchingSpec.cxx:28: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/src/TPCITSMatchingSpec.cxx:55: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTrackingWorkflow/src/VertexTrackMatcherSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/VertexTrackMatcherSpec.cxx:27: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/src/hmp-matcher-workflow.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/hmp-matcher-workflow.cxx:33: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/src/tof-matcher-workflow.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/tof-matcher-workflow.cxx:33: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/study/include/GlobalTrackingStudy/HistoManager.h`

```text
Detectors/GlobalTrackingWorkflow/study/include/GlobalTrackingStudy/HistoManager.h:17: Wrong include format for external header TObjArray.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/study/src/SVStudy.cxx`

```text
Detectors/GlobalTrackingWorkflow/study/src/SVStudy.cxx:47: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/SVStudy.cxx:49: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/SVStudy.cxx:50: Wrong include format for external header GPUParam.inc [wrong-format-external]
Detectors/GlobalTrackingWorkflow/study/src/SVStudy.cxx:51: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/SVStudy.cxx:52: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/SVStudy.cxx:53: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTrackingWorkflow/study/src/TPCTrackStudy.cxx`

```text
Detectors/GlobalTrackingWorkflow/study/src/TPCTrackStudy.cxx:17: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/TPCTrackStudy.cxx:30: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTrackingWorkflow/study/src/TrackMCStudy.cxx`

```text
Detectors/GlobalTrackingWorkflow/study/src/TrackMCStudy.cxx:56: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/TrackMCStudy.cxx:57: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/TrackMCStudy.cxx:58: Wrong include format for external header GPUParam.inc [wrong-format-external]
Detectors/GlobalTrackingWorkflow/study/src/TrackMCStudy.cxx:60: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx`

```text
Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx:45: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx:46: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx:47: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx:48: Wrong include format for external header GPUParam.inc [wrong-format-external]
Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx:49: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx:52: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCInterpolationSpec.h`

```text
Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCInterpolationSpec.h:21: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCUnbinnedResidualReaderSpec.h`

```text
Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCUnbinnedResidualReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/include/TPCInterpolationWorkflow/TPCUnbinnedResidualReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/src/TPCResidualReaderSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/src/TPCResidualReaderSpec.cxx:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/src/TPCResidualReaderSpec.cxx:20: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/src/TPCResidualReaderSpec.cxx:21: Wrong include format for external header TGrid.h [wrong-format-external]
```

#### `Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/src/TPCUnbinnedResidualReaderSpec.cxx`

```text
Detectors/GlobalTrackingWorkflow/tpcinterpolationworkflow/src/TPCUnbinnedResidualReaderSpec.cxx:18: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/HMPID/base/src/Geo.cxx`

```text
Detectors/HMPID/base/src/Geo.cxx:20: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/HMPID/base/src/Geo.cxx:21: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/HMPID/base/src/Param.cxx`

```text
Detectors/HMPID/base/src/Param.cxx:13: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `Detectors/HMPID/calibration/macros/makeHMPIDCCDBEntryForDCS.C`

```text
Detectors/HMPID/calibration/macros/makeHMPIDCCDBEntryForDCS.C:14: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/HMPID/calibration/macros/readHMPIDDCSEntries.C`

```text
Detectors/HMPID/calibration/macros/readHMPIDDCSEntries.C:21: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/HMPID/calibration/macros/readHMPIDDCSEntries.C:22: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `Detectors/HMPID/calibration/testWorkflow/HMPIDDCSDataProcessorSpec.h`

```text
Detectors/HMPID/calibration/testWorkflow/HMPIDDCSDataProcessorSpec.h:0: Unused header [unused]
```

#### `Detectors/HMPID/calibration/testWorkflow/hmpid-dcs-data-workflow.cxx`

```text
Detectors/HMPID/calibration/testWorkflow/hmpid-dcs-data-workflow.cxx:23: Wrong include format for external header HMPIDDCSDataProcessorSpec.h" // #include "TOFDCSDataProcessorSpec.h [wrong-format-external]
```

#### `Detectors/HMPID/reconstruction/include/HMPIDReconstruction/Clusterer.h`

```text
Detectors/HMPID/reconstruction/include/HMPIDReconstruction/Clusterer.h:25: Wrong include format for external header TMatrixF.h [wrong-format-external]
```

#### `Detectors/HMPID/reconstruction/include/HMPIDReconstruction/HmpidDecoder.h`

```text
Detectors/HMPID/reconstruction/include/HMPIDReconstruction/HmpidDecoder.h:0: Unused header [unused]
```

#### `Detectors/HMPID/reconstruction/include/HMPIDReconstruction/Recon.h`

```text
Detectors/HMPID/reconstruction/include/HMPIDReconstruction/Recon.h:18: Wrong include format for external header Math/GenVector/RotationX.h [wrong-format-external]
Detectors/HMPID/reconstruction/include/HMPIDReconstruction/Recon.h:19: Wrong include format for external header Math/GenVector/RotationY.h [wrong-format-external]
Detectors/HMPID/reconstruction/include/HMPIDReconstruction/Recon.h:20: Wrong include format for external header Math/GenVector/RotationZ.h [wrong-format-external]
Detectors/HMPID/reconstruction/include/HMPIDReconstruction/Recon.h:23: Wrong include format for external header Math/Vector3D.h [wrong-format-external]
```

#### `Detectors/HMPID/reconstruction/src/Clusterer.cxx`

```text
Detectors/HMPID/reconstruction/src/Clusterer.cxx:15: Wrong include format for external header FairLogger.h [wrong-format-external]
```

#### `Detectors/HMPID/simulation/src/Detector.cxx`

```text
Detectors/HMPID/simulation/src/Detector.cxx:14: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/HMPID/simulation/src/Detector.cxx:15: Wrong include format for external header TGeoShapeAssembly.h [wrong-format-external]
Detectors/HMPID/simulation/src/Detector.cxx:16: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/HMPID/simulation/src/Detector.cxx:17: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/HMPID/simulation/src/Detector.cxx:18: Wrong include format for external header TGeoXtru.h [wrong-format-external]
Detectors/HMPID/simulation/src/Detector.cxx:19: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/HMPID/simulation/src/Detector.cxx:20: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/HMPID/simulation/src/Detector.cxx:21: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/HMPID/simulation/src/Detector.cxx:22: Wrong include format for external header TF2.h [wrong-format-external]
Detectors/HMPID/simulation/src/Detector.cxx:23: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToClustersSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToClustersSpec.h:29: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToClustersSpec.h:30: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsWriterSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsWriterSpec.h:22: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsWriterSpec.h:23: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/HMPMatchedReaderSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/HMPMatchedReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/HMPID/workflow/include/HMPIDWorkflow/HMPMatchedReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/HMPID/workflow/src/DataDecoderSpec.cxx`

```text
Detectors/HMPID/workflow/src/DataDecoderSpec.cxx:27: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/HMPID/workflow/src/DataDecoderSpec.cxx:28: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/HMPID/workflow/src/DataDecoderSpec2.cxx`

```text
Detectors/HMPID/workflow/src/DataDecoderSpec2.cxx:27: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/HMPID/workflow/src/DataDecoderSpec2.cxx:28: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/HMPID/workflow/src/DigitsToRawSpec.cxx`

```text
Detectors/HMPID/workflow/src/DigitsToRawSpec.cxx:44: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/HMPID/workflow/src/DigitsToRawSpec.cxx:45: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/HMPID/workflow/src/DigitsWriterSpec.cxx`

```text
Detectors/HMPID/workflow/src/DigitsWriterSpec.cxx:31: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/HMPID/workflow/src/DigitsWriterSpec.cxx:32: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/HMPID/workflow/src/HMPMatchedReaderSpec.cxx`

```text
Detectors/HMPID/workflow/src/HMPMatchedReaderSpec.cxx:16: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/HMPID/workflow/src/HMPMatchedReaderSpec.cxx:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/HMPID/workflow/src/HMPMatchedWriterSpec.cxx`

```text
Detectors/HMPID/workflow/src/HMPMatchedWriterSpec.cxx:19: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Detectors/HMPID/workflow/src/HMPMatchedWriterSpec.cxx:20: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
```

#### `Detectors/HMPID/workflow/src/PedestalsCalculationSpec.cxx`

```text
Detectors/HMPID/workflow/src/PedestalsCalculationSpec.cxx:27: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/HMPID/workflow/src/PedestalsCalculationSpec.cxx:28: Wrong include format for external header TString.h [wrong-format-external]
Detectors/HMPID/workflow/src/PedestalsCalculationSpec.cxx:29: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/HMPID/workflow/src/PedestalsCalculationSpec.cxx:30: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/HMPID/workflow/src/PedestalsCalculationSpec.cxx:31: Wrong include format for external header TMatrixF.h [wrong-format-external]
```

#### `Detectors/HMPID/workflow/src/RawToDigitsSpec.cxx`

```text
Detectors/HMPID/workflow/src/RawToDigitsSpec.cxx:31: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/HMPID/workflow/src/RawToDigitsSpec.cxx:32: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h`

```text
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:21: Wrong include format for external header TObject.h [wrong-format-external]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:22: Wrong include format for external header TGaxis.h [wrong-format-external]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:24: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/src/TestDataReader.cxx`

```text
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/src/TestDataReader.cxx:17: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/base/include/ITSBase/ContainerFactory.h`

```text
Detectors/ITSMFT/ITS/base/include/ITSBase/ContainerFactory.h:18: Wrong include format for external header FairContFact.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/include/ITSBase/ContainerFactory.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/base/include/ITSBase/GeometryTGeo.h`

```text
Detectors/ITSMFT/ITS/base/include/ITSBase/GeometryTGeo.h:28: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/base/include/ITSBase/MisalignmentParameter.h`

```text
Detectors/ITSMFT/ITS/base/include/ITSBase/MisalignmentParameter.h:18: Wrong include format for external header FairParGenericSet.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/include/ITSBase/MisalignmentParameter.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/include/ITSBase/MisalignmentParameter.h:22: Wrong include format for external header TArrayD.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/base/src/ContainerFactory.cxx`

```text
Detectors/ITSMFT/ITS/base/src/ContainerFactory.cxx:16: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/ContainerFactory.cxx:17: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx`

```text
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:12: Wrong include format for external header FairDetector.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:14: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:15: Wrong include format for external header FairRun.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:16: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:17: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:18: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:20: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:21: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:22: Wrong include format for external header TGeoPcon.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:23: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:24: Wrong include format for external header TString.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:25: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/DescriptorInnerBarrel.cxx:26: Wrong include format for external header TVirtualMCStack.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/base/src/GeometryTGeo.cxx`

```text
Detectors/ITSMFT/ITS/base/src/GeometryTGeo.cxx:35: Wrong include format for external header TClass.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/GeometryTGeo.cxx:36: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/GeometryTGeo.cxx:37: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/GeometryTGeo.cxx:38: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/GeometryTGeo.cxx:39: Wrong include format for external header TMathBase.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/GeometryTGeo.cxx:40: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/ITSMFT/ITS/base/src/GeometryTGeo.cxx:41: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/base/src/MisalignmentParameter.cxx`

```text
Detectors/ITSMFT/ITS/base/src/MisalignmentParameter.cxx:17: Wrong include format for external header FairParamList.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/calibration/include/ITSCalibration/NoiseCalibrator.h`

```text
Detectors/ITSMFT/ITS/calibration/include/ITSCalibration/NoiseCalibrator.h:22: Wrong include format for external header gsl/span [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/calibration/include/ITSCalibration/NoiseSlotCalibrator.h`

```text
Detectors/ITSMFT/ITS/calibration/include/ITSCalibration/NoiseSlotCalibrator.h:25: Wrong include format for external header gsl/span [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/calibration/src/NoiseCalibrator.cxx`

```text
Detectors/ITSMFT/ITS/calibration/src/NoiseCalibrator.cxx:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/calibration/src/NoiseSlotCalibrator.cxx`

```text
Detectors/ITSMFT/ITS/calibration/src/NoiseSlotCalibrator.cxx:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/macros/DCS/makeITSCCDBEntryForDCS.C`

```text
Detectors/ITSMFT/ITS/macros/DCS/makeITSCCDBEntryForDCS.C:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/macros/test/CheckDROF.C`

```text
Detectors/ITSMFT/ITS/macros/test/CheckDROF.C:22: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/ITSMFT/ITS/macros/test/CheckDROF.C:24: Wrong include format for external header TH2D.h [wrong-format-external]
Detectors/ITSMFT/ITS/macros/test/CheckDROF.C:25: Wrong include format for external header TH3D.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/macros/test/CheckITSTracksVsROF.C`

```text
Detectors/ITSMFT/ITS/macros/test/CheckITSTracksVsROF.C:21: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckITSTracksVsROF.C:22: Wrong include format for project header CommonConstants/LHCConstants.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckITSTracksVsROF.C:23: Wrong include format for project header DataFormatsParameters/GRPLHCIFData.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckITSTracksVsROF.C:24: Wrong include format for project header DataFormatsFIT/Triggers.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckITSTracksVsROF.C:25: Wrong include format for project header DataFormatsFT0/Digit.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckITSTracksVsROF.C:26: Wrong include format for project header Framework/DataTypes.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckITSTracksVsROF.C:27: Wrong include format for project header DataFormatsParameters/AggregatedRunInfo.h [wrong-format-local]
```

#### `Detectors/ITSMFT/ITS/macros/test/CheckLUtime.C`

```text
Detectors/ITSMFT/ITS/macros/test/CheckLUtime.C:16: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C`

```text
Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C:13: Wrong include format for project header DataFormatsITSMFT/ROFRecord.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C:14: Wrong include format for project header DataFormatsITSMFT/CompCluster.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C:15: Wrong include format for project header ITSBase/GeometryTGeo.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C:16: Wrong include format for project header Framework/Logger.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C:17: Wrong include format for project header DataFormatsITSMFT/TopologyDictionary.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C:18: Wrong include format for project header DetectorsCommonDataFormats/DetectorNameConf.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C:19: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C:20: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C:21: Wrong include format for project header ITSMFTReconstruction/ChipMappingITS.h [wrong-format-local]
Detectors/ITSMFT/ITS/macros/test/CheckSquasher.C:22: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
```

#### `Detectors/ITSMFT/ITS/macros/test/CheckTracks.C`

```text
Detectors/ITSMFT/ITS/macros/test/CheckTracks.C:16: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/macros/test/CompareArtefacts.C`

```text
Detectors/ITSMFT/ITS/macros/test/CompareArtefacts.C:2: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/ITSMFT/ITS/macros/test/CompareArtefacts.C:3: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/ITSMFT/ITS/macros/test/CompareArtefacts.C:4: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/ITSMFT/ITS/macros/test/CompareArtefacts.C:5: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/ITSMFT/ITS/macros/test/CompareArtefacts.C:6: Wrong include format for external header TLegend.h [wrong-format-external]
Detectors/ITSMFT/ITS/macros/test/CompareArtefacts.C:7: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/ITSMFT/ITS/macros/test/CompareArtefacts.C:8: Wrong include format for external header TString.h [wrong-format-external]
Detectors/ITSMFT/ITS/macros/test/CompareArtefacts.C:9: Wrong include format for external header TStyle.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/AvgClusSize.h`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/AvgClusSize.h:20: Wrong include format for project header Steer/MCKinematicsReader.h [wrong-format-local]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/Helpers.h`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/Helpers.h:20: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/Helpers.h:21: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/Helpers.h:22: Wrong include format for external header TGraphAsymmErrors.h [wrong-format-external]
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/Helpers.h:23: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/Helpers.h:24: Wrong include format for external header TPaveText.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/ImpactParameter.h`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/ImpactParameter.h:15: Wrong include format for project header ReconstructionDataFormats/GlobalTrackID.h [wrong-format-local]
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/ImpactParameter.h:16: Wrong include format for project header Framework/DataProcessorSpec.h [wrong-format-local]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/PIDStudy.h`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/PIDStudy.h:20: Wrong include format for project header Steer/MCKinematicsReader.h [wrong-format-local]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/TrackCuts.h`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/TrackCuts.h:45: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/TrackMethods.h`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/include/ITSStudies/TrackMethods.h:20: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:11: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/src/Helpers.cxx`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/src/Helpers.cxx:17: Wrong include format for external header TLegend.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/src/ImpactParameter.cxx`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/src/ImpactParameter.cxx:47: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackExtension.cxx`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackExtension.cxx:32: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackExtension.cxx:33: Wrong include format for external header TH1D.h [wrong-format-external]
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackExtension.cxx:34: Wrong include format for external header TH2D.h [wrong-format-external]
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackExtension.cxx:35: Wrong include format for external header TEfficiency.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/postprocessing/workflow/standalone-postprocessing-workflow.cxx`

```text
Detectors/ITSMFT/ITS/postprocessing/workflow/standalone-postprocessing-workflow.cxx:79: Wrong include format for project header Framework/runDataProcessing.h [wrong-format-local]
```

#### `Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/Detector.h`

```text
Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/Detector.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/Detector.h:25: Wrong include format for external header TArrayD.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/Detector.h:26: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/Detector.h:27: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/Detector.h:28: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/V11Geometry.h`

```text
Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/V11Geometry.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/V1Layer.h`

```text
Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/V1Layer.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/V3Cage.h`

```text
Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/V3Cage.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/V3Layer.h`

```text
Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/V3Layer.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/V3Services.h`

```text
Detectors/ITSMFT/ITS/simulation/include/ITSSimulation/V3Services.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx`

```text
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:12: Wrong include format for external header FairDetector.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:14: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:15: Wrong include format for external header FairRun.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:16: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:17: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:18: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:20: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:21: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:22: Wrong include format for external header TGeoPcon.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:23: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:24: Wrong include format for external header TString.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:25: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/DescriptorInnerBarrelITS2.cxx:26: Wrong include format for external header TVirtualMCStack.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/src/Detector.cxx`

```text
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:29: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:32: Wrong include format for external header FairDetector.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:33: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:34: Wrong include format for external header FairRun.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:35: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:36: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:37: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:39: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:40: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:41: Wrong include format for external header TGeoPcon.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:42: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:43: Wrong include format for external header TString.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:44: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:45: Wrong include format for external header TVirtualMCStack.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:46: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:47: Wrong include format for external header TGeoParallelWorld.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/src/V11Geometry.cxx`

```text
Detectors/ITSMFT/ITS/simulation/src/V11Geometry.cxx:31: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/ITSMFT/ITS/simulation/src/V11Geometry.cxx:32: Wrong include format for external header TMathBase.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/src/V1Layer.cxx`

```text
Detectors/ITSMFT/ITS/simulation/src/V1Layer.cxx:31: Wrong include format for external header TMathBase.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/src/V3Layer.cxx`

```text
Detectors/ITSMFT/ITS/simulation/src/V3Layer.cxx:35: Wrong include format for external header TMathBase.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/simulation/src/V3Services.cxx`

```text
Detectors/ITSMFT/ITS/simulation/src/V3Services.cxx:35: Wrong include format for external header TMathBase.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h`

```text
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:23: Incomplete relative path ITStrackingGPU/Utils.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/Utils.h [incomplete-relative-path]
```

#### `Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackerTraitsGPU.h`

```text
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackerTraitsGPU.h:17: Incomplete relative path ITStrackingGPU/TimeFrameGPU.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h [incomplete-relative-path]
```

#### `Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackingKernels.h`

```text
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackingKernels.h:24: Incomplete relative path ITStrackingGPU/Utils.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/Utils.h [incomplete-relative-path]
```

#### `Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/Utils.h`

```text
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/Utils.h:26: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/Utils.h:27: Incomplete absolute path GPUCommonHelpers.h to GPU/Common/GPUCommonHelpers.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/Utils.h:28: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/Utils.h:29: Incomplete absolute path GPUCommonDefAPI.h to GPU/Common/GPUCommonDefAPI.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/GPU/cuda/TimeFrameGPU.cu`

```text
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TimeFrameGPU.cu:23: Incomplete relative path ITStrackingGPU/TimeFrameGPU.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h [incomplete-relative-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TimeFrameGPU.cu:26: Incomplete relative path ITStrackingGPU/Utils.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/Utils.h [incomplete-relative-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TimeFrameGPU.cu:29: Incomplete relative path ITStrackingGPU/TrackingKernels.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackingKernels.h [incomplete-relative-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TimeFrameGPU.cu:31: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TimeFrameGPU.cu:32: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TimeFrameGPU.cu:33: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TimeFrameGPU.cu:34: Incomplete absolute path GPUCommonHelpers.h to GPU/Common/GPUCommonHelpers.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TimeFrameGPU.cu:35: Incomplete absolute path utils/strtag.h to GPU/GPUTracking/utils/strtag.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/GPU/cuda/TrackerTraitsGPU.cxx`

```text
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TrackerTraitsGPU.cxx:22: Incomplete relative path ITStrackingGPU/TrackerTraitsGPU.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackerTraitsGPU.h [incomplete-relative-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TrackerTraitsGPU.cxx:23: Incomplete relative path ITStrackingGPU/TrackingKernels.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackingKernels.h [incomplete-relative-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TrackerTraitsGPU.cxx:24: Incomplete relative path ITStrackingGPU/LaunchGeometry.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/LaunchGeometry.h [incomplete-relative-path]
```

#### `Detectors/ITSMFT/ITS/tracking/GPU/cuda/TrackingKernels.cu`

```text
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TrackingKernels.cu:44: Incomplete relative path ITStrackingGPU/LaunchGeometry.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/LaunchGeometry.h [incomplete-relative-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TrackingKernels.cu:52: Incomplete relative path ITStrackingGPU/TrackingKernels.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackingKernels.h [incomplete-relative-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TrackingKernels.cu:53: Incomplete relative path ITStrackingGPU/Utils.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/Utils.h [incomplete-relative-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TrackingKernels.cu:55: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/GPU/cuda/TrackingKernels.cu:58: Incomplete absolute path utils/strtag.h to GPU/GPUTracking/utils/strtag.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/Cell.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/Cell.h:25: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/Cluster.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/Cluster.h:22: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/Cluster.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/ClusterLines.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/ClusterLines.h:21: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/ClusterLines.h:27: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/ClusterLines.h:28: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/ExternalAllocator.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/ExternalAllocator.h:20: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/ExternalAllocator.h:21: Incomplete absolute path Base/GPUMemoryResource.h to GPU/GPUTracking/Base/GPUMemoryResource.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/IndexTableUtils.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/IndexTableUtils.h:24: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/IndexTableUtils.h:25: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/LayerMask.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/LayerMask.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/LayerMask.h:24: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/LineProjection.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/LineProjection.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackExtensionHypothesis.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackExtensionHypothesis.h:17: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackFollower.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackFollower.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackFollower.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackITSInternal.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackITSInternal.h:17: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackingInterface.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackingInterface.h:27: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackingInterface.h:28: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackingInterface.h:29: Incomplete absolute path GPUChainITS.h to GPU/GPUTracking/Global/GPUChainITS.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackingTopology.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackingTopology.h:27: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackingTopology.h:28: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/Tracklet.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/Tracklet.h:23: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/Tracklet.h:24: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/Tracklet.h:25: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/Tracklet.h:26: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/VertexerTraits.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/VertexerTraits.h:34: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/VertexerTraits.h:35: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/tracking/src/FastMultEstConfig.cxx`

```text
Detectors/ITSMFT/ITS/tracking/src/FastMultEstConfig.cxx:13: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/tracking/src/TrackerTraits.cxx`

```text
Detectors/ITSMFT/ITS/tracking/src/TrackerTraits.cxx:37: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/workflow-ca/include/ITSCAWorkflow/PublicationAdapter.h`

```text
Detectors/ITSMFT/ITS/workflow-ca/include/ITSCAWorkflow/PublicationAdapter.h:26: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSAdaposParserSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSAdaposParserSpec.h:29: Wrong include format for project header ITSMFTReconstruction/RawPixelDecoder.h [wrong-format-local]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSParserSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/DCSParserSpec.h:56: Wrong include format for project header ITSMFTReconstruction/RawPixelDecoder.h [wrong-format-local]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/RecoWorkflow.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/RecoWorkflow.h:19: Incomplete absolute path GPUDataTypesConfig.h to GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdAggregatorSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdAggregatorSpec.h:27: Wrong include format for project header ITSMFTReconstruction/RawPixelDecoder.h [wrong-format-local]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdCalibratorSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdCalibratorSpec.h:44: Wrong include format for project header ITSMFTReconstruction/RawPixelDecoder.h [wrong-format-local]
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdCalibratorSpec.h:52: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdCalibratorSpec.h:53: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdCalibratorSpec.h:54: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/ThresholdCalibratorSpec.h:55: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/TrackerSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/TrackerSpec.h:26: Incomplete absolute path GPUDataTypesConfig.h to GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h [incomplete-absolute-path]
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/TrackerSpec.h:29: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/VertexReaderSpec.h`

```text
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/VertexReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/ITSMFT/ITS/workflow/include/ITSWorkflow/VertexReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/alignment/src/TracksToRecords.cxx`

```text
Detectors/ITSMFT/MFT/alignment/src/TracksToRecords.cxx:19: Wrong include format for project header Framework/InputRecord.h [wrong-format-local]
```

#### `Detectors/ITSMFT/MFT/assessment/include/MFTAssessment/MFTAssessment.h`

```text
Detectors/ITSMFT/MFT/assessment/include/MFTAssessment/MFTAssessment.h:29: Wrong include format for project header DataFormatsITSMFT/ROFRecord.h [wrong-format-local]
Detectors/ITSMFT/MFT/assessment/include/MFTAssessment/MFTAssessment.h:30: Wrong include format for project header DataFormatsITSMFT/CompCluster.h [wrong-format-local]
```

#### `Detectors/ITSMFT/MFT/assessment/src/MFTAssessment.cxx`

```text
Detectors/ITSMFT/MFT/assessment/src/MFTAssessment.cxx:16: Wrong include format for project header Framework/InputRecord.h [wrong-format-local]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/Barrel.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/Barrel.h:15: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Barrel.h:16: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/Flex.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/Flex.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/Geometry.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/Geometry.h:20: Wrong include format for external header TNamed.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/GeometryTGeo.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/GeometryTGeo.h:28: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/HalfDetector.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/HalfDetector.h:20: Wrong include format for external header TNamed.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/HalfDetector.h:21: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/HalfDisk.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/HalfDisk.h:20: Wrong include format for external header TNamed.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/HalfDiskSegmentation.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/HalfDiskSegmentation.h:20: Wrong include format for external header TXMLEngine.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/HalfSegmentation.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/HalfSegmentation.h:20: Wrong include format for external header TNamed.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/HalfSegmentation.h:21: Wrong include format for external header TXMLEngine.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/HeatExchanger.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/HeatExchanger.h:20: Wrong include format for external header TNamed.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/HeatExchanger.h:21: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/HeatExchanger.h:22: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/Ladder.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/Ladder.h:20: Wrong include format for external header TNamed.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Ladder.h:21: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/LadderSegmentation.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/LadderSegmentation.h:20: Wrong include format for external header TClonesArray.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/LadderSegmentation.h:21: Wrong include format for external header TXMLEngine.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:19: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:20: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:21: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:22: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:23: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:24: Wrong include format for external header TGeoCone.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:25: Wrong include format for external header TGeoArb8.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:26: Wrong include format for external header TGeoBoolNode.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:27: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:28: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PCBSupport.h:29: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/PatchPanel.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/PatchPanel.h:18: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PatchPanel.h:19: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/PowerSupplyUnit.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/PowerSupplyUnit.h:20: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/PowerSupplyUnit.h:21: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/Segmentation.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/Segmentation.h:20: Wrong include format for external header TNamed.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Segmentation.h:21: Wrong include format for external header TClonesArray.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:20: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:21: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:22: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:23: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:24: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:25: Wrong include format for external header TGeoCone.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:26: Wrong include format for external header TGeoArb8.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:27: Wrong include format for external header TGeoBoolNode.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:28: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:29: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/Support.h:30: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/include/MFTBase/VSegmentation.h`

```text
Detectors/ITSMFT/MFT/base/include/MFTBase/VSegmentation.h:23: Wrong include format for external header TNamed.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/include/MFTBase/VSegmentation.h:24: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/Barrel.cxx`

```text
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:12: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:13: Wrong include format for external header TGeoCone.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:14: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:15: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:16: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:17: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:18: Wrong include format for external header TGeoShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:19: Wrong include format for external header TGeoTrd1.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:20: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:21: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:22: Wrong include format for external header TGeoXtru.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Barrel.cxx:23: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/Flex.cxx`

```text
Detectors/ITSMFT/MFT/base/src/Flex.cxx:16: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Flex.cxx:17: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Flex.cxx:18: Wrong include format for external header TGeoTrd2.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Flex.cxx:19: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Flex.cxx:20: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Flex.cxx:21: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Flex.cxx:22: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Flex.cxx:23: Wrong include format for external header TGeoBoolNode.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Flex.cxx:24: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/GeometryBuilder.cxx`

```text
Detectors/ITSMFT/MFT/base/src/GeometryBuilder.cxx:28: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/GeometryBuilder.cxx:29: Wrong include format for external header TGeoManager.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/HalfCone.cxx`

```text
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:18: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:19: Wrong include format for external header TGeoBoolNode.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:20: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:21: Wrong include format for external header TGeoCone.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:22: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:23: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:24: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:25: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:26: Wrong include format for external header TGeoShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:27: Wrong include format for external header TGeoTrd1.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:28: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:29: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:30: Wrong include format for external header TGeoXtru.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfCone.cxx:31: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/HalfDetector.cxx`

```text
Detectors/ITSMFT/MFT/base/src/HalfDetector.cxx:16: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/HalfDisk.cxx`

```text
Detectors/ITSMFT/MFT/base/src/HalfDisk.cxx:16: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfDisk.cxx:17: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HalfDisk.cxx:18: Wrong include format for external header TGeoBBox.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/HalfDiskSegmentation.cxx`

```text
Detectors/ITSMFT/MFT/base/src/HalfDiskSegmentation.cxx:16: Wrong include format for external header TClonesArray.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/HalfSegmentation.cxx`

```text
Detectors/ITSMFT/MFT/base/src/HalfSegmentation.cxx:16: Wrong include format for external header TClonesArray.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx`

```text
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:18: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:19: Wrong include format for external header TGeoBoolNode.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:20: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:21: Wrong include format for external header TGeoCone.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:22: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:23: Wrong include format for external header TGeoTorus.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:24: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:25: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:26: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/Ladder.cxx`

```text
Detectors/ITSMFT/MFT/base/src/Ladder.cxx:16: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Ladder.cxx:17: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Ladder.cxx:18: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Ladder.cxx:19: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Ladder.cxx:20: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/Ladder.cxx:21: Wrong include format for external header TGeoBoolNode.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx`

```text
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:16: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:17: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:18: Wrong include format for external header TGeoCone.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:19: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:20: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:21: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:22: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:23: Wrong include format for external header TGeoShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:24: Wrong include format for external header TGeoTrd1.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:25: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:26: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:27: Wrong include format for external header TGeoXtru.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PatchPanel.cxx:28: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx`

```text
Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx:16: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx:17: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx:18: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx:19: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx:20: Wrong include format for external header TGeoTorus.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx:21: Wrong include format for external header TGeoCone.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx:22: Wrong include format for external header TGeoBoolNode.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx:23: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx:24: Wrong include format for external header TGeoSphere.h [wrong-format-external]
Detectors/ITSMFT/MFT/base/src/PowerSupplyUnit.cxx:25: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/calibration/include/MFTCalibration/NoiseCalibrator.h`

```text
Detectors/ITSMFT/MFT/calibration/include/MFTCalibration/NoiseCalibrator.h:23: Wrong include format for external header gsl/span [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/calibration/src/NoiseCalibrator.cxx`

```text
Detectors/ITSMFT/MFT/calibration/src/NoiseCalibrator.cxx:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/condition/include/MFTCondition/DCSConfigReader.h`

```text
Detectors/ITSMFT/MFT/condition/include/MFTCondition/DCSConfigReader.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/condition/macros/makeMFTCCDBEntryForDCS.C`

```text
Detectors/ITSMFT/MFT/condition/macros/makeMFTCCDBEntryForDCS.C:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/condition/src/DCSConfigReader.cxx`

```text
Detectors/ITSMFT/MFT/condition/src/DCSConfigReader.cxx:12: Wrong include format for project header MFTCondition/DCSConfigReader.h [wrong-format-local]
Detectors/ITSMFT/MFT/condition/src/DCSConfigReader.cxx:15: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/condition/src/MFTDCSProcessor.cxx`

```text
Detectors/ITSMFT/MFT/condition/src/MFTDCSProcessor.cxx:12: Wrong include format for project header MFTCondition/MFTDCSProcessor.h [wrong-format-local]
Detectors/ITSMFT/MFT/condition/src/MFTDCSProcessor.cxx:13: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/simulation/include/MFTSimulation/Detector.h`

```text
Detectors/ITSMFT/MFT/simulation/include/MFTSimulation/Detector.h:20: Wrong include format for external header TLorentzVector.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/simulation/include/MFTSimulation/DigitizerTask.h`

```text
Detectors/ITSMFT/MFT/simulation/include/MFTSimulation/DigitizerTask.h:22: Wrong include format for external header FairTask.h [wrong-format-external]
Detectors/ITSMFT/MFT/simulation/include/MFTSimulation/DigitizerTask.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/simulation/src/Detector.cxx`

```text
Detectors/ITSMFT/MFT/simulation/src/Detector.cxx:30: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/simulation/src/Detector.cxx:31: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/ITSMFT/MFT/simulation/src/Detector.cxx:32: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ITSMFT/MFT/simulation/src/Detector.cxx:33: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Detectors/ITSMFT/MFT/simulation/src/Detector.cxx:34: Wrong include format for external header TVector3.h [wrong-format-external]
Detectors/ITSMFT/MFT/simulation/src/Detector.cxx:35: Wrong include format for external header TVirtualMC.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/simulation/src/DigitizerTask.cxx`

```text
Detectors/ITSMFT/MFT/simulation/src/DigitizerTask.cxx:23: Wrong include format for external header FairRootManager.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/tracking/include/MFTTracking/Cluster.h`

```text
Detectors/ITSMFT/MFT/tracking/include/MFTTracking/Cluster.h:21: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/MFTAssessmentSpec.h`

```text
Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/MFTAssessmentSpec.h:20: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/TrackReaderSpec.h`

```text
Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/TrackReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/TrackReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/TrackerSpec.h`

```text
Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/TrackerSpec.h:26: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/TracksToRecordsSpec.h`

```text
Detectors/ITSMFT/MFT/workflow/include/MFTWorkflow/TracksToRecordsSpec.h:22: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/workflow/src/MFTAssessmentSpec.cxx`

```text
Detectors/ITSMFT/MFT/workflow/src/MFTAssessmentSpec.cxx:22: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/workflow/src/TrackerSpec.cxx`

```text
Detectors/ITSMFT/MFT/workflow/src/TrackerSpec.cxx:26: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/ITSMFT/MFT/workflow/src/TracksToRecordsSpec.cxx`

```text
Detectors/ITSMFT/MFT/workflow/src/TracksToRecordsSpec.cxx:20: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/Clusterer.h`

```text
Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/Clusterer.h:36: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/AlpideChip.h`

```text
Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/AlpideChip.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/Digitizer.h`

```text
Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/Digitizer.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/Digitizer.h:22: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/Hit.h`

```text
Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/Hit.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/Hit.h:20: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `Detectors/ITSMFT/common/simulation/src/AlpideChip.cxx`

```text
Detectors/ITSMFT/common/simulation/src/AlpideChip.cxx:24: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ITSMFT/common/simulation/src/AlpideChip.cxx:25: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `Detectors/ITSMFT/common/simulation/test/testAlpideSimResponse.cxx`

```text
Detectors/ITSMFT/common/simulation/test/testAlpideSimResponse.cxx:18: Wrong include format for external header FairLogger.h [wrong-format-external]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/GenericTrack.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/GenericTrack.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/GlobalMeasurement.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/GlobalMeasurement.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/IdTypes.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/IdTypes.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/IndexTableUtils.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/IndexTableUtils.h:26: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/IndexTableUtils.h:27: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/LayerMask.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/LayerMask.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/LayerMask.h:24: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/MathUtils.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/MathUtils.h:22: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/MathUtils.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/Propagator.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/Propagator.h:15: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/ROFLookupTables.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/ROFLookupTables.h:34: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/ROFLookupTables.h:35: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/ROFViews.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/ROFViews.h:28: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/ROFViews.h:29: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/RefitDriver.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/RefitDriver.h:15: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/SurfaceDescriptor.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/SurfaceDescriptor.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/SurfaceMeasurement.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/SurfaceMeasurement.h:17: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/SurfaceTrackState.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/SurfaceTrackState.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/TrackSeed.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/TrackSeed.h:22: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/TrackingPrimitives.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/TrackingPrimitives.h:16: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/Triplet.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/Triplet.h:26: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/TripletFitting.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/TripletFitting.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/detail/TrackingKernelParameters.h`

```text
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/detail/TrackingKernelParameters.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/ITSMFT/common/tracking/include/ITSMFTTracking/detail/TrackingKernelParameters.h:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/src/BoundedAllocator.cxx`

```text
Detectors/ITSMFT/common/tracking/src/BoundedAllocator.cxx:17: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/src/IOUtils.cxx`

```text
Detectors/ITSMFT/common/tracking/src/IOUtils.cxx:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/src/IndexTableConfiguration.cxx`

```text
Detectors/ITSMFT/common/tracking/src/IndexTableConfiguration.cxx:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/src/Tracker.cxx`

```text
Detectors/ITSMFT/common/tracking/src/Tracker.cxx:34: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/tracking/src/TrackerTraits.cxx`

```text
Detectors/ITSMFT/common/tracking/src/TrackerTraits.cxx:30: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DeadMapBuilderSpec.h`

```text
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DeadMapBuilderSpec.h:44: Wrong include format for project header ITSMFTReconstruction/RawPixelDecoder.h [wrong-format-local]
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DeadMapBuilderSpec.h:54: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DeadMapBuilderSpec.h:55: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DeadMapBuilderSpec.h:56: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DeadMapBuilderSpec.h:57: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/ITSMFT/common/workflow/include/ITSMFTWorkflow/DeadMapBuilderSpec.h:58: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ITSMFT/common/workflow/src/trigger-writer-workflow.cxx`

```text
Detectors/ITSMFT/common/workflow/src/trigger-writer-workflow.cxx:16: Wrong include format for project header DataFormatsITSMFT/PhysTrigger.h [wrong-format-local]
```

#### `Detectors/ITSMFT/test/HitAnalysis/include/HitAnalysis/HitAnalysis.h`

```text
Detectors/ITSMFT/test/HitAnalysis/include/HitAnalysis/HitAnalysis.h:24: Wrong include format for external header FairTask.h [wrong-format-external]
Detectors/ITSMFT/test/HitAnalysis/include/HitAnalysis/HitAnalysis.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Base/include/MCHBase/DecoderError.h`

```text
Detectors/MUON/MCH/Base/include/MCHBase/DecoderError.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Base/include/MCHBase/HeartBeatPacket.h`

```text
Detectors/MUON/MCH/Base/include/MCHBase/HeartBeatPacket.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalData.h`

```text
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalData.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalDigit.h`

```text
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalDigit.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Calibration/src/BadChannelCalibrationDevice.cxx`

```text
Detectors/MUON/MCH/Calibration/src/BadChannelCalibrationDevice.cxx:23: Wrong include format for external header TObjString.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Calibration/src/PedestalData.cxx`

```text
Detectors/MUON/MCH/Calibration/src/PedestalData.cxx:17: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Conditions/src/scan-hvlv-ccdb.cxx`

```text
Detectors/MUON/MCH/Conditions/src/scan-hvlv-ccdb.cxx:30: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/MUON/MCH/Conditions/src/scan-hvlv-ccdb.cxx:31: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/MUON/MCH/Conditions/src/scan-hvlv-ccdb.cxx:32: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/MUON/MCH/Conditions/src/scan-hvlv-ccdb.cxx:33: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/MUON/MCH/Conditions/src/scan-hvlv-ccdb.cxx:34: Wrong include format for external header TLine.h [wrong-format-external]
Detectors/MUON/MCH/Conditions/src/scan-hvlv-ccdb.cxx:35: Wrong include format for external header TMultiGraph.h [wrong-format-external]
Detectors/MUON/MCH/Conditions/src/scan-hvlv-ccdb.cxx:36: Wrong include format for external header TStyle.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Contour/include/MCHContour/ContourCreator.h`

```text
Detectors/MUON/MCH/Contour/include/MCHContour/ContourCreator.h:19: Wrong include format for external header ContourCreator.inl [wrong-format-external]
```

#### `Detectors/MUON/MCH/Contour/test/BBox.cxx`

```text
Detectors/MUON/MCH/Contour/test/BBox.cxx:23: Explicit relative path ../include/MCHContour/BBox.h [explicit-relative-path]
```

#### `Detectors/MUON/MCH/Contour/test/Contour.cxx`

```text
Detectors/MUON/MCH/Contour/test/Contour.cxx:21: Explicit relative path ../include/MCHContour/Contour.h [explicit-relative-path]
```

#### `Detectors/MUON/MCH/Contour/test/ContourCreator.cxx`

```text
Detectors/MUON/MCH/Contour/test/ContourCreator.cxx:22: Explicit relative path ../include/MCHContour/ContourCreator.h [explicit-relative-path]
```

#### `Detectors/MUON/MCH/Contour/test/Edge.cxx`

```text
Detectors/MUON/MCH/Contour/test/Edge.cxx:21: Explicit relative path ../include/MCHContour/Edge.h [explicit-relative-path]
```

#### `Detectors/MUON/MCH/Contour/test/Interval.cxx`

```text
Detectors/MUON/MCH/Contour/test/Interval.cxx:22: Explicit relative path ../include/MCHContour/Interval.h [explicit-relative-path]
```

#### `Detectors/MUON/MCH/Contour/test/Polygon.cxx`

```text
Detectors/MUON/MCH/Contour/test/Polygon.cxx:21: Explicit relative path ../include/MCHContour/Polygon.h [explicit-relative-path]
Detectors/MUON/MCH/Contour/test/Polygon.cxx:22: Explicit relative path ../include/MCHContour/BBox.h [explicit-relative-path]
```

#### `Detectors/MUON/MCH/Contour/test/SegmentTree.cxx`

```text
Detectors/MUON/MCH/Contour/test/SegmentTree.cxx:22: Explicit relative path ../include/MCHContour/SegmentTree.h [explicit-relative-path]
```

#### `Detectors/MUON/MCH/Contour/test/Vertex.cxx`

```text
Detectors/MUON/MCH/Contour/test/Vertex.cxx:21: Explicit relative path ../include/MCHContour/Vertex.h [explicit-relative-path]
```

#### `Detectors/MUON/MCH/DevIO/Digits/digits-dumper.cxx`

```text
Detectors/MUON/MCH/DevIO/Digits/digits-dumper.cxx:12: Wrong include format for external header boost/program_options.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Evaluation/include/MCHEvaluation/ExtendedTrack.h`

```text
Detectors/MUON/MCH/Evaluation/include/MCHEvaluation/ExtendedTrack.h:18: Wrong include format for external header Math/Vector4D.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Evaluation/src/ExtendedTrack.cxx`

```text
Detectors/MUON/MCH/Evaluation/src/ExtendedTrack.cxx:17: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Geometry/Creator/src/Geometry.cxx`

```text
Detectors/MUON/MCH/Geometry/Creator/src/Geometry.cxx:21: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Creator/src/Geometry.cxx:22: Wrong include format for external header TGeoManager.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Geometry/MisAligner/include/MCHGeometryMisAligner/MisAligner.h`

```text
Detectors/MUON/MCH/Geometry/MisAligner/include/MCHGeometryMisAligner/MisAligner.h:20: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Geometry/Test/Helpers.cxx`

```text
Detectors/MUON/MCH/Geometry/Test/Helpers.cxx:23: Wrong include format for external header Math/GenVector/Cartesian3D.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/Helpers.cxx:24: Wrong include format for external header TGLRnrCtx.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/Helpers.cxx:25: Wrong include format for external header TGLViewer.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/Helpers.cxx:26: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/Helpers.cxx:27: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/Helpers.cxx:28: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/Helpers.cxx:29: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/Helpers.cxx:30: Wrong include format for external header TPRegexp.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/Helpers.cxx:31: Wrong include format for external header TVirtualPad.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Geometry/Test/misAlign.C`

```text
Detectors/MUON/MCH/Geometry/Test/misAlign.C:12: Wrong include format for external header TGLRnrCtx.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/misAlign.C:13: Wrong include format for external header TGLViewer.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/misAlign.C:14: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/misAlign.C:15: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/misAlign.C:16: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/misAlign.C:17: Wrong include format for external header TPRegexp.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/misAlign.C:18: Wrong include format for external header TVirtualPad.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/misAlign.C:27: Wrong include format for external header Math/GenVector/Cartesian3D.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Geometry/Test/testGeometryCreator.cxx`

```text
Detectors/MUON/MCH/Geometry/Test/testGeometryCreator.cxx:23: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/testGeometryCreator.cxx:24: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Geometry/Test/testGeometryMisAligner.cxx`

```text
Detectors/MUON/MCH/Geometry/Test/testGeometryMisAligner.cxx:24: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/testGeometryMisAligner.cxx:27: Wrong include format for external header Math/GenVector/Cartesian3D.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/testGeometryMisAligner.cxx:28: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Geometry/Test/testGeometryTransformer.cxx`

```text
Detectors/MUON/MCH/Geometry/Test/testGeometryTransformer.cxx:23: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/MUON/MCH/Geometry/Test/testGeometryTransformer.cxx:24: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Geometry/Transformer/src/convert-geometry.cxx`

```text
Detectors/MUON/MCH/Geometry/Transformer/src/convert-geometry.cxx:21: Wrong include format for external header TGeoPhysicalNode.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/GlobalMapping/include/MCHGlobalMapping/ChannelCode.h`

```text
Detectors/MUON/MCH/GlobalMapping/include/MCHGlobalMapping/ChannelCode.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/GlobalMapping/src/global-mapper.cxx`

```text
Detectors/MUON/MCH/GlobalMapping/src/global-mapper.cxx:21: Wrong include format for external header boost/program_options.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/IO/src/DigitWriterSpec.cxx`

```text
Detectors/MUON/MCH/IO/src/DigitWriterSpec.cxx:20: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Detectors/MUON/MCH/IO/src/DigitWriterSpec.cxx:21: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
```

#### `Detectors/MUON/MCH/Mapping/Impl3/src/CathodeSegmentationCImpl3.cxx`

```text
Detectors/MUON/MCH/Mapping/Impl3/src/CathodeSegmentationCImpl3.cxx:17: Wrong include format for external header o2mchmappingimpl3_export.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/Impl3/src/CathodeSegmentationImpl3.cxx`

```text
Detectors/MUON/MCH/Mapping/Impl3/src/CathodeSegmentationImpl3.cxx:16: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/Impl3/src/CreateSegmentation.cxx`

```text
Detectors/MUON/MCH/Mapping/Impl3/src/CreateSegmentation.cxx:15: Wrong include format for external header o2mchmappingimpl3_export.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/Impl3/src/PadGroupType.cxx`

```text
Detectors/MUON/MCH/Mapping/Impl3/src/PadGroupType.cxx:15: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/Impl4/src/CathodeSegmentationCImpl4.cxx`

```text
Detectors/MUON/MCH/Mapping/Impl4/src/CathodeSegmentationCImpl4.cxx:17: Wrong include format for external header o2mchmappingimpl4_export.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/Impl4/src/CathodeSegmentationImpl4.cxx`

```text
Detectors/MUON/MCH/Mapping/Impl4/src/CathodeSegmentationImpl4.cxx:16: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/Impl4/src/CreateSegmentation.cxx`

```text
Detectors/MUON/MCH/Mapping/Impl4/src/CreateSegmentation.cxx:15: Wrong include format for external header o2mchmappingimpl4_export.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/Impl4/src/PadGroupType.cxx`

```text
Detectors/MUON/MCH/Mapping/Impl4/src/PadGroupType.cxx:15: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/Interface/include/MCHMappingInterface/Segmentation.h`

```text
Detectors/MUON/MCH/Mapping/Interface/include/MCHMappingInterface/Segmentation.h:177: Wrong include format for external header Segmentation.inl [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/SegContour/src/SVGSegmentation.cxx`

```text
Detectors/MUON/MCH/Mapping/SegContour/src/SVGSegmentation.cxx:15: Wrong include format for external header boost/program_options.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/test/src/BenchCathodeSegmentation.cxx`

```text
Detectors/MUON/MCH/Mapping/test/src/BenchCathodeSegmentation.cxx:17: Wrong include format for external header benchmark/benchmark.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/test/src/BenchSegmentation.cxx`

```text
Detectors/MUON/MCH/Mapping/test/src/BenchSegmentation.cxx:17: Wrong include format for external header benchmark/benchmark.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/test/src/CathodeSegmentation.cxx`

```text
Detectors/MUON/MCH/Mapping/test/src/CathodeSegmentation.cxx:21: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/test/src/Segmentation.cxx`

```text
Detectors/MUON/MCH/Mapping/test/src/Segmentation.cxx:19: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Mapping/test/src/generatePadIndices.cxx`

```text
Detectors/MUON/MCH/Mapping/test/src/generatePadIndices.cxx:12: Wrong include format for external header rapidjson/document.h [wrong-format-external]
Detectors/MUON/MCH/Mapping/test/src/generatePadIndices.cxx:13: Wrong include format for external header rapidjson/writer.h [wrong-format-external]
Detectors/MUON/MCH/Mapping/test/src/generatePadIndices.cxx:14: Wrong include format for external header rapidjson/ostreamwrapper.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/Common/src/SampaBunchCrossingCounter.cxx`

```text
Detectors/MUON/MCH/Raw/Common/src/SampaBunchCrossingCounter.cxx:14: Incomplete absolute path NofBits.h to Detectors/MUON/MCH/Raw/ImplHelpers/NofBits.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Common/src/SampaCluster.cxx`

```text
Detectors/MUON/MCH/Raw/Common/src/SampaCluster.cxx:14: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Common/src/SampaHeader.cxx`

```text
Detectors/MUON/MCH/Raw/Common/src/SampaHeader.cxx:20: Incomplete absolute path NofBits.h to Detectors/MUON/MCH/Raw/ImplHelpers/NofBits.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Decoder/include/MCHRawDecoder/OrbitInfo.h`

```text
Detectors/MUON/MCH/Raw/Decoder/include/MCHRawDecoder/OrbitInfo.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/Decoder/src/BareElinkDecoder.h`

```text
Detectors/MUON/MCH/Raw/Decoder/src/BareElinkDecoder.h:15: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Decoder/src/BareGBTDecoder.h`

```text
Detectors/MUON/MCH/Raw/Decoder/src/BareGBTDecoder.h:21: Incomplete absolute path MakeArray.h to Detectors/MUON/MCH/Raw/ImplHelpers/MakeArray.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Decoder/src/BareGBTDecoder.h:22: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Decoder/src/UserLogicEndpointDecoder.h`

```text
Detectors/MUON/MCH/Raw/Decoder/src/UserLogicEndpointDecoder.h:21: Incomplete absolute path MakeArray.h to Detectors/MUON/MCH/Raw/ImplHelpers/MakeArray.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Decoder/src/UserLogicEndpointDecoder.h:22: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Decoder/src/testUserLogicEndpointDecoder.cxx`

```text
Detectors/MUON/MCH/Raw/Decoder/src/testUserLogicEndpointDecoder.cxx:20: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Decoder/src/testUserLogicEndpointDecoder.cxx:22: Incomplete absolute path DumpBuffer.h to Detectors/MUON/MCH/Raw/ImplHelpers/DumpBuffer.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Decoder/src/testUserLogicEndpointDecoder.cxx:29: Incomplete absolute path MoveBuffer.h to Detectors/MUON/MCH/Raw/ImplHelpers/MoveBuffer.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH10L.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH10L.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH10R.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH10R.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH1L.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH1L.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH1R.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH1R.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH2L.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH2L.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH2R.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH2R.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH3L.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH3L.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH3R.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH3R.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH4L.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH4L.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH4R.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH4R.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH5L.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH5L.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH5R.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH5R.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH6L.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH6L.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH6R.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH6R.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH7L.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH7L.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH7R.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH7R.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH8L.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH8L.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH8R.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH8R.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH9L.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH9L.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/CH9R.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/CH9R.cxx:16: Wrong include format for external header CH.cxx [wrong-format-external]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/DsDetId.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/DsDetId.cxx:13: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/ElecMap/src/DsElecId.cxx`

```text
Detectors/MUON/MCH/Raw/ElecMap/src/DsElecId.cxx:13: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Encoder/Payload/BareElinkEncoder.h`

```text
Detectors/MUON/MCH/Raw/Encoder/Payload/BareElinkEncoder.h:15: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Encoder/Payload/BareElinkEncoder.h:22: Incomplete absolute path NofBits.h to Detectors/MUON/MCH/Raw/ImplHelpers/NofBits.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Encoder/Payload/BitSet.cxx`

```text
Detectors/MUON/MCH/Raw/Encoder/Payload/BitSet.cxx:18: Incomplete absolute path NofBits.h to Detectors/MUON/MCH/Raw/ImplHelpers/NofBits.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Encoder/Payload/EncoderImplHelper.cxx`

```text
Detectors/MUON/MCH/Raw/Encoder/Payload/EncoderImplHelper.cxx:12: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Encoder/Payload/EncoderImplHelper.cxx:16: Incomplete absolute path NofBits.h to Detectors/MUON/MCH/Raw/ImplHelpers/NofBits.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Encoder/Payload/GBTEncoder.h`

```text
Detectors/MUON/MCH/Raw/Encoder/Payload/GBTEncoder.h:23: Incomplete absolute path MakeArray.h to Detectors/MUON/MCH/Raw/ImplHelpers/MakeArray.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Encoder/Payload/GBTEncoder.h:24: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Encoder/Payload/GBTEncoder.h:25: Incomplete absolute path MoveBuffer.h to Detectors/MUON/MCH/Raw/ImplHelpers/MoveBuffer.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Encoder/Payload/GBTEncoder.h:29: Incomplete absolute path DumpBuffer.h to Detectors/MUON/MCH/Raw/ImplHelpers/DumpBuffer.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Encoder/Payload/PayloadEncoderImpl.h`

```text
Detectors/MUON/MCH/Raw/Encoder/Payload/PayloadEncoderImpl.h:15: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Encoder/Payload/PayloadEncoderImpl.h:21: Incomplete absolute path MakeArray.h to Detectors/MUON/MCH/Raw/ImplHelpers/MakeArray.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Encoder/Payload/PayloadEncoderImpl.h:36: Incomplete absolute path NofBits.h to Detectors/MUON/MCH/Raw/ImplHelpers/NofBits.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Encoder/Payload/UserLogicElinkEncoder.h`

```text
Detectors/MUON/MCH/Raw/Encoder/Payload/UserLogicElinkEncoder.h:15: Incomplete absolute path Assertions.h to Detectors/MUON/MCH/Raw/ImplHelpers/Assertions.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Encoder/Payload/UserLogicElinkEncoder.h:21: Incomplete absolute path MoveBuffer.h to Detectors/MUON/MCH/Raw/ImplHelpers/MoveBuffer.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Encoder/Payload/UserLogicElinkEncoder.h:22: Incomplete absolute path NofBits.h to Detectors/MUON/MCH/Raw/ImplHelpers/NofBits.h [incomplete-absolute-path]
```

#### `Detectors/MUON/MCH/Raw/Tools/rawdump.cxx`

```text
Detectors/MUON/MCH/Raw/Tools/rawdump.cxx:16: Incomplete absolute path DumpBuffer.h to Detectors/MUON/MCH/Raw/ImplHelpers/DumpBuffer.h [incomplete-absolute-path]
Detectors/MUON/MCH/Raw/Tools/rawdump.cxx:21: Wrong include format for external header boost/program_options.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Simulation/src/Detector.cxx`

```text
Detectors/MUON/MCH/Simulation/src/Detector.cxx:16: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/MUON/MCH/Simulation/src/Detector.cxx:20: Wrong include format for external header TGeoManager.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Simulation/src/Response.cxx`

```text
Detectors/MUON/MCH/Simulation/src/Response.cxx:23: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/MUON/MCH/Simulation/src/Response.cxx:24: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Simulation/src/Stepper.cxx`

```text
Detectors/MUON/MCH/Simulation/src/Stepper.cxx:17: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/MUON/MCH/Simulation/src/Stepper.cxx:18: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/MUON/MCH/Simulation/src/Stepper.cxx:19: Wrong include format for external header TVirtualMCStack.h [wrong-format-external]
Detectors/MUON/MCH/Simulation/src/Stepper.cxx:20: Wrong include format for external header TMCProcess.h [wrong-format-external]
Detectors/MUON/MCH/Simulation/src/Stepper.cxx:22: Wrong include format for external header TArrayI.h [wrong-format-external]
Detectors/MUON/MCH/Simulation/src/Stepper.cxx:24: Wrong include format for external header FairRootManager.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Simulation/src/Stepper.h`

```text
Detectors/MUON/MCH/Simulation/src/Stepper.h:16: Wrong include format for external header TVirtualMC.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Simulation/test/benchDigitMerging.cxx`

```text
Detectors/MUON/MCH/Simulation/test/benchDigitMerging.cxx:12: Wrong include format for external header benchmark/benchmark.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Simulation/test/testDigitMerging.cxx`

```text
Detectors/MUON/MCH/Simulation/test/testDigitMerging.cxx:20: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Simulation/test/testDigitizer.cxx`

```text
Detectors/MUON/MCH/Simulation/test/testDigitizer.cxx:32: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/MUON/MCH/Simulation/test/testDigitizer.cxx:33: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
Detectors/MUON/MCH/Simulation/test/testDigitizer.cxx:34: Wrong include format for external header boost/format.hpp [wrong-format-external]
```

#### `Detectors/MUON/MCH/Simulation/test/testRegularGeometry.cxx`

```text
Detectors/MUON/MCH/Simulation/test/testRegularGeometry.cxx:23: Wrong include format for external header TGeoManager.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Simulation/test/testResponse.cxx`

```text
Detectors/MUON/MCH/Simulation/test/testResponse.cxx:24: Wrong include format for external header TH1D.h [wrong-format-external]
Detectors/MUON/MCH/Simulation/test/testResponse.cxx:25: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `Detectors/MUON/MCH/Workflow/src/preclusters-to-clusters-GEM-workflow.cxx`

```text
Detectors/MUON/MCH/Workflow/src/preclusters-to-clusters-GEM-workflow.cxx:20: Wrong include format for external header MCHWorkflow/ClusterFinderGEMSpec.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Base/src/GeometryTransformer.cxx`

```text
Detectors/MUON/MID/Base/src/GeometryTransformer.cxx:21: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/MUON/MID/Base/src/GeometryTransformer.cxx:22: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/MUON/MID/Base/src/GeometryTransformer.cxx:23: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/MUON/MID/Base/src/GeometryTransformer.cxx:24: Wrong include format for external header Math/GenVector/RotationX.h [wrong-format-external]
Detectors/MUON/MID/Base/src/GeometryTransformer.cxx:25: Wrong include format for external header Math/GenVector/RotationY.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Calibration/macros/build_rejectlist.C`

```text
Detectors/MUON/MID/Calibration/macros/build_rejectlist.C:24: Wrong include format for external header rapidjson/document.h [wrong-format-external]
Detectors/MUON/MID/Calibration/macros/build_rejectlist.C:25: Wrong include format for external header rapidjson/istreamwrapper.h [wrong-format-external]
Detectors/MUON/MID/Calibration/macros/build_rejectlist.C:26: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/MUON/MID/Calibration/macros/build_rejectlist.C:27: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/MUON/MID/Calibration/macros/build_rejectlist.C:28: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/MUON/MID/Calibration/macros/build_rejectlist.C:29: Wrong include format for external header TTimeStamp.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Calibration/macros/ccdbUtils.C`

```text
Detectors/MUON/MID/Calibration/macros/ccdbUtils.C:20: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/MUON/MID/Calibration/macros/ccdbUtils.C:21: Wrong include format for external header TObjString.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Clustering/test/bench_Clusterizer.cxx`

```text
Detectors/MUON/MID/Clustering/test/bench_Clusterizer.cxx:17: Wrong include format for external header benchmark/benchmark.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Efficiency/macros/makeMIDEfficiencyCCDBEntry.C`

```text
Detectors/MUON/MID/Efficiency/macros/makeMIDEfficiencyCCDBEntry.C:15: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Filtering/exe/mask-maker.cxx`

```text
Detectors/MUON/MID/Filtering/exe/mask-maker.cxx:19: Wrong include format for external header boost/program_options.hpp [wrong-format-external]
```

#### `Detectors/MUON/MID/GlobalMapping/exe/global-mapper.cxx`

```text
Detectors/MUON/MID/GlobalMapping/exe/global-mapper.cxx:23: Wrong include format for external header boost/program_options.hpp [wrong-format-external]
```

#### `Detectors/MUON/MID/QC/exe/raw-checker.cxx`

```text
Detectors/MUON/MID/QC/exe/raw-checker.cxx:22: Wrong include format for external header boost/program_options.hpp [wrong-format-external]
```

#### `Detectors/MUON/MID/QC/exe/raw-ul-checker.cxx`

```text
Detectors/MUON/MID/QC/exe/raw-ul-checker.cxx:23: Wrong include format for external header boost/program_options.hpp [wrong-format-external]
```

#### `Detectors/MUON/MID/QC/src/RawDataChecker.cxx`

```text
Detectors/MUON/MID/QC/src/RawDataChecker.cxx:20: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Raw/exe/rawdump.cxx`

```text
Detectors/MUON/MID/Raw/exe/rawdump.cxx:18: Wrong include format for external header fmt/format.h [wrong-format-external]
Detectors/MUON/MID/Raw/exe/rawdump.cxx:19: Wrong include format for external header boost/program_options.hpp [wrong-format-external]
```

#### `Detectors/MUON/MID/Raw/src/CrateMapper.cxx`

```text
Detectors/MUON/MID/Raw/src/CrateMapper.cxx:22: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Raw/src/ELinkManager.cxx`

```text
Detectors/MUON/MID/Raw/src/ELinkManager.cxx:19: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Raw/src/ROBoardConfig.cxx`

```text
Detectors/MUON/MID/Raw/src/ROBoardConfig.cxx:20: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Raw/src/ROBoardConfigHandler.cxx`

```text
Detectors/MUON/MID/Raw/src/ROBoardConfigHandler.cxx:24: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Raw/test/bench_Raw.cxx`

```text
Detectors/MUON/MID/Raw/test/bench_Raw.cxx:17: Wrong include format for external header benchmark/benchmark.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Simulation/include/MIDSimulation/Stepper.h`

```text
Detectors/MUON/MID/Simulation/include/MIDSimulation/Stepper.h:16: Wrong include format for external header TVirtualMC.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Simulation/macros/drawMIDGeometry.C`

```text
Detectors/MUON/MID/Simulation/macros/drawMIDGeometry.C:2: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/MUON/MID/Simulation/macros/drawMIDGeometry.C:3: Wrong include format for external header TString.h [wrong-format-external]
Detectors/MUON/MID/Simulation/macros/drawMIDGeometry.C:4: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/MUON/MID/Simulation/macros/drawMIDGeometry.C:6: Wrong include format for external header FairRunSim.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Simulation/src/Detector.cxx`

```text
Detectors/MUON/MID/Simulation/src/Detector.cxx:17: Wrong include format for external header FairVolume.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Simulation/src/Stepper.cxx`

```text
Detectors/MUON/MID/Simulation/src/Stepper.cxx:18: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/MUON/MID/Simulation/src/Stepper.cxx:19: Wrong include format for external header FairRootManager.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Simulation/test/testGeometry.cxx`

```text
Detectors/MUON/MID/Simulation/test/testGeometry.cxx:27: Wrong include format for external header TGeoManager.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Tracking/test/bench_Tracker.cxx`

```text
Detectors/MUON/MID/Tracking/test/bench_Tracker.cxx:17: Wrong include format for external header benchmark/benchmark.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Workflow/include/MIDWorkflow/ColumnDataSpecsUtils.h`

```text
Detectors/MUON/MID/Workflow/include/MIDWorkflow/ColumnDataSpecsUtils.h:26: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Workflow/src/ChannelCalibratorSpec.cxx`

```text
Detectors/MUON/MID/Workflow/src/ChannelCalibratorSpec.cxx:40: Wrong include format for external header TObjString.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Workflow/src/ClusterizerSpec.cxx`

```text
Detectors/MUON/MID/Workflow/src/ClusterizerSpec.cxx:23: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/MUON/MID/Workflow/src/DecodedDataAggregatorSpec.cxx`

```text
Detectors/MUON/MID/Workflow/src/DecodedDataAggregatorSpec.cxx:22: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/MUON/MID/Workflow/src/DigitReaderSpec.cxx`

```text
Detectors/MUON/MID/Workflow/src/DigitReaderSpec.cxx:24: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/MUON/MID/Workflow/src/DigitReaderSpec.cxx:25: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/MUON/MID/Workflow/src/DigitReaderSpec.cxx:26: Wrong include format for external header TTreeReader.h [wrong-format-external]
Detectors/MUON/MID/Workflow/src/DigitReaderSpec.cxx:27: Wrong include format for external header TTreeReaderValue.h [wrong-format-external]
```

#### `Detectors/MUON/Workflow/src/ChamberEfficiencySpec.cxx`

```text
Detectors/MUON/Workflow/src/ChamberEfficiencySpec.cxx:23: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/MUON/Workflow/src/ChamberEfficiencySpec.cxx:24: Wrong include format for external header TH1.h [wrong-format-external]
```

#### `Detectors/O2TrivialMC/include/O2TrivialMC/O2TrivialMCApplication.h`

```text
Detectors/O2TrivialMC/include/O2TrivialMC/O2TrivialMCApplication.h:17: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/O2TrivialMC/include/O2TrivialMC/O2TrivialMCApplication.h:18: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/O2TrivialMC/include/O2TrivialMC/O2TrivialMCApplication.h:19: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/O2TrivialMC/include/O2TrivialMC/O2TrivialMCApplication.h:20: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/O2TrivialMC/include/O2TrivialMC/O2TrivialMCApplication.h:22: Wrong include format for external header TVirtualMCApplication.h [wrong-format-external]
```

#### `Detectors/PHOS/base/include/PHOSBase/Mapping.h`

```text
Detectors/PHOS/base/include/PHOSBase/Mapping.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/PHOS/base/include/PHOSBase/RCUTrailer.h`

```text
Detectors/PHOS/base/include/PHOSBase/RCUTrailer.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/PHOS/base/src/Geometry.cxx`

```text
Detectors/PHOS/base/src/Geometry.cxx:14: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/PHOS/base/src/Geometry.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/PHOS/base/src/Mapping.cxx`

```text
Detectors/PHOS/base/src/Mapping.cxx:16: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSBadMapCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSBadMapCalibDevice.h:22: Wrong include format for external header TH1.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSEnergyCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSEnergyCalibDevice.h:29: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSEnergyCalibDevice.h:30: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSHGLGRatioCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSHGLGRatioCalibDevice.h:22: Wrong include format for external header TH2.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSPedestalCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSPedestalCalibDevice.h:22: Wrong include format for external header TH2.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSRunbyrunCalibrator.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSRunbyrunCalibrator.h:24: Wrong include format for external header TH1.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/TurnOnHistos.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/TurnOnHistos.h:24: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/src/PHOSL1phaseCalibDevice.cxx`

```text
Detectors/PHOS/calib/src/PHOSL1phaseCalibDevice.cxx:20: Wrong include format for external header FairLogger.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/src/PHOSL1phaseCalibrator.cxx`

```text
Detectors/PHOS/calib/src/PHOSL1phaseCalibrator.cxx:21: Wrong include format for external header FairLogger.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/src/PHOSRunbyrunCalibrator.cxx`

```text
Detectors/PHOS/calib/src/PHOSRunbyrunCalibrator.cxx:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/PHOS/calib/src/PHOSRunbyrunCalibrator.cxx:20: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/src/PHOSTurnonCalibDevice.cxx`

```text
Detectors/PHOS/calib/src/PHOSTurnonCalibDevice.cxx:20: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/PHOS/calib/src/PHOSTurnonCalibDevice.cxx:21: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/PHOS/calib/src/PHOSTurnonCalibDevice.cxx:22: Wrong include format for external header TGraphAsymmErrors.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/src/PHOSTurnonCalibrator.cxx`

```text
Detectors/PHOS/calib/src/PHOSTurnonCalibrator.cxx:21: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/PHOS/calib/src/PHOSTurnonCalibrator.cxx:22: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/PHOS/calib/src/PHOSTurnonCalibrator.cxx:23: Wrong include format for external header TGraphAsymmErrors.h [wrong-format-external]
```

#### `Detectors/PHOS/calib/src/recalibrator.cxx`

```text
Detectors/PHOS/calib/src/recalibrator.cxx:25: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/PHOS/calib/src/recalibrator.cxx:26: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/PHOS/calib/src/recalibrator.cxx:27: Wrong include format for external header TH2F.h [wrong-format-external]
```

#### `Detectors/PHOS/reconstruction/include/PHOSReconstruction/CaloRawFitter.h`

```text
Detectors/PHOS/reconstruction/include/PHOSReconstruction/CaloRawFitter.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/PHOS/reconstruction/include/PHOSReconstruction/RawPayload.h`

```text
Detectors/PHOS/reconstruction/include/PHOSReconstruction/RawPayload.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/PHOS/reconstruction/src/AltroDecoder.cxx`

```text
Detectors/PHOS/reconstruction/src/AltroDecoder.cxx:14: Wrong include format for external header InfoLogger/InfoLogger.hxx [wrong-format-external]
```

#### `Detectors/PHOS/reconstruction/src/Clusterer.cxx`

```text
Detectors/PHOS/reconstruction/src/Clusterer.cxx:15: Wrong include format for external header TDecompBK.h [wrong-format-external]
```

#### `Detectors/PHOS/simulation/include/PHOSSimulation/Detector.h`

```text
Detectors/PHOS/simulation/include/PHOSSimulation/Detector.h:18: Wrong include format for external header RStringView.h [wrong-format-external]
Detectors/PHOS/simulation/include/PHOSSimulation/Detector.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/PHOS/simulation/include/PHOSSimulation/RawWriter.h`

```text
Detectors/PHOS/simulation/include/PHOSSimulation/RawWriter.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/PHOS/simulation/src/Detector.cxx`

```text
Detectors/PHOS/simulation/src/Detector.cxx:16: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/PHOS/simulation/src/Detector.cxx:17: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/PHOS/simulation/src/Detector.cxx:18: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/PHOS/simulation/src/Detector.cxx:19: Wrong include format for external header TGeoPhysicalNode.h [wrong-format-external]
Detectors/PHOS/simulation/src/Detector.cxx:21: Wrong include format for external header FairGeoNode.h [wrong-format-external]
Detectors/PHOS/simulation/src/Detector.cxx:22: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/PHOS/simulation/src/Detector.cxx:23: Wrong include format for external header FairVolume.h [wrong-format-external]
```

#### `Detectors/PHOS/simulation/src/GeometryParams.cxx`

```text
Detectors/PHOS/simulation/src/GeometryParams.cxx:13: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/PHOS/testsimulation/PutPhosInTop.C`

```text
Detectors/PHOS/testsimulation/PutPhosInTop.C:2: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/PHOS/testsimulation/PutPhosInTop.C:3: Wrong include format for external header TString.h [wrong-format-external]
Detectors/PHOS/testsimulation/PutPhosInTop.C:4: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/PHOS/testsimulation/PutPhosInTop.C:8: Wrong include format for external header FairRunSim.h [wrong-format-external]
```

#### `Detectors/PHOS/testsimulation/drawPHOSgeometry.C`

```text
Detectors/PHOS/testsimulation/drawPHOSgeometry.C:4: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/PHOS/testsimulation/drawPHOSgeometry.C:7: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/PHOS/testsimulation/drawPHOSgeometry.C:8: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/PHOS/testsimulation/drawPHOSgeometry.C:9: Wrong include format for external header TString.h [wrong-format-external]
Detectors/PHOS/testsimulation/drawPHOSgeometry.C:10: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/PHOS/testsimulation/plot_dig_phos.C`

```text
Detectors/PHOS/testsimulation/plot_dig_phos.C:18: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/PHOS/testsimulation/plot_dig_phos.C:19: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/PHOS/testsimulation/plot_dig_phos.C:20: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/PHOS/testsimulation/plot_dig_phos.C:21: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/PHOS/testsimulation/plot_dig_phos.C:22: Wrong include format for external header TH2.h [wrong-format-external]
```

#### `Detectors/PHOS/testsimulation/plot_hit_phos.C`

```text
Detectors/PHOS/testsimulation/plot_hit_phos.C:7: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/PHOS/testsimulation/plot_hit_phos.C:8: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/PHOS/testsimulation/plot_hit_phos.C:9: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/PHOS/testsimulation/plot_hit_phos.C:10: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/PHOS/testsimulation/plot_hit_phos.C:11: Wrong include format for external header TH2.h [wrong-format-external]
```

#### `Detectors/PHOS/workflow/include/PHOSWorkflow/CellReaderSpec.h`

```text
Detectors/PHOS/workflow/include/PHOSWorkflow/CellReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/PHOS/workflow/include/PHOSWorkflow/CellReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/PHOS/workflow/include/PHOSWorkflow/DigitReaderSpec.h`

```text
Detectors/PHOS/workflow/include/PHOSWorkflow/DigitReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/PHOS/workflow/include/PHOSWorkflow/DigitReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/Passive/include/DetectorsPassive/Cave.h`

```text
Detectors/Passive/include/DetectorsPassive/Cave.h:28: Wrong include format for external header FairDetector.h [wrong-format-external]
Detectors/Passive/include/DetectorsPassive/Cave.h:29: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Passive/include/DetectorsPassive/Compensator.h`

```text
Detectors/Passive/include/DetectorsPassive/Compensator.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Passive/include/DetectorsPassive/Dipole.h`

```text
Detectors/Passive/include/DetectorsPassive/Dipole.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Passive/include/DetectorsPassive/ExternalModule.h`

```text
Detectors/Passive/include/DetectorsPassive/ExternalModule.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Passive/include/DetectorsPassive/Hall.h`

```text
Detectors/Passive/include/DetectorsPassive/Hall.h:15: Wrong include format for external header FairModule.h [wrong-format-external]
```

#### `Detectors/Passive/include/DetectorsPassive/Magnet.h`

```text
Detectors/Passive/include/DetectorsPassive/Magnet.h:29: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Passive/include/DetectorsPassive/PassiveBase.h`

```text
Detectors/Passive/include/DetectorsPassive/PassiveBase.h:15: Wrong include format for external header FairModule.h [wrong-format-external]
```

#### `Detectors/Passive/include/DetectorsPassive/PassiveContFact.h`

```text
Detectors/Passive/include/DetectorsPassive/PassiveContFact.h:28: Wrong include format for external header FairContFact.h [wrong-format-external]
Detectors/Passive/include/DetectorsPassive/PassiveContFact.h:29: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Passive/include/DetectorsPassive/Pipe.h`

```text
Detectors/Passive/include/DetectorsPassive/Pipe.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Passive/include/DetectorsPassive/PipeRun4.h`

```text
Detectors/Passive/include/DetectorsPassive/PipeRun4.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Passive/macro/PutFrameInTop.C`

```text
Detectors/Passive/macro/PutFrameInTop.C:2: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Passive/macro/PutFrameInTop.C:3: Wrong include format for external header TString.h [wrong-format-external]
Detectors/Passive/macro/PutFrameInTop.C:4: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/Passive/macro/PutFrameInTop.C:6: Wrong include format for external header FairRunSim.h [wrong-format-external]
```

#### `Detectors/Passive/src/Absorber.cxx`

```text
Detectors/Passive/src/Absorber.cxx:16: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Passive/src/Absorber.cxx:17: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Passive/src/Absorber.cxx:18: Wrong include format for project header DetectorsPassive/Absorber.h [wrong-format-local]
```

#### `Detectors/Passive/src/Cave.cxx`

```text
Detectors/Passive/src/Cave.cxx:31: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Passive/src/Cave.cxx:32: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Passive/src/Cave.cxx:33: Wrong include format for external header TGeoPgon.h [wrong-format-external]
Detectors/Passive/src/Cave.cxx:34: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/Passive/src/Cave.cxx:35: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
```

#### `Detectors/Passive/src/Compensator.cxx`

```text
Detectors/Passive/src/Compensator.cxx:12: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Passive/src/Compensator.cxx:13: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Passive/src/Compensator.cxx:14: Wrong include format for project header DetectorsPassive/Compensator.h [wrong-format-local]
Detectors/Passive/src/Compensator.cxx:15: Wrong include format for project header DetectorsPassive/HallSimParam.h [wrong-format-local]
```

#### `Detectors/Passive/src/Dipole.cxx`

```text
Detectors/Passive/src/Dipole.cxx:12: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Passive/src/Dipole.cxx:13: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Passive/src/Dipole.cxx:14: Wrong include format for project header DetectorsPassive/Dipole.h [wrong-format-local]
```

#### `Detectors/Passive/src/ExternalModule.cxx`

```text
Detectors/Passive/src/ExternalModule.cxx:14: Wrong include format for project header DetectorsPassive/ExternalModule.h [wrong-format-local]
Detectors/Passive/src/ExternalModule.cxx:15: Wrong include format for project header CADSupport/CADGeometryUtils.h [wrong-format-local]
Detectors/Passive/src/ExternalModule.cxx:17: Wrong include format for project header CommonUtils/FileSystemUtils.h [wrong-format-local]
```

#### `Detectors/Passive/src/Hall.cxx`

```text
Detectors/Passive/src/Hall.cxx:12: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Passive/src/Hall.cxx:13: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Passive/src/Hall.cxx:14: Wrong include format for project header DetectorsPassive/Hall.h [wrong-format-local]
Detectors/Passive/src/Hall.cxx:24: Wrong include format for project header DetectorsPassive/HallSimParam.h [wrong-format-local]
```

#### `Detectors/Passive/src/Magnet.cxx`

```text
Detectors/Passive/src/Magnet.cxx:24: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Passive/src/Magnet.cxx:25: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Passive/src/Magnet.cxx:26: Wrong include format for project header DetectorsPassive/Magnet.h [wrong-format-local]
```

#### `Detectors/Passive/src/PassiveContFact.cxx`

```text
Detectors/Passive/src/PassiveContFact.cxx:36: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Detectors/Passive/src/PassiveContFact.cxx:37: Wrong include format for external header TList.h [wrong-format-external]
Detectors/Passive/src/PassiveContFact.cxx:38: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/Passive/src/Pipe.cxx`

```text
Detectors/Passive/src/Pipe.cxx:13: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Passive/src/Pipe.cxx:14: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Passive/src/Pipe.cxx:22: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Passive/src/Pipe.cxx:23: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/Passive/src/Pipe.cxx:24: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/Passive/src/Pipe.cxx:25: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/Passive/src/PipeRun4.cxx`

```text
Detectors/Passive/src/PipeRun4.cxx:13: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Passive/src/PipeRun4.cxx:14: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Passive/src/PipeRun4.cxx:22: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Passive/src/PipeRun4.cxx:23: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/Passive/src/PipeRun4.cxx:24: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/Passive/src/PipeRun4.cxx:25: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/Passive/src/Shil.cxx`

```text
Detectors/Passive/src/Shil.cxx:12: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Passive/src/Shil.cxx:13: Wrong include format for project header DetectorsPassive/Shil.h [wrong-format-local]
Detectors/Passive/src/Shil.cxx:14: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
```

#### `Detectors/Raw/TFReaderDD/include/TFReaderDD/SubTimeFrameFile.h`

```text
Detectors/Raw/TFReaderDD/include/TFReaderDD/SubTimeFrameFile.h:23: Wrong include format for project header Headers/DataHeader.h [wrong-format-local]
```

#### `Detectors/Raw/TFReaderDD/include/TFReaderDD/SubTimeFrameFileReader.h`

```text
Detectors/Raw/TFReaderDD/include/TFReaderDD/SubTimeFrameFileReader.h:18: Wrong include format for project header Headers/DataHeader.h [wrong-format-local]
Detectors/Raw/TFReaderDD/include/TFReaderDD/SubTimeFrameFileReader.h:19: Wrong include format for project header Headers/STFHeader.h [wrong-format-local]
Detectors/Raw/TFReaderDD/include/TFReaderDD/SubTimeFrameFileReader.h:21: Wrong include format for project header Headers/Stack.h [wrong-format-local]
Detectors/Raw/TFReaderDD/include/TFReaderDD/SubTimeFrameFileReader.h:24: Wrong include format for project header Framework/OutputRoute.h [wrong-format-local]
```

#### `Detectors/Raw/TFReaderDD/src/SubTimeFrameFileReader.cxx`

```text
Detectors/Raw/TFReaderDD/src/SubTimeFrameFileReader.cxx:33: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/Raw/include/DetectorsRaw/RDHUtils.h`

```text
Detectors/Raw/include/DetectorsRaw/RDHUtils.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/Raw/include/DetectorsRaw/RDHUtils.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `Detectors/TOF/base/include/TOFBase/Digit.h`

```text
Detectors/TOF/base/include/TOFBase/Digit.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TOF/base/include/TOFBase/EventTimeMaker.h`

```text
Detectors/TOF/base/include/TOFBase/EventTimeMaker.h:21: Wrong include format for external header TRandom.h [wrong-format-external]
Detectors/TOF/base/include/TOFBase/EventTimeMaker.h:22: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/TOF/base/include/TOFBase/Geo.h`

```text
Detectors/TOF/base/include/TOFBase/Geo.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TOF/base/include/TOFBase/Strip.h`

```text
Detectors/TOF/base/include/TOFBase/Strip.h:20: Wrong include format for project header TOFBase/Digit.h [wrong-format-local]
```

#### `Detectors/TOF/base/include/TOFBase/Utils.h`

```text
Detectors/TOF/base/include/TOFBase/Utils.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TOF/base/src/EventTimeMaker.cxx`

```text
Detectors/TOF/base/src/EventTimeMaker.cxx:20: Wrong include format for external header TRandom.h [wrong-format-external]
Detectors/TOF/base/src/EventTimeMaker.cxx:21: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/TOF/base/src/Geo.cxx`

```text
Detectors/TOF/base/src/Geo.cxx:13: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/TOF/base/src/Geo.cxx:14: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/TOF/base/src/WindowFiller.cxx`

```text
Detectors/TOF/base/src/WindowFiller.cxx:14: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TOF/base/src/WindowFiller.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/base/src/WindowFiller.cxx:16: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TOF/base/src/WindowFiller.cxx:17: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TOF/base/src/WindowFiller.cxx:18: Wrong include format for external header TLeaf.h [wrong-format-external]
Detectors/TOF/base/src/WindowFiller.cxx:19: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TOF/base/src/WindowFiller.cxx:20: Wrong include format for external header TProfile2D.h [wrong-format-external]
Detectors/TOF/base/src/WindowFiller.cxx:21: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/TOF/calibration/include/TOFCalibration/CalibTOF.h`

```text
Detectors/TOF/calibration/include/TOFCalibration/CalibTOF.h:28: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TOF/calibration/include/TOFCalibration/CalibTOF.h:29: Wrong include format for external header TH1D.h [wrong-format-external]
Detectors/TOF/calibration/include/TOFCalibration/CalibTOF.h:30: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TOF/calibration/include/TOFCalibration/CalibTOF.h:31: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/TOF/calibration/include/TOFCalibration/CalibTOF.h:32: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/calibration/include/TOFCalibration/CalibTOF.h:33: Wrong include format for external header TGraphErrors.h [wrong-format-external]
```

#### `Detectors/TOF/calibration/include/TOFCalibration/LHCClockCalibrator.h`

```text
Detectors/TOF/calibration/include/TOFCalibration/LHCClockCalibrator.h:28: Wrong include format for external header TH2F.h [wrong-format-external]
```

#### `Detectors/TOF/calibration/include/TOFCalibration/TOFChannelCalibrator.h`

```text
Detectors/TOF/calibration/include/TOFCalibration/TOFChannelCalibrator.h:27: Wrong include format for external header TGraphErrors.h [wrong-format-external]
Detectors/TOF/calibration/include/TOFCalibration/TOFChannelCalibrator.h:28: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/TOF/calibration/include/TOFCalibration/TOFChannelCalibrator.h:30: Wrong include format for external header TLinearFitter.h [wrong-format-external]
Detectors/TOF/calibration/include/TOFCalibration/TOFChannelCalibrator.h:31: Wrong include format for external header Fit/Fitter.h [wrong-format-external]
Detectors/TOF/calibration/include/TOFCalibration/TOFChannelCalibrator.h:44: Wrong include format for external header TProfile.h [wrong-format-external]
Detectors/TOF/calibration/include/TOFCalibration/TOFChannelCalibrator.h:45: Wrong include format for external header TH2F.h [wrong-format-external]
```

#### `Detectors/TOF/calibration/include/TOFCalibration/TOFFEElightConfig.h`

```text
Detectors/TOF/calibration/include/TOFCalibration/TOFFEElightConfig.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TOF/calibration/include/TOFCalibration/TOFFEElightReader.h`

```text
Detectors/TOF/calibration/include/TOFCalibration/TOFFEElightReader.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TOF/calibration/macros/makeTOFCCDBEntryForDCS.C`

```text
Detectors/TOF/calibration/macros/makeTOFCCDBEntryForDCS.C:14: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/calibration/src/CalibTOF.cxx`

```text
Detectors/TOF/calibration/src/CalibTOF.cxx:25: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TOF/calibration/src/CalibTOF.cxx:26: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/TOF/calibration/src/TOFChannelCalibrator.cxx`

```text
Detectors/TOF/calibration/src/TOFChannelCalibrator.cxx:18: Wrong include format for external header Fit/Fitter.h [wrong-format-external]
Detectors/TOF/calibration/src/TOFChannelCalibrator.cxx:19: Wrong include format for external header Fit/BinData.h [wrong-format-external]
Detectors/TOF/calibration/src/TOFChannelCalibrator.cxx:20: Wrong include format for external header Math/WrappedMultiTF1.h [wrong-format-external]
```

#### `Detectors/TOF/calibration/src/TOFDCSProcessor.cxx`

```text
Detectors/TOF/calibration/src/TOFDCSProcessor.cxx:12: Wrong include format for project header TOFCalibration/TOFDCSProcessor.h [wrong-format-local]
Detectors/TOF/calibration/src/TOFDCSProcessor.cxx:14: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TOF/calibration/src/TOFFEElightConfig.cxx`

```text
Detectors/TOF/calibration/src/TOFFEElightConfig.cxx:12: Wrong include format for project header TOFCalibration/TOFFEElightConfig.h [wrong-format-local]
```

#### `Detectors/TOF/calibration/src/TOFFEElightReader.cxx`

```text
Detectors/TOF/calibration/src/TOFFEElightReader.cxx:12: Wrong include format for project header TOFCalibration/TOFFEElightReader.h [wrong-format-local]
```

#### `Detectors/TOF/calibration/testWorkflow/TOFChannelCalibratorSpec.h`

```text
Detectors/TOF/calibration/testWorkflow/TOFChannelCalibratorSpec.h:32: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C`

```text
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:1: Incomplete absolute path CalibTimeSlewingParamTOF.h to DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibTimeSlewingParamTOF.h [incomplete-absolute-path]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:2: Wrong include format for external header AliTOFCalibFineSlewing.h [wrong-format-external]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:3: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:4: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:5: Wrong include format for external header AliCDBEntry.h [wrong-format-external]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:6: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:7: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:8: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:9: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:10: Wrong include format for external header AliTOFChannelOffline.h [wrong-format-external]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:11: Wrong include format for external header TH1C.h [wrong-format-external]
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:12: Wrong include format for external header AliTOFGeometry.h [wrong-format-external]
```

#### `Detectors/TOF/prototyping/checkDRMobj_tof.C`

```text
Detectors/TOF/prototyping/checkDRMobj_tof.C:13: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/prototyping/checkDRMobj_tof.C:14: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TOF/prototyping/checkDRMobj_tof.C:15: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/TOF/prototyping/checkRotation.C`

```text
Detectors/TOF/prototyping/checkRotation.C:2: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/prototyping/checkTS.C`

```text
Detectors/TOF/prototyping/checkTS.C:1: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/prototyping/checkTS.C:2: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TOF/prototyping/checkTS.C:3: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/TOF/prototyping/checkTS.C:4: Wrong include format for external header TProfile.h [wrong-format-external]
```

#### `Detectors/TOF/prototyping/convertTreeTo02object.C`

```text
Detectors/TOF/prototyping/convertTreeTo02object.C:2: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/prototyping/convertTreeTo02object.C:3: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TOF/prototyping/convertTreeTo02object.C:4: Wrong include format for external header TLeaf.h [wrong-format-external]
```

#### `Detectors/TOF/prototyping/drawTOFgeometry.C`

```text
Detectors/TOF/prototyping/drawTOFgeometry.C:15: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/TOF/prototyping/drawTOFgeometry.C:17: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/TOF/prototyping/drawTOFgeometry.C:19: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TOF/prototyping/drawTOFgeometry.C:20: Wrong include format for external header TString.h [wrong-format-external]
Detectors/TOF/prototyping/drawTOFgeometry.C:21: Wrong include format for external header TString.h [wrong-format-external]
Detectors/TOF/prototyping/drawTOFgeometry.C:22: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/TOF/prototyping/findLabels.C`

```text
Detectors/TOF/prototyping/findLabels.C:2: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/prototyping/findLabels.C:3: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TOF/prototyping/findTOFclusterFromLabel.C`

```text
Detectors/TOF/prototyping/findTOFclusterFromLabel.C:13: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/prototyping/findTOFclusterFromLabel.C:14: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TOF/prototyping/makeDRMobj_tof.C`

```text
Detectors/TOF/prototyping/makeDRMobj_tof.C:13: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/prototyping/makeDRMobj_tof.C:14: Wrong include format for external header TH2F.h [wrong-format-external]
```

#### `Detectors/TOF/prototyping/testCCDB.C`

```text
Detectors/TOF/prototyping/testCCDB.C:4: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TOF/prototyping/testCCDB.C:5: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/reconstruction/include/TOFReconstruction/ClustererTask.h`

```text
Detectors/TOF/reconstruction/include/TOFReconstruction/ClustererTask.h:18: Wrong include format for external header FairTask.h [wrong-format-external]
```

#### `Detectors/TOF/reconstruction/src/ClustererTask.cxx`

```text
Detectors/TOF/reconstruction/src/ClustererTask.cxx:22: Wrong include format for external header FairRootManager.h [wrong-format-external]
```

#### `Detectors/TOF/reconstruction/src/Decoder.cxx`

```text
Detectors/TOF/reconstruction/src/Decoder.cxx:17: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/TOF/reconstruction/src/Encoder.cxx`

```text
Detectors/TOF/reconstruction/src/Encoder.cxx:19: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/TOF/simulation/src/Detector.cxx`

```text
Detectors/TOF/simulation/src/Detector.cxx:12: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/TOF/simulation/src/Detector.cxx:13: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/TOF/simulation/src/Detector.cxx:14: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/TOF/simulation/src/Detector.cxx:15: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/TOF/simulation/src/Detector.cxx:16: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/TOF/simulation/src/Detector.cxx:17: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TOF/simulation/src/Detector.cxx:18: Wrong include format for external header TString.h [wrong-format-external]
Detectors/TOF/simulation/src/Detector.cxx:21: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/TOF/simulation/src/Detector.cxx:22: Wrong include format for external header FairRootManager.h [wrong-format-external]
```

#### `Detectors/TOF/simulation/src/Digitizer.cxx`

```text
Detectors/TOF/simulation/src/Digitizer.cxx:17: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TOF/simulation/src/Digitizer.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/simulation/src/Digitizer.cxx:19: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TOF/simulation/src/Digitizer.cxx:20: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TOF/simulation/src/Digitizer.cxx:21: Wrong include format for external header TLeaf.h [wrong-format-external]
Detectors/TOF/simulation/src/Digitizer.cxx:22: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TOF/simulation/src/Digitizer.cxx:23: Wrong include format for external header TProfile2D.h [wrong-format-external]
Detectors/TOF/simulation/src/Digitizer.cxx:24: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedAnalysisTask.h`

```text
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedAnalysisTask.h:23: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedAnalysisTask.h:24: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedAnalysisTask.h:25: Wrong include format for external header TGlobal.h [wrong-format-external]
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedAnalysisTask.h:26: Wrong include format for external header TFunction.h [wrong-format-external]
```

#### `Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedDecodingTask.h`

```text
Detectors/TOF/workflow/include/TOFWorkflowUtils/CompressedDecodingTask.h:26: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/TOF/workflow/src/CompressedInspectorTask.cxx`

```text
Detectors/TOF/workflow/src/CompressedInspectorTask.cxx:24: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/workflow/src/CompressedInspectorTask.cxx:25: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TOF/workflow/src/CompressedInspectorTask.cxx:26: Wrong include format for external header TH2F.h [wrong-format-external]
```

#### `Detectors/TOF/workflow/src/TOFClusterizerSpec.cxx`

```text
Detectors/TOF/workflow/src/TOFClusterizerSpec.cxx:30: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/TOF/workflow/src/TOFClusterizerSpec.cxx:37: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/TOF/workflow/src/make-parameter-collection.cxx`

```text
Detectors/TOF/workflow/src/make-parameter-collection.cxx:19: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/TOF/workflow/src/make-parameter-collection.cxx:20: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TOF/workflow/src/make-parameter-collection.cxx:21: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TOF/workflow/src/make-parameter-collection.cxx:23: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/CalibClusReaderSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/CalibClusReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/workflowIO/include/TOFWorkflowIO/CalibClusReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/CalibInfoReaderSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/CalibInfoReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/ClusterReaderSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/ClusterReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/workflowIO/include/TOFWorkflowIO/ClusterReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/DigitReaderSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/DigitReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFMatchedReaderSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFMatchedReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFMatchedReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFRawWriterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFRawWriterSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/src/CalibInfoReaderSpec.cxx`

```text
Detectors/TOF/workflowIO/src/CalibInfoReaderSpec.cxx:17: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/TOF/workflowIO/src/CalibInfoReaderSpec.cxx:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/src/DigitReaderSpec.cxx`

```text
Detectors/TOF/workflowIO/src/DigitReaderSpec.cxx:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/src/TOFCalibWriterSpec.cxx`

```text
Detectors/TOF/workflowIO/src/TOFCalibWriterSpec.cxx:19: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Detectors/TOF/workflowIO/src/TOFCalibWriterSpec.cxx:20: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
Detectors/TOF/workflowIO/src/TOFCalibWriterSpec.cxx:21: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TOF/workflowIO/src/TOFCalibWriterSpec.cxx:22: Wrong include format for external header TBranch.h [wrong-format-external]
Detectors/TOF/workflowIO/src/TOFCalibWriterSpec.cxx:23: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/src/TOFIntegrateClusterReaderSpec.cxx`

```text
Detectors/TOF/workflowIO/src/TOFIntegrateClusterReaderSpec.cxx:24: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/TOF/workflowIO/src/TOFIntegrateClusterReaderSpec.cxx:25: Wrong include format for external header TGrid.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/src/TOFMatchableWriterSpec.cxx`

```text
Detectors/TOF/workflowIO/src/TOFMatchableWriterSpec.cxx:19: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TOF/workflowIO/src/TOFMatchableWriterSpec.cxx:20: Wrong include format for external header TBranch.h [wrong-format-external]
Detectors/TOF/workflowIO/src/TOFMatchableWriterSpec.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/src/TOFMatchedReaderSpec.cxx`

```text
Detectors/TOF/workflowIO/src/TOFMatchedReaderSpec.cxx:16: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TOF/workflowIO/src/TOFMatchedReaderSpec.cxx:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TOF/workflowIO/src/TOFMatchedWriterSpec.cxx`

```text
Detectors/TOF/workflowIO/src/TOFMatchedWriterSpec.cxx:19: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Detectors/TOF/workflowIO/src/TOFMatchedWriterSpec.cxx:20: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
```

#### `Detectors/TPC/base/include/TPCBase/CRUCalibHelpers.h`

```text
Detectors/TPC/base/include/TPCBase/CRUCalibHelpers.h:26: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TPC/base/include/TPCBase/CRUCalibHelpers.h:27: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/base/include/TPCBase/CalDet.h`

```text
Detectors/TPC/base/include/TPCBase/CalDet.h:28: Wrong include format for project header Framework/Logger.h [wrong-format-local]
Detectors/TPC/base/include/TPCBase/CalDet.h:30: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/base/include/TPCBase/ContainerFactory.h`

```text
Detectors/TPC/base/include/TPCBase/ContainerFactory.h:15: Wrong include format for external header FairContFact.h [wrong-format-external]
Detectors/TPC/base/include/TPCBase/ContainerFactory.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/base/include/TPCBase/FEEConfig.h`

```text
Detectors/TPC/base/include/TPCBase/FEEConfig.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/base/include/TPCBase/PadPos.h`

```text
Detectors/TPC/base/include/TPCBase/PadPos.h:28: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/TPC/base/include/TPCBase/ParameterDetector.h`

```text
Detectors/TPC/base/include/TPCBase/ParameterDetector.h:21: Incomplete absolute path GPUCommonConfigurableParam.h to GPU/Common/GPUCommonConfigurableParam.h [incomplete-absolute-path]
```

#### `Detectors/TPC/base/include/TPCBase/ParameterElectronics.h`

```text
Detectors/TPC/base/include/TPCBase/ParameterElectronics.h:21: Incomplete absolute path GPUCommonConfigurableParam.h to GPU/Common/GPUCommonConfigurableParam.h [incomplete-absolute-path]
```

#### `Detectors/TPC/base/include/TPCBase/ParameterGas.h`

```text
Detectors/TPC/base/include/TPCBase/ParameterGas.h:20: Incomplete absolute path GPUCommonConfigurableParam.h to GPU/Common/GPUCommonConfigurableParam.h [incomplete-absolute-path]
```

#### `Detectors/TPC/base/src/CRUCalibHelpers.cxx`

```text
Detectors/TPC/base/src/CRUCalibHelpers.cxx:18: Wrong include format for external header TROOT.h [wrong-format-external]
```

#### `Detectors/TPC/base/src/CommonModeCorrection.cxx`

```text
Detectors/TPC/base/src/CommonModeCorrection.cxx:24: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/TPC/base/src/CommonModeCorrection.cxx:25: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TPC/base/src/CommonModeCorrection.cxx:26: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/base/src/ContainerFactory.cxx`

```text
Detectors/TPC/base/src/ContainerFactory.cxx:13: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
```

#### `Detectors/TPC/base/src/FEEConfig.cxx`

```text
Detectors/TPC/base/src/FEEConfig.cxx:19: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/TPC/base/src/Mapper.cxx`

```text
Detectors/TPC/base/src/Mapper.cxx:20: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `Detectors/TPC/base/src/Utils.cxx`

```text
Detectors/TPC/base/src/Utils.cxx:20: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/base/src/Utils.cxx:21: Wrong include format for external header TObject.h [wrong-format-external]
Detectors/TPC/base/src/Utils.cxx:22: Wrong include format for external header TClass.h [wrong-format-external]
Detectors/TPC/base/src/Utils.cxx:23: Wrong include format for external header TKey.h [wrong-format-external]
Detectors/TPC/base/src/Utils.cxx:24: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TPC/base/src/Utils.cxx:25: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/base/src/Utils.cxx:26: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/TPC/base/src/Utils.cxx:27: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/base/src/Utils.cxx:28: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/TPC/base/src/Utils.cxx:29: Wrong include format for external header TGrid.h [wrong-format-external]
```

#### `Detectors/TPC/base/test/testTPCCDBInterface.cxx`

```text
Detectors/TPC/base/test/testTPCCDBInterface.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/base/test/testTPCParameters.cxx`

```text
Detectors/TPC/base/test/testTPCParameters.cxx:24: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
Detectors/TPC/base/test/testTPCParameters.cxx:25: Wrong include format for project header CommonUtils/ConfigurableParamHelper.h [wrong-format-local]
```

#### `Detectors/TPC/baserecsim/include/TPCBaseRecSim/DeadChannelMapCreator.h`

```text
Detectors/TPC/baserecsim/include/TPCBaseRecSim/DeadChannelMapCreator.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/baserecsim/src/CDBInterface.cxx`

```text
Detectors/TPC/baserecsim/src/CDBInterface.cxx:26: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/baserecsim/src/CDBInterface.cxx:27: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/TPC/baserecsim/src/Painter.cxx`

```text
Detectors/TPC/baserecsim/src/Painter.cxx:18: Wrong include format for external header TAxis.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:19: Wrong include format for external header TMultiGraph.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:20: Wrong include format for external header TGraphErrors.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:21: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:22: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:23: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:24: Wrong include format for external header TH3.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:25: Wrong include format for external header TH2Poly.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:26: Wrong include format for external header TProfile2D.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:27: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:28: Wrong include format for external header TLine.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:29: Wrong include format for external header TLatex.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:30: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:31: Wrong include format for external header TPaveText.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:32: Wrong include format for external header TPaletteAxis.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:33: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TPC/baserecsim/src/Painter.cxx:34: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/TPC/baserecsim/src/TPCFlagsMemberCustomStreamer.cxx`

```text
Detectors/TPC/baserecsim/src/TPCFlagsMemberCustomStreamer.cxx:15: Wrong include format for project header DataFormatsTPC/Defs.h [wrong-format-local]
```

#### `Detectors/TPC/baserecsim/test/testTPCCalDet.cxx`

```text
Detectors/TPC/baserecsim/test/testTPCCalDet.cxx:22: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TPC/baserecsim/test/testTPCCalDet.cxx:26: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/SpacePoints/include/SpacePoints/ResidualAggregator.h`

```text
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/ResidualAggregator.h:30: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/ResidualAggregator.h:31: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackInterpolation.h`

```text
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackInterpolation.h:44: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackResiduals.h`

```text
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackResiduals.h:32: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackResiduals.h:33: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/SpacePoints/macro/SmoothingExtrapolate.C`

```text
Detectors/TPC/calibration/SpacePoints/macro/SmoothingExtrapolate.C:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/SmoothingExtrapolate.C:18: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/SmoothingExtrapolate.C:19: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/SmoothingExtrapolate.C:20: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/SmoothingExtrapolate.C:21: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/SmoothingExtrapolate.C:22: Wrong include format for external header TProfile.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/SmoothingExtrapolate.C:23: Wrong include format for external header Math/MinimizerOptions.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/SmoothingExtrapolate.C:33: Wrong include format for external header TPCBase/CDBTypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/SpacePoints/macro/staticMapCreatorCPM.C`

```text
Detectors/TPC/calibration/SpacePoints/macro/staticMapCreatorCPM.C:16: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/staticMapCreatorCPM.C:36: Wrong include format for external header TTreePerfStats.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/staticMapCreatorCPM.C:68: Wrong include format for external header TROOT.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C`

```text
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:16: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:17: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:18: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:19: Wrong include format for external header THStack.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:20: Wrong include format for external header TLegend.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:21: Wrong include format for external header TProfile.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:22: Wrong include format for external header TProfile2D.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:23: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:24: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:25: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:26: Wrong include format for external header TLatex.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/macro/voxResQA.C:27: Wrong include format for external header TPaletteAxis.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/SpacePoints/src/TrackInterpolation.cxx`

```text
Detectors/TPC/calibration/SpacePoints/src/TrackInterpolation.cxx:32: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/src/TrackInterpolation.cxx:36: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
Detectors/TPC/calibration/SpacePoints/src/TrackInterpolation.cxx:37: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
Detectors/TPC/calibration/SpacePoints/src/TrackInterpolation.cxx:38: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
Detectors/TPC/calibration/SpacePoints/src/TrackInterpolation.cxx:39: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
Detectors/TPC/calibration/SpacePoints/src/TrackInterpolation.cxx:40: Wrong include format for external header GPUParam.inc [wrong-format-external]
```

#### `Detectors/TPC/calibration/SpacePoints/src/TrackResiduals.cxx`

```text
Detectors/TPC/calibration/SpacePoints/src/TrackResiduals.cxx:24: Wrong include format for external header TMatrixDSym.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/src/TrackResiduals.cxx:25: Wrong include format for external header TDecompChol.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/src/TrackResiduals.cxx:26: Wrong include format for external header TVectorD.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/src/TrackResiduals.cxx:33: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/TPC/calibration/SpacePoints/src/TrackResiduals.cxx:34: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CMVContainer.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CMVContainer.h:24: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CMVHelper.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CMVHelper.h:21: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/include/TPCCalibration/CMVHelper.h:22: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CalculatedEdx.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CalculatedEdx.h:23: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
Detectors/TPC/calibration/include/TPCCalibration/CalculatedEdx.h:24: Incomplete absolute path CalibdEdxContainer.h to GPU/GPUTracking/DataTypes/CalibdEdxContainer.h [incomplete-absolute-path]
Detectors/TPC/calibration/include/TPCCalibration/CalculatedEdx.h:27: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CalibPadGainTracks.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CalibPadGainTracks.h:24: Incomplete absolute path CalibdEdxTrackTopologyPol.h to GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CalibPedestal.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CalibPedestal.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CalibPulser.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CalibPulser.h:22: Wrong include format for external header TH2S.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CalibRawBase.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CalibRawBase.h:24: Wrong include format for external header TString.h [wrong-format-external]
Detectors/TPC/calibration/include/TPCCalibration/CalibRawBase.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TPC/calibration/include/TPCCalibration/CalibRawBase.h:26: Wrong include format for external header TChain.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CalibdEdx.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CalibdEdx.h:34: Wrong include format for external header THn.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CorrectdEdxDistortions.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CorrectdEdxDistortions.h:20: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CorrectionMapsLoader.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CorrectionMapsLoader.h:20: Incomplete absolute path CorrectionMapsHelper.h to GPU/TPCFastTransformation/CorrectionMapsHelper.h [incomplete-absolute-path]
Detectors/TPC/calibration/include/TPCCalibration/CorrectionMapsLoader.h:21: Incomplete absolute path CorrectionMapsTypes.h to GPU/TPCFastTransformation/CorrectionMapsTypes.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/CorrectionMapsOptions.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/CorrectionMapsOptions.h:23: Incomplete absolute path CorrectionMapsTypes.h to GPU/TPCFastTransformation/CorrectionMapsTypes.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/DigitDump.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/DigitDump.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TPC/calibration/include/TPCCalibration/DigitDump.h:25: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/FastHisto.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/FastHisto.h:26: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/IDCAverageGroup.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/IDCAverageGroup.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/IDCCCDBHelper.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/IDCCCDBHelper.h:18: Wrong include format for project header Framework/Logger.h [wrong-format-local]
Detectors/TPC/calibration/include/TPCCalibration/IDCCCDBHelper.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/IDCDrawHelper.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/IDCDrawHelper.h:20: Wrong include format for external header functional [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/IDCFactorization.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/IDCFactorization.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/IDCFourierTransform.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/IDCFourierTransform.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/IDCFourierTransformBase.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/IDCFourierTransformBase.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/IDCGroup.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/IDCGroup.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/IDCGroupHelperRegion.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/IDCGroupHelperRegion.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/IDCGroupHelperSector.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/IDCGroupHelperSector.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/PressureTemperatureHelper.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/PressureTemperatureHelper.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/SACDrawHelper.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/SACDrawHelper.h:20: Wrong include format for external header functional [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/SACFactorization.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/SACFactorization.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/SectorEdgeFluctuations.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/SectorEdgeFluctuations.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/TPCFastSpaceChargeCorrectionHelper.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/TPCFastSpaceChargeCorrectionHelper.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TPC/calibration/include/TPCCalibration/TPCFastSpaceChargeCorrectionHelper.h:26: Incomplete absolute path TPCFastSpaceChargeCorrectionMap.h to GPU/TPCFastTransformation/TPCFastSpaceChargeCorrectionMap.h [incomplete-absolute-path]
Detectors/TPC/calibration/include/TPCCalibration/TPCFastSpaceChargeCorrectionHelper.h:27: Incomplete absolute path TPCFastSpaceChargeCorrection.h to GPU/TPCFastTransformation/TPCFastSpaceChargeCorrection.h [incomplete-absolute-path]
Detectors/TPC/calibration/include/TPCCalibration/TPCFastSpaceChargeCorrectionHelper.h:28: Incomplete absolute path TPCFastTransformGeo.h to GPU/TPCFastTransformation/TPCFastTransformGeo.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/TrackDump.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/TrackDump.h:27: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/include/TPCCalibration/VDriftHelper.h`

```text
Detectors/TPC/calibration/include/TPCCalibration/VDriftHelper.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/macro/comparePedestalsAndNoise.C`

```text
Detectors/TPC/calibration/macro/comparePedestalsAndNoise.C:13: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TPC/calibration/macro/comparePedestalsAndNoise.C:14: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/macro/comparePedestalsAndNoise.C:15: Wrong include format for external header TPCBaseRecSim/CalDet.h [wrong-format-external]
Detectors/TPC/calibration/macro/comparePedestalsAndNoise.C:16: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TPC/calibration/macro/comparePedestalsAndNoise.C:17: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TPC/calibration/macro/comparePedestalsAndNoise.C:18: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/macro/drawCMV.C`

```text
Detectors/TPC/calibration/macro/drawCMV.C:18: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawCMV.C:19: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawCMV.C:20: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawCMV.C:21: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/macro/drawNoiseAndPedestal.C`

```text
Detectors/TPC/calibration/macro/drawNoiseAndPedestal.C:17: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawNoiseAndPedestal.C:18: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawNoiseAndPedestal.C:19: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawNoiseAndPedestal.C:20: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawNoiseAndPedestal.C:25: Wrong include format for external header TPad.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawNoiseAndPedestal.C:26: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawNoiseAndPedestal.C:27: Wrong include format for external header TH1F.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/macro/drawPulser.C`

```text
Detectors/TPC/calibration/macro/drawPulser.C:14: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawPulser.C:15: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawPulser.C:16: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawPulser.C:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawPulser.C:22: Wrong include format for external header TPad.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawPulser.C:23: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawPulser.C:24: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawPulser.C:25: Wrong include format for external header TString.h [wrong-format-external]
Detectors/TPC/calibration/macro/drawPulser.C:26: Wrong include format for external header TStyle.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/macro/dumpDigits.C`

```text
Detectors/TPC/calibration/macro/dumpDigits.C:16: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/macro/mergeNoiseAndPedestal.C`

```text
Detectors/TPC/calibration/macro/mergeNoiseAndPedestal.C:13: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/calibration/macro/mergeNoiseAndPedestal.C:14: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/macro/mergeNoiseAndPedestal.C:16: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/macro/prepareCMFiles.C`

```text
Detectors/TPC/calibration/macro/prepareCMFiles.C:16: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TPC/calibration/macro/prepareCMFiles.C:17: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TPC/calibration/macro/prepareCMFiles.C:18: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/macro/prepareITFiles.C`

```text
Detectors/TPC/calibration/macro/prepareITFiles.C:19: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TPC/calibration/macro/prepareITFiles.C:20: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TPC/calibration/macro/prepareITFiles.C:21: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/macro/preparePedestalFiles.C`

```text
Detectors/TPC/calibration/macro/preparePedestalFiles.C:18: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/macro/preparePedestalFiles.C:19: Wrong include format for external header TROOT.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/macro/runPedestal.C`

```text
Detectors/TPC/calibration/macro/runPedestal.C:16: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/macro/runPedestal.C:17: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/calibration/macro/runPedestal.C:18: Wrong include format for external header TH2.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/macro/runPulser.C`

```text
Detectors/TPC/calibration/macro/runPulser.C:16: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CMVContainer.cxx`

```text
Detectors/TPC/calibration/src/CMVContainer.cxx:22: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CMVHelper.cxx`

```text
Detectors/TPC/calibration/src/CMVHelper.cxx:21: Wrong include format for external header TParameter.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CalculatedEdx.cxx`

```text
Detectors/TPC/calibration/src/CalculatedEdx.cxx:26: Incomplete absolute path CalibdEdxTrackTopologyPol.h to GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.h [incomplete-absolute-path]
Detectors/TPC/calibration/src/CalculatedEdx.cxx:28: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
Detectors/TPC/calibration/src/CalculatedEdx.cxx:29: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/src/CalibLaserTracks.cxx`

```text
Detectors/TPC/calibration/src/CalibLaserTracks.cxx:21: Wrong include format for external header TLinearFitter.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CalibPadGainTracks.cxx`

```text
Detectors/TPC/calibration/src/CalibPadGainTracks.cxx:22: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
Detectors/TPC/calibration/src/CalibPadGainTracks.cxx:24: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
Detectors/TPC/calibration/src/CalibPadGainTracks.cxx:25: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
Detectors/TPC/calibration/src/CalibPadGainTracks.cxx:31: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CalibPadGainTracksBase.cxx`

```text
Detectors/TPC/calibration/src/CalibPadGainTracksBase.cxx:23: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibPadGainTracksBase.cxx:24: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CalibPedestal.cxx`

```text
Detectors/TPC/calibration/src/CalibPedestal.cxx:17: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibPedestal.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CalibPulser.cxx`

```text
Detectors/TPC/calibration/src/CalibPulser.cxx:19: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibPulser.cxx:20: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CalibRawBase.cxx`

```text
Detectors/TPC/calibration/src/CalibRawBase.cxx:15: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibRawBase.cxx:16: Wrong include format for external header TGrid.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibRawBase.cxx:17: Wrong include format for external header TObjString.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibRawBase.cxx:18: Wrong include format for external header TObjArray.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CalibTreeDump.cxx`

```text
Detectors/TPC/calibration/src/CalibTreeDump.cxx:20: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibTreeDump.cxx:21: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibTreeDump.cxx:22: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CalibdEdx.cxx`

```text
Detectors/TPC/calibration/src/CalibdEdx.cxx:38: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibdEdx.cxx:39: Wrong include format for external header THn.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibdEdx.cxx:40: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/calibration/src/CalibdEdx.cxx:41: Wrong include format for external header TLinearFitter.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/CorrectdEdxDistortions.cxx`

```text
Detectors/TPC/calibration/src/CorrectdEdxDistortions.cxx:18: Incomplete absolute path TPCFastTransform.h to GPU/TPCFastTransformation/TPCFastTransform.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/src/CorrectionMapsLoader.cxx`

```text
Detectors/TPC/calibration/src/CorrectionMapsLoader.cxx:23: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/DigitAdd.cxx`

```text
Detectors/TPC/calibration/src/DigitAdd.cxx:12: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/src/DigitDump.cxx`

```text
Detectors/TPC/calibration/src/DigitDump.cxx:16: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/calibration/src/DigitDump.cxx:17: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/IDCAverageGroup.cxx`

```text
Detectors/TPC/calibration/src/IDCAverageGroup.cxx:22: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCAverageGroup.cxx:23: Wrong include format for external header TKey.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCAverageGroup.cxx:25: Wrong include format for external header TH2Poly.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCAverageGroup.cxx:26: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCAverageGroup.cxx:27: Wrong include format for external header TLatex.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCAverageGroup.cxx:28: Wrong include format for external header TStyle.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/IDCCCDBHelper.cxx`

```text
Detectors/TPC/calibration/src/IDCCCDBHelper.cxx:23: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCCCDBHelper.cxx:24: Wrong include format for external header TLine.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCCCDBHelper.cxx:25: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCCCDBHelper.cxx:26: Wrong include format for external header TH2Poly.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCCCDBHelper.cxx:27: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCCCDBHelper.cxx:28: Wrong include format for external header TText.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCCCDBHelper.cxx:32: Wrong include format for external header TProfile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/IDCDrawHelper.cxx`

```text
Detectors/TPC/calibration/src/IDCDrawHelper.cxx:15: Wrong include format for external header TH2Poly.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCDrawHelper.cxx:16: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCDrawHelper.cxx:17: Wrong include format for external header TLatex.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCDrawHelper.cxx:18: Wrong include format for external header TGraphErrors.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCDrawHelper.cxx:19: Wrong include format for external header TMultiGraph.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCDrawHelper.cxx:21: Wrong include format for external header TROOT.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/IDCFactorization.cxx`

```text
Detectors/TPC/calibration/src/IDCFactorization.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCFactorization.cxx:23: Wrong include format for external header TKey.h [wrong-format-external]
Detectors/TPC/calibration/src/IDCFactorization.cxx:24: Wrong include format for external header TROOT.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/IDCFourierTransform.cxx`

```text
Detectors/TPC/calibration/src/IDCFourierTransform.cxx:16: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/IDCGroup.cxx`

```text
Detectors/TPC/calibration/src/IDCGroup.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/IDCGroupHelperRegion.cxx`

```text
Detectors/TPC/calibration/src/IDCGroupHelperRegion.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/SACDrawHelper.cxx`

```text
Detectors/TPC/calibration/src/SACDrawHelper.cxx:14: Wrong include format for external header TH2Poly.h [wrong-format-external]
Detectors/TPC/calibration/src/SACDrawHelper.cxx:15: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/calibration/src/SACDrawHelper.cxx:16: Wrong include format for external header TLatex.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/SACFactorization.cxx`

```text
Detectors/TPC/calibration/src/SACFactorization.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/SectorEdgeFluctuations.cxx`

```text
Detectors/TPC/calibration/src/SectorEdgeFluctuations.cxx:17: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/calibration/src/SectorEdgeFluctuations.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/TPCFastSpaceChargeCorrectionHelper.cxx`

```text
Detectors/TPC/calibration/src/TPCFastSpaceChargeCorrectionHelper.cxx:25: Incomplete absolute path TPCFastTransform.h to GPU/TPCFastTransformation/TPCFastTransform.h [incomplete-absolute-path]
Detectors/TPC/calibration/src/TPCFastSpaceChargeCorrectionHelper.cxx:26: Incomplete absolute path ChebyshevFit1D.h to GPU/TPCFastTransformation/ChebyshevFit1D.h [incomplete-absolute-path]
Detectors/TPC/calibration/src/TPCFastSpaceChargeCorrectionHelper.cxx:27: Incomplete absolute path Spline2DHelper.h to GPU/Utils/Spline2DHelper.h [incomplete-absolute-path]
Detectors/TPC/calibration/src/TPCFastSpaceChargeCorrectionHelper.cxx:28: Wrong include format for external header Riostream.h [wrong-format-external]
Detectors/TPC/calibration/src/TPCFastSpaceChargeCorrectionHelper.cxx:31: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/TPC/calibration/src/TPCFastSpaceChargeCorrectionHelper.cxx:32: Wrong include format for external header TTreeReader.h [wrong-format-external]
Detectors/TPC/calibration/src/TPCFastSpaceChargeCorrectionHelper.cxx:33: Wrong include format for external header TTreeReaderValue.h [wrong-format-external]
Detectors/TPC/calibration/src/TPCFastSpaceChargeCorrectionHelper.cxx:34: Wrong include format for external header ROOT/TTreeProcessorMT.hxx [wrong-format-external]
```

#### `Detectors/TPC/calibration/src/TrackDump.cxx`

```text
Detectors/TPC/calibration/src/TrackDump.cxx:16: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `Detectors/TPC/calibration/test/testO2TPCIDCFourierTransform.cxx`

```text
Detectors/TPC/calibration/test/testO2TPCIDCFourierTransform.cxx:22: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/TPC/dcs/include/TPCdcs/DCSProcessor.h`

```text
Detectors/TPC/dcs/include/TPCdcs/DCSProcessor.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/dcs/macro/makeTPCCCDBEntryForDCS.C`

```text
Detectors/TPC/dcs/macro/makeTPCCCDBEntryForDCS.C:15: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/dcs/src/DCSConfigSpec.cxx`

```text
Detectors/TPC/dcs/src/DCSConfigSpec.cxx:28: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/monitor/include/TPCMonitor/SimpleEventDisplay.h`

```text
Detectors/TPC/monitor/include/TPCMonitor/SimpleEventDisplay.h:18: Wrong include format for external header TH1.h [wrong-format-external]
```

#### `Detectors/TPC/monitor/include/TPCMonitor/SimpleEventDisplayGUI.h`

```text
Detectors/TPC/monitor/include/TPCMonitor/SimpleEventDisplayGUI.h:22: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/TPC/monitor/macro/RunCompareMode3.C`

```text
Detectors/TPC/monitor/macro/RunCompareMode3.C:13: Wrong include format for external header TObjString.h [wrong-format-external]
Detectors/TPC/monitor/macro/RunCompareMode3.C:14: Wrong include format for external header TObjArray.h [wrong-format-external]
```

#### `Detectors/TPC/monitor/macro/RunFindAdcError.C`

```text
Detectors/TPC/monitor/macro/RunFindAdcError.C:29: Wrong include format for external header TH2F.h [wrong-format-external]
```

#### `Detectors/TPC/monitor/run/runMonitor.cxx`

```text
Detectors/TPC/monitor/run/runMonitor.cxx:20: Wrong include format for external header TRint.h [wrong-format-external]
```

#### `Detectors/TPC/monitor/src/SimpleEventDisplay.cxx`

```text
Detectors/TPC/monitor/src/SimpleEventDisplay.cxx:15: Wrong include format for external header TH1D.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplay.cxx:16: Wrong include format for external header TH2S.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplay.cxx:17: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplay.cxx:18: Wrong include format for external header TString.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplay.cxx:19: Wrong include format for external header TH2Poly.h [wrong-format-external]
```

#### `Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx`

```text
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:20: Wrong include format for external header TGFrame.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:21: Wrong include format for external header TGTextEntry.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:22: Wrong include format for external header TGLabel.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:23: Wrong include format for external header TGButton.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:24: Wrong include format for external header TGNumberEntry.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:25: Wrong include format for external header TGButtonGroup.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:26: Wrong include format for external header TQObject.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:27: Wrong include format for external header TH2Poly.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:28: Wrong include format for external header TPolyMarker.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:29: Wrong include format for external header TLine.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:31: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:32: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:33: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:34: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:35: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:36: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:37: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:38: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:39: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:40: Wrong include format for external header TApplication.h [wrong-format-external]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:44: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `Detectors/TPC/qc/include/TPCQC/Clusters.h`

```text
Detectors/TPC/qc/include/TPCQC/Clusters.h:21: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/TPC/qc/include/TPCQC/Helpers.h`

```text
Detectors/TPC/qc/include/TPCQC/Helpers.h:21: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TPC/qc/include/TPCQC/Helpers.h:22: Wrong include format for external header TH2F.h [wrong-format-external]
```

#### `Detectors/TPC/qc/include/TPCQC/PID.h`

```text
Detectors/TPC/qc/include/TPCQC/PID.h:26: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/TPC/qc/include/TPCQC/PID.h:28: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/TPC/qc/include/TPCQC/SACs.h`

```text
Detectors/TPC/qc/include/TPCQC/SACs.h:21: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/TPC/qc/include/TPCQC/TrackClusters.h`

```text
Detectors/TPC/qc/include/TPCQC/TrackClusters.h:21: Wrong include format for external header TH1F.h [wrong-format-external]
```

#### `Detectors/TPC/qc/include/TPCQC/Tracks.h`

```text
Detectors/TPC/qc/include/TPCQC/Tracks.h:27: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/TPC/qc/include/TPCQC/Tracks.h:28: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TPC/qc/include/TPCQC/Tracks.h:29: Wrong include format for external header TH2F.h [wrong-format-external]
```

#### `Detectors/TPC/qc/macro/runClusters.C`

```text
Detectors/TPC/qc/macro/runClusters.C:14: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/qc/macro/runClusters.C:15: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/qc/macro/runPID.C`

```text
Detectors/TPC/qc/macro/runPID.C:19: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/qc/macro/runPID.C:20: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/qc/macro/runPID.C:21: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/qc/macro/runPID.C:22: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/TPC/qc/macro/runTracks.C`

```text
Detectors/TPC/qc/macro/runTracks.C:18: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/qc/macro/runTracks.C:19: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/qc/macro/runTracks.C:20: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/qc/macro/runTracks.C:21: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/qc/macro/runTracks.C:22: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/TPC/qc/macro/runTracks.C:23: Wrong include format for external header TH2.h [wrong-format-external]
```

#### `Detectors/TPC/qc/src/Clusters.cxx`

```text
Detectors/TPC/qc/src/Clusters.cxx:15: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/TPC/qc/src/Clusters.cxx:16: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/TPC/qc/src/Clusters.cxx:17: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/qc/src/DCSPTemperature.cxx`

```text
Detectors/TPC/qc/src/DCSPTemperature.cxx:13: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/qc/src/DCSPTemperature.cxx:14: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/qc/src/DCSPTemperature.cxx:15: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/TPC/qc/src/DCSPTemperature.cxx:16: Wrong include format for external header TAxis.h [wrong-format-external]
Detectors/TPC/qc/src/DCSPTemperature.cxx:17: Wrong include format for external header TMultiGraph.h [wrong-format-external]
Detectors/TPC/qc/src/DCSPTemperature.cxx:18: Wrong include format for external header TLegend.h [wrong-format-external]
```

#### `Detectors/TPC/qc/src/GPUErrorQA.cxx`

```text
Detectors/TPC/qc/src/GPUErrorQA.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/qc/src/GPUErrorQA.cxx:16: Wrong include format for external header TH1I.h [wrong-format-external]
Detectors/TPC/qc/src/GPUErrorQA.cxx:20: Incomplete absolute path GPUErrors.h to GPU/GPUTracking/Global/GPUErrors.h [incomplete-absolute-path]
```

#### `Detectors/TPC/qc/src/IDCsVsSACs.cxx`

```text
Detectors/TPC/qc/src/IDCsVsSACs.cxx:15: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/qc/src/IDCsVsSACs.cxx:16: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/qc/src/IDCsVsSACs.cxx:17: Wrong include format for external header TH2Poly.h [wrong-format-external]
Detectors/TPC/qc/src/IDCsVsSACs.cxx:18: Wrong include format for external header TProfile.h [wrong-format-external]
```

#### `Detectors/TPC/qc/src/PID.cxx`

```text
Detectors/TPC/qc/src/PID.cxx:19: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/qc/src/PID.cxx:20: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/qc/src/PID.cxx:21: Wrong include format for external header TMathBase.h [wrong-format-external]
Detectors/TPC/qc/src/PID.cxx:22: Wrong include format for external header TObjArray.h [wrong-format-external]
```

#### `Detectors/TPC/qc/src/SACs.cxx`

```text
Detectors/TPC/qc/src/SACs.cxx:12: Wrong include format for project header Framework/Logger.h [wrong-format-local]
Detectors/TPC/qc/src/SACs.cxx:15: Wrong include format for external header TH2Poly.h [wrong-format-external]
Detectors/TPC/qc/src/SACs.cxx:16: Wrong include format for external header fmt/format.h [wrong-format-external]
Detectors/TPC/qc/src/SACs.cxx:17: Wrong include format for external header TText.h [wrong-format-external]
Detectors/TPC/qc/src/SACs.cxx:18: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/TPC/qc/src/SACs.cxx:19: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/qc/src/SACs.cxx:20: Wrong include format for external header TColor.h [wrong-format-external]
```

#### `Detectors/TPC/qc/src/TrackClusters.cxx`

```text
Detectors/TPC/qc/src/TrackClusters.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/qc/src/TrackClusters.cxx:19: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TPC/qc/src/TrackClusters.cxx:26: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
```

#### `Detectors/TPC/qc/src/Tracking.cxx`

```text
Detectors/TPC/qc/src/Tracking.cxx:20: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/TPC/qc/src/Tracking.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/qc/src/Tracking.cxx:22: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/qc/src/Tracking.cxx:23: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TPC/qc/src/Tracking.cxx:24: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TPC/qc/src/Tracking.cxx:25: Wrong include format for external header TH1D.h [wrong-format-external]
Detectors/TPC/qc/src/Tracking.cxx:30: Incomplete absolute path GPUO2InterfaceQA.h to GPU/GPUTracking/Interface/GPUO2InterfaceQA.h [incomplete-absolute-path]
Detectors/TPC/qc/src/Tracking.cxx:31: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
Detectors/TPC/qc/src/Tracking.cxx:32: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
```

#### `Detectors/TPC/qc/src/Tracks.cxx`

```text
Detectors/TPC/qc/src/Tracks.cxx:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/qc/src/Tracks.cxx:20: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/include/TPCReconstruction/ClustererTask.h`

```text
Detectors/TPC/reconstruction/include/TPCReconstruction/ClustererTask.h:19: Wrong include format for external header FairTask.h [wrong-format-external]
Detectors/TPC/reconstruction/include/TPCReconstruction/ClustererTask.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/include/TPCReconstruction/IonTailCorrection.h`

```text
Detectors/TPC/reconstruction/include/TPCReconstruction/IonTailCorrection.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/include/TPCReconstruction/TPCFastTransformHelperO2.h`

```text
Detectors/TPC/reconstruction/include/TPCReconstruction/TPCFastTransformHelperO2.h:24: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/include/TPCReconstruction/TPCFastTransformHelperO2.h:25: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `Detectors/TPC/reconstruction/macro/addInclude.C`

```text
Detectors/TPC/reconstruction/macro/addInclude.C:13: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/macro/createTPCSpaceChargeCorrection.C`

```text
Detectors/TPC/reconstruction/macro/createTPCSpaceChargeCorrection.C:31: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/createTPCSpaceChargeCorrection.C:32: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/createTPCSpaceChargeCorrection.C:33: Wrong include format for external header TH3.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/createTPCSpaceChargeCorrection.C:34: Wrong include format for external header TLatex.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/macro/findKrBoxCluster.C`

```text
Detectors/TPC/reconstruction/macro/findKrBoxCluster.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/findKrBoxCluster.C:18: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/findKrBoxCluster.C:19: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/findKrBoxCluster.C:20: Wrong include format for external header TGrid.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/macro/getTPCTransformationExample.C`

```text
Detectors/TPC/reconstruction/macro/getTPCTransformationExample.C:21: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/getTPCTransformationExample.C:22: Wrong include format for external header TStyle.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/macro/makeIonTail.C`

```text
Detectors/TPC/reconstruction/macro/makeIonTail.C:25: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/makeIonTail.C:26: Wrong include format for external header TChain.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/macro/readClusters.C`

```text
Detectors/TPC/reconstruction/macro/readClusters.C:16: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/readClusters.C:17: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/readClusters.C:18: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/readClusters.C:19: Wrong include format for external header TH1F.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/macro/testRawRead.C`

```text
Detectors/TPC/reconstruction/macro/testRawRead.C:13: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/testRawRead.C:14: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TPC/reconstruction/macro/testRawRead.C:15: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/src/ClustererTask.cxx`

```text
Detectors/TPC/reconstruction/src/ClustererTask.cxx:18: Wrong include format for external header FairRootManager.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/src/RawReaderCRU.cxx`

```text
Detectors/TPC/reconstruction/src/RawReaderCRU.cxx:18: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/reconstruction/src/RawReaderCRU.cxx:19: Wrong include format for external header TObjArray.h [wrong-format-external]
```

#### `Detectors/TPC/reconstruction/src/TPCFastTransformHelperO2.cxx`

```text
Detectors/TPC/reconstruction/src/TPCFastTransformHelperO2.cxx:26: Incomplete absolute path TPCFastTransform.h to GPU/TPCFastTransformation/TPCFastTransform.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/src/TPCFastTransformHelperO2.cxx:27: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/src/TPCFastTransformHelperO2.cxx:28: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/src/TPCFastTransformHelperO2.cxx:28: Wrong include format for project header GPUCommonLogger.h [wrong-format-local]
```

#### `Detectors/TPC/reconstruction/src/TPCTrackingDigitsPreCheck.cxx`

```text
Detectors/TPC/reconstruction/src/TPCTrackingDigitsPreCheck.cxx:22: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/src/TPCTrackingDigitsPreCheck.cxx:23: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
```

#### `Detectors/TPC/reconstruction/test/testGPUCATracking.cxx`

```text
Detectors/TPC/reconstruction/test/testGPUCATracking.cxx:27: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/test/testGPUCATracking.cxx:28: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/test/testGPUCATracking.cxx:29: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/test/testGPUCATracking.cxx:30: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/test/testGPUCATracking.cxx:31: Incomplete absolute path TPCPadGainCalib.h to GPU/GPUTracking/DataTypes/TPCPadGainCalib.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/test/testGPUCATracking.cxx:32: Incomplete absolute path CalibdEdxContainer.h to GPU/GPUTracking/DataTypes/CalibdEdxContainer.h [incomplete-absolute-path]
```

#### `Detectors/TPC/reconstruction/test/testGPUGeometry.cxx`

```text
Detectors/TPC/reconstruction/test/testGPUGeometry.cxx:24: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `Detectors/TPC/reconstruction/test/testTPCFastTransform.cxx`

```text
Detectors/TPC/reconstruction/test/testTPCFastTransform.cxx:28: Incomplete absolute path TPCFastTransform.h to GPU/TPCFastTransformation/TPCFastTransform.h [incomplete-absolute-path]
Detectors/TPC/reconstruction/test/testTPCFastTransform.cxx:29: Wrong include format for external header Riostream.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/include/TPCSimulation/Detector.h`

```text
Detectors/TPC/simulation/include/TPCSimulation/Detector.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TPC/simulation/include/TPCSimulation/Detector.h:17: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Detectors/TPC/simulation/include/TPCSimulation/Detector.h:18: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/include/TPCSimulation/DigitGlobalPad.h`

```text
Detectors/TPC/simulation/include/TPCSimulation/DigitGlobalPad.h:23: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/include/TPCSimulation/IDCSim.h`

```text
Detectors/TPC/simulation/include/TPCSimulation/IDCSim.h:26: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/include/TPCSimulation/Point.h`

```text
Detectors/TPC/simulation/include/TPCSimulation/Point.h:19: Wrong include format for project header CommonUtils/ShmAllocator.h [wrong-format-local]
```

#### `Detectors/TPC/simulation/include/TPCSimulation/SAMPAProcessing.h`

```text
Detectors/TPC/simulation/include/TPCSimulation/SAMPAProcessing.h:29: Wrong include format for external header TSpline.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/macro/krGenerator.C`

```text
Detectors/TPC/simulation/macro/krGenerator.C:19: Wrong include format for external header FairGenerator.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/macro/laserTrackGenerator.C`

```text
Detectors/TPC/simulation/macro/laserTrackGenerator.C:22: Wrong include format for external header FairGenerator.h [wrong-format-external]
Detectors/TPC/simulation/macro/laserTrackGenerator.C:23: Wrong include format for external header FairPrimaryGenerator.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/macro/plotCluster.C`

```text
Detectors/TPC/simulation/macro/plotCluster.C:35: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/simulation/macro/plotCluster.C:36: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/TPC/simulation/macro/plotCluster.C:37: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/simulation/macro/plotCluster.C:38: Wrong include format for external header TFitResult.h [wrong-format-external]
Detectors/TPC/simulation/macro/plotCluster.C:39: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TPC/simulation/macro/plotCluster.C:40: Wrong include format for external header TLatex.h [wrong-format-external]
Detectors/TPC/simulation/macro/plotCluster.C:41: Wrong include format for external header TLine.h [wrong-format-external]
Detectors/TPC/simulation/macro/plotCluster.C:42: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TPC/simulation/macro/plotCluster.C:43: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/simulation/macro/plotCluster.C:44: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/macro/readMCtruth.C`

```text
Detectors/TPC/simulation/macro/readMCtruth.C:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/simulation/macro/readMCtruth.C:20: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/macro/toyCluster.C`

```text
Detectors/TPC/simulation/macro/toyCluster.C:38: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/simulation/macro/toyCluster.C:39: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/simulation/macro/toyCluster.C:40: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/TPC/simulation/macro/toyCluster.C:41: Wrong include format for external header TRandom.h [wrong-format-external]
Detectors/TPC/simulation/macro/toyCluster.C:54: Wrong include format for project header SimulationDataFormat/IOMCTruthContainerView.h [wrong-format-local]
```

#### `Detectors/TPC/simulation/src/Detector.cxx`

```text
Detectors/TPC/simulation/src/Detector.cxx:23: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:25: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:29: Wrong include format for external header FairGeoVolume.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:30: Wrong include format for external header FairGeoNode.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:31: Wrong include format for external header FairGeoLoader.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:32: Wrong include format for external header FairGeoInterface.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:33: Wrong include format for external header FairRun.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:34: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:36: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:38: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:39: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:41: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:44: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:45: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:46: Wrong include format for external header TGeoPcon.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:47: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:48: Wrong include format for external header TGeoCone.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:49: Wrong include format for external header TGeoPgon.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:50: Wrong include format for external header TGeoTrd1.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:51: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:52: Wrong include format for external header TGeoPara.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:53: Wrong include format for external header TGeoPhysicalNode.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:54: Wrong include format for external header TGeoArb8.h [wrong-format-external]
Detectors/TPC/simulation/src/Detector.cxx:55: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/src/Digitizer.cxx`

```text
Detectors/TPC/simulation/src/Digitizer.cxx:16: Wrong include format for external header TH3.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/src/GeneratorKrDecay.cxx`

```text
Detectors/TPC/simulation/src/GeneratorKrDecay.cxx:18: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
Detectors/TPC/simulation/src/GeneratorKrDecay.cxx:19: Wrong include format for external header TParticle.h [wrong-format-external]
Detectors/TPC/simulation/src/GeneratorKrDecay.cxx:20: Wrong include format for external header TParticlePDG.h [wrong-format-external]
Detectors/TPC/simulation/src/GeneratorKrDecay.cxx:21: Wrong include format for external header TRandom.h [wrong-format-external]
Detectors/TPC/simulation/src/GeneratorKrDecay.cxx:22: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/src/IDCSim.cxx`

```text
Detectors/TPC/simulation/src/IDCSim.cxx:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/simulation/src/IDCSim.cxx:20: Wrong include format for external header TH2Poly.h [wrong-format-external]
Detectors/TPC/simulation/src/IDCSim.cxx:21: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/simulation/src/IDCSim.cxx:22: Wrong include format for external header TLatex.h [wrong-format-external]
Detectors/TPC/simulation/src/IDCSim.cxx:23: Wrong include format for external header TKey.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/test/testTPCElectronTransport.cxx`

```text
Detectors/TPC/simulation/test/testTPCElectronTransport.cxx:25: Wrong include format for external header TH1D.h [wrong-format-external]
Detectors/TPC/simulation/test/testTPCElectronTransport.cxx:26: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `Detectors/TPC/simulation/test/testTPCGEMAmplification.cxx`

```text
Detectors/TPC/simulation/test/testTPCGEMAmplification.cxx:25: Wrong include format for external header TH1D.h [wrong-format-external]
Detectors/TPC/simulation/test/testTPCGEMAmplification.cxx:26: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `Detectors/TPC/simworkflow/src/ChunkedDigitPublisher.cxx`

```text
Detectors/TPC/simworkflow/src/ChunkedDigitPublisher.cxx:27: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Detectors/TPC/simworkflow/src/ChunkedDigitPublisher.cxx:28: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
Detectors/TPC/simworkflow/src/ChunkedDigitPublisher.cxx:29: Wrong include format for project header SimulationDataFormat/ConstMCTruthContainer.h [wrong-format-local]
Detectors/TPC/simworkflow/src/ChunkedDigitPublisher.cxx:30: Wrong include format for project header CommonUtils/FileSystemUtils.h [wrong-format-local]
```

#### `Detectors/TPC/simworkflow/src/TPCDigitRootWriterSpec.cxx`

```text
Detectors/TPC/simworkflow/src/TPCDigitRootWriterSpec.cxx:27: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Detectors/TPC/simworkflow/src/TPCDigitRootWriterSpec.cxx:28: Wrong include format for project header SimulationDataFormat/ConstMCTruthContainer.h [wrong-format-local]
Detectors/TPC/simworkflow/src/TPCDigitRootWriterSpec.cxx:29: Wrong include format for project header SimulationDataFormat/IOMCTruthContainerView.h [wrong-format-local]
```

#### `Detectors/TPC/spacecharge/include/TPCSpaceCharge/DataContainer3D.h`

```text
Detectors/TPC/spacecharge/include/TPCSpaceCharge/DataContainer3D.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/spacecharge/include/TPCSpaceCharge/RegularGrid3D.h`

```text
Detectors/TPC/spacecharge/include/TPCSpaceCharge/RegularGrid3D.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/spacecharge/include/TPCSpaceCharge/SpaceChargeHelpers.h`

```text
Detectors/TPC/spacecharge/include/TPCSpaceCharge/SpaceChargeHelpers.h:25: Wrong include format for external header TFormula.h [wrong-format-external]
```

#### `Detectors/TPC/spacecharge/include/TPCSpaceCharge/SpaceChargeParameter.h`

```text
Detectors/TPC/spacecharge/include/TPCSpaceCharge/SpaceChargeParameter.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TPC/spacecharge/macro/calculateDistortionsCorrections.C`

```text
Detectors/TPC/spacecharge/macro/calculateDistortionsCorrections.C:20: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/spacecharge/macro/createResidualDistortionObject.C`

```text
Detectors/TPC/spacecharge/macro/createResidualDistortionObject.C:18: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C`

```text
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:96: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:97: Wrong include format for external header TH3F.h [wrong-format-external]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:98: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:99: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:100: Wrong include format for external header TRandom.h [wrong-format-external]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:101: Wrong include format for external header TString.h [wrong-format-external]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:102: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:103: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/spacecharge/src/DataContainer3D.cxx`

```text
Detectors/TPC/spacecharge/src/DataContainer3D.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/spacecharge/src/DataContainer3D.cxx:19: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/TPC/spacecharge/src/DataContainer3D.cxx:20: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/spacecharge/src/SpaceCharge.cxx`

```text
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:19: Wrong include format for external header fmt/core.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:22: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:31: Incomplete absolute path GPUDebugStreamer.h to GPU/Common/GPUDebugStreamer.h [incomplete-absolute-path]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:37: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:38: Wrong include format for external header TH3.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:39: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:40: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:41: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:42: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:43: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:44: Wrong include format for external header THnSparse.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceCharge.cxx:45: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/TPC/spacecharge/src/SpaceChargeIO.cxx`

```text
Detectors/TPC/spacecharge/src/SpaceChargeIO.cxx:28: Wrong include format for external header fmt/core.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceChargeIO.cxx:29: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceChargeIO.cxx:30: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceChargeIO.cxx:31: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/TPC/spacecharge/src/SpaceChargeIO.cxx:32: Wrong include format for external header ROOT/RDataFrame.hxx [wrong-format-external]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/CalibLaserTracksSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/CalibLaserTracksSpec.h:18: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCAggregateCMVSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCAggregateCMVSpec.h:28: Wrong include format for external header TMemFile.h [wrong-format-external]
Detectors/TPC/workflow/include/TPCWorkflow/TPCAggregateCMVSpec.h:29: Wrong include format for external header TParameter.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCCalibPadGainTracksSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCCalibPadGainTracksSpec.h:29: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
Detectors/TPC/workflow/include/TPCWorkflow/TPCCalibPadGainTracksSpec.h:31: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
```

#### `Detectors/TPC/workflow/include/TPCWorkflow/TPCFLPCMVSpec.h`

```text
Detectors/TPC/workflow/include/TPCWorkflow/TPCFLPCMVSpec.h:32: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/readers/include/TPCReaderWorkflow/TrackReaderSpec.h`

```text
Detectors/TPC/workflow/readers/include/TPCReaderWorkflow/TrackReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/workflow/readers/include/TPCReaderWorkflow/TrackReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/readers/include/TPCReaderWorkflow/TriggerReaderSpec.h`

```text
Detectors/TPC/workflow/readers/include/TPCReaderWorkflow/TriggerReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/workflow/readers/include/TPCReaderWorkflow/TriggerReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/CMVToVectorSpec.cxx`

```text
Detectors/TPC/workflow/src/CMVToVectorSpec.cxx:26: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/CalDetMergerPublisherSpec.cxx`

```text
Detectors/TPC/workflow/src/CalDetMergerPublisherSpec.cxx:26: Wrong include format for external header TMemFile.h [wrong-format-external]
Detectors/TPC/workflow/src/CalDetMergerPublisherSpec.cxx:27: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/CalibProcessingHelper.cxx`

```text
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:20: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
```

#### `Detectors/TPC/workflow/src/CalibdEdxSpec.cxx`

```text
Detectors/TPC/workflow/src/CalibdEdxSpec.cxx:16: Wrong include format for external header GPUO2InterfaceConfiguration.inc [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/CalibratordEdxSpec.cxx`

```text
Detectors/TPC/workflow/src/CalibratordEdxSpec.cxx:16: Wrong include format for external header GPUO2InterfaceConfiguration.inc [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/ClusterSharingMapSpec.cxx`

```text
Detectors/TPC/workflow/src/ClusterSharingMapSpec.cxx:21: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/ClusterSharingMapSpec.cxx:22: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
```

#### `Detectors/TPC/workflow/src/EntropyEncoderSpec.cxx`

```text
Detectors/TPC/workflow/src/EntropyEncoderSpec.cxx:24: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/EntropyEncoderSpec.cxx:25: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/EntropyEncoderSpec.cxx:26: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/EntropyEncoderSpec.cxx:28: Wrong include format for external header TPCClusterDecompressionCore.inc [wrong-format-external]
Detectors/TPC/workflow/src/EntropyEncoderSpec.cxx:29: Wrong include format for external header GPUTPCCompressionKernels.inc [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/FileWriterSpec.cxx`

```text
Detectors/TPC/workflow/src/FileWriterSpec.cxx:21: Wrong include format for external header fmt/format.h [wrong-format-external]
Detectors/TPC/workflow/src/FileWriterSpec.cxx:23: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/IDCToVectorSpec.cxx`

```text
Detectors/TPC/workflow/src/IDCToVectorSpec.cxx:25: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/MonitorWorkflowSpec.cxx`

```text
Detectors/TPC/workflow/src/MonitorWorkflowSpec.cxx:16: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/RawToDigitsSpec.cxx`

```text
Detectors/TPC/workflow/src/RawToDigitsSpec.cxx:16: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/TPCIntegrateClusterReaderSpec.cxx`

```text
Detectors/TPC/workflow/src/TPCIntegrateClusterReaderSpec.cxx:28: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/TPC/workflow/src/TPCIntegrateClusterReaderSpec.cxx:29: Wrong include format for external header TGrid.h [wrong-format-external]
Detectors/TPC/workflow/src/TPCIntegrateClusterReaderSpec.cxx:30: Wrong include format for external header TChainElement.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/TPCRefitter.cxx`

```text
Detectors/TPC/workflow/src/TPCRefitter.cxx:20: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/TPCRefitter.cxx:33: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/TPCRefitter.cxx:34: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
```

#### `Detectors/TPC/workflow/src/TPCScalerSpec.cxx`

```text
Detectors/TPC/workflow/src/TPCScalerSpec.cxx:26: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/TPCTimeSeriesSpec.cxx`

```text
Detectors/TPC/workflow/src/TPCTimeSeriesSpec.cxx:50: Wrong include format for external header TROOT.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/TrackAndClusterFilterSpec.cxx`

```text
Detectors/TPC/workflow/src/TrackAndClusterFilterSpec.cxx:14: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Detectors/TPC/workflow/src/ZSSpec.cxx`

```text
Detectors/TPC/workflow/src/ZSSpec.cxx:25: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/ZSSpec.cxx:26: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/ZSSpec.cxx:27: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/ZSSpec.cxx:37: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
```

#### `Detectors/TPC/workflow/src/convertDigitsToRawZS.cxx`

```text
Detectors/TPC/workflow/src/convertDigitsToRawZS.cxx:22: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TPC/workflow/src/convertDigitsToRawZS.cxx:23: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TPC/workflow/src/convertDigitsToRawZS.cxx:24: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/TPC/workflow/src/convertDigitsToRawZS.cxx:26: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/convertDigitsToRawZS.cxx:27: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
Detectors/TPC/workflow/src/convertDigitsToRawZS.cxx:45: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
```

#### `Detectors/TPC/workflow/src/tpc-time-series.cxx`

```text
Detectors/TPC/workflow/src/tpc-time-series.cxx:25: Incomplete absolute path GPUDebugStreamer.h to GPU/Common/GPUDebugStreamer.h [incomplete-absolute-path]
```

#### `Detectors/TPC/workflow/test/test_ft_EPN_Aggregator.cxx`

```text
Detectors/TPC/workflow/test/test_ft_EPN_Aggregator.cxx:30: Wrong include format for external header TRandom.h [wrong-format-external]
Detectors/TPC/workflow/test/test_ft_EPN_Aggregator.cxx:31: Wrong include format for external header TKey.h [wrong-format-external]
```

#### `Detectors/TRD/base/include/TRDBase/Calibrations.h`

```text
Detectors/TRD/base/include/TRDBase/Calibrations.h:39: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/base/include/TRDBase/ChamberStatus.h`

```text
Detectors/TRD/base/include/TRDBase/ChamberStatus.h:25: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/base/include/TRDBase/FeeParam.h`

```text
Detectors/TRD/base/include/TRDBase/FeeParam.h:31: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/base/include/TRDBase/GeometryBase.h`

```text
Detectors/TRD/base/include/TRDBase/GeometryBase.h:15: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/TRD/base/include/TRDBase/GeometryFlat.h`

```text
Detectors/TRD/base/include/TRDBase/GeometryFlat.h:18: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
Detectors/TRD/base/include/TRDBase/GeometryFlat.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
Detectors/TRD/base/include/TRDBase/GeometryFlat.h:20: Incomplete absolute path GPUCommonTransform3D.h to GPU/Common/GPUCommonTransform3D.h [incomplete-absolute-path]
```

#### `Detectors/TRD/base/include/TRDBase/PadPlane.h`

```text
Detectors/TRD/base/include/TRDBase/PadPlane.h:16: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
Detectors/TRD/base/include/TRDBase/PadPlane.h:17: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `Detectors/TRD/base/include/TRDBase/PadResponse.h`

```text
Detectors/TRD/base/include/TRDBase/PadResponse.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/base/macros/OCDB2CCDB.C`

```text
Detectors/TRD/base/macros/OCDB2CCDB.C:45: Wrong include format for external header TError.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:46: Wrong include format for external header TVectorD.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:47: Wrong include format for external header TTreeStream.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:48: Wrong include format for external header TObjString.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:49: Wrong include format for external header TTimeStamp.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:50: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:51: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:52: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:53: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:54: Wrong include format for external header TList.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:55: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:56: Wrong include format for external header TGrid.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:57: Wrong include format for external header AliCDBManager.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:58: Wrong include format for external header AliCDBStorage.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:59: Wrong include format for external header AliCDBEntry.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:60: Wrong include format for external header AliTRDcalibDB.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:64: Wrong include format for external header AliTRDCalDet.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:65: Wrong include format for external header AliTRDCalPad.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:66: Wrong include format for external header AliTRDCalROC.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:67: Wrong include format for external header AliTRDCalPadStatus.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:68: Wrong include format for external header AliTRDCalChamberStatus.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:69: Wrong include format for external header AliTRDCalSingleChamberStatus.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:70: Wrong include format for external header AliTRDCalOnlineGainTable.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:71: Wrong include format for external header AliTRDCalOnlineGainTableROC.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:72: Wrong include format for external header AliTRDCalOnlineGainTableMCM.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDB.C:77: Wrong include format for external header AliTRDCalTrapConfig.h [wrong-format-external]
```

#### `Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C`

```text
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:43: Wrong include format for external header TError.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:44: Wrong include format for external header TVectorD.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:45: Wrong include format for external header TTreeStream.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:46: Wrong include format for external header TObjString.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:47: Wrong include format for external header TTimeStamp.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:48: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:49: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:50: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:51: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:52: Wrong include format for external header TList.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:53: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:54: Wrong include format for external header TGrid.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:55: Wrong include format for external header AliCDBManager.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:56: Wrong include format for external header AliCDBStorage.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:57: Wrong include format for external header AliCDBEntry.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:58: Wrong include format for external header AliTRDcalibDB.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:62: Wrong include format for external header AliTRDCalDet.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:63: Wrong include format for external header AliTRDCalPad.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:64: Wrong include format for external header AliTRDCalROC.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:65: Wrong include format for external header AliTRDCalPadStatus.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:66: Wrong include format for external header AliTRDCalChamberStatus.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:67: Wrong include format for external header AliTRDCalSingleChamberStatus.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:68: Wrong include format for external header AliTRDCalOnlineGainTable.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:69: Wrong include format for external header AliTRDCalOnlineGainTableROC.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:70: Wrong include format for external header AliTRDCalOnlineGainTableMCM.h [wrong-format-external]
Detectors/TRD/base/macros/OCDB2CCDBTrapConfig.C:75: Wrong include format for external header AliTRDCalTrapConfig.h [wrong-format-external]
```

#### `Detectors/TRD/base/macros/PrintTrapConfig.C`

```text
Detectors/TRD/base/macros/PrintTrapConfig.C:43: Wrong include format for external header TError.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:44: Wrong include format for external header TVectorD.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:45: Wrong include format for external header TTreeStream.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:46: Wrong include format for external header TObjString.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:47: Wrong include format for external header TTimeStamp.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:48: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:49: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:50: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:51: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:52: Wrong include format for external header TList.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:53: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:54: Wrong include format for external header TGrid.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:55: Wrong include format for external header AliCDBManager.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:56: Wrong include format for external header AliCDBStorage.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:57: Wrong include format for external header AliCDBEntry.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:58: Wrong include format for external header AliTRDcalibDB.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:62: Wrong include format for external header AliTRDCalDet.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:63: Wrong include format for external header AliTRDCalPad.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:64: Wrong include format for external header AliTRDCalROC.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:65: Wrong include format for external header AliTRDCalPadStatus.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:66: Wrong include format for external header AliTRDCalChamberStatus.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:67: Wrong include format for external header AliTRDCalSingleChamberStatus.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:68: Wrong include format for external header AliTRDCalOnlineGainTable.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:69: Wrong include format for external header AliTRDCalOnlineGainTableROC.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:70: Wrong include format for external header AliTRDCalOnlineGainTableMCM.h [wrong-format-external]
Detectors/TRD/base/macros/PrintTrapConfig.C:75: Wrong include format for external header AliTRDCalTrapConfig.h [wrong-format-external]
```

#### `Detectors/TRD/base/macros/Readocdb.C`

```text
Detectors/TRD/base/macros/Readocdb.C:44: Wrong include format for external header TError.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:45: Wrong include format for external header TVectorD.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:46: Wrong include format for external header TTreeStream.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:47: Wrong include format for external header TObjString.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:48: Wrong include format for external header TTimeStamp.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:49: Wrong include format for external header TH1.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:50: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:51: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:52: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:53: Wrong include format for external header TList.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:54: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:55: Wrong include format for external header TGrid.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:56: Wrong include format for external header AliCDBManager.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:57: Wrong include format for external header AliCDBStorage.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:58: Wrong include format for external header AliCDBEntry.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:59: Wrong include format for external header AliTRDcalibDB.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:63: Wrong include format for external header AliTRDCalDet.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:64: Wrong include format for external header AliTRDCalPad.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:65: Wrong include format for external header AliTRDCalROC.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:66: Wrong include format for external header AliTRDCalPadStatus.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:67: Wrong include format for external header AliTRDCalChamberStatus.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:68: Wrong include format for external header AliTRDCalSingleChamberStatus.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:69: Wrong include format for external header AliTRDCalOnlineGainTable.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:70: Wrong include format for external header AliTRDCalOnlineGainTableROC.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:71: Wrong include format for external header AliTRDCalOnlineGainTableMCM.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:76: Wrong include format for external header AliTRDCalTrapConfig.h [wrong-format-external]
Detectors/TRD/base/macros/Readocdb.C:83: Wrong include format for external header TRDBase/ChamberNoise.h [wrong-format-external]
```

#### `Detectors/TRD/base/src/Calibrations.cxx`

```text
Detectors/TRD/base/src/Calibrations.cxx:23: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/TRD/base/src/ChamberStatus.cxx`

```text
Detectors/TRD/base/src/ChamberStatus.cxx:20: Wrong include format for external header TH2D.h [wrong-format-external]
```

#### `Detectors/TRD/base/src/TrackletTransformer.cxx`

```text
Detectors/TRD/base/src/TrackletTransformer.cxx:15: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/CalibratorGain.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/CalibratorGain.h:27: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/CalibratorGain.h:28: Wrong include format for external header TProfile.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/CalibratorGain.h:29: Wrong include format for external header Fit/Fitter.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/CalibratorGain.h:30: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/CalibratorGain.h:31: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/CalibratorNoise.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/CalibratorNoise.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/CalibratorVdExB.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/CalibratorVdExB.h:27: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/CalibratorVdExB.h:28: Wrong include format for external header TProfile.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/CalibratorVdExB.h:29: Wrong include format for external header Fit/Fitter.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/CalibratorVdExB.h:30: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/CalibratorVdExB.h:31: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/KrClusterFinder.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/KrClusterFinder.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/KrClusterFinder.h:25: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/KrClusterFinder.h:26: Wrong include format for external header Fit/Fitter.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/KrClusterFinder.h:27: Wrong include format for external header Fit/FitResult.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h:21: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h:22: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/PulseHeight.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/PulseHeight.h:25: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/PulseHeight.h:26: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h:27: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h:28: Wrong include format for external header TProfile.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h:29: Wrong include format for external header TF1.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h:30: Wrong include format for external header Fit/Fitter.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h:31: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h:32: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/TrackBasedCalib.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/TrackBasedCalib.h:27: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
Detectors/TRD/calibration/include/TRDCalibration/TrackBasedCalib.h:29: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/macros/makeTRDCCDBEntryForDCS.C`

```text
Detectors/TRD/calibration/macros/makeTRDCCDBEntryForDCS.C:14: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/macros/manualCalibFit.C`

```text
Detectors/TRD/calibration/macros/manualCalibFit.C:32: Wrong include format for project header TRDCalibration/CalibratorVdExB.h [wrong-format-local]
```

#### `Detectors/TRD/calibration/macros/readTRDVoltages.C`

```text
Detectors/TRD/calibration/macros/readTRDVoltages.C:21: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/TRD/calibration/macros/readTRDVoltages.C:22: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/src/CalibratorGain.cxx`

```text
Detectors/TRD/calibration/src/CalibratorGain.cxx:22: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/src/CalibratorVdExB.cxx`

```text
Detectors/TRD/calibration/src/CalibratorVdExB.cxx:22: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/src/KrClusterFinder.cxx`

```text
Detectors/TRD/calibration/src/KrClusterFinder.cxx:17: Wrong include format for external header Math/IntegratorOptions.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/src/PadCalibCCDBBuilder.cxx`

```text
Detectors/TRD/calibration/src/PadCalibCCDBBuilder.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/calibration/src/PadCalibCCDBBuilder.cxx:22: Wrong include format for external header TH2.h [wrong-format-external]
Detectors/TRD/calibration/src/PadCalibCCDBBuilder.cxx:23: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TRD/calibration/src/PadCalibCCDBBuilder.cxx:24: Wrong include format for external header TString.h [wrong-format-external]
Detectors/TRD/calibration/src/PadCalibCCDBBuilder.cxx:25: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/src/T0Fit.cxx`

```text
Detectors/TRD/calibration/src/T0Fit.cxx:22: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/TRD/calibration/src/T0Fit.cxx:30: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/TRD/calibration/src/TrackBasedCalib.cxx`

```text
Detectors/TRD/calibration/src/TrackBasedCalib.cxx:16: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
```

#### `Detectors/TRD/macros/ParseTrapRawOutput.C`

```text
Detectors/TRD/macros/ParseTrapRawOutput.C:7: Wrong include format for external header DataFormatsTRD/LinkData.h [wrong-format-external]
```

#### `Detectors/TRD/macros/convertRun2ToRun3Digits.C`

```text
Detectors/TRD/macros/convertRun2ToRun3Digits.C:4: Wrong include format for external header TClonesArray.h [wrong-format-external]
Detectors/TRD/macros/convertRun2ToRun3Digits.C:5: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TRD/macros/convertRun2ToRun3Digits.C:6: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TRD/macros/convertRun2ToRun3Digits.C:7: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TRD/pid/include/TRDPID/Dummy.h`

```text
Detectors/TRD/pid/include/TRDPID/Dummy.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/pid/include/TRDPID/LQND.h`

```text
Detectors/TRD/pid/include/TRDPID/LQND.h:19: Wrong include format for external header TGraph.h [wrong-format-external]
```

#### `Detectors/TRD/pid/include/TRDPID/ML.h`

```text
Detectors/TRD/pid/include/TRDPID/ML.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/pid/include/TRDPID/PIDBase.h`

```text
Detectors/TRD/pid/include/TRDPID/PIDBase.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/qc/include/TRDQC/StatusHelper.h`

```text
Detectors/TRD/qc/include/TRDQC/StatusHelper.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/qc/include/TRDQC/Tracking.h`

```text
Detectors/TRD/qc/include/TRDQC/Tracking.h:29: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
Detectors/TRD/qc/include/TRDQC/Tracking.h:31: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/TRD/qc/include/TRDQC/Tracking.h:32: Wrong include format for external header TH1.h [wrong-format-external]
```

#### `Detectors/TRD/qc/src/Tracking.cxx`

```text
Detectors/TRD/qc/src/Tracking.cxx:16: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
```

#### `Detectors/TRD/simulation/include/TRDSimulation/SimParam.h`

```text
Detectors/TRD/simulation/include/TRDSimulation/SimParam.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/simulation/include/TRDSimulation/TrapConfig.h`

```text
Detectors/TRD/simulation/include/TRDSimulation/TrapConfig.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/TRD/simulation/src/Detector.cxx`

```text
Detectors/TRD/simulation/src/Detector.cxx:22: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/TRD/simulation/src/Detector.cxx:23: Wrong include format for external header FairRootManager.h [wrong-format-external]
```

#### `Detectors/TRD/simulation/src/TRsim.cxx`

```text
Detectors/TRD/simulation/src/TRsim.cxx:51: Wrong include format for external header FairModule.h [wrong-format-external]
```

#### `Detectors/TRD/simulation/src/Trap2CRU.cxx`

```text
Detectors/TRD/simulation/src/Trap2CRU.cxx:29: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/simulation/src/Trap2CRU.cxx:30: Wrong include format for external header TTree.h [wrong-format-external]
Detectors/TRD/simulation/src/Trap2CRU.cxx:39: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/TRD/simulation/src/TrapConfigHandler.cxx`

```text
Detectors/TRD/simulation/src/TrapConfigHandler.cxx:32: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TRD/simulation/src/TrapConfigHandler.cxx:33: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/TRD/simulation/src/TrapConfigHandler.cxx:34: Wrong include format for external header TGraph.h [wrong-format-external]
```

#### `Detectors/TRD/simulation/src/TrapSimulator.cxx`

```text
Detectors/TRD/simulation/src/TrapSimulator.cxx:25: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
Detectors/TRD/simulation/src/TrapSimulator.cxx:30: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/TRD/simulation/src/TrapSimulator.cxx:31: Wrong include format for external header TH1F.h [wrong-format-external]
Detectors/TRD/simulation/src/TrapSimulator.cxx:32: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/TRD/simulation/src/TrapSimulator.cxx:33: Wrong include format for external header TLine.h [wrong-format-external]
Detectors/TRD/simulation/src/TrapSimulator.cxx:34: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/TRD/simulation/src/TrapSimulator.cxx:35: Wrong include format for external header TRandom.h [wrong-format-external]
Detectors/TRD/simulation/src/TrapSimulator.cxx:36: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/TRD/simulation/src/trap2raw.cxx`

```text
Detectors/TRD/simulation/src/trap2raw.cxx:22: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/KrClustererSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/KrClustererSpec.h:27: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/TRDGlobalTrackingSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/TRDGlobalTrackingSpec.h:19: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/TRD/workflow/include/TRDWorkflow/TRDGlobalTrackingSpec.h:21: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
Detectors/TRD/workflow/include/TRDWorkflow/TRDGlobalTrackingSpec.h:22: Incomplete absolute path GPUTRDTracker.h to GPU/GPUTracking/TRDTracking/GPUTRDTracker.h [incomplete-absolute-path]
Detectors/TRD/workflow/include/TRDWorkflow/TRDGlobalTrackingSpec.h:23: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
Detectors/TRD/workflow/include/TRDWorkflow/TRDGlobalTrackingSpec.h:36: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
Detectors/TRD/workflow/include/TRDWorkflow/TRDGlobalTrackingSpec.h:37: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
```

#### `Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDCalibReaderSpec.h`

```text
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDCalibReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDCalibReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDDigitReaderSpec.h`

```text
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDDigitReaderSpec.h:19: Wrong include format for project header SimulationDataFormat/IOMCTruthContainerView.h [wrong-format-local]
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDDigitReaderSpec.h:21: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDDigitReaderSpec.h:22: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDPHReaderSpec.h`

```text
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDPHReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDPHReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDTrackReaderSpec.h`

```text
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDTrackReaderSpec.h:24: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDTrackReaderSpec.h:25: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDTrackletReaderSpec.h`

```text
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDTrackletReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/workflow/io/include/TRDWorkflowIO/TRDTrackletReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/io/src/TRDCalibReaderSpec.cxx`

```text
Detectors/TRD/workflow/io/src/TRDCalibReaderSpec.cxx:18: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/io/src/TRDCalibratedTrackletWriterSpec.cxx`

```text
Detectors/TRD/workflow/io/src/TRDCalibratedTrackletWriterSpec.cxx:14: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
Detectors/TRD/workflow/io/src/TRDCalibratedTrackletWriterSpec.cxx:15: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
```

#### `Detectors/TRD/workflow/io/src/TRDDigitReaderSpec.cxx`

```text
Detectors/TRD/workflow/io/src/TRDDigitReaderSpec.cxx:18: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
Detectors/TRD/workflow/io/src/TRDDigitReaderSpec.cxx:20: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Detectors/TRD/workflow/io/src/TRDDigitReaderSpec.cxx:21: Wrong include format for project header SimulationDataFormat/ConstMCTruthContainer.h [wrong-format-local]
```

#### `Detectors/TRD/workflow/io/src/TRDDigitWriterSpec.cxx`

```text
Detectors/TRD/workflow/io/src/TRDDigitWriterSpec.cxx:20: Wrong include format for project header SimulationDataFormat/ConstMCTruthContainer.h [wrong-format-local]
Detectors/TRD/workflow/io/src/TRDDigitWriterSpec.cxx:21: Wrong include format for project header SimulationDataFormat/IOMCTruthContainerView.h [wrong-format-local]
```

#### `Detectors/TRD/workflow/io/src/TRDPHReaderSpec.cxx`

```text
Detectors/TRD/workflow/io/src/TRDPHReaderSpec.cxx:18: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/io/src/TRDTrackletReaderSpec.cxx`

```text
Detectors/TRD/workflow/io/src/TRDTrackletReaderSpec.cxx:18: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/io/src/TRDTrackletWriterSpec.cxx`

```text
Detectors/TRD/workflow/io/src/TRDTrackletWriterSpec.cxx:16: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
Detectors/TRD/workflow/io/src/TRDTrackletWriterSpec.cxx:17: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
```

#### `Detectors/TRD/workflow/src/TRDDigitizerSpec.cxx`

```text
Detectors/TRD/workflow/src/TRDDigitizerSpec.cxx:19: Wrong include format for external header TStopwatch.h [wrong-format-external]
Detectors/TRD/workflow/src/TRDDigitizerSpec.cxx:20: Wrong include format for external header TChain.h [wrong-format-external]
Detectors/TRD/workflow/src/TRDDigitizerSpec.cxx:22: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Detectors/TRD/workflow/src/TRDDigitizerSpec.cxx:23: Wrong include format for project header SimulationDataFormat/ConstMCTruthContainer.h [wrong-format-local]
```

#### `Detectors/TRD/workflow/src/TRDEventDisplayFeedSpec.cxx`

```text
Detectors/TRD/workflow/src/TRDEventDisplayFeedSpec.cxx:12: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx`

```text
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:47: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:48: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:49: Wrong include format for external header GPUChainTrackingGetters.inc [wrong-format-external]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:50: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:51: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:52: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:53: Incomplete absolute path GPUO2ConfigurableParam.h to GPU/GPUTracking/DataTypes/GPUO2ConfigurableParam.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:54: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:55: Incomplete absolute path GPUTRDDef.h to GPU/GPUTracking/DataTypes/GPUTRDDef.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:56: Incomplete absolute path GPUTRDTrack.h to GPU/GPUTracking/DataTypes/GPUTRDTrack.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:57: Incomplete absolute path GPUTRDTrackletWord.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:58: Incomplete absolute path GPUTRDInterfaces.h to GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:59: Incomplete absolute path GPUTRDGeometry.h to GPU/GPUTracking/TRDTracking/GPUTRDGeometry.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:60: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
Detectors/TRD/workflow/src/TRDGlobalTrackingSpec.cxx:61: Incomplete absolute path GPUTRDTrackerKernels.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackerKernels.h [incomplete-absolute-path]
```

#### `Detectors/TRD/workflow/src/TRDTrapSimulatorSpec.cxx`

```text
Detectors/TRD/workflow/src/TRDTrapSimulatorSpec.cxx:22: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/TRD/workflow/src/TRDTrapSimulatorSpec.cxx:29: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/TRD/workflow/src/TrackBasedCalibSpec.cxx`

```text
Detectors/TRD/workflow/src/TrackBasedCalibSpec.cxx:27: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/interface/include/ACTSInterface/ITrackingGeometryBuilder.h`

```text
Detectors/Upgrades/ALICE3/ACTS/interface/include/ACTSInterface/ITrackingGeometryBuilder.h:24: Wrong include format for external header Acts/Geometry/GeometryContext.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/include/ACTSInterface/ITrackingGeometryBuilder.h:25: Wrong include format for external header Acts/Geometry/TrackingGeometry.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/include/ACTSInterface/ITrackingGeometryBuilder.h:26: Wrong include format for external header Acts/Surfaces/SurfacePlacementBase.hpp [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/interface/include/ACTSInterface/MagneticFieldAdapter.h`

```text
Detectors/Upgrades/ALICE3/ACTS/interface/include/ACTSInterface/MagneticFieldAdapter.h:21: Wrong include format for external header Acts/MagneticField/MagneticFieldProvider.hpp [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/interface/include/ACTSInterface/SurfaceIndexMap.h`

```text
Detectors/Upgrades/ALICE3/ACTS/interface/include/ACTSInterface/SurfaceIndexMap.h:27: Wrong include format for external header Acts/Geometry/GeometryIdentifier.hpp [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/interface/include/ACTSInterface/TrackingGeometryManager.h`

```text
Detectors/Upgrades/ALICE3/ACTS/interface/include/ACTSInterface/TrackingGeometryManager.h:26: Wrong include format for external header Acts/Utilities/Logger.hpp [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/interface/include/ALICE3ACTS/TrkTGeoBlueprintBuilder.h`

```text
Detectors/Upgrades/ALICE3/ACTS/interface/include/ALICE3ACTS/TrkTGeoBlueprintBuilder.h:22: Wrong include format for external header Acts/Utilities/Logger.hpp [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/interface/src/MagneticFieldAdapter.cxx`

```text
Detectors/Upgrades/ALICE3/ACTS/interface/src/MagneticFieldAdapter.cxx:23: Wrong include format for external header Acts/Definitions/Units.hpp [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/interface/src/SurfaceIndexMap.cxx`

```text
Detectors/Upgrades/ALICE3/ACTS/interface/src/SurfaceIndexMap.cxx:25: Wrong include format for external header Acts/Definitions/Units.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/SurfaceIndexMap.cxx:26: Wrong include format for external header Acts/Geometry/GeometryContext.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/SurfaceIndexMap.cxx:27: Wrong include format for external header Acts/Geometry/TrackingGeometry.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/SurfaceIndexMap.cxx:28: Wrong include format for external header Acts/Surfaces/BoundaryTolerance.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/SurfaceIndexMap.cxx:29: Wrong include format for external header Acts/Surfaces/Surface.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/SurfaceIndexMap.cxx:30: Wrong include format for external header Acts/Surfaces/SurfacePlacementBase.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/SurfaceIndexMap.cxx:31: Wrong include format for external header ActsPlugins/Root/TGeoDetectorElement.hpp [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/interface/src/TrackingGeometryManager.cxx`

```text
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrackingGeometryManager.cxx:26: Wrong include format for external header Acts/Geometry/GeometryIdentifier.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrackingGeometryManager.cxx:27: Wrong include format for external header Acts/Geometry/TrackingVolume.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrackingGeometryManager.cxx:28: Wrong include format for external header Acts/Surfaces/Surface.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrackingGeometryManager.cxx:29: Wrong include format for external header ActsPlugins/Json/JsonMaterialDecorator.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrackingGeometryManager.cxx:30: Wrong include format for external header ActsPlugins/Json/MaterialMapJsonConverter.hpp [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx`

```text
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:19: Wrong include format for external header Acts/Definitions/Units.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:20: Wrong include format for external header Acts/Geometry/Blueprint.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:21: Wrong include format for external header Acts/Geometry/BlueprintOptions.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:22: Wrong include format for external header Acts/Geometry/ContainerBlueprintNode.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:23: Wrong include format for external header Acts/Geometry/CylinderVolumeBounds.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:24: Wrong include format for external header Acts/Geometry/GeometryIdentifierBlueprintNode.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:25: Wrong include format for external header Acts/Geometry/LayerBlueprintNode.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:26: Wrong include format for external header Acts/Geometry/TrackingVolume.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:27: Wrong include format for external header Acts/Geometry/VolumeAttachmentStrategy.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:28: Wrong include format for external header Acts/Geometry/VolumeResizeStrategy.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:29: Wrong include format for external header Acts/Surfaces/CylinderBounds.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:30: Wrong include format for external header Acts/Surfaces/Surface.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:31: Wrong include format for external header ActsPlugins/Root/TGeoAxes.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:32: Wrong include format for external header ActsPlugins/Root/TGeoDetectorElement.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:33: Wrong include format for external header ActsPlugins/Root/TGeoLayerBuilder.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:34: Wrong include format for external header ActsPlugins/Root/TGeoParser.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:47: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:48: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:49: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/interface/src/TrkTGeoBlueprintBuilder.cxx:50: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/macros/CheckActsTrackingGeometry.C`

```text
Detectors/Upgrades/ALICE3/ACTS/macros/CheckActsTrackingGeometry.C:41: Wrong include format for external header Acts/Definitions/Units.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/macros/CheckActsTrackingGeometry.C:42: Wrong include format for external header Acts/Geometry/TrackingGeometry.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/macros/CheckActsTrackingGeometry.C:43: Wrong include format for external header Acts/Surfaces/Surface.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/ACTS/macros/CheckActsTrackingGeometry.C:47: Wrong include format for external header ALICE3ACTS/Gen3BlueprintBuilder.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ACTS/workflow/include/ACTSWorkflow/ActsGeometryService.h`

```text
Detectors/Upgrades/ALICE3/ACTS/workflow/include/ACTSWorkflow/ActsGeometryService.h:24: Wrong include format for external header Acts/Geometry/TrackingGeometry.hpp [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/include/DataFormatsECal/Digit.h`

```text
Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/include/DataFormatsECal/Digit.h:21: Wrong include format for project header CommonDataFormat/TimeStamp.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/include/DataFormatsECal/MCLabel.h`

```text
Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/include/DataFormatsECal/MCLabel.h:20: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/src/Cluster.cxx`

```text
Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/src/Cluster.cxx:19: Wrong include format for project header DataFormatsECal/Cluster.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/src/Cluster.cxx:20: Wrong include format for project header DataFormatsECal/Digit.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/src/Digit.cxx`

```text
Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/src/Digit.cxx:17: Wrong include format for project header DataFormatsECal/Digit.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/src/MCLabel.cxx`

```text
Detectors/Upgrades/ALICE3/ECal/DataFormatsECal/src/MCLabel.cxx:17: Wrong include format for project header DataFormatsECal/MCLabel.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/base/include/ECalBase/ECalBaseParam.h`

```text
Detectors/Upgrades/ALICE3/ECal/base/include/ECalBase/ECalBaseParam.h:20: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/base/include/ECalBase/ECalBaseParam.h:21: Wrong include format for project header CommonUtils/ConfigurableParamHelper.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/base/include/ECalBase/GeometryTGeo.h`

```text
Detectors/Upgrades/ALICE3/ECal/base/include/ECalBase/GeometryTGeo.h:20: Wrong include format for project header DetectorsCommonDataFormats/DetMatrixCache.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/base/include/ECalBase/Hit.h`

```text
Detectors/Upgrades/ALICE3/ECal/base/include/ECalBase/Hit.h:20: Wrong include format for project header SimulationDataFormat/BaseHits.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/base/include/ECalBase/Hit.h:21: Wrong include format for project header CommonUtils/ShmAllocator.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/base/src/ECalBaseParam.cxx`

```text
Detectors/Upgrades/ALICE3/ECal/base/src/ECalBaseParam.cxx:17: Wrong include format for project header ECalBase/ECalBaseParam.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/base/src/Geometry.cxx`

```text
Detectors/Upgrades/ALICE3/ECal/base/src/Geometry.cxx:17: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/Upgrades/ALICE3/ECal/base/src/Geometry.cxx:20: Wrong include format for project header ECalBase/Geometry.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/base/src/Geometry.cxx:21: Wrong include format for project header ECalBase/ECalBaseParam.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/base/src/GeometryTGeo.cxx`

```text
Detectors/Upgrades/ALICE3/ECal/base/src/GeometryTGeo.cxx:17: Wrong include format for project header ECalBase/GeometryTGeo.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/base/src/Hit.cxx`

```text
Detectors/Upgrades/ALICE3/ECal/base/src/Hit.cxx:17: Wrong include format for project header ECalBase/Hit.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/reconstruction/include/ECalReconstruction/Clusterizer.h`

```text
Detectors/Upgrades/ALICE3/ECal/reconstruction/include/ECalReconstruction/Clusterizer.h:22: Wrong include format for project header DataFormatsECal/Digit.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/reconstruction/include/ECalReconstruction/Clusterizer.h:23: Wrong include format for project header DataFormatsECal/Cluster.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/reconstruction/src/Clusterizer.cxx`

```text
Detectors/Upgrades/ALICE3/ECal/reconstruction/src/Clusterizer.cxx:20: Wrong include format for project header ECalReconstruction/Clusterizer.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/reconstruction/src/Clusterizer.cxx:21: Wrong include format for project header ECalBase/Geometry.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/reconstruction/src/Clusterizer.cxx:22: Wrong include format for project header DataFormatsECal/Digit.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/reconstruction/src/Clusterizer.cxx:23: Wrong include format for project header DataFormatsECal/Cluster.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/simulation/include/ECalSimulation/Detector.h`

```text
Detectors/Upgrades/ALICE3/ECal/simulation/include/ECalSimulation/Detector.h:20: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/include/ECalSimulation/Detector.h:21: Wrong include format for project header ECalBase/Hit.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/include/ECalSimulation/Detector.h:22: Wrong include format for project header ECalBase/GeometryTGeo.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/simulation/include/ECalSimulation/Digitizer.h`

```text
Detectors/Upgrades/ALICE3/ECal/simulation/include/ECalSimulation/Digitizer.h:20: Wrong include format for project header ECalBase/Hit.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/include/ECalSimulation/Digitizer.h:21: Wrong include format for project header DataFormatsECal/Digit.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/include/ECalSimulation/Digitizer.h:22: Wrong include format for project header DataFormatsECal/MCLabel.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/include/ECalSimulation/Digitizer.h:23: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/simulation/src/Detector.cxx`

```text
Detectors/Upgrades/ALICE3/ECal/simulation/src/Detector.cxx:27: Wrong include format for project header DetectorsBase/Stack.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/src/Detector.cxx:28: Wrong include format for project header ECalBase/Hit.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/src/Detector.cxx:29: Wrong include format for project header ECalBase/ECalBaseParam.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/src/Detector.cxx:30: Wrong include format for project header ECalBase/Geometry.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/src/Detector.cxx:31: Wrong include format for project header ECalSimulation/Detector.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/ECal/simulation/src/Digitizer.cxx`

```text
Detectors/Upgrades/ALICE3/ECal/simulation/src/Digitizer.cxx:21: Wrong include format for project header ECalSimulation/Digitizer.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/src/Digitizer.cxx:22: Wrong include format for project header ECalBase/Hit.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/src/Digitizer.cxx:23: Wrong include format for project header ECalBase/Geometry.h [wrong-format-local]
Detectors/Upgrades/ALICE3/ECal/simulation/src/Digitizer.cxx:24: Wrong include format for project header DataFormatsECal/Digit.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/FCT/base/include/FCTBase/GeometryTGeo.h`

```text
Detectors/Upgrades/ALICE3/FCT/base/include/FCTBase/GeometryTGeo.h:30: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/FCT/base/src/GeometryTGeo.cxx`

```text
Detectors/Upgrades/ALICE3/FCT/base/src/GeometryTGeo.cxx:32: Wrong include format for external header TClass.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/base/src/GeometryTGeo.cxx:33: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/base/src/GeometryTGeo.cxx:34: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/base/src/GeometryTGeo.cxx:35: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/base/src/GeometryTGeo.cxx:36: Wrong include format for external header TMathBase.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/base/src/GeometryTGeo.cxx:37: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/base/src/GeometryTGeo.cxx:38: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/FCT/simulation/include/FCTSimulation/Detector.h`

```text
Detectors/Upgrades/ALICE3/FCT/simulation/include/FCTSimulation/Detector.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/include/FCTSimulation/Detector.h:24: Wrong include format for external header TArrayD.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/include/FCTSimulation/Detector.h:25: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/include/FCTSimulation/Detector.h:26: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/include/FCTSimulation/Detector.h:27: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/FCT/simulation/include/FCTSimulation/FCTLayer.h`

```text
Detectors/Upgrades/ALICE3/FCT/simulation/include/FCTSimulation/FCTLayer.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx`

```text
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:25: Wrong include format for external header FairDetector.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:27: Wrong include format for external header FairModule.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:28: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:29: Wrong include format for external header FairRun.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:30: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:31: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:32: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:34: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:35: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:36: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:37: Wrong include format for external header TGeoPcon.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:38: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:39: Wrong include format for external header TParticle.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:40: Wrong include format for external header TString.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:41: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:42: Wrong include format for external header TVirtualMCStack.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:43: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:44: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FCT/simulation/src/Detector.cxx:45: Wrong include format for external header TDatime.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/FCT/simulation/src/FCTLayer.cxx`

```text
Detectors/Upgrades/ALICE3/FCT/simulation/src/FCTLayer.cxx:29: Wrong include format for external header TMathBase.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/FD3/base/include/FD3Base/GeometryTGeo.h`

```text
Detectors/Upgrades/ALICE3/FD3/base/include/FD3Base/GeometryTGeo.h:14: Wrong include format for project header DetectorsCommonDataFormats/DetMatrixCache.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h`

```text
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:24: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:25: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:26: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx`

```text
Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx:26: Wrong include format for external header FairDetector.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx:28: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx:29: Wrong include format for external header FairRun.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx:30: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx:31: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx:32: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx:34: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx:35: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx:36: Wrong include format for external header TVector3.h [wrong-format-external]
Detectors/Upgrades/ALICE3/FD3/simulation/src/Detector.cxx:43: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/GlobalReconstruction/reconstruction/include/ALICE3GlobalReconstruction/TimeFrameGPU.h`

```text
Detectors/Upgrades/ALICE3/GlobalReconstruction/reconstruction/include/ALICE3GlobalReconstruction/TimeFrameGPU.h:20: Incomplete absolute path ITStrackingGPU/TimeFrameGPU.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h [incomplete-absolute-path]
```

#### `Detectors/Upgrades/ALICE3/GlobalReconstruction/reconstruction/include/ALICE3GlobalReconstruction/TrackerACTS.h`

```text
Detectors/Upgrades/ALICE3/GlobalReconstruction/reconstruction/include/ALICE3GlobalReconstruction/TrackerACTS.h:22: Wrong include format for external header Acts/Definitions/Units.hpp [wrong-format-external]
Detectors/Upgrades/ALICE3/GlobalReconstruction/reconstruction/include/ALICE3GlobalReconstruction/TrackerACTS.h:26: Wrong include format for external header TH2F.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/GlobalReconstruction/workflow/include/ALICE3GlobalReconstructionWorkflow/RecoWorkflow.h`

```text
Detectors/Upgrades/ALICE3/GlobalReconstruction/workflow/include/ALICE3GlobalReconstructionWorkflow/RecoWorkflow.h:16: Incomplete absolute path GPUDataTypesConfig.h to GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h [incomplete-absolute-path]
```

#### `Detectors/Upgrades/ALICE3/GlobalReconstruction/workflow/include/ALICE3GlobalReconstructionWorkflow/TrackerSpec.h`

```text
Detectors/Upgrades/ALICE3/GlobalReconstruction/workflow/include/ALICE3GlobalReconstructionWorkflow/TrackerSpec.h:27: Incomplete absolute path GPUDataTypesConfig.h to GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h [incomplete-absolute-path]
Detectors/Upgrades/ALICE3/GlobalReconstruction/workflow/include/ALICE3GlobalReconstructionWorkflow/TrackerSpec.h:31: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/GlobalReconstruction/workflow/src/TrackerSpecGPU.cxx`

```text
Detectors/Upgrades/ALICE3/GlobalReconstruction/workflow/src/TrackerSpecGPU.cxx:16: Incomplete absolute path ITStrackingGPU/TrackerTraitsGPU.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackerTraitsGPU.h [incomplete-absolute-path]
```

#### `Detectors/Upgrades/ALICE3/IOTOF/base/include/IOTOFBase/GeometryTGeo.h`

```text
Detectors/Upgrades/ALICE3/IOTOF/base/include/IOTOFBase/GeometryTGeo.h:18: Wrong include format for project header DetectorsCommonDataFormats/DetMatrixCache.h [wrong-format-local]
Detectors/Upgrades/ALICE3/IOTOF/base/include/IOTOFBase/GeometryTGeo.h:20: Wrong include format for project header IOTOFBase/IOTOFBaseParam.h [wrong-format-local]
Detectors/Upgrades/ALICE3/IOTOF/base/include/IOTOFBase/GeometryTGeo.h:21: Wrong include format for project header MathUtils/Cartesian.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/IOTOF/base/src/GeometryTGeo.cxx`

```text
Detectors/Upgrades/ALICE3/IOTOF/base/src/GeometryTGeo.cxx:12: Wrong include format for project header IOTOFBase/GeometryTGeo.h [wrong-format-local]
Detectors/Upgrades/ALICE3/IOTOF/base/src/GeometryTGeo.cxx:13: Wrong include format for project header IOTOFBase/IOTOFBaseParam.h [wrong-format-local]
Detectors/Upgrades/ALICE3/IOTOF/base/src/GeometryTGeo.cxx:14: Wrong include format for project header MathUtils/Utils.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/IOTOF/macros/CheckTopologiesIOTOF.C`

```text
Detectors/Upgrades/ALICE3/IOTOF/macros/CheckTopologiesIOTOF.C:22: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/Upgrades/ALICE3/IOTOF/macros/CheckTopologiesIOTOF.C:23: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/Upgrades/ALICE3/IOTOF/macros/CheckTopologiesIOTOF.C:24: Wrong include format for external header TGraphErrors.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/IOTOF/simulation/include/IOTOFSimulation/Chip.h`

```text
Detectors/Upgrades/ALICE3/IOTOF/simulation/include/IOTOFSimulation/Chip.h:23: Wrong include format for project header DataFormatsIOTOF/Digit.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/IOTOF/simulation/include/IOTOFSimulation/TF3Chip.h`

```text
Detectors/Upgrades/ALICE3/IOTOF/simulation/include/IOTOFSimulation/TF3Chip.h:16: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/IOTOF/simulation/src/TF3Chip.cxx`

```text
Detectors/Upgrades/ALICE3/IOTOF/simulation/src/TF3Chip.cxx:19: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Upgrades/ALICE3/IOTOF/simulation/src/TF3Chip.cxx:20: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/IOTOF/workflow/include/IOTOFWorkflow/DigitReaderSpec.h`

```text
Detectors/Upgrades/ALICE3/IOTOF/workflow/include/IOTOFWorkflow/DigitReaderSpec.h:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/Upgrades/ALICE3/IOTOF/workflow/include/IOTOFWorkflow/DigitReaderSpec.h:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/IOTOF/workflow/src/DigitReaderSpec.cxx`

```text
Detectors/Upgrades/ALICE3/IOTOF/workflow/src/DigitReaderSpec.cxx:14: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/MID/base/include/MI3Base/GeometryTGeo.h`

```text
Detectors/Upgrades/ALICE3/MID/base/include/MI3Base/GeometryTGeo.h:15: Wrong include format for project header DetectorsCommonDataFormats/DetMatrixCache.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/MID/base/src/GeometryTGeo.cxx`

```text
Detectors/Upgrades/ALICE3/MID/base/src/GeometryTGeo.cxx:12: Wrong include format for project header MI3Base/GeometryTGeo.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/Passive/include/Alice3DetectorsPassive/PassiveBase.h`

```text
Detectors/Upgrades/ALICE3/Passive/include/Alice3DetectorsPassive/PassiveBase.h:15: Wrong include format for external header FairModule.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/Passive/include/Alice3DetectorsPassive/Pipe.h`

```text
Detectors/Upgrades/ALICE3/Passive/include/Alice3DetectorsPassive/Pipe.h:15: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/Passive/src/Absorber.cxx`

```text
Detectors/Upgrades/ALICE3/Passive/src/Absorber.cxx:12: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Upgrades/ALICE3/Passive/src/Absorber.cxx:13: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Upgrades/ALICE3/Passive/src/Absorber.cxx:14: Wrong include format for project header Alice3DetectorsPassive/Absorber.h [wrong-format-local]
Detectors/Upgrades/ALICE3/Passive/src/Absorber.cxx:15: Wrong include format for project header Alice3DetectorsPassive/PassiveBaseParam.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/Passive/src/Magnet.cxx`

```text
Detectors/Upgrades/ALICE3/Passive/src/Magnet.cxx:12: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Upgrades/ALICE3/Passive/src/Magnet.cxx:13: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Upgrades/ALICE3/Passive/src/Magnet.cxx:14: Wrong include format for project header Alice3DetectorsPassive/Magnet.h [wrong-format-local]
Detectors/Upgrades/ALICE3/Passive/src/Magnet.cxx:15: Wrong include format for project header Alice3DetectorsPassive/PassiveBaseParam.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx`

```text
Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx:13: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx:14: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx:15: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx:16: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx:17: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx:18: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx:19: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx:20: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx:21: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/Upgrades/ALICE3/Passive/src/Pipe.cxx:22: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/RICH/base/include/RICHBase/GeometryTGeo.h`

```text
Detectors/Upgrades/ALICE3/RICH/base/include/RICHBase/GeometryTGeo.h:15: Wrong include format for project header DetectorsCommonDataFormats/DetMatrixCache.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/RICH/base/src/GeometryTGeo.cxx`

```text
Detectors/Upgrades/ALICE3/RICH/base/src/GeometryTGeo.cxx:12: Wrong include format for project header RICHBase/GeometryTGeo.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/FT3/base/src/GeometryTGeo.cxx`

```text
Detectors/Upgrades/ALICE3/TRKFT3/FT3/base/src/GeometryTGeo.cxx:13: Wrong include format for project header FT3Base/GeometryTGeo.h [wrong-format-local]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/base/src/GeometryTGeo.cxx:24: Wrong include format for external header TClass.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/base/src/GeometryTGeo.cxx:25: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/base/src/GeometryTGeo.cxx:26: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/base/src/GeometryTGeo.cxx:27: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/base/src/GeometryTGeo.cxx:28: Wrong include format for external header TMathBase.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/base/src/GeometryTGeo.cxx:29: Wrong include format for external header TObjArray.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/base/src/GeometryTGeo.cxx:30: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/include/FT3Simulation/Detector.h`

```text
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/include/FT3Simulation/Detector.h:18: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/include/FT3Simulation/Detector.h:25: Wrong include format for external header TArrayD.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/include/FT3Simulation/Detector.h:26: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/include/FT3Simulation/Detector.h:27: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/include/FT3Simulation/Detector.h:28: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/include/FT3Simulation/FT3Layer.h`

```text
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/include/FT3Simulation/FT3Layer.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx`

```text
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:26: Wrong include format for external header FairDetector.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:27: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:28: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:29: Wrong include format for external header FairRun.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:30: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:31: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:33: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:34: Wrong include format for external header TGeoPcon.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:35: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:36: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:37: Wrong include format for external header TString.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:38: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/Detector.cxx:39: Wrong include format for external header TVirtualMCStack.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/FT3Layer.cxx`

```text
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/FT3Layer.cxx:29: Wrong include format for external header TMathBase.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/FT3Module.cxx`

```text
Detectors/Upgrades/ALICE3/TRKFT3/FT3/simulation/src/FT3Module.cxx:23: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/TRK/base/include/TRKBase/GeometryTGeo.h`

```text
Detectors/Upgrades/ALICE3/TRKFT3/TRK/base/include/TRKBase/GeometryTGeo.h:16: Wrong include format for project header DetectorsCommonDataFormats/DetMatrixCache.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/TRK/base/src/GeometryTGeo.cxx`

```text
Detectors/Upgrades/ALICE3/TRKFT3/TRK/base/src/GeometryTGeo.cxx:12: Wrong include format for project header TRKBase/GeometryTGeo.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/TRKServices.cxx`

```text
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/TRKServices.cxx:12: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/TRKServices.cxx:13: Wrong include format for project header Framework/Logger.h [wrong-format-local]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/TRKServices.cxx:22: Wrong include format for project header TRKBase/GeometryTGeo.h [wrong-format-local]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/TRKServices.cxx:23: Wrong include format for project header TRKBase/Specs.h [wrong-format-local]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/TRKServices.cxx:24: Wrong include format for project header TRKBase/TRKBaseParam.h [wrong-format-local]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/TRKServices.cxx:25: Wrong include format for project header TRKSimulation/TRKServices.h [wrong-format-local]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/VDGeometryBuilder.cxx`

```text
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/VDGeometryBuilder.cxx:20: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/VDGeometryBuilder.cxx:21: Wrong include format for external header TGeoManager.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/VDLayer.cxx`

```text
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/VDLayer.cxx:18: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/VDLayer.cxx:19: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/VDLayer.cxx:20: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/VDLayer.cxx:21: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/VDLayer.cxx:22: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/TRK/simulation/src/VDLayer.cxx:24: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/common/simulation/include/TRKFT3Simulation/Digitizer.h`

```text
Detectors/Upgrades/ALICE3/TRKFT3/common/simulation/include/TRKFT3Simulation/Digitizer.h:22: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/common/simulation/include/TRKFT3Simulation/Digitizer.h:23: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/common/workflow/include/TRKWorkflow/ClusterReaderSpec.h`

```text
Detectors/Upgrades/ALICE3/TRKFT3/common/workflow/include/TRKWorkflow/ClusterReaderSpec.h:22: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/common/workflow/include/TRKWorkflow/ClusterReaderSpec.h:23: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/common/workflow/include/TRKWorkflow/DigitReaderSpec.h`

```text
Detectors/Upgrades/ALICE3/TRKFT3/common/workflow/include/TRKWorkflow/DigitReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/Upgrades/ALICE3/TRKFT3/common/workflow/include/TRKWorkflow/DigitReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/Upgrades/ALICE3/TRKFT3/common/workflow/src/DigitReaderSpec.cxx`

```text
Detectors/Upgrades/ALICE3/TRKFT3/common/workflow/src/DigitReaderSpec.cxx:14: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/base/include/ITS3Base/SpecsV2.h`

```text
Detectors/Upgrades/ITS3/base/include/ITS3Base/SpecsV2.h:20: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/macros/test/CheckChipResponseFile.C`

```text
Detectors/Upgrades/ITS3/macros/test/CheckChipResponseFile.C:31: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/macros/test/CheckDigitsDensity.C`

```text
Detectors/Upgrades/ITS3/macros/test/CheckDigitsDensity.C:43: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/macros/test/CheckDigitsITS3.C`

```text
Detectors/Upgrades/ITS3/macros/test/CheckDigitsITS3.C:40: Wrong include format for external header fairlogger/Logger.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C`

```text
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:14: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:15: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:16: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:17: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:18: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:19: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:20: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:21: Wrong include format for external header TGLViewer.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:22: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:24: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:25: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:26: Wrong include format for external header TH1D.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:27: Wrong include format for external header TH2D.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:28: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:29: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:30: Wrong include format for external header TRandom3.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:31: Wrong include format for external header TLine.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegment.C:32: Wrong include format for external header TArc.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C`

```text
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:17: Wrong include format for external header TArc.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:18: Wrong include format for external header TCanvas.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:19: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:20: Wrong include format for external header TGaxis.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:21: Wrong include format for external header TGraph.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:22: Wrong include format for external header TH2F.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:23: Wrong include format for external header TNtuple.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:24: Wrong include format for external header TROOT.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:25: Wrong include format for external header TString.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:26: Wrong include format for external header TStyle.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckMosaixSegmentTrans.C:27: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/macros/test/CheckROFs.C`

```text
Detectors/Upgrades/ITS3/macros/test/CheckROFs.C:18: Wrong include format for external header TEfficiency.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/macros/test/CheckTracksITS3.C`

```text
Detectors/Upgrades/ITS3/macros/test/CheckTracksITS3.C:18: Wrong include format for external header TEfficiency.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CheckTracksITS3.C:26: Wrong include format for external header TGeoGlobalMagField.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/macros/test/CorrTracksClusters.C`

```text
Detectors/Upgrades/ITS3/macros/test/CorrTracksClusters.C:14: Wrong include format for external header TEfficiency.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/macros/test/CreateITS3StaticDeadMap.C`

```text
Detectors/Upgrades/ITS3/macros/test/CreateITS3StaticDeadMap.C:16: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/CreateITS3StaticDeadMap.C:17: Wrong include format for external header TError.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/macros/test/TestSensorGeometry.C`

```text
Detectors/Upgrades/ITS3/macros/test/TestSensorGeometry.C:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/TestSensorGeometry.C:18: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/TestSensorGeometry.C:19: Wrong include format for external header TGeoMaterial.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/TestSensorGeometry.C:20: Wrong include format for external header TGeoMedium.h [wrong-format-external]
Detectors/Upgrades/ITS3/macros/test/TestSensorGeometry.C:21: Wrong include format for external header TList.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/reconstruction/src/BuildTopologyDictionary.cxx`

```text
Detectors/Upgrades/ITS3/reconstruction/src/BuildTopologyDictionary.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/simulation/include/ITS3Simulation/DescriptorInnerBarrelITS3.h`

```text
Detectors/Upgrades/ITS3/simulation/include/ITS3Simulation/DescriptorInnerBarrelITS3.h:23: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/simulation/include/ITS3Simulation/Digitizer.h`

```text
Detectors/Upgrades/ITS3/simulation/include/ITS3Simulation/Digitizer.h:21: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/Upgrades/ITS3/simulation/include/ITS3Simulation/Digitizer.h:22: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/simulation/include/ITS3Simulation/ITS3Services.h`

```text
Detectors/Upgrades/ITS3/simulation/include/ITS3Simulation/ITS3Services.h:19: Wrong include format for external header TGeoVolume.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/simulation/src/ITS3Layer.cxx`

```text
Detectors/Upgrades/ITS3/simulation/src/ITS3Layer.cxx:17: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/Upgrades/ITS3/simulation/src/ITS3Layer.cxx:18: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/Upgrades/ITS3/simulation/src/ITS3Layer.cxx:19: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/workflow/include/ITS3Workflow/RecoWorkflow.h`

```text
Detectors/Upgrades/ITS3/workflow/include/ITS3Workflow/RecoWorkflow.h:19: Incomplete absolute path GPUDataTypesConfig.h to GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h [incomplete-absolute-path]
```

#### `Detectors/Upgrades/ITS3/workflow/include/ITS3Workflow/TrackerSpec.h`

```text
Detectors/Upgrades/ITS3/workflow/include/ITS3Workflow/TrackerSpec.h:26: Incomplete absolute path GPUDataTypesConfig.h to GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h [incomplete-absolute-path]
Detectors/Upgrades/ITS3/workflow/include/ITS3Workflow/TrackerSpec.h:29: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `Detectors/Upgrades/ITS3/workflow/src/its3-reco-workflow.cxx`

```text
Detectors/Upgrades/ITS3/workflow/src/its3-reco-workflow.cxx:21: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
Detectors/Upgrades/ITS3/workflow/src/its3-reco-workflow.cxx:22: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
Detectors/Upgrades/ITS3/workflow/src/its3-reco-workflow.cxx:23: Incomplete absolute path GPUChainITS.h to GPU/GPUTracking/Global/GPUChainITS.h [incomplete-absolute-path]
```

#### `Detectors/Vertexing/StrangenessTracking/include/StrangenessTracking/IndexTableUtils.h`

```text
Detectors/Vertexing/StrangenessTracking/include/StrangenessTracking/IndexTableUtils.h:18: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/Vertexing/include/DetectorsVertexing/PVertexer.h`

```text
Detectors/Vertexing/include/DetectorsVertexing/PVertexer.h:36: Wrong include format for external header gsl/span [wrong-format-external]
```

#### `Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h`

```text
Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h:19: Wrong include format for external header gsl/span [wrong-format-external]
```

#### `Detectors/Vertexing/include/DetectorsVertexing/SVertexer.h`

```text
Detectors/Vertexing/include/DetectorsVertexing/SVertexer.h:18: Wrong include format for external header gsl/span [wrong-format-external]
Detectors/Vertexing/include/DetectorsVertexing/SVertexer.h:37: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
```

#### `Detectors/Vertexing/include/DetectorsVertexing/VertexTrackMatcher.h`

```text
Detectors/Vertexing/include/DetectorsVertexing/VertexTrackMatcher.h:19: Wrong include format for external header gsl/span [wrong-format-external]
```

#### `Detectors/Vertexing/src/PVertexer.cxx`

```text
Detectors/Vertexing/src/PVertexer.cxx:18: Wrong include format for external header Math/SMatrix.h [wrong-format-external]
Detectors/Vertexing/src/PVertexer.cxx:19: Wrong include format for external header Math/SVector.h [wrong-format-external]
```

#### `Detectors/Vertexing/src/SVertexer.cxx`

```text
Detectors/Vertexing/src/SVertexer.cxx:21: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `Detectors/ZDC/base/include/ZDCBase/Geometry.h`

```text
Detectors/ZDC/base/include/ZDCBase/Geometry.h:16: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Detectors/ZDC/calib/src/ZDCDCSProcessor.cxx`

```text
Detectors/ZDC/calib/src/ZDCDCSProcessor.cxx:12: Wrong include format for external header Rtypes.h [wrong-format-external]
Detectors/ZDC/calib/src/ZDCDCSProcessor.cxx:20: Wrong include format for project header ZDCCalib/ZDCDCSProcessor.h [wrong-format-local]
```

#### `Detectors/ZDC/calib/testWorkflow/DataGeneratorSpec.h`

```text
Detectors/ZDC/calib/testWorkflow/DataGeneratorSpec.h:26: Wrong include format for external header DataFormatsZDC/CalibInfoZDC.h [wrong-format-external]
```

#### `Detectors/ZDC/macro/CreateInterCalibConfig.C`

```text
Detectors/ZDC/macro/CreateInterCalibConfig.C:16: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ZDC/macro/InspectCCDBFile.C`

```text
Detectors/ZDC/macro/InspectCCDBFile.C:1: Wrong include format for external header TDirectory.h [wrong-format-external]
Detectors/ZDC/macro/InspectCCDBFile.C:2: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/ZDC/macro/InspectCCDBFile.C:3: Wrong include format for external header TKey.h [wrong-format-external]
Detectors/ZDC/macro/InspectCCDBFile.C:4: Wrong include format for external header TObject.h [wrong-format-external]
Detectors/ZDC/macro/InspectCCDBFile.C:5: Wrong include format for external header TString.h [wrong-format-external]
Detectors/ZDC/macro/InspectCCDBFile.C:6: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/ZDC/macro/makeZDCCCDBEntryForDCS.C`

```text
Detectors/ZDC/macro/makeZDCCCDBEntryForDCS.C:14: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Detectors/ZDC/raw/include/ZDCRaw/RawReaderZDC.h`

```text
Detectors/ZDC/raw/include/ZDCRaw/RawReaderZDC.h:19: Wrong include format for project header CommonDataFormat/InteractionRecord.h [wrong-format-local]
Detectors/ZDC/raw/include/ZDCRaw/RawReaderZDC.h:20: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Detectors/ZDC/simulation/include/ZDCSimulation/Detector.h`

```text
Detectors/ZDC/simulation/include/ZDCSimulation/Detector.h:16: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ZDC/simulation/include/ZDCSimulation/Detector.h:23: Wrong include format for external header TParticle.h [wrong-format-external]
```

#### `Detectors/ZDC/simulation/src/Detector.cxx`

```text
Detectors/ZDC/simulation/src/Detector.cxx:14: Wrong include format for external header FairRootManager.h [wrong-format-external]
Detectors/ZDC/simulation/src/Detector.cxx:15: Wrong include format for external header FairVolume.h [wrong-format-external]
Detectors/ZDC/simulation/src/Detector.cxx:21: Wrong include format for external header TMath.h [wrong-format-external]
Detectors/ZDC/simulation/src/Detector.cxx:22: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/ZDC/simulation/src/Detector.cxx:23: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/ZDC/simulation/src/Detector.cxx:24: Wrong include format for external header TGeoTube.h [wrong-format-external]
Detectors/ZDC/simulation/src/Detector.cxx:25: Wrong include format for external header TGeoCone.h [wrong-format-external]
Detectors/ZDC/simulation/src/Detector.cxx:26: Wrong include format for external header TGeoCompositeShape.h [wrong-format-external]
Detectors/ZDC/simulation/src/Detector.cxx:27: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Detectors/ZDC/simulation/src/Detector.cxx:28: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Detectors/ZDC/workflow/include/ZDCWorkflow/DigitReaderSpec.h`

```text
Detectors/ZDC/workflow/include/ZDCWorkflow/DigitReaderSpec.h:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/ZDC/workflow/include/ZDCWorkflow/DigitReaderSpec.h:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/ZDC/workflow/include/ZDCWorkflow/RecEventReaderSpec.h`

```text
Detectors/ZDC/workflow/include/ZDCWorkflow/RecEventReaderSpec.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/ZDC/workflow/include/ZDCWorkflow/RecEventReaderSpec.h:18: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/ZDC/workflow/include/ZDCWorkflow/RecoReaderSpec.h`

```text
Detectors/ZDC/workflow/include/ZDCWorkflow/RecoReaderSpec.h:15: Wrong include format for external header TFile.h [wrong-format-external]
Detectors/ZDC/workflow/include/ZDCWorkflow/RecoReaderSpec.h:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/ZDC/workflow/src/DigitReaderSpec.cxx`

```text
Detectors/ZDC/workflow/src/DigitReaderSpec.cxx:16: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `Detectors/gconfig/UserDecay.C`

```text
Detectors/gconfig/UserDecay.C:11: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
Detectors/gconfig/UserDecay.C:12: Wrong include format for external header TParticlePDG.h [wrong-format-external]
Detectors/gconfig/UserDecay.C:13: Wrong include format for external header TVirtualMC.h [wrong-format-external]
```

#### `Detectors/gconfig/commonConfig.C`

```text
Detectors/gconfig/commonConfig.C:8: Wrong include format for external header TVirtualMC.h [wrong-format-external]
```

#### `Detectors/gconfig/g3Config.C`

```text
Detectors/gconfig/g3Config.C:14: Wrong include format for external header TGeant3.h [wrong-format-external]
Detectors/gconfig/g3Config.C:15: Wrong include format for external header TGeant3TGeo.h [wrong-format-external]
Detectors/gconfig/g3Config.C:16: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/gconfig/g3Config.C:19: Wrong include format for external header commonConfig.C [wrong-format-external]
```

#### `Detectors/gconfig/g3libs.C`

```text
Detectors/gconfig/g3libs.C:11: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Detectors/gconfig/g4Config.C`

```text
Detectors/gconfig/g4Config.C:57: Wrong include format for external header TGeant4.h [wrong-format-external]
Detectors/gconfig/g4Config.C:58: Wrong include format for external header TString.h [wrong-format-external]
Detectors/gconfig/g4Config.C:59: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/gconfig/g4Config.C:60: Wrong include format for external header TSystem.h [wrong-format-external]
Detectors/gconfig/g4Config.C:61: Wrong include format for external header TG4RunConfiguration.h [wrong-format-external]
Detectors/gconfig/g4Config.C:66: Wrong include format for external header G4ScoringManager.hh [wrong-format-external]
Detectors/gconfig/g4Config.C:67: Wrong include format for external header G4VScoringMesh.hh [wrong-format-external]
Detectors/gconfig/g4Config.C:72: Wrong include format for external header commonConfig.C [wrong-format-external]
```

#### `Detectors/gconfig/include/SimSetup/G4LocalFieldConstruction.h`

```text
Detectors/gconfig/include/SimSetup/G4LocalFieldConstruction.h:15: Wrong include format for external header TG4VUserPostDetConstruction.h [wrong-format-external]
```

#### `Detectors/gconfig/include/SimSetup/G4RunConfiguration.h`

```text
Detectors/gconfig/include/SimSetup/G4RunConfiguration.h:15: Wrong include format for external header TG4RunConfiguration.h [wrong-format-external]
```

#### `Detectors/gconfig/src/FlukaConfig.cxx`

```text
Detectors/gconfig/src/FlukaConfig.cxx:12: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/gconfig/src/FlukaConfig.cxx:17: Wrong include format for external header FairModule.h [wrong-format-external]
Detectors/gconfig/src/FlukaConfig.cxx:20: Explicit relative path ../commonConfig.C [explicit-relative-path]
Detectors/gconfig/src/FlukaConfig.cxx:20: Not a header suffix in ../commonConfig.C [suspicious-suffix]
Detectors/gconfig/src/FlukaConfig.cxx:20: Wrong include format for external header ../commonConfig.C [wrong-format-external]
```

#### `Detectors/gconfig/src/G3Config.cxx`

```text
Detectors/gconfig/src/G3Config.cxx:12: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/gconfig/src/G3Config.cxx:13: Wrong include format for external header TGeant3.h [wrong-format-external]
Detectors/gconfig/src/G3Config.cxx:14: Wrong include format for external header TGeant3TGeo.h [wrong-format-external]
Detectors/gconfig/src/G3Config.cxx:18: Wrong include format for external header FairModule.h [wrong-format-external]
Detectors/gconfig/src/G3Config.cxx:29: Explicit relative path ../g3Config.C [explicit-relative-path]
Detectors/gconfig/src/G3Config.cxx:29: Not a header suffix in ../g3Config.C [suspicious-suffix]
Detectors/gconfig/src/G3Config.cxx:29: Wrong include format for external header ../g3Config.C [wrong-format-external]
```

#### `Detectors/gconfig/src/G4Config.cxx`

```text
Detectors/gconfig/src/G4Config.cxx:12: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/gconfig/src/G4Config.cxx:17: Wrong include format for external header TGeant4.h [wrong-format-external]
Detectors/gconfig/src/G4Config.cxx:18: Wrong include format for external header TG4RunConfiguration.h [wrong-format-external]
Detectors/gconfig/src/G4Config.cxx:19: Wrong include format for external header FairModule.h [wrong-format-external]
Detectors/gconfig/src/G4Config.cxx:31: Explicit relative path ../g4Config.C [explicit-relative-path]
Detectors/gconfig/src/G4Config.cxx:31: Not a header suffix in ../g4Config.C [suspicious-suffix]
Detectors/gconfig/src/G4Config.cxx:31: Wrong include format for external header ../g4Config.C [wrong-format-external]
```

#### `Detectors/gconfig/src/G4LocalFieldConstruction.cxx`

```text
Detectors/gconfig/src/G4LocalFieldConstruction.cxx:15: Wrong include format for external header TG4GeometryManager.h [wrong-format-external]
```

#### `Detectors/gconfig/src/MCReplayConfig.cxx`

```text
Detectors/gconfig/src/MCReplayConfig.cxx:12: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/gconfig/src/MCReplayConfig.cxx:13: Wrong include format for external header MCReplay/MCReplayEngine.h [wrong-format-external]
Detectors/gconfig/src/MCReplayConfig.cxx:18: Wrong include format for external header FairModule.h [wrong-format-external]
Detectors/gconfig/src/MCReplayConfig.cxx:20: Explicit relative path ../commonConfig.C [explicit-relative-path]
Detectors/gconfig/src/MCReplayConfig.cxx:20: Not a header suffix in ../commonConfig.C [suspicious-suffix]
Detectors/gconfig/src/MCReplayConfig.cxx:20: Wrong include format for external header ../commonConfig.C [wrong-format-external]
```

#### `Detectors/gconfig/src/O2MonopolePhysics.cxx`

```text
Detectors/gconfig/src/O2MonopolePhysics.cxx:41: Wrong include format for external header TG4ComposedPhysicsList.h [wrong-format-external]
```

#### `Detectors/gconfig/src/O2TrivialMCConfig.cxx`

```text
Detectors/gconfig/src/O2TrivialMCConfig.cxx:11: Wrong include format for external header FairRunSim.h [wrong-format-external]
Detectors/gconfig/src/O2TrivialMCConfig.cxx:16: Wrong include format for external header FairModule.h [wrong-format-external]
Detectors/gconfig/src/O2TrivialMCConfig.cxx:18: Explicit relative path ../commonConfig.C [explicit-relative-path]
Detectors/gconfig/src/O2TrivialMCConfig.cxx:18: Not a header suffix in ../commonConfig.C [suspicious-suffix]
Detectors/gconfig/src/O2TrivialMCConfig.cxx:18: Wrong include format for external header ../commonConfig.C [wrong-format-external]
```

#### `Detectors/gconfig/src/SimSetup.cxx`

```text
Detectors/gconfig/src/SimSetup.cxx:14: Wrong include format for external header TVirtualMC.h [wrong-format-external]
```

#### `Detectors/gconfig/src/VecGeomChecks.cxx`

```text
Detectors/gconfig/src/VecGeomChecks.cxx:14: Wrong include format for external header TGeoBBox.h [wrong-format-external]
Detectors/gconfig/src/VecGeomChecks.cxx:15: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/gconfig/src/VecGeomChecks.cxx:16: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
Detectors/gconfig/src/VecGeomChecks.cxx:17: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/gconfig/src/VecGeomChecks.cxx:18: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/gconfig/src/VecGeomChecks.cxx:19: Wrong include format for external header TRandom3.h [wrong-format-external]
```

#### `Detectors/gconfig/src/VecGeomG4Map.cxx`

```text
Detectors/gconfig/src/VecGeomG4Map.cxx:14: Wrong include format for external header TG4RootDetectorConstruction.h [wrong-format-external]
Detectors/gconfig/src/VecGeomG4Map.cxx:16: Wrong include format for external header G4PhysicalVolumeStore.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomG4Map.cxx:17: Wrong include format for external header G4VPhysicalVolume.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomG4Map.cxx:19: Wrong include format for external header TGeoManager.h [wrong-format-external]
Detectors/gconfig/src/VecGeomG4Map.cxx:20: Wrong include format for external header TGeoNode.h [wrong-format-external]
Detectors/gconfig/src/VecGeomG4Map.cxx:21: Wrong include format for external header TGeoVolume.h [wrong-format-external]
Detectors/gconfig/src/VecGeomG4Map.cxx:22: Wrong include format for external header TString.h [wrong-format-external]
Detectors/gconfig/src/VecGeomG4Map.cxx:24: Wrong include format for external header TGeo2VecGeom/RootGeoManager.h [wrong-format-external]
```

#### `Detectors/gconfig/src/VecGeomG4Navigator.cxx`

```text
Detectors/gconfig/src/VecGeomG4Navigator.cxx:14: Wrong include format for external header G4Exception.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomG4Navigator.cxx:15: Wrong include format for external header G4TouchableHistory.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomG4Navigator.cxx:16: Wrong include format for external header G4VPhysicalVolume.hh [wrong-format-external]
```

#### `Detectors/gconfig/src/VecGeomG4NavigatorBase.cxx`

```text
Detectors/gconfig/src/VecGeomG4NavigatorBase.cxx:14: Wrong include format for external header G4VPhysicalVolume.hh [wrong-format-external]
```

#### `Detectors/gconfig/src/VecGeomG4NavigatorBase.h`

```text
Detectors/gconfig/src/VecGeomG4NavigatorBase.h:17: Wrong include format for external header G4Navigator.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomG4NavigatorBase.h:18: Wrong include format for external header G4SystemOfUnits.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomG4NavigatorBase.h:19: Wrong include format for external header G4ThreeVector.hh [wrong-format-external]
```

#### `Detectors/gconfig/src/VecGeomG4PropagatingNavigator.cxx`

```text
Detectors/gconfig/src/VecGeomG4PropagatingNavigator.cxx:14: Wrong include format for external header G4TouchableHistory.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomG4PropagatingNavigator.cxx:15: Wrong include format for external header G4VPhysicalVolume.hh [wrong-format-external]
```

#### `Detectors/gconfig/src/VecGeomNavigation.cxx`

```text
Detectors/gconfig/src/VecGeomNavigation.cxx:31: Wrong include format for external header TG4RootDetectorConstruction.h [wrong-format-external]
Detectors/gconfig/src/VecGeomNavigation.cxx:32: Wrong include format for external header TG4RootNavMgr.h [wrong-format-external]
Detectors/gconfig/src/VecGeomNavigation.cxx:34: Wrong include format for external header G4EventManager.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomNavigation.cxx:35: Wrong include format for external header G4FieldManager.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomNavigation.cxx:36: Wrong include format for external header G4PropagatorInField.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomNavigation.cxx:37: Wrong include format for external header G4SteppingManager.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomNavigation.cxx:38: Wrong include format for external header G4TrackingManager.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomNavigation.cxx:39: Wrong include format for external header G4TransportationManager.hh [wrong-format-external]
Detectors/gconfig/src/VecGeomNavigation.cxx:41: Wrong include format for external header TMCManager.h [wrong-format-external]
Detectors/gconfig/src/VecGeomNavigation.cxx:42: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

### EventVisualisation

#### `EventVisualisation/Base/include/EventVisualisationBase/DataSource.h`

```text
EventVisualisation/Base/include/EventVisualisationBase/DataSource.h:20: Wrong include format for project header EventVisualisationDataConverter/VisualisationConstants.h [wrong-format-local]
EventVisualisation/Base/include/EventVisualisationBase/DataSource.h:21: Wrong include format for project header EventVisualisationBase/DataReader.h [wrong-format-local]
EventVisualisation/Base/include/EventVisualisationBase/DataSource.h:22: Wrong include format for project header EventVisualisationDataConverter/VisualisationEvent.h [wrong-format-local]
```

#### `EventVisualisation/Base/include/EventVisualisationBase/DataSourceOffline.h`

```text
EventVisualisation/Base/include/EventVisualisationBase/DataSourceOffline.h:19: Wrong include format for project header EventVisualisationBase/DataSource.h [wrong-format-local]
EventVisualisation/Base/include/EventVisualisationBase/DataSourceOffline.h:20: Wrong include format for project header EventVisualisationBase/DataReader.h [wrong-format-local]
EventVisualisation/Base/include/EventVisualisationBase/DataSourceOffline.h:21: Wrong include format for project header EventVisualisationBase/DataSourceOnline.h [wrong-format-local]
EventVisualisation/Base/include/EventVisualisationBase/DataSourceOffline.h:22: Wrong include format for project header EventVisualisationBase/FileWatcher.h [wrong-format-local]
```

#### `EventVisualisation/Base/include/EventVisualisationBase/DataSourceOnline.h`

```text
EventVisualisation/Base/include/EventVisualisationBase/DataSourceOnline.h:19: Wrong include format for project header EventVisualisationBase/DataSource.h [wrong-format-local]
EventVisualisation/Base/include/EventVisualisationBase/DataSourceOnline.h:20: Wrong include format for project header EventVisualisationBase/DataReader.h [wrong-format-local]
EventVisualisation/Base/include/EventVisualisationBase/DataSourceOnline.h:21: Wrong include format for project header EventVisualisationBase/FileWatcher.h [wrong-format-local]
```

#### `EventVisualisation/Base/src/DataSource.cxx`

```text
EventVisualisation/Base/src/DataSource.cxx:16: Wrong include format for project header EventVisualisationBase/DataSource.h [wrong-format-local]
```

#### `EventVisualisation/Base/src/DataSourceOffline.cxx`

```text
EventVisualisation/Base/src/DataSourceOffline.cxx:16: Wrong include format for project header EventVisualisationBase/DataSourceOffline.h [wrong-format-local]
```

#### `EventVisualisation/Base/src/DataSourceOnline.cxx`

```text
EventVisualisation/Base/src/DataSourceOnline.cxx:16: Wrong include format for project header EventVisualisationBase/DataSourceOnline.h [wrong-format-local]
```

#### `EventVisualisation/DataConverter/include/EventVisualisationDataConverter/VisualisationCalo.h`

```text
EventVisualisation/DataConverter/include/EventVisualisationDataConverter/VisualisationCalo.h:20: Wrong include format for external header rapidjson/document.h [wrong-format-external]
```

#### `EventVisualisation/DataConverter/include/EventVisualisationDataConverter/VisualisationCluster.h`

```text
EventVisualisation/DataConverter/include/EventVisualisationDataConverter/VisualisationCluster.h:21: Wrong include format for external header rapidjson/document.h [wrong-format-external]
```

#### `EventVisualisation/DataConverter/include/EventVisualisationDataConverter/VisualisationTrack.h`

```text
EventVisualisation/DataConverter/include/EventVisualisationDataConverter/VisualisationTrack.h:25: Wrong include format for external header rapidjson/document.h [wrong-format-external]
```

#### `EventVisualisation/DataConverter/src/VisualisationEventJSONSerializer.cxx`

```text
EventVisualisation/DataConverter/src/VisualisationEventJSONSerializer.cxx:23: Wrong include format for external header rapidjson/document.h [wrong-format-external]
EventVisualisation/DataConverter/src/VisualisationEventJSONSerializer.cxx:24: Wrong include format for external header rapidjson/prettywriter.h [wrong-format-external]
EventVisualisation/DataConverter/src/VisualisationEventJSONSerializer.cxx:25: Wrong include format for external header rapidjson/stringbuffer.h [wrong-format-external]
```

#### `EventVisualisation/DataConverter/src/converter.cxx`

```text
EventVisualisation/DataConverter/src/converter.cxx:19: Wrong include format for project header EventVisualisationDataConverter/Location.h [wrong-format-local]
EventVisualisation/DataConverter/src/converter.cxx:20: Wrong include format for project header EventVisualisationDataConverter/VisualisationEventJSONSerializer.h [wrong-format-local]
EventVisualisation/DataConverter/src/converter.cxx:21: Wrong include format for project header EventVisualisationDataConverter/VisualisationEventROOTSerializer.h [wrong-format-local]
EventVisualisation/DataConverter/src/converter.cxx:22: Wrong include format for project header EventVisualisationDataConverter/VisualisationEventOpenGLSerializer.h [wrong-format-local]
EventVisualisation/DataConverter/src/converter.cxx:23: Wrong include format for project header EventVisualisationBase/DirectoryLoader.h [wrong-format-local]
```

#### `EventVisualisation/View/include/EventVisualisationView/EventManager.h`

```text
EventVisualisation/View/include/EventVisualisationView/EventManager.h:25: Wrong include format for external header TEveCaloData.h [wrong-format-external]
```

#### `EventVisualisation/View/include/EventVisualisationView/Screenshot.h`

```text
EventVisualisation/View/include/EventVisualisationView/Screenshot.h:21: Wrong include format for project header DetectorsCommonDataFormats/DetID.h [wrong-format-local]
```

#### `EventVisualisation/View/src/EventManager.cxx`

```text
EventVisualisation/View/src/EventManager.cxx:26: Wrong include format for project header EventVisualisationBase/DataSourceOnline.h [wrong-format-local]
```

#### `EventVisualisation/View/src/EventManagerFrame.cxx`

```text
EventVisualisation/View/src/EventManagerFrame.cxx:24: Wrong include format for project header EventVisualisationBase/DataSourceOnline.h [wrong-format-local]
EventVisualisation/View/src/EventManagerFrame.cxx:25: Wrong include format for project header EventVisualisationBase/ConfigurationManager.h [wrong-format-local]
EventVisualisation/View/src/EventManagerFrame.cxx:26: Wrong include format for project header EventVisualisationBase/DirectoryLoader.h [wrong-format-local]
EventVisualisation/View/src/EventManagerFrame.cxx:27: Wrong include format for project header EventVisualisationView/EventManagerFrame.h [wrong-format-local]
EventVisualisation/View/src/EventManagerFrame.cxx:28: Wrong include format for project header EventVisualisationView/MultiView.h [wrong-format-local]
EventVisualisation/View/src/EventManagerFrame.cxx:29: Wrong include format for project header EventVisualisationView/Screenshot.h [wrong-format-local]
EventVisualisation/View/src/EventManagerFrame.cxx:30: Wrong include format for project header EventVisualisationView/Options.h [wrong-format-local]
```

#### `EventVisualisation/View/src/Options.cxx`

```text
EventVisualisation/View/src/Options.cxx:17: Wrong include format for external header rapidjson/document.h [wrong-format-external]
EventVisualisation/View/src/Options.cxx:18: Wrong include format for external header rapidjson/stringbuffer.h [wrong-format-external]
EventVisualisation/View/src/Options.cxx:19: Wrong include format for external header rapidjson/prettywriter.h [wrong-format-external]
```

#### `EventVisualisation/View/src/Screenshot.cxx`

```text
EventVisualisation/View/src/Screenshot.cxx:17: Wrong include format for project header EventVisualisationView/Screenshot.h [wrong-format-local]
EventVisualisation/View/src/Screenshot.cxx:18: Wrong include format for project header EventVisualisationView/MultiView.h [wrong-format-local]
EventVisualisation/View/src/Screenshot.cxx:22: Wrong include format for external header TROOT.h [wrong-format-external]
```

#### `EventVisualisation/Workflow/include/EveWorkflow/EveWorkflowHelper.h`

```text
EventVisualisation/Workflow/include/EveWorkflow/EveWorkflowHelper.h:31: Incomplete absolute path TPCFastTransform.h to GPU/TPCFastTransformation/TPCFastTransform.h [incomplete-absolute-path]
```

#### `EventVisualisation/Workflow/src/EveWorkflowHelper.cxx`

```text
EventVisualisation/Workflow/src/EveWorkflowHelper.cxx:15: Wrong include format for project header EveWorkflow/EveWorkflowHelper.h [wrong-format-local]
```

#### `EventVisualisation/Workflow/src/O2DPLDisplay.cxx`

```text
EventVisualisation/Workflow/src/O2DPLDisplay.cxx:37: Wrong include format for project header EventVisualisationBase/DirectoryLoader.h [wrong-format-local]
```

### Examples

#### `Examples/Ex2/include/Ex2/A.h`

```text
Examples/Ex2/include/Ex2/A.h:15: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Examples/Ex3/include/Ex3/A.h`

```text
Examples/Ex3/include/Ex3/A.h:15: Wrong include format for external header TObject.h [wrong-format-external]
```

#### `Examples/Ex4/include/Ex4/A.h`

```text
Examples/Ex4/include/Ex4/A.h:15: Wrong include format for external header TObject.h [wrong-format-external]
```

### Framework

#### `Framework/AODMerger/src/aodMerger.cxx`

```text
Framework/AODMerger/src/aodMerger.cxx:18: Wrong include format for external header TSystem.h [wrong-format-external]
Framework/AODMerger/src/aodMerger.cxx:19: Wrong include format for external header TFile.h [wrong-format-external]
Framework/AODMerger/src/aodMerger.cxx:20: Wrong include format for external header TTree.h [wrong-format-external]
Framework/AODMerger/src/aodMerger.cxx:21: Wrong include format for external header TList.h [wrong-format-external]
Framework/AODMerger/src/aodMerger.cxx:22: Wrong include format for external header TKey.h [wrong-format-external]
Framework/AODMerger/src/aodMerger.cxx:23: Wrong include format for external header TDirectory.h [wrong-format-external]
Framework/AODMerger/src/aodMerger.cxx:24: Wrong include format for external header TObjString.h [wrong-format-external]
```

#### `Framework/AODMerger/src/aodStrainer.cxx`

```text
Framework/AODMerger/src/aodStrainer.cxx:20: Wrong include format for external header TSystem.h [wrong-format-external]
Framework/AODMerger/src/aodStrainer.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
Framework/AODMerger/src/aodStrainer.cxx:22: Wrong include format for external header TTree.h [wrong-format-external]
Framework/AODMerger/src/aodStrainer.cxx:23: Wrong include format for external header TList.h [wrong-format-external]
Framework/AODMerger/src/aodStrainer.cxx:24: Wrong include format for external header TKey.h [wrong-format-external]
Framework/AODMerger/src/aodStrainer.cxx:25: Wrong include format for external header TDirectory.h [wrong-format-external]
Framework/AODMerger/src/aodStrainer.cxx:26: Wrong include format for external header TObjString.h [wrong-format-external]
```

#### `Framework/AODMerger/src/aodThinner.cxx`

```text
Framework/AODMerger/src/aodThinner.cxx:17: Wrong include format for external header TSystem.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:18: Wrong include format for external header TStopwatch.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:19: Wrong include format for external header TString.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:20: Wrong include format for external header TRegexp.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:22: Wrong include format for external header TTree.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:23: Wrong include format for external header TBranch.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:24: Wrong include format for external header TList.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:25: Wrong include format for external header TKey.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:26: Wrong include format for external header TDirectory.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:27: Wrong include format for external header TObjString.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:28: Wrong include format for external header TGrid.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:29: Wrong include format for external header TMap.h [wrong-format-external]
Framework/AODMerger/src/aodThinner.cxx:30: Wrong include format for external header TLeaf.h [wrong-format-external]
```

#### `Framework/AODNative/test/fuzz/fuzz_RootFile.cxx`

```text
Framework/AODNative/test/fuzz/fuzz_RootFile.cxx:19: Explicit relative path ../RootFraming.h [explicit-relative-path]
```

#### `Framework/AODNative/test/test_Objects.cxx`

```text
Framework/AODNative/test/test_Objects.cxx:14: Incomplete absolute path Cursor.h to Framework/AODNative/src/Cursor.h [incomplete-absolute-path]
```

#### `Framework/AnalysisSupport/include/Framework/TableTreeHelpers.h`

```text
Framework/AnalysisSupport/include/Framework/TableTreeHelpers.h:17: Wrong include format for external header TFile.h [wrong-format-external]
Framework/AnalysisSupport/include/Framework/TableTreeHelpers.h:18: Wrong include format for external header TTreeReader.h [wrong-format-external]
Framework/AnalysisSupport/include/Framework/TableTreeHelpers.h:19: Wrong include format for external header TTreeReaderValue.h [wrong-format-external]
Framework/AnalysisSupport/include/Framework/TableTreeHelpers.h:20: Wrong include format for external header TTreeReaderArray.h [wrong-format-external]
```

#### `Framework/AnalysisSupport/src/AODReaderHelpers.cxx`

```text
Framework/AnalysisSupport/src/AODReaderHelpers.cxx:13: Explicit relative path ../src/ExpressionJSONHelpers.h [explicit-relative-path]
Framework/AnalysisSupport/src/AODReaderHelpers.cxx:13: Wrong relative path ../src/ExpressionJSONHelpers.h to /home/vkucera/alice/src/ExpressionJSONHelpers.h [wrong-relative-path]
Framework/AnalysisSupport/src/AODReaderHelpers.cxx:14: Explicit relative path ../src/IndexJSONHelpers.h [explicit-relative-path]
Framework/AnalysisSupport/src/AODReaderHelpers.cxx:14: Wrong relative path ../src/IndexJSONHelpers.h to /home/vkucera/alice/src/IndexJSONHelpers.h [wrong-relative-path]
```

#### `Framework/AnalysisSupport/src/DataInputDirector.cxx`

```text
Framework/AnalysisSupport/src/DataInputDirector.cxx:21: Wrong include format for external header Monitoring/Tags.h [wrong-format-external]
Framework/AnalysisSupport/src/DataInputDirector.cxx:22: Wrong include format for external header Monitoring/Metric.h [wrong-format-external]
Framework/AnalysisSupport/src/DataInputDirector.cxx:23: Wrong include format for external header Monitoring/Monitoring.h [wrong-format-external]
Framework/AnalysisSupport/src/DataInputDirector.cxx:25: Wrong include format for external header rapidjson/document.h [wrong-format-external]
Framework/AnalysisSupport/src/DataInputDirector.cxx:26: Wrong include format for external header rapidjson/prettywriter.h [wrong-format-external]
Framework/AnalysisSupport/src/DataInputDirector.cxx:27: Wrong include format for external header rapidjson/filereadstream.h [wrong-format-external]
Framework/AnalysisSupport/src/DataInputDirector.cxx:32: Wrong include format for external header TGrid.h [wrong-format-external]
Framework/AnalysisSupport/src/DataInputDirector.cxx:33: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Framework/AnalysisSupport/src/DataInputDirector.h`

```text
Framework/AnalysisSupport/src/DataInputDirector.h:14: Wrong include format for external header TFile.h [wrong-format-external]
Framework/AnalysisSupport/src/DataInputDirector.h:29: Wrong include format for external header rapidjson/fwd.h [wrong-format-external]
```

#### `Framework/AnalysisSupport/test/compareNativeToRoot.cxx`

```text
Framework/AnalysisSupport/test/compareNativeToRoot.cxx:22: Explicit relative path ../src/AODInputFile.h [explicit-relative-path]
Framework/AnalysisSupport/test/compareNativeToRoot.cxx:23: Explicit relative path ../src/NativeAOD.h [explicit-relative-path]
```

#### `Framework/AnalysisSupport/test/test_DataInputDirector.cxx`

```text
Framework/AnalysisSupport/test/test_DataInputDirector.cxx:19: Explicit relative path ../src/DataInputDirector.h [explicit-relative-path]
```

#### `Framework/AnalysisSupport/test/test_NavigateToLevel.cxx`

```text
Framework/AnalysisSupport/test/test_NavigateToLevel.cxx:14: Explicit relative path ../src/DataInputDirector.h [explicit-relative-path]
```

#### `Framework/CCDBSupport/src/CCDBPathTable.h`

```text
Framework/CCDBSupport/src/CCDBPathTable.h:14: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `Framework/CCDBSupport/test/test_CCDBHelpers.cxx`

```text
Framework/CCDBSupport/test/test_CCDBHelpers.cxx:13: Explicit relative path ../src/CCDBFetcherHelper.h [explicit-relative-path]
```

#### `Framework/Core/include/Framework/ArrowTypes.h`

```text
Framework/Core/include/Framework/ArrowTypes.h:16: Wrong include format for external header arrow/type_fwd.h [wrong-format-external]
```

#### `Framework/Core/include/Framework/Concepts.h`

```text
Framework/Core/include/Framework/Concepts.h:15: Wrong include format for project header Framework/Traits.h [wrong-format-local]
```

#### `Framework/Core/include/Framework/DataDescriptorMatcher.h`

```text
Framework/Core/include/Framework/DataDescriptorMatcher.h:318: Wrong include format for external header DataDescriptorMatcher.inc [wrong-format-external]
```

#### `Framework/Core/include/Framework/DataOutputDirector.h`

```text
Framework/Core/include/Framework/DataOutputDirector.h:14: Wrong include format for external header TFile.h [wrong-format-external]
Framework/Core/include/Framework/DataOutputDirector.h:19: Wrong include format for external header rapidjson/fwd.h [wrong-format-external]
```

#### `Framework/Core/include/Framework/FairMQResizableBuffer.h`

```text
Framework/Core/include/Framework/FairMQResizableBuffer.h:18: Wrong include format for external header arrow/io/interfaces.h [wrong-format-external]
Framework/Core/include/Framework/FairMQResizableBuffer.h:19: Wrong include format for external header arrow/status.h [wrong-format-external]
Framework/Core/include/Framework/FairMQResizableBuffer.h:20: Wrong include format for external header arrow/util/future.h [wrong-format-external]
```

#### `Framework/Core/include/Framework/LocalRootFileService.h`

```text
Framework/Core/include/Framework/LocalRootFileService.h:15: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `Framework/Core/include/Framework/StepTHn.h`

```text
Framework/Core/include/Framework/StepTHn.h:18: Wrong include format for external header TNamed.h [wrong-format-external]
Framework/Core/include/Framework/StepTHn.h:19: Wrong include format for external header THnSparse.h [wrong-format-external]
Framework/Core/include/Framework/StepTHn.h:20: Wrong include format for external header TAxis.h [wrong-format-external]
Framework/Core/include/Framework/StepTHn.h:21: Wrong include format for external header TArray.h [wrong-format-external]
```

#### `Framework/Core/include/Framework/TimesliceIndex.h`

```text
Framework/Core/include/Framework/TimesliceIndex.h:169: Wrong include format for external header TimesliceIndex.inc [wrong-format-external]
```

#### `Framework/Core/src/Array2D.cxx`

```text
Framework/Core/src/Array2D.cxx:12: Wrong include format for project header Framework/Array2D.h [wrong-format-local]
Framework/Core/src/Array2D.cxx:13: Wrong include format for project header Framework/RuntimeError.h [wrong-format-local]
Framework/Core/src/Array2D.cxx:14: Wrong include format for project header Framework/CompilerBuiltins.h [wrong-format-local]
```

#### `Framework/Core/src/AsyncQueue.cxx`

```text
Framework/Core/src/AsyncQueue.cxx:14: Incomplete absolute path x9.h to Framework/Foundation/3rdparty/x9/x9.h [incomplete-absolute-path]
```

#### `Framework/Core/src/CommonMessageBackends.cxx`

```text
Framework/Core/src/CommonMessageBackends.cxx:27: Wrong include format for project header Headers/DataHeader.h [wrong-format-local]
```

#### `Framework/Core/src/CommonServices.cxx`

```text
Framework/Core/src/CommonServices.cxx:53: Explicit relative path ../src/DataProcessingStatus.h [explicit-relative-path]
```

#### `Framework/Core/src/ConfigurationOptionsRetriever.cxx`

```text
Framework/Core/src/ConfigurationOptionsRetriever.cxx:13: Wrong include format for external header Configuration/ConfigurationInterface.h [wrong-format-external]
```

#### `Framework/Core/src/DPLMonitoringBackend.h`

```text
Framework/Core/src/DPLMonitoringBackend.h:15: Wrong include format for external header Monitoring/Backend.h [wrong-format-external]
```

#### `Framework/Core/src/DataOutputDirector.cxx`

```text
Framework/Core/src/DataOutputDirector.cxx:20: Wrong include format for external header rapidjson/document.h [wrong-format-external]
Framework/Core/src/DataOutputDirector.cxx:21: Wrong include format for external header rapidjson/prettywriter.h [wrong-format-external]
Framework/Core/src/DataOutputDirector.cxx:22: Wrong include format for external header rapidjson/filereadstream.h [wrong-format-external]
Framework/Core/src/DataOutputDirector.cxx:24: Wrong include format for external header TMap.h [wrong-format-external]
Framework/Core/src/DataOutputDirector.cxx:25: Wrong include format for external header TObjString.h [wrong-format-external]
```

#### `Framework/Core/src/DataProcessingDevice.cxx`

```text
Framework/Core/src/DataProcessingDevice.cxx:58: Wrong include format for project header Framework/Tracing.h [wrong-format-local]
```

#### `Framework/Core/src/DeviceSpec.cxx`

```text
Framework/Core/src/DeviceSpec.cxx:11: Explicit relative path ../src/WorkflowHelpers.h [explicit-relative-path]
```

#### `Framework/Core/src/Expressions.cxx`

```text
Framework/Core/src/Expressions.cxx:15: Wrong include format for external header arrow/table.h [wrong-format-external]
Framework/Core/src/Expressions.cxx:16: Wrong include format for external header gandiva/tree_expr_builder.h [wrong-format-external]
```

#### `Framework/Core/src/ExternalFairMQDeviceProxy.cxx`

```text
Framework/Core/src/ExternalFairMQDeviceProxy.cxx:41: Explicit relative path ./DeviceSpecHelpers.h [explicit-relative-path]
Framework/Core/src/ExternalFairMQDeviceProxy.cxx:42: Wrong include format for external header Monitoring/Monitoring.h [wrong-format-external]
```

#### `Framework/Core/src/IndexJSONHelpers.h`

```text
Framework/Core/src/IndexJSONHelpers.h:14: Wrong include format for project header Framework/AnalysisHelpers.h [wrong-format-local]
```

#### `Framework/Core/src/StepTHn.cxx`

```text
Framework/Core/src/StepTHn.cxx:22: Wrong include format for external header TList.h [wrong-format-external]
Framework/Core/src/StepTHn.cxx:23: Wrong include format for external header TCollection.h [wrong-format-external]
Framework/Core/src/StepTHn.cxx:24: Wrong include format for external header TArrayF.h [wrong-format-external]
Framework/Core/src/StepTHn.cxx:25: Wrong include format for external header TArrayD.h [wrong-format-external]
Framework/Core/src/StepTHn.cxx:26: Wrong include format for external header THn.h [wrong-format-external]
Framework/Core/src/StepTHn.cxx:27: Wrong include format for external header TMath.h [wrong-format-external]
```

#### `Framework/Core/src/TMessageSerializer.cxx`

```text
Framework/Core/src/TMessageSerializer.cxx:11: Wrong include format for project header Framework/TMessageSerializer.h [wrong-format-local]
```

#### `Framework/Core/test/TestClasses.cxx`

```text
Framework/Core/test/TestClasses.cxx:12: Incomplete relative path test/TestClasses.h to Framework/Core/test/TestClasses.h [incomplete-relative-path]
```

#### `Framework/Core/test/benchmark_HistogramRegistry.cxx`

```text
Framework/Core/test/benchmark_HistogramRegistry.cxx:14: Wrong include format for external header TList.h [wrong-format-external]
```

#### `Framework/Core/test/benchmark_WorkflowHelpers.cxx`

```text
Framework/Core/test/benchmark_WorkflowHelpers.cxx:17: Explicit relative path ../src/WorkflowHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_ASoA.cxx`

```text
Framework/Core/test/test_ASoA.cxx:18: Wrong include format for external header gandiva/tree_expr_builder.h [wrong-format-external]
Framework/Core/test/test_ASoA.cxx:19: Wrong include format for external header arrow/status.h [wrong-format-external]
Framework/Core/test/test_ASoA.cxx:20: Wrong include format for external header gandiva/filter.h [wrong-format-external]
```

#### `Framework/Core/test/test_ComputingQuotaEvaluator.cxx`

```text
Framework/Core/test/test_ComputingQuotaEvaluator.cxx:20: Wrong include format for external header uv.h [wrong-format-external]
```

#### `Framework/Core/test/test_ComputingResourceHelpers.cxx`

```text
Framework/Core/test/test_ComputingResourceHelpers.cxx:14: Explicit relative path ../src/ComputingResourceHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_ConfigurationOptionsRetriever.cxx`

```text
Framework/Core/test/test_ConfigurationOptionsRetriever.cxx:12: Explicit relative path ../src/ConfigurationOptionsRetriever.h [explicit-relative-path]
```

#### `Framework/Core/test/test_ControlServiceHelpers.cxx`

```text
Framework/Core/test/test_ControlServiceHelpers.cxx:12: Explicit relative path ../src/ControlServiceHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_DataRelayer.cxx`

```text
Framework/Core/test/test_DataRelayer.cxx:24: Explicit relative path ../src/DataRelayerHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_DeviceSpec.cxx`

```text
Framework/Core/test/test_DeviceSpec.cxx:15: Explicit relative path ../src/DeviceSpecHelpers.h [explicit-relative-path]
Framework/Core/test/test_DeviceSpec.cxx:16: Explicit relative path ../src/GraphvizHelpers.h [explicit-relative-path]
Framework/Core/test/test_DeviceSpec.cxx:17: Explicit relative path ../src/WorkflowHelpers.h [explicit-relative-path]
Framework/Core/test/test_DeviceSpec.cxx:21: Explicit relative path ../src/SimpleResourceManager.h [explicit-relative-path]
Framework/Core/test/test_DeviceSpec.cxx:22: Explicit relative path ../src/ComputingResourceHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_DeviceSpecHelpers.cxx`

```text
Framework/Core/test/test_DeviceSpecHelpers.cxx:17: Explicit relative path ../src/DeviceSpecHelpers.h [explicit-relative-path]
Framework/Core/test/test_DeviceSpecHelpers.cxx:24: Explicit relative path ../src/SimpleResourceManager.h [explicit-relative-path]
Framework/Core/test/test_DeviceSpecHelpers.cxx:25: Explicit relative path ../src/ComputingResourceHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_DeviceStateHelpers.cxx`

```text
Framework/Core/test/test_DeviceStateHelpers.cxx:13: Explicit relative path ../src/DeviceStateHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_Expressions.cxx`

```text
Framework/Core/test/test_Expressions.cxx:15: Explicit relative path ../src/ExpressionJSONHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_FrameworkDataFlowToDDS.cxx`

```text
Framework/Core/test/test_FrameworkDataFlowToDDS.cxx:14: Explicit relative path ../src/DDSConfigHelpers.h [explicit-relative-path]
Framework/Core/test/test_FrameworkDataFlowToDDS.cxx:15: Explicit relative path ../src/DeviceSpecHelpers.h [explicit-relative-path]
Framework/Core/test/test_FrameworkDataFlowToDDS.cxx:16: Explicit relative path ../src/SimpleResourceManager.h [explicit-relative-path]
Framework/Core/test/test_FrameworkDataFlowToDDS.cxx:17: Explicit relative path ../src/ComputingResourceHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_FrameworkDataFlowToO2Control.cxx`

```text
Framework/Core/test/test_FrameworkDataFlowToO2Control.cxx:14: Explicit relative path ../src/O2ControlHelpers.h [explicit-relative-path]
Framework/Core/test/test_FrameworkDataFlowToO2Control.cxx:15: Explicit relative path ../src/DeviceSpecHelpers.h [explicit-relative-path]
Framework/Core/test/test_FrameworkDataFlowToO2Control.cxx:16: Explicit relative path ../src/SimpleResourceManager.h [explicit-relative-path]
Framework/Core/test/test_FrameworkDataFlowToO2Control.cxx:17: Explicit relative path ../src/ComputingResourceHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_Graphviz.cxx`

```text
Framework/Core/test/test_Graphviz.cxx:13: Explicit relative path ../src/ComputingResourceHelpers.h [explicit-relative-path]
Framework/Core/test/test_Graphviz.cxx:14: Explicit relative path ../src/DeviceSpecHelpers.h [explicit-relative-path]
Framework/Core/test/test_Graphviz.cxx:15: Explicit relative path ../src/GraphvizHelpers.h [explicit-relative-path]
Framework/Core/test/test_Graphviz.cxx:16: Explicit relative path ../src/SimpleResourceManager.h [explicit-relative-path]
```

#### `Framework/Core/test/test_HTTPParser.cxx`

```text
Framework/Core/test/test_HTTPParser.cxx:12: Explicit relative path ../src/HTTPParser.h [explicit-relative-path]
```

#### `Framework/Core/test/test_IndexBuilder.cxx`

```text
Framework/Core/test/test_IndexBuilder.cxx:13: Explicit relative path ../src/IndexJSONHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_Mermaid.cxx`

```text
Framework/Core/test/test_Mermaid.cxx:13: Explicit relative path ../src/ComputingResourceHelpers.h [explicit-relative-path]
Framework/Core/test/test_Mermaid.cxx:14: Explicit relative path ../src/DeviceSpecHelpers.h [explicit-relative-path]
Framework/Core/test/test_Mermaid.cxx:15: Explicit relative path ../src/MermaidHelpers.h [explicit-relative-path]
Framework/Core/test/test_Mermaid.cxx:16: Explicit relative path ../src/SimpleResourceManager.h [explicit-relative-path]
```

#### `Framework/Core/test/test_OptionsHelpers.cxx`

```text
Framework/Core/test/test_OptionsHelpers.cxx:14: Explicit relative path ../src/OptionsHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_ResourcesMonitoringHelpers.cxx`

```text
Framework/Core/test/test_ResourcesMonitoringHelpers.cxx:12: Explicit relative path ../src/ResourcesMonitoringHelper.h [explicit-relative-path]
```

#### `Framework/Core/test/test_Root2ArrowTable.cxx`

```text
Framework/Core/test/test_Root2ArrowTable.cxx:17: Explicit relative path ../src/ArrowDebugHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_Services.cxx`

```text
Framework/Core/test/test_Services.cxx:16: Wrong include format for project header Framework/DeviceState.h [wrong-format-local]
```

#### `Framework/Core/test/test_TableSpawner.cxx`

```text
Framework/Core/test/test_TableSpawner.cxx:15: Wrong include format for project header Framework/AnalysisDataModel.h [wrong-format-local]
Framework/Core/test/test_TableSpawner.cxx:16: Wrong include format for project header Framework/TableBuilder.h [wrong-format-local]
```

#### `Framework/Core/test/test_TimeParallelPipelining.cxx`

```text
Framework/Core/test/test_TimeParallelPipelining.cxx:14: Explicit relative path ../src/DeviceSpecHelpers.h [explicit-relative-path]
Framework/Core/test/test_TimeParallelPipelining.cxx:15: Explicit relative path ../src/SimpleResourceManager.h [explicit-relative-path]
Framework/Core/test/test_TimeParallelPipelining.cxx:16: Explicit relative path ../src/ComputingResourceHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_TopologyPolicies.cxx`

```text
Framework/Core/test/test_TopologyPolicies.cxx:15: Explicit relative path ../src/DeviceSpecHelpers.h [explicit-relative-path]
Framework/Core/test/test_TopologyPolicies.cxx:16: Explicit relative path ../src/GraphvizHelpers.h [explicit-relative-path]
Framework/Core/test/test_TopologyPolicies.cxx:17: Explicit relative path ../src/WorkflowHelpers.h [explicit-relative-path]
Framework/Core/test/test_TopologyPolicies.cxx:21: Explicit relative path ../src/SimpleResourceManager.h [explicit-relative-path]
Framework/Core/test/test_TopologyPolicies.cxx:22: Explicit relative path ../src/ComputingResourceHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_WorkflowHelpers.cxx`

```text
Framework/Core/test/test_WorkflowHelpers.cxx:18: Explicit relative path ../src/WorkflowHelpers.h [explicit-relative-path]
```

#### `Framework/Core/test/test_WorkflowSerialization.cxx`

```text
Framework/Core/test/test_WorkflowSerialization.cxx:13: Explicit relative path ../src/WorkflowSerializationHelpers.h [explicit-relative-path]
```

#### `Framework/DataInspector/src/DIMessages.cxx`

```text
Framework/DataInspector/src/DIMessages.cxx:12: Wrong include format for external header rapidjson/document.h [wrong-format-external]
Framework/DataInspector/src/DIMessages.cxx:13: Wrong include format for external header rapidjson/writer.h [wrong-format-external]
Framework/DataInspector/src/DIMessages.cxx:14: Wrong include format for external header rapidjson/stringbuffer.h [wrong-format-external]
```

#### `Framework/DataInspector/src/DISocket.h`

```text
Framework/DataInspector/src/DISocket.h:16: Wrong include format for external header boost/asio.hpp [wrong-format-external]
Framework/DataInspector/src/DISocket.h:17: Wrong include format for external header boost/endian/conversion.hpp [wrong-format-external]
```

#### `Framework/DataInspector/src/DataInspector.cxx`

```text
Framework/DataInspector/src/DataInspector.cxx:36: Wrong include format for external header boost/asio.hpp [wrong-format-external]
Framework/DataInspector/src/DataInspector.cxx:41: Wrong include format for external header boost/archive/iterators/base64_from_binary.hpp [wrong-format-external]
Framework/DataInspector/src/DataInspector.cxx:42: Wrong include format for external header boost/archive/iterators/transform_width.hpp [wrong-format-external]
Framework/DataInspector/src/DataInspector.cxx:43: Wrong include format for external header boost/predef/other/endian.h [wrong-format-external]
```

#### `Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx`

```text
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:15: Wrong include format for external header catch_amalgamated.hpp [wrong-format-external]
```

#### `Framework/Foundation/3rdparty/x9/examples/x9_example_1.c`

```text
Framework/Foundation/3rdparty/x9/examples/x9_example_1.c:34: Explicit relative path ../x9.h [explicit-relative-path]
```

#### `Framework/Foundation/3rdparty/x9/examples/x9_example_2.c`

```text
Framework/Foundation/3rdparty/x9/examples/x9_example_2.c:44: Explicit relative path ../x9.h [explicit-relative-path]
```

#### `Framework/Foundation/3rdparty/x9/examples/x9_example_3.c`

```text
Framework/Foundation/3rdparty/x9/examples/x9_example_3.c:43: Explicit relative path ../x9.h [explicit-relative-path]
```

#### `Framework/Foundation/3rdparty/x9/examples/x9_example_4.c`

```text
Framework/Foundation/3rdparty/x9/examples/x9_example_4.c:48: Explicit relative path ../x9.h [explicit-relative-path]
```

#### `Framework/Foundation/3rdparty/x9/examples/x9_example_5.c`

```text
Framework/Foundation/3rdparty/x9/examples/x9_example_5.c:43: Explicit relative path ../x9.h [explicit-relative-path]
```

#### `Framework/Foundation/3rdparty/x9/examples/x9_example_6.c`

```text
Framework/Foundation/3rdparty/x9/examples/x9_example_6.c:42: Explicit relative path ../x9.h [explicit-relative-path]
```

#### `Framework/Foundation/3rdparty/x9/profiling/x9_profiler.c`

```text
Framework/Foundation/3rdparty/x9/profiling/x9_profiler.c:28: Explicit relative path ../x9.h [explicit-relative-path]
```

#### `Framework/Foundation/include/Framework/Features.h`

```text
Framework/Foundation/include/Framework/Features.h:0: Unused header [unused]
```

#### `Framework/Foundation/include/Framework/StructToTuple.h`

```text
Framework/Foundation/include/Framework/StructToTuple.h:14: Wrong include format for project header Framework/Traits.h [wrong-format-local]
```

#### `Framework/GUISupport/src/FrameworkGUIDataRelayerUsage.cxx`

```text
Framework/GUISupport/src/FrameworkGUIDataRelayerUsage.cxx:11: Wrong include format for external header DebugGUI/imgui.h [wrong-format-external]
```

#### `Framework/GUISupport/src/FrameworkGUIDebugger.cxx`

```text
Framework/GUISupport/src/FrameworkGUIDebugger.cxx:14: Wrong include format for external header DebugGUI/imgui.h [wrong-format-external]
Framework/GUISupport/src/FrameworkGUIDebugger.cxx:15: Wrong include format for external header DebugGUI/implot.h [wrong-format-external]
Framework/GUISupport/src/FrameworkGUIDebugger.cxx:16: Wrong include format for external header DebugGUI/imgui_extras.h [wrong-format-external]
```

#### `Framework/GUISupport/src/FrameworkGUIDeviceInspector.cxx`

```text
Framework/GUISupport/src/FrameworkGUIDeviceInspector.cxx:27: Wrong include format for external header DebugGUI/imgui.h [wrong-format-external]
```

#### `Framework/GUISupport/src/FrameworkGUIDevicesGraph.cxx`

```text
Framework/GUISupport/src/FrameworkGUIDevicesGraph.cxx:21: Explicit relative path ../src/WorkflowHelpers.h [explicit-relative-path]
Framework/GUISupport/src/FrameworkGUIDevicesGraph.cxx:21: Wrong relative path ../src/WorkflowHelpers.h to /home/vkucera/alice/src/WorkflowHelpers.h [wrong-relative-path]
Framework/GUISupport/src/FrameworkGUIDevicesGraph.cxx:22: Wrong include format for external header DebugGUI/imgui.h [wrong-format-external]
```

#### `Framework/GUISupport/src/PaletteHelpers.h`

```text
Framework/GUISupport/src/PaletteHelpers.h:14: Wrong include format for external header DebugGUI/imgui.h [wrong-format-external]
```

#### `Framework/GUISupport/src/SpyServiceHelpers.cxx`

```text
Framework/GUISupport/src/SpyServiceHelpers.cxx:14: Wrong include format for external header DebugGUI/imgui.h [wrong-format-external]
```

#### `Framework/PhysicsSupport/include/Framework/O2DatabasePDGPlugin.h`

```text
Framework/PhysicsSupport/include/Framework/O2DatabasePDGPlugin.h:16: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `Framework/PhysicsSupport/src/Plugin.cxx`

```text
Framework/PhysicsSupport/src/Plugin.cxx:17: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `Framework/RootAnalysisHelpers/include/Framework/RCombinedDS.h`

```text
Framework/RootAnalysisHelpers/include/Framework/RCombinedDS.h:14: Wrong include format for external header ROOT/RDataFrame.hxx [wrong-format-external]
Framework/RootAnalysisHelpers/include/Framework/RCombinedDS.h:15: Wrong include format for external header ROOT/RDataSource.hxx [wrong-format-external]
```

#### `Framework/RootAnalysisHelpers/test/test_RDataFrameSupport.cxx`

```text
Framework/RootAnalysisHelpers/test/test_RDataFrameSupport.cxx:32: Explicit relative path ../src/ArrowDebugHelpers.h [explicit-relative-path]
Framework/RootAnalysisHelpers/test/test_RDataFrameSupport.cxx:32: Wrong relative path ../src/ArrowDebugHelpers.h to /home/vkucera/alice/src/ArrowDebugHelpers.h [wrong-relative-path]
```

#### `Framework/Utils/src/RawParser.cxx`

```text
Framework/Utils/src/RawParser.cxx:20: Wrong include format for external header fmt/format.h [wrong-format-external]
```

#### `Framework/Utils/test/test_RootTreeReader.cxx`

```text
Framework/Utils/test/test_RootTreeReader.cxx:25: Explicit relative path ../../Core/test/TestClasses.h [explicit-relative-path]
```

#### `Framework/Utils/test/test_RootTreeWriter.cxx`

```text
Framework/Utils/test/test_RootTreeWriter.cxx:25: Explicit relative path ../../Core/test/TestClasses.h [explicit-relative-path]
```

#### `Framework/Utils/test/test_RootTreeWriterWorkflow.cxx`

```text
Framework/Utils/test/test_RootTreeWriterWorkflow.cxx:29: Explicit relative path ../../Core/test/TestClasses.h [explicit-relative-path]
```

### GPU

#### `GPU/Common/GPUCommonDoubleBinary64.h`

```text
GPU/Common/GPUCommonDoubleBinary64.h:0: Unused header [unused]
```

#### `GPU/Common/GPUCommonLogger.h`

```text
GPU/Common/GPUCommonLogger.h:97: Wrong include format for project header Framework/Logger.h [wrong-format-local]
```

#### `GPU/Common/GPUCommonTypeTraits.h`

```text
GPU/Common/GPUCommonTypeTraits.h:0: Unused header [unused]
```

#### `GPU/Common/test/testGPUsortCUDA.cu`

```text
GPU/Common/test/testGPUsortCUDA.cu:23: Incomplete relative path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-relative-path]
```

#### `GPU/Common/test/testSMatrixImp.cu`

```text
GPU/Common/test/testSMatrixImp.cu:18: Wrong include format for external header hip/hip_runtime.h [wrong-format-external]
GPU/Common/test/testSMatrixImp.cu:26: Wrong include format for project header MathUtils/SMatrixGPU.h [wrong-format-local]
```

#### `GPU/GPUTracking/Base/GPUConstantMem.h`

```text
GPU/GPUTracking/Base/GPUConstantMem.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUConstantMem.h:20: Incomplete absolute path GPUTPCTracker.h to GPU/GPUTracking/SectorTracker/GPUTPCTracker.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUConstantMem.h:22: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUConstantMem.h:23: Incomplete absolute path GPUErrors.h to GPU/GPUTracking/Global/GPUErrors.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUConstantMem.h:25: Incomplete absolute path GPUTPCGMMerger.h to GPU/GPUTracking/Merger/GPUTPCGMMerger.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUConstantMem.h:26: Incomplete absolute path GPUTRDTracker.h to GPU/GPUTracking/TRDTracking/GPUTRDTracker.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUConstantMem.h:28: Incomplete absolute path GPUTPCCompression.h to GPU/GPUTracking/DataCompression/GPUTPCCompression.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUConstantMem.h:29: Incomplete absolute path GPUTPCDecompression.h to GPU/GPUTracking/DataCompression/GPUTPCDecompression.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUConstantMem.h:30: Incomplete absolute path GPUTPCClusterFinder.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUConstantMem.h:31: Incomplete absolute path GPUTrackingRefit.h to GPU/GPUTracking/Refit/GPUTrackingRefit.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUConstantMem.h:38: Incomplete absolute path GPUTPCNNClusterizer.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizer.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUGeneralKernels.h`

```text
GPU/GPUTracking/Base/GPUGeneralKernels.h:18: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUGeneralKernels.h:19: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUGeneralKernels.h:20: Incomplete absolute path GPUDataTypesConfig.h to GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUKernelDebugOutput.h`

```text
GPU/GPUTracking/Base/GPUKernelDebugOutput.h:18: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUMemoryResource.h`

```text
GPU/GPUTracking/Base/GPUMemoryResource.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUParam.cxx`

```text
GPU/GPUTracking/Base/GPUParam.cxx:17: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUParam.cxx:18: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUParam.cxx:19: Incomplete absolute path GPUCommonConstants.h to GPU/Common/GPUCommonConstants.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUParam.cxx:20: Incomplete absolute path GPUTPCGMPolynomialFieldManager.h to GPU/GPUTracking/Merger/GPUTPCGMPolynomialFieldManager.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUParam.cxx:21: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUParam.cxx:24: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUParam.cxx:31: Incomplete relative path utils/qconfig_rtc.h to GPU/GPUTracking/utils/qconfig_rtc.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/GPUParam.h`

```text
GPU/GPUTracking/Base/GPUParam.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUParam.h:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUParam.h:20: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUParam.h:21: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUParam.h:22: Incomplete absolute path GPUTPCGMPolynomialField.h to GPU/GPUTracking/DataTypes/GPUTPCGMPolynomialField.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUParamRTC.h`

```text
GPU/GPUTracking/Base/GPUParamRTC.h:28: Incomplete relative path utils/qconfig.h to GPU/GPUTracking/utils/qconfig.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/GPUProcessor.cxx`

```text
GPU/GPUTracking/Base/GPUProcessor.cxx:17: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUProcessor.h`

```text
GPU/GPUTracking/Base/GPUProcessor.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUProcessor.h:19: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstruction.cxx`

```text
GPU/GPUTracking/Base/GPUReconstruction.cxx:30: Incomplete absolute path GPUROOTDumpCore.h to GPU/GPUTracking/Debug/GPUROOTDumpCore.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.cxx:31: Incomplete absolute path GPUConfigDump.h to GPU/GPUTracking/DataTypes/GPUConfigDump.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.cxx:32: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.cxx:34: Incomplete absolute path GPUCommonHelpers.h to GPU/Common/GPUCommonHelpers.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.cxx:35: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.cxx:38: Incomplete absolute path GPUChain.h to GPU/GPUTracking/Global/GPUChain.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.cxx:39: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.cxx:41: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.cxx:42: Incomplete relative path utils/strtag.h to GPU/GPUTracking/utils/strtag.h [incomplete-relative-path]
GPU/GPUTracking/Base/GPUReconstruction.cxx:43: Incomplete relative path utils/stdspinlock.h to GPU/GPUTracking/utils/stdspinlock.h [incomplete-relative-path]
GPU/GPUTracking/Base/GPUReconstruction.cxx:46: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstruction.h`

```text
GPU/GPUTracking/Base/GPUReconstruction.h:30: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.h:32: Incomplete absolute path GPUOutputControl.h to GPU/GPUTracking/DataTypes/GPUOutputControl.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.h:35: Incomplete absolute path GPUCommonAlignedAlloc.h to GPU/Common/GPUCommonAlignedAlloc.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstruction.h:36: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionAvailableBackends.template.h`

```text
GPU/GPUTracking/Base/GPUReconstructionAvailableBackends.template.h:0: Unused header [unused]
```

#### `GPU/GPUTracking/Base/GPUReconstructionCPU.cxx`

```text
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:18: Incomplete absolute path GPUChain.h to GPU/GPUTracking/Global/GPUChain.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:19: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:20: Incomplete absolute path GPUTPCGMMergedTrack.h to GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:21: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:22: Incomplete absolute path GPUTRDTrackletWord.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:23: Incomplete absolute path AliHLTTPCClusterMCData.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCClusterMCData.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:24: Incomplete absolute path GPUTPCMCInfo.h to GPU/GPUTracking/SectorTracker/GPUTPCMCInfo.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:25: Incomplete absolute path GPUTRDTrack.h to GPU/GPUTracking/DataTypes/GPUTRDTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:26: Incomplete absolute path GPUTRDTracker.h to GPU/GPUTracking/TRDTracking/GPUTRDTracker.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:27: Incomplete absolute path AliHLTTPCRawCluster.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCRawCluster.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:28: Incomplete absolute path GPUTRDTrackletLabels.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletLabels.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:31: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:32: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:33: Wrong include format for external header GPUReconstructionProcessingKernels.inc [wrong-format-external]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:34: Incomplete absolute path GPUTPCClusterOccupancyMap.h to GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPU.cxx:131: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
```

#### `GPU/GPUTracking/Base/GPUReconstructionCPUKernels.h`

```text
GPU/GPUTracking/Base/GPUReconstructionCPUKernels.h:19: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionCPUKernels.h:20: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionConvert.cxx`

```text
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:23: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:24: Incomplete absolute path GPUTPCClusterData.h to GPU/GPUTracking/SectorTracker/GPUTPCClusterData.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:25: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:26: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:27: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:28: Incomplete absolute path AliHLTTPCRawCluster.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCRawCluster.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:30: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:34: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionConvert.h`

```text
GPU/GPUTracking/Base/GPUReconstructionConvert.h:21: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionDebug.cxx`

```text
GPU/GPUTracking/Base/GPUReconstructionDebug.cxx:17: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionDebug.cxx:18: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionDeviceBase.cxx`

```text
GPU/GPUTracking/Base/GPUReconstructionDeviceBase.cxx:19: Incomplete absolute path GPUTPCTracker.h to GPU/GPUTracking/SectorTracker/GPUTPCTracker.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionDeviceBase.cxx:24: Explicit relative path ../utils/pthread_mutex_win32_wrapper.h [explicit-relative-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionDeviceBase.h`

```text
GPU/GPUTracking/Base/GPUReconstructionDeviceBase.h:20: Incomplete absolute path GPUChain.h to GPU/GPUTracking/Global/GPUChain.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionIO.h`

```text
GPU/GPUTracking/Base/GPUReconstructionIO.h:19: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionIncludes.h`

```text
GPU/GPUTracking/Base/GPUReconstructionIncludes.h:25: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionIncludes.h:26: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionIncludes.h:27: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionIncludesDeviceAll.template.h`

```text
GPU/GPUTracking/Base/GPUReconstructionIncludesDeviceAll.template.h:18: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionIncludesITS.h`

```text
GPU/GPUTracking/Base/GPUReconstructionIncludesITS.h:23: Incomplete absolute path ITStrackingGPU/TrackerTraitsGPU.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackerTraitsGPU.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionIncludesITS.h:24: Incomplete absolute path ITStrackingGPU/TimeFrameGPU.h to Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionKernelMacros.h`

```text
GPU/GPUTracking/Base/GPUReconstructionKernelMacros.h:19: Incomplete absolute path GPUDefMacros.h to GPU/GPUTracking/Definitions/GPUDefMacros.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionLibrary.cxx`

```text
GPU/GPUTracking/Base/GPUReconstructionLibrary.cxx:27: Wrong include format for external header GPUReconstructionAvailableBackends.h [wrong-format-external]
GPU/GPUTracking/Base/GPUReconstructionLibrary.cxx:28: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionLibrary.cxx:30: Incomplete relative path utils/qlibload.h to GPU/GPUTracking/utils/qlibload.h [incomplete-relative-path]
GPU/GPUTracking/Base/GPUReconstructionLibrary.cxx:32: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionProcessing.cxx`

```text
GPU/GPUTracking/Base/GPUReconstructionProcessing.cxx:17: Wrong include format for external header GPUDefParametersLoad.inc [wrong-format-external]
GPU/GPUTracking/Base/GPUReconstructionProcessing.cxx:18: Wrong include format for external header GPUReconstructionKernelIncludes.h [wrong-format-external]
GPU/GPUTracking/Base/GPUReconstructionProcessing.cxx:19: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionProcessing.cxx:20: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionProcessing.cxx:148: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
GPU/GPUTracking/Base/GPUReconstructionProcessing.cxx:163: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
```

#### `GPU/GPUTracking/Base/GPUReconstructionProcessing.h`

```text
GPU/GPUTracking/Base/GPUReconstructionProcessing.h:20: Incomplete relative path utils/timer.h to GPU/GPUTracking/utils/timer.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx`

```text
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:17: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:18: Wrong include format for external header GPUChainTrackingGetters.inc [wrong-format-external]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:19: Incomplete relative path display/GPUDisplayInterface.h to GPU/GPUTracking/display/GPUDisplayInterface.h [incomplete-relative-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:20: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:21: Incomplete absolute path AliHLTTPCClusterMCData.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCClusterMCData.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:22: Incomplete absolute path GPUTPCMCInfo.h to GPU/GPUTracking/SectorTracker/GPUTPCMCInfo.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:23: Incomplete absolute path GPUTPCClusterData.h to GPU/GPUTracking/SectorTracker/GPUTPCClusterData.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:24: Incomplete absolute path AliHLTTPCRawCluster.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCRawCluster.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:25: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:26: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.cxx:27: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/GPUReconstructionTimeframe.h`

```text
GPU/GPUTracking/Base/GPUReconstructionTimeframe.h:18: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.h:19: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Base/GPUReconstructionTimeframe.h:20: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.cxx`

```text
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.cxx:17: Incomplete relative path GPUReconstructionIncludes.h to GPU/GPUTracking/Base/GPUReconstructionIncludes.h [incomplete-relative-path]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.cxx:18: Wrong include format for external header GPUReconstructionKernelIncludes.h [wrong-format-external]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.cxx:19: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.cxx:20: Incomplete relative path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-relative-path]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.cxx:21: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.cxx:22: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.cxx:429: Wrong include format for external header GPUReconstructionProcessingKernels.inc [wrong-format-external]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.cxx:445: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
```

#### `GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.h`

```text
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevice.h:18: Incomplete relative path GPUReconstructionDeviceBase.h to GPU/GPUTracking/Base/GPUReconstructionDeviceBase.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDeviceGenRTC.cxx`

```text
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDeviceGenRTC.cxx:16: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDeviceGenRTC.cxx:24: Wrong include format for external header GPUReconstructionKernelIncludes.h [wrong-format-external]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDeviceGenRTC.cxx:25: Incomplete relative path GPUReconstructionKernelMacros.h to GPU/GPUTracking/Base/GPUReconstructionKernelMacros.h [incomplete-relative-path]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDeviceGenRTC.cxx:26: Wrong include format for external header GPUReconstructionRTCHelpers.inc [wrong-format-external]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDeviceGenRTC.cxx:27: Incomplete relative path utils/qGetLdBinarySymbols.h to GPU/GPUTracking/utils/qGetLdBinarySymbols.h [incomplete-relative-path]
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDeviceGenRTC.cxx:134: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
```

#### `GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDeviceIncludesSystem.h`

```text
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDeviceIncludesSystem.h:19: Incomplete relative path GPUStdSystemHeaders.h to GPU/GPUTracking/Base/GPUStdSystemHeaders.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevicertc.cxx`

```text
GPU/GPUTracking/Base/cpudevice/GPUReconstructionCPUDevicertc.cxx:24: Wrong include format for external header GPUReconstructionIncludesDeviceAll.h [wrong-format-external]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:23: Incomplete relative path GPUReconstructionIncludes.h to GPU/GPUTracking/Base/GPUReconstructionIncludes.h [incomplete-relative-path]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:24: Incomplete relative path GPUParamRTC.h to GPU/GPUTracking/Base/GPUParamRTC.h [incomplete-relative-path]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:25: Wrong include format for external header GPUReconstructionCUDAHelpers.inc [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:26: Wrong include format for external header GPUDefParametersLoad.inc [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:27: Wrong include format for external header GPUReconstructionKernelIncludes.h [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:28: Incomplete relative path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-relative-path]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:31: Incomplete relative path utils/qGetLdBinarySymbols.h to GPU/GPUTracking/utils/qGetLdBinarySymbols.h [incomplete-relative-path]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:42: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:60: Incomplete relative path GPUReconstructionIncludesITS.h to GPU/GPUTracking/Base/GPUReconstructionIncludesITS.h [incomplete-relative-path]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:351: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.cu:622: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.h`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.h:18: Incomplete relative path GPUReconstructionDeviceBase.h to GPU/GPUTracking/Base/GPUReconstructionDeviceBase.h [incomplete-relative-path]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDA.h:19: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDADef.h`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDADef.h:26: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAExternalProvider.cu`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAExternalProvider.cu:25: Incomplete relative path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-relative-path]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAExternalProvider.cu:28: Wrong include format for external header MatLayerCylSet.cxx [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAExternalProvider.cu:29: Wrong include format for external header MatLayerCyl.cxx [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAExternalProvider.cu:30: Wrong include format for external header Ray.cxx [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAExternalProvider.cu:31: Wrong include format for external header TrackParametrization.cxx [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAExternalProvider.cu:32: Wrong include format for external header TrackParametrizationWithError.cxx [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAExternalProvider.cu:33: Wrong include format for external header Propagator.cxx [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAExternalProvider.cu:34: Wrong include format for external header TrackLTIntegral.cxx [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAExternalProvider.cu:35: Wrong include format for external header GPUReconstructionCUDAHelpers.inc [wrong-format-external]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAGenRTC.cxx`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAGenRTC.cxx:18: Wrong include format for external header GPUReconstructionRTCHelpers.inc [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAGenRTC.cxx:19: Wrong include format for external header GPUKernelsWith1Warp.inc [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAGenRTC.cxx:25: Incomplete relative path utils/qGetLdBinarySymbols.h to GPU/GPUTracking/utils/qGetLdBinarySymbols.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAIncludesSystem.h`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAIncludesSystem.h:19: Incomplete relative path GPUStdSystemHeaders.h to GPU/GPUTracking/Base/GPUStdSystemHeaders.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAInternals.h`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAInternals.h:21: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAInternals.h:25: Incomplete absolute path GPUCommonHelpers.h to GPU/Common/GPUCommonHelpers.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAKernels.cu`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAKernels.cu:24: Wrong include format for external header GPUReconstructionIncludesDeviceAll.h [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAKernels.cu:26: Wrong include format for external header GPUReconstructionCUDAKernelsSpecialize.inc [wrong-format-external]
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAKernels.cu:27: Wrong include format for external header GPUReconstructionProcessingKernels.inc [wrong-format-external]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDARTCCalls.cu`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDARTCCalls.cu:31: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAkernel.template.cu`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDAkernel.template.cu:20: Incomplete relative path GPUReconstructionKernelMacros.h to GPU/GPUTracking/Base/GPUReconstructionKernelMacros.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/cuda/GPUReconstructionCUDArtc.cu`

```text
GPU/GPUTracking/Base/cuda/GPUReconstructionCUDArtc.cu:25: Wrong include format for external header GPUReconstructionIncludesDeviceAll.h [wrong-format-external]
```

#### `GPU/GPUTracking/Base/hip/GPUReconstructionHIPIncludesSystem.h`

```text
GPU/GPUTracking/Base/hip/GPUReconstructionHIPIncludesSystem.h:19: Incomplete relative path GPUStdSystemHeaders.h to GPU/GPUTracking/Base/GPUStdSystemHeaders.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/metal/GPUReconstructionMetal.h`

```text
GPU/GPUTracking/Base/metal/GPUReconstructionMetal.h:15: Incomplete relative path GPUReconstructionDeviceBase.h to GPU/GPUTracking/Base/GPUReconstructionDeviceBase.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/metal/GPUReconstructionMetalIncludesHost.h`

```text
GPU/GPUTracking/Base/metal/GPUReconstructionMetalIncludesHost.h:35: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/metal/GPUReconstructionMetalIncludesHost.h:38: Incomplete relative path GPUReconstructionIncludes.h to GPU/GPUTracking/Base/GPUReconstructionIncludes.h [incomplete-relative-path]
GPU/GPUTracking/Base/metal/GPUReconstructionMetalIncludesHost.h:39: Incomplete absolute path GPUCommonHelpers.h to GPU/Common/GPUCommonHelpers.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/opencl/GPUReconstructionOCL.cxx`

```text
GPU/GPUTracking/Base/opencl/GPUReconstructionOCL.cxx:16: Wrong include format for external header GPUDefParametersLoad.inc [wrong-format-external]
GPU/GPUTracking/Base/opencl/GPUReconstructionOCL.cxx:17: Incomplete relative path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-relative-path]
GPU/GPUTracking/Base/opencl/GPUReconstructionOCL.cxx:29: Incomplete relative path utils/qGetLdBinarySymbols.h to GPU/GPUTracking/utils/qGetLdBinarySymbols.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/opencl/GPUReconstructionOCL.h`

```text
GPU/GPUTracking/Base/opencl/GPUReconstructionOCL.h:18: Incomplete relative path GPUReconstructionDeviceBase.h to GPU/GPUTracking/Base/GPUReconstructionDeviceBase.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Base/opencl/GPUReconstructionOCLIncludesHost.h`

```text
GPU/GPUTracking/Base/opencl/GPUReconstructionOCLIncludesHost.h:30: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Base/opencl/GPUReconstructionOCLIncludesHost.h:33: Incomplete relative path GPUReconstructionIncludes.h to GPU/GPUTracking/Base/GPUReconstructionIncludes.h [incomplete-relative-path]
GPU/GPUTracking/Base/opencl/GPUReconstructionOCLIncludesHost.h:34: Incomplete absolute path GPUCommonHelpers.h to GPU/Common/GPUCommonHelpers.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Base/opencl/GPUReconstructionOCLKernels.cxx`

```text
GPU/GPUTracking/Base/opencl/GPUReconstructionOCLKernels.cxx:16: Wrong include format for external header GPUReconstructionKernelIncludes.h [wrong-format-external]
GPU/GPUTracking/Base/opencl/GPUReconstructionOCLKernels.cxx:18: Wrong include format for external header GPUReconstructionOCLKernelsSpecialize.inc [wrong-format-external]
GPU/GPUTracking/Base/opencl/GPUReconstructionOCLKernels.cxx:19: Wrong include format for external header GPUReconstructionProcessingKernels.inc [wrong-format-external]
GPU/GPUTracking/Base/opencl/GPUReconstructionOCLKernels.cxx:81: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCClusterRejection.h`

```text
GPU/GPUTracking/DataCompression/GPUTPCClusterRejection.h:18: Incomplete absolute path GPUTPCGMMergerTypes.h to GPU/GPUTracking/Merger/GPUTPCGMMergerTypes.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCClusterRejection.h:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCClusterStatistics.cxx`

```text
GPU/GPUTracking/DataCompression/GPUTPCClusterStatistics.cxx:16: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCClusterStatistics.cxx:17: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCCompression.cxx`

```text
GPU/GPUTracking/DataCompression/GPUTPCCompression.cxx:16: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompression.cxx:17: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompression.cxx:18: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompression.cxx:19: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
GPU/GPUTracking/DataCompression/GPUTPCCompression.cxx:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCCompression.h`

```text
GPU/GPUTracking/DataCompression/GPUTPCCompression.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompression.h:20: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompression.h:21: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompression.h:22: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompression.h:23: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompression.h:25: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCCompressionKernels.cxx`

```text
GPU/GPUTracking/DataCompression/GPUTPCCompressionKernels.cxx:16: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompressionKernels.cxx:17: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompressionKernels.cxx:18: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompressionKernels.cxx:19: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompressionKernels.cxx:22: Wrong include format for external header GPUTPCCompressionKernels.inc [wrong-format-external]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCCompressionKernels.h`

```text
GPU/GPUTracking/DataCompression/GPUTPCCompressionKernels.h:18: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCCompressionTrackModel.cxx`

```text
GPU/GPUTracking/DataCompression/GPUTPCCompressionTrackModel.cxx:16: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompressionTrackModel.cxx:17: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/DataCompression/GPUTPCCompressionTrackModel.cxx:70: Incomplete absolute path GPUTPCTrackLinearisation.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackLinearisation.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompressionTrackModel.cxx:71: Incomplete absolute path GPUTPCTracker.h to GPU/GPUTracking/SectorTracker/GPUTPCTracker.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCCompressionTrackModel.h`

```text
GPU/GPUTracking/DataCompression/GPUTPCCompressionTrackModel.h:22: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompressionTrackModel.h:26: Incomplete absolute path GPUTPCGMPropagator.h to GPU/GPUTracking/Merger/GPUTPCGMPropagator.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompressionTrackModel.h:27: Incomplete absolute path GPUTPCGMTrackParam.h to GPU/GPUTracking/Merger/GPUTPCGMTrackParam.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCCompressionTrackModel.h:30: Incomplete absolute path GPUTPCTrackParam.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackParam.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCDecompression.cxx`

```text
GPU/GPUTracking/DataCompression/GPUTPCDecompression.cxx:17: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompression.cxx:18: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompression.cxx:19: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompression.cxx:20: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCDecompression.h`

```text
GPU/GPUTracking/DataCompression/GPUTPCDecompression.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompression.h:20: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompression.h:21: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompression.h:22: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompression.h:23: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompression.h:24: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompression.h:26: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.cxx`

```text
GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.cxx:16: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.cxx:17: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.cxx:19: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.cxx:20: Wrong include format for external header TPCClusterDecompressionCore.inc [wrong-format-external]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.h`

```text
GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.h:18: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.h:19: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.h:20: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.h:21: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataCompression/TPCClusterDecompressor.cxx`

```text
GPU/GPUTracking/DataCompression/TPCClusterDecompressor.cxx:16: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/TPCClusterDecompressor.cxx:17: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/TPCClusterDecompressor.cxx:19: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/DataCompression/TPCClusterDecompressor.cxx:23: Wrong include format for external header TPCClusterDecompressionCore.inc [wrong-format-external]
```

#### `GPU/GPUTracking/DataTypes/CalibdEdxContainer.cxx`

```text
GPU/GPUTracking/DataTypes/CalibdEdxContainer.cxx:16: Wrong include format for external header TFile.h [wrong-format-external]
GPU/GPUTracking/DataTypes/CalibdEdxContainer.cxx:20: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/CalibdEdxContainer.cxx:21: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/CalibdEdxContainer.h`

```text
GPU/GPUTracking/DataTypes/CalibdEdxContainer.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/CalibdEdxContainer.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/CalibdEdxContainer.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/CalibdEdxContainer.h:25: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.cxx`

```text
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.cxx:13: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.cxx:14: Wrong include format for external header TFile.h [wrong-format-external]
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.cxx:24: Wrong include format for external header NDPiecewisePolynomials.inc [wrong-format-external]
```

#### `GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.h`

```text
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.h:18: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.h:19: Incomplete absolute path NDPiecewisePolynomials.h to GPU/Utils/NDPiecewisePolynomials.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologyPol.h:21: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologySpline.cxx`

```text
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologySpline.cxx:18: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologySpline.h`

```text
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologySpline.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologySpline.h:22: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologySpline.h:23: Incomplete absolute path Spline.h to GPU/Utils/Spline.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/CalibdEdxTrackTopologySpline.h:24: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUConfigDump.cxx`

```text
GPU/GPUTracking/DataTypes/GPUConfigDump.cxx:23: Incomplete relative path utils/qconfig_helpers.h to GPU/GPUTracking/utils/qconfig_helpers.h [incomplete-relative-path]
GPU/GPUTracking/DataTypes/GPUConfigDump.cxx:32: Incomplete relative path utils/qconfig_internal.h to GPU/GPUTracking/utils/qconfig_internal.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/DataTypes/GPUConfigDump.h`

```text
GPU/GPUTracking/DataTypes/GPUConfigDump.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h`

```text
GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h:29: Incomplete relative path utils/bitfield.h to GPU/GPUTracking/utils/bitfield.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/DataTypes/GPUDataTypesIO.h`

```text
GPU/GPUTracking/DataTypes/GPUDataTypesIO.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUDataTypesQA.h`

```text
GPU/GPUTracking/DataTypes/GPUDataTypesQA.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUHostDataTypes.h`

```text
GPU/GPUTracking/DataTypes/GPUHostDataTypes.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUKernelClassesFwd.h`

```text
GPU/GPUTracking/DataTypes/GPUKernelClassesFwd.h:23: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
```

#### `GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.cxx`

```text
GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.cxx:17: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h`

```text
GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h:18: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUNewCalibValues.h`

```text
GPU/GPUTracking/DataTypes/GPUNewCalibValues.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUO2ConfigurableParam.cxx`

```text
GPU/GPUTracking/DataTypes/GPUO2ConfigurableParam.cxx:16: Incomplete relative path Interface/GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-relative-path]
GPU/GPUTracking/DataTypes/GPUO2ConfigurableParam.cxx:38: Incomplete absolute path GPUSettingsList.h to GPU/GPUTracking/Definitions/GPUSettingsList.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/GPUO2ConfigurableParam.cxx:83: Incomplete absolute path GPUSettingsList.h to GPU/GPUTracking/Definitions/GPUSettingsList.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUO2ConfigurableParam.h`

```text
GPU/GPUTracking/DataTypes/GPUO2ConfigurableParam.h:29: Incomplete absolute path GPUDefMacros.h to GPU/GPUTracking/Definitions/GPUDefMacros.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/GPUO2ConfigurableParam.h:62: Incomplete absolute path GPUSettingsList.h to GPU/GPUTracking/Definitions/GPUSettingsList.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUOutputControl.h`

```text
GPU/GPUTracking/DataTypes/GPUOutputControl.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUSettings.h`

```text
GPU/GPUTracking/DataTypes/GPUSettings.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/GPUSettings.h:88: Incomplete relative path utils/qconfig.h to GPU/GPUTracking/utils/qconfig.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.cxx`

```text
GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.cxx:16: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.h`

```text
GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTPCExtraADC.h`

```text
GPU/GPUTracking/DataTypes/GPUTPCExtraADC.h:15: Incomplete absolute path GPUDefConstantsAndSettings.h to GPU/GPUTracking/Definitions/GPUDefConstantsAndSettings.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h`

```text
GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTPCGMPolynomialField.cxx`

```text
GPU/GPUTracking/DataTypes/GPUTPCGMPolynomialField.cxx:18: Incomplete absolute path GPUCommonConstants.h to GPU/Common/GPUCommonConstants.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTPCGMPolynomialField.h`

```text
GPU/GPUTracking/DataTypes/GPUTPCGMPolynomialField.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTPCGeometry.h`

```text
GPU/GPUTracking/DataTypes/GPUTPCGeometry.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTRDDef.h`

```text
GPU/GPUTracking/DataTypes/GPUTRDDef.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTRDInterfaceO2Track.h`

```text
GPU/GPUTracking/DataTypes/GPUTRDInterfaceO2Track.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTRDRecoParam.cxx`

```text
GPU/GPUTracking/DataTypes/GPUTRDRecoParam.cxx:16: Wrong include format for external header GPUO2InterfaceConfiguration.inc [wrong-format-external]
GPU/GPUTracking/DataTypes/GPUTRDRecoParam.cxx:19: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/GPUTRDRecoParam.cxx:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h`

```text
GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h:20: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h:21: Incomplete absolute path GPUCommonArray.h to GPU/Common/GPUCommonArray.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h:22: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTRDTrack.cxx`

```text
GPU/GPUTracking/DataTypes/GPUTRDTrack.cxx:16: Incomplete absolute path GPUTRDInterfaces.h to GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/GPUTRDTrack.cxx:19: Wrong include format for external header GPUTRDTrack.inc [wrong-format-external]
```

#### `GPU/GPUTracking/DataTypes/GPUTRDTrack.h`

```text
GPU/GPUTracking/DataTypes/GPUTRDTrack.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/GPUTRDTrack.h:20: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/GPUTRDTrackO2.cxx`

```text
GPU/GPUTracking/DataTypes/GPUTRDTrackO2.cxx:18: Wrong include format for external header GPUTRDTrack.inc [wrong-format-external]
```

#### `GPU/GPUTracking/DataTypes/GPUTriggerOutputs.h`

```text
GPU/GPUTracking/DataTypes/GPUTriggerOutputs.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/ORTRootSerializer.h`

```text
GPU/GPUTracking/DataTypes/ORTRootSerializer.h:19: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/TPCPadBitMap.h`

```text
GPU/GPUTracking/DataTypes/TPCPadBitMap.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/TPCPadBitMap.h:20: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/TPCPadBitMap.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/TPCPadGainCalib.h`

```text
GPU/GPUTracking/DataTypes/TPCPadGainCalib.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/TPCPadGainCalib.h:20: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/DataTypes/TPCPadGainCalib.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/DataTypes/TPCZSLinkMapping.h`

```text
GPU/GPUTracking/DataTypes/TPCZSLinkMapping.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Debug/GPUROOTDump.h`

```text
GPU/GPUTracking/Debug/GPUROOTDump.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Debug/GPUROOTDumpCore.h`

```text
GPU/GPUTracking/Debug/GPUROOTDumpCore.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Debug/GPUROOTDumpCore.h:19: Incomplete relative path utils/stdspinlock.h to GPU/GPUTracking/utils/stdspinlock.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Debug/GPUTPCClusterFilter.cxx`

```text
GPU/GPUTracking/Debug/GPUTPCClusterFilter.cxx:15: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Debug/GPUTPCClusterFilter.h`

```text
GPU/GPUTracking/Debug/GPUTPCClusterFilter.h:21: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Definitions/GPUDef.h`

```text
GPU/GPUTracking/Definitions/GPUDef.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Definitions/GPUDef.h:22: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Definitions/GPUDefConstantsAndSettings.h`

```text
GPU/GPUTracking/Definitions/GPUDefConstantsAndSettings.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Definitions/GPUDefParametersConstants.h`

```text
GPU/GPUTracking/Definitions/GPUDefParametersConstants.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Definitions/GPUDefParametersWrapper.h`

```text
GPU/GPUTracking/Definitions/GPUDefParametersWrapper.h:22: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Definitions/GPUDefParametersWrapper.h:25: Wrong include format for external header GPUDefParametersDefaults.h [wrong-format-external]
```

#### `GPU/GPUTracking/Definitions/GPUGetConstexpr.h`

```text
GPU/GPUTracking/Definitions/GPUGetConstexpr.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Definitions/GPULogging.h`

```text
GPU/GPUTracking/Definitions/GPULogging.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Definitions/GPUSettingsList.h`

```text
GPU/GPUTracking/Definitions/GPUSettingsList.h:22: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Global/GPUChain.h`

```text
GPU/GPUTracking/Global/GPUChain.h:18: Incomplete absolute path GPUReconstructionCPU.h to GPU/GPUTracking/Base/GPUReconstructionCPU.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChain.h:19: Incomplete absolute path GPUReconstructionCPUKernels.h to GPU/GPUTracking/Base/GPUReconstructionCPUKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChain.h:20: Incomplete absolute path GPUKernelClassesFwd.h to GPU/GPUTracking/DataTypes/GPUKernelClassesFwd.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChain.h:267: Wrong include format for external header GPUReconstructionKernelList.h [wrong-format-external]
```

#### `GPU/GPUTracking/Global/GPUChainITS.cxx`

```text
GPU/GPUTracking/Global/GPUChainITS.cxx:16: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainITS.cxx:19: Incomplete absolute path GPUReconstructionIncludesITS.h to GPU/GPUTracking/Base/GPUReconstructionIncludesITS.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Global/GPUChainTracking.cxx`

```text
GPU/GPUTracking/Global/GPUChainTracking.cxx:21: Wrong include format for external header GPUChainTrackingGetters.inc [wrong-format-external]
GPU/GPUTracking/Global/GPUChainTracking.cxx:22: Incomplete absolute path GPUReconstructionIO.h to GPU/GPUTracking/Base/GPUReconstructionIO.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:24: Incomplete absolute path GPUTPCGMMergedTrack.h to GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:25: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:26: Incomplete absolute path GPUTPCTrack.h to GPU/GPUTracking/SectorTracker/GPUTPCTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:27: Incomplete absolute path GPUTPCHitId.h to GPU/GPUTracking/SectorTracker/GPUTPCHitId.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:28: Incomplete absolute path GPUTPCClusterData.h to GPU/GPUTracking/SectorTracker/GPUTPCClusterData.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:29: Incomplete absolute path TPCZSLinkMapping.h to GPU/GPUTracking/DataTypes/TPCZSLinkMapping.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:30: Incomplete absolute path GPUTRDTrackletWord.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:31: Incomplete absolute path AliHLTTPCClusterMCData.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCClusterMCData.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:32: Incomplete absolute path GPUTPCMCInfo.h to GPU/GPUTracking/SectorTracker/GPUTPCMCInfo.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:33: Incomplete absolute path GPUTRDTrack.h to GPU/GPUTracking/DataTypes/GPUTRDTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:34: Incomplete absolute path GPUTRDTracker.h to GPU/GPUTracking/TRDTracking/GPUTRDTracker.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:35: Incomplete absolute path AliHLTTPCRawCluster.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCRawCluster.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:36: Incomplete absolute path GPUTRDTrackletLabels.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletLabels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:37: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:38: Incomplete relative path display/GPUDisplayInterface.h to GPU/GPUTracking/display/GPUDisplayInterface.h [incomplete-relative-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:39: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:40: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:41: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:43: Incomplete absolute path GPUNewCalibValues.h to GPU/GPUTracking/DataTypes/GPUNewCalibValues.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:44: Incomplete absolute path GPUTriggerOutputs.h to GPU/GPUTracking/DataTypes/GPUTriggerOutputs.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:45: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
GPU/GPUTracking/Global/GPUChainTracking.cxx:47: Incomplete absolute path GPUTPCClusterStatistics.h to GPU/GPUTracking/DataCompression/GPUTPCClusterStatistics.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:48: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:49: Incomplete absolute path GPUTPCCFChainContext.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChainContext.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:50: Incomplete absolute path GPUTrackingRefit.h to GPU/GPUTracking/Refit/GPUTrackingRefit.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:51: Incomplete absolute path CalibdEdxContainer.h to GPU/GPUTracking/DataTypes/CalibdEdxContainer.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:53: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:55: Incomplete relative path utils/linux_helpers.h to GPU/GPUTracking/utils/linux_helpers.h [incomplete-relative-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:56: Incomplete relative path utils/strtag.h to GPU/GPUTracking/utils/strtag.h [incomplete-relative-path]
GPU/GPUTracking/Global/GPUChainTracking.cxx:59: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Global/GPUChainTracking.h`

```text
GPU/GPUTracking/Global/GPUChainTracking.h:19: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.h:20: Incomplete absolute path GPUDataTypesConfig.h to GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.h:21: Incomplete absolute path GPUCommonAlignedAlloc.h to GPU/Common/GPUCommonAlignedAlloc.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTracking.h:22: Incomplete relative path utils/HashStreamBuf.h to GPU/GPUTracking/utils/HashStreamBuf.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:18: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:19: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:20: Incomplete absolute path GPUTPCExtraADC.h to GPU/GPUTracking/DataTypes/GPUTPCExtraADC.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:21: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:23: Incomplete absolute path GPUNewCalibValues.h to GPU/GPUTracking/DataTypes/GPUNewCalibValues.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:24: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:25: Incomplete absolute path CfChargePos.h to GPU/GPUTracking/TPCClusterFinder/CfChargePos.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:26: Incomplete absolute path CfArray2D.h to GPU/GPUTracking/TPCClusterFinder/CfArray2D.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:27: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:28: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:29: Incomplete absolute path GPUTPCCFStreamCompaction.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFStreamCompaction.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:30: Incomplete absolute path GPUTPCCFChargeMapFiller.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChargeMapFiller.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:31: Incomplete absolute path GPUTPCCFDecodeZS.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:32: Incomplete absolute path GPUTPCCFCheckPadBaseline.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFCheckPadBaseline.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:33: Incomplete absolute path GPUTPCCFPeakFinder.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFPeakFinder.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:34: Incomplete absolute path GPUTPCCFNoiseSuppression.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFNoiseSuppression.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:35: Incomplete absolute path GPUTPCCFDeconvolution.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDeconvolution.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:36: Incomplete absolute path GPUTPCCFClusterizer.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFClusterizer.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:37: Incomplete absolute path GPUTPCCFGather.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFGather.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:38: Incomplete absolute path GPUTPCCFMCLabelFlattener.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFMCLabelFlattener.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:39: Incomplete absolute path GPUTriggerOutputs.h to GPU/GPUTracking/DataTypes/GPUTriggerOutputs.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:40: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:41: Incomplete absolute path GPUTPCCFChainContext.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChainContext.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:49: Incomplete absolute path GPUTPCNNClusterizerKernels.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:50: Incomplete absolute path GPUTPCNNClusterizerHost.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerHost.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:51: Incomplete absolute path ORTRootSerializer.h to GPU/GPUTracking/DataTypes/ORTRootSerializer.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:58: Incomplete relative path utils/VcShim.h to GPU/GPUTracking/utils/VcShim.h [incomplete-relative-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:59: Incomplete relative path utils/strtag.h to GPU/GPUTracking/utils/strtag.h [incomplete-relative-path]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:60: Incomplete relative path utils/vecpod.h to GPU/GPUTracking/utils/vecpod.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:17: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:18: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:19: Incomplete absolute path GPUTPCExtraADC.h to GPU/GPUTracking/DataTypes/GPUTPCExtraADC.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:21: Incomplete absolute path GPUTPCCFChainContext.h to GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChainContext.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:22: Incomplete absolute path TPCClusterDecompressor.h to GPU/GPUTracking/DataCompression/TPCClusterDecompressor.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:23: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:24: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:25: Incomplete absolute path GPUTPCCompressionKernels.h to GPU/GPUTracking/DataCompression/GPUTPCCompressionKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:26: Incomplete absolute path GPUTPCDecompressionKernels.h to GPU/GPUTracking/DataCompression/GPUTPCDecompressionKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:29: Incomplete relative path utils/strtag.h to GPU/GPUTracking/utils/strtag.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:17: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:18: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:19: Incomplete absolute path GPUTPCClusterFilter.h to GPU/GPUTracking/Debug/GPUTPCClusterFilter.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:26: Incomplete absolute path bitmapfile.h to GPU/GPUTracking/display/helpers/bitmapfile.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingIO.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:16: Incomplete absolute path GPUReconstructionIO.h to GPU/GPUTracking/Base/GPUReconstructionIO.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:17: Incomplete absolute path GPUTPCClusterData.h to GPU/GPUTracking/SectorTracker/GPUTPCClusterData.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:18: Incomplete absolute path GPUTPCGMMergedTrack.h to GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:19: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:20: Incomplete absolute path GPUTPCTrack.h to GPU/GPUTracking/SectorTracker/GPUTPCTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:21: Incomplete absolute path GPUTPCHitId.h to GPU/GPUTracking/SectorTracker/GPUTPCHitId.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:22: Incomplete absolute path GPUTRDTrackletWord.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:23: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:24: Incomplete absolute path AliHLTTPCClusterMCData.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCClusterMCData.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:25: Incomplete absolute path GPUTPCMCInfo.h to GPU/GPUTracking/SectorTracker/GPUTPCMCInfo.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:26: Incomplete absolute path GPUTRDTrack.h to GPU/GPUTracking/DataTypes/GPUTRDTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:27: Incomplete absolute path GPUTRDTracker.h to GPU/GPUTracking/TRDTracking/GPUTRDTracker.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:28: Incomplete absolute path AliHLTTPCRawCluster.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCRawCluster.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:29: Incomplete absolute path GPUTRDTrackletLabels.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletLabels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:30: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:31: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:32: Incomplete absolute path GPUReconstructionConvert.h to GPU/GPUTracking/Base/GPUReconstructionConvert.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:33: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:35: Incomplete absolute path TPCZSLinkMapping.h to GPU/GPUTracking/DataTypes/TPCZSLinkMapping.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:36: Incomplete absolute path GPUTriggerOutputs.h to GPU/GPUTracking/DataTypes/GPUTriggerOutputs.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:37: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:41: Incomplete absolute path GPUTPCClusterStatistics.h to GPU/GPUTracking/DataCompression/GPUTPCClusterStatistics.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:43: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:45: Incomplete absolute path CalibdEdxContainer.h to GPU/GPUTracking/DataTypes/CalibdEdxContainer.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:47: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:51: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:17: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:18: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:19: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:20: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:21: Incomplete absolute path GPUTPCGMMerger.h to GPU/GPUTracking/Merger/GPUTPCGMMerger.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:22: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:23: Incomplete absolute path GPUTPCGMMergerGPU.h to GPU/GPUTracking/Merger/GPUTPCGMMergerGPU.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:24: Incomplete absolute path GPUTPCGMO2Output.h to GPU/GPUTracking/Merger/GPUTPCGMO2Output.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:25: Incomplete absolute path GPUTPCGlobalDebugSortKernels.h to GPU/GPUTracking/Merger/GPUTPCGlobalDebugSortKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:26: Incomplete relative path utils/strtag.h to GPU/GPUTracking/utils/strtag.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingRefit.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingRefit.cxx:16: Wrong include format for external header GPUChainTrackingGetters.inc [wrong-format-external]
GPU/GPUTracking/Global/GPUChainTrackingRefit.cxx:17: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingRefit.cxx:18: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingRefit.cxx:19: Incomplete absolute path GPUTrackingRefit.h to GPU/GPUTracking/Refit/GPUTrackingRefit.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingRefit.cxx:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingRefit.cxx:21: Incomplete absolute path GPUTrackingRefitKernel.h to GPU/GPUTracking/Refit/GPUTrackingRefitKernel.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:17: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:18: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:19: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:21: Incomplete absolute path GPUTPCClusterOccupancyMap.h to GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:22: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:23: Incomplete absolute path GPUTPCExtrapolationTracking.h to GPU/GPUTracking/SectorTracker/GPUTPCExtrapolationTracking.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:24: Incomplete absolute path GPUTPCCreateOccupancyMap.h to GPU/GPUTracking/SectorTracker/GPUTPCCreateOccupancyMap.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:25: Incomplete absolute path GPUTPCCreateTrackingData.h to GPU/GPUTracking/SectorTracker/GPUTPCCreateTrackingData.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:26: Incomplete absolute path GPUTPCNeighboursFinder.h to GPU/GPUTracking/SectorTracker/GPUTPCNeighboursFinder.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:27: Incomplete absolute path GPUTPCNeighboursCleaner.h to GPU/GPUTracking/SectorTracker/GPUTPCNeighboursCleaner.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:28: Incomplete absolute path GPUTPCStartHitsFinder.h to GPU/GPUTracking/SectorTracker/GPUTPCStartHitsFinder.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:29: Incomplete absolute path GPUTPCStartHitsSorter.h to GPU/GPUTracking/SectorTracker/GPUTPCStartHitsSorter.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:30: Incomplete absolute path GPUTPCTrackletConstructor.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:31: Incomplete absolute path GPUTPCTrackletSelector.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackletSelector.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:32: Incomplete absolute path GPUTPCSectorDebugSortKernels.h to GPU/GPUTracking/SectorTracker/GPUTPCSectorDebugSortKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:33: Incomplete relative path utils/strtag.h to GPU/GPUTracking/utils/strtag.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:16: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:17: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:18: Incomplete absolute path GPUTRDTrackletWord.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:19: Incomplete absolute path GPUTRDTrackletLabels.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletLabels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:20: Incomplete absolute path GPUTRDTrack.h to GPU/GPUTracking/DataTypes/GPUTRDTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:21: Incomplete absolute path GPUTRDTracker.h to GPU/GPUTracking/TRDTracking/GPUTRDTracker.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:23: Incomplete absolute path GPUTRDTrackerKernels.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackerKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:24: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:25: Incomplete relative path utils/strtag.h to GPU/GPUTracking/utils/strtag.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx:16: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx:17: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx:19: Incomplete absolute path GPUReconstructionConvert.h to GPU/GPUTracking/Base/GPUReconstructionConvert.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx:20: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx:21: Incomplete absolute path AliHLTTPCRawCluster.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCRawCluster.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx:22: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx:23: Incomplete absolute path GPUTPCClusterData.h to GPU/GPUTracking/SectorTracker/GPUTPCClusterData.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx:28: Incomplete relative path utils/strtag.h to GPU/GPUTracking/utils/strtag.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Global/GPUErrors.cxx`

```text
GPU/GPUTracking/Global/GPUErrors.cxx:16: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUErrors.cxx:17: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUErrors.cxx:18: Incomplete absolute path GPUDefMacros.h to GPU/GPUTracking/Definitions/GPUDefMacros.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUErrors.cxx:19: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Global/GPUErrors.h`

```text
GPU/GPUTracking/Global/GPUErrors.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Global/GPUTrackingInputProvider.cxx`

```text
GPU/GPUTracking/Global/GPUTrackingInputProvider.cxx:16: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUTrackingInputProvider.cxx:17: Incomplete absolute path GPUTRDTrackletWord.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUTrackingInputProvider.cxx:18: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUTrackingInputProvider.cxx:19: Incomplete absolute path GPUTPCClusterOccupancyMap.h to GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUTrackingInputProvider.cxx:21: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUTrackingInputProvider.cxx:23: Incomplete absolute path GPUTRDSpacePoint.h to GPU/GPUTracking/TRDTracking/GPUTRDSpacePoint.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Global/GPUTrackingInputProvider.h`

```text
GPU/GPUTracking/Global/GPUTrackingInputProvider.h:18: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/Global/GPUTrackingInputProvider.h:19: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2Interface.cxx`

```text
GPU/GPUTracking/Interface/GPUO2Interface.cxx:16: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2Interface.cxx:17: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2Interface.cxx:18: Wrong include format for external header GPUChainTrackingGetters.inc [wrong-format-external]
GPU/GPUTracking/Interface/GPUO2Interface.cxx:19: Incomplete absolute path GPUChainITS.h to GPU/GPUTracking/Global/GPUChainITS.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2Interface.cxx:20: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2Interface.cxx:21: Incomplete absolute path GPUOutputControl.h to GPU/GPUTracking/DataTypes/GPUOutputControl.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2Interface.cxx:23: Incomplete absolute path GPUReconstructionConvert.h to GPU/GPUTracking/Base/GPUReconstructionConvert.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2Interface.cxx:24: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/Interface/GPUO2Interface.cxx:25: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2Interface.cxx:26: Incomplete absolute path GPUOutputControl.h to GPU/GPUTracking/DataTypes/GPUOutputControl.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2Interface.h`

```text
GPU/GPUTracking/Interface/GPUO2Interface.h:18: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2Interface.h:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2Interface.h:20: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2Interface.h:21: Incomplete absolute path GPUDataTypesConfig.h to GPU/GPUTracking/DataTypes/GPUDataTypesConfig.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.cxx`

```text
GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.cxx:16: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h`

```text
GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h:18: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h:19: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h:20: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h:21: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h:22: Incomplete absolute path GPUOutputControl.h to GPU/GPUTracking/DataTypes/GPUOutputControl.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2InterfaceDisplay.cxx`

```text
GPU/GPUTracking/Interface/GPUO2InterfaceDisplay.cxx:15: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceDisplay.cxx:16: Incomplete relative path display/GPUDisplayInterface.h to GPU/GPUTracking/display/GPUDisplayInterface.h [incomplete-relative-path]
GPU/GPUTracking/Interface/GPUO2InterfaceDisplay.cxx:17: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2InterfaceDisplay.h`

```text
GPU/GPUTracking/Interface/GPUO2InterfaceDisplay.h:18: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceDisplay.h:21: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2InterfaceQA.cxx`

```text
GPU/GPUTracking/Interface/GPUO2InterfaceQA.cxx:15: Wrong include format for external header TGraphAsymmErrors.h [wrong-format-external]
GPU/GPUTracking/Interface/GPUO2InterfaceQA.cxx:16: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceQA.cxx:17: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2InterfaceQA.h`

```text
GPU/GPUTracking/Interface/GPUO2InterfaceQA.h:18: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2InterfaceRefit.cxx`

```text
GPU/GPUTracking/Interface/GPUO2InterfaceRefit.cxx:19: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceRefit.cxx:20: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceRefit.cxx:21: Incomplete absolute path GPUTrackingRefit.h to GPU/GPUTracking/Refit/GPUTrackingRefit.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceRefit.cxx:22: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceRefit.cxx:23: Incomplete absolute path GPUTPCClusterOccupancyMap.h to GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h`

```text
GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h:18: Incomplete absolute path GPUO2ExternalUser.h to GPU/GPUTracking/DataTypes/GPUO2ExternalUser.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Interface/GPUO2InterfaceUtils.cxx`

```text
GPU/GPUTracking/Interface/GPUO2InterfaceUtils.cxx:18: Incomplete absolute path TPCPadGainCalib.h to GPU/GPUTracking/DataTypes/TPCPadGainCalib.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceUtils.cxx:19: Incomplete absolute path CalibdEdxContainer.h to GPU/GPUTracking/DataTypes/CalibdEdxContainer.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceUtils.cxx:22: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceUtils.cxx:23: Incomplete absolute path GPUReconstructionConvert.h to GPU/GPUTracking/Base/GPUReconstructionConvert.h [incomplete-absolute-path]
GPU/GPUTracking/Interface/GPUO2InterfaceUtils.cxx:29: Incomplete absolute path GPUTPCClusterOccupancyMap.h to GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMBorderTrack.h`

```text
GPU/GPUTracking/Merger/GPUTPCGMBorderTrack.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMBorderTrack.h:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h`

```text
GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h:19: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx`

```text
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:19: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:22: Incomplete absolute path AliHLTTPCClusterMCData.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCClusterMCData.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:23: Incomplete absolute path GPUROOTDump.h to GPU/GPUTracking/Debug/GPUROOTDump.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:30: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:33: Incomplete absolute path GPUTPCTracker.h to GPU/GPUTracking/SectorTracker/GPUTPCTracker.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:34: Incomplete absolute path GPUTPCTrackParam.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:36: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:37: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:38: Incomplete absolute path GPUTPCConvertImpl.h to GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:39: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:40: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:42: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:43: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:44: Incomplete absolute path GPUCommonConstants.h to GPU/Common/GPUCommonConstants.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:46: Incomplete absolute path GPUTPCTrackParam.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:48: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:49: Incomplete absolute path GPUTPCTrackLinearisation.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackLinearisation.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:149: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:150: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.cxx:168: Incomplete absolute path GPUQAHelper.h to GPU/GPUTracking/qa/GPUQAHelper.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMMerger.h`

```text
GPU/GPUTracking/Merger/GPUTPCGMMerger.h:18: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.h:19: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.h:24: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.h:26: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMerger.h:27: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx`

```text
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:21: Incomplete absolute path GPUTPCTracker.h to GPU/GPUTracking/SectorTracker/GPUTPCTracker.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:22: Incomplete absolute path GPUTPCTrackParam.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:24: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:25: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:26: Incomplete absolute path GPUTPCTrackParam.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:28: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:29: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:33: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:34: Incomplete absolute path GPUDebugStreamer.h to GPU/Common/GPUDebugStreamer.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:35: Incomplete absolute path GPUTPCClusterOccupancyMap.h to GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:36: Incomplete absolute path GPUTrackingRefit.h to GPU/GPUTracking/Refit/GPUTrackingRefit.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:37: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerDump.cxx:38: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMMergerGPU.cxx`

```text
GPU/GPUTracking/Merger/GPUTPCGMMergerGPU.cxx:16: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerGPU.cxx:17: Incomplete absolute path GPUReconstructionThreading.h to GPU/GPUTracking/Base/GPUReconstructionThreading.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMMergerGPU.h`

```text
GPU/GPUTracking/Merger/GPUTPCGMMergerGPU.h:18: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerGPU.h:19: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMMergerTypes.h`

```text
GPU/GPUTracking/Merger/GPUTPCGMMergerTypes.h:18: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMMergerTypes.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMO2Output.cxx`

```text
GPU/GPUTracking/Merger/GPUTPCGMO2Output.cxx:15: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMO2Output.cxx:17: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMO2Output.cxx:21: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMO2Output.cxx:22: Incomplete absolute path GPUGetConstexpr.h to GPU/GPUTracking/Definitions/GPUGetConstexpr.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMO2Output.cxx:27: Incomplete absolute path GPUQAHelper.h to GPU/GPUTracking/qa/GPUQAHelper.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMO2Output.h`

```text
GPU/GPUTracking/Merger/GPUTPCGMO2Output.h:18: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMPhysicalTrackModel.cxx`

```text
GPU/GPUTracking/Merger/GPUTPCGMPhysicalTrackModel.cxx:16: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMPolynomialFieldManager.cxx`

```text
GPU/GPUTracking/Merger/GPUTPCGMPolynomialFieldManager.cxx:15: Incomplete absolute path GPUCommonConstants.h to GPU/Common/GPUCommonConstants.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMPolynomialFieldManager.cxx:17: Incomplete absolute path GPUTPCGMPolynomialField.h to GPU/GPUTracking/DataTypes/GPUTPCGMPolynomialField.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMPolynomialFieldManager.h`

```text
GPU/GPUTracking/Merger/GPUTPCGMPolynomialFieldManager.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMPropagator.cxx`

```text
GPU/GPUTracking/Merger/GPUTPCGMPropagator.cxx:17: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMPropagator.cxx:18: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMPropagator.cxx:19: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMPropagator.cxx:20: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/Merger/GPUTPCGMPropagator.cxx:22: Incomplete absolute path GPUDebugStreamer.h to GPU/Common/GPUDebugStreamer.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMPropagator.h`

```text
GPU/GPUTracking/Merger/GPUTPCGMPropagator.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMPropagator.h:20: Incomplete absolute path GPUTPCGMPolynomialField.h to GPU/GPUTracking/DataTypes/GPUTPCGMPolynomialField.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMPropagator.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMSectorTrack.cxx`

```text
GPU/GPUTracking/Merger/GPUTPCGMSectorTrack.cxx:15: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMSectorTrack.cxx:18: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMSectorTrack.cxx:20: Incomplete absolute path GPUTPCConvertImpl.h to GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMSectorTrack.cxx:21: Wrong include format for external header GPUParam.inc [wrong-format-external]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMSectorTrack.h`

```text
GPU/GPUTracking/Merger/GPUTPCGMSectorTrack.h:18: Incomplete absolute path GPUTPCTrack.h to GPU/GPUTracking/SectorTracker/GPUTPCTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMSectorTrack.h:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMSectorTrack.h:21: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx`

```text
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:18: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:24: Incomplete absolute path GPUTPCGMPolynomialField.h to GPU/GPUTracking/DataTypes/GPUTPCGMPolynomialField.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:26: Incomplete absolute path GPUTPCTracker.h to GPU/GPUTracking/SectorTracker/GPUTPCTracker.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:27: Incomplete absolute path GPUdEdx.h to GPU/GPUTracking/dEdx/GPUdEdx.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:28: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:29: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:30: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:31: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:32: Incomplete absolute path GPUTPCConvertImpl.h to GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:34: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:35: Incomplete absolute path GPUGetConstexpr.h to GPU/GPUTracking/Definitions/GPUGetConstexpr.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:38: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.cxx:39: Incomplete absolute path AliHLTTPCClusterMCData.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCClusterMCData.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGMTrackParam.h`

```text
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.h:18: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.h:19: Incomplete absolute path GPUTPCGMMergedTrackHit.h to GPU/GPUTracking/DataTypes/GPUTPCGMMergedTrackHit.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGMTrackParam.h:22: Incomplete absolute path GPUdEdxInfo.h to GPU/GPUTracking/DataTypes/GPUdEdxInfo.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGlobalDebugSortKernels.cxx`

```text
GPU/GPUTracking/Merger/GPUTPCGlobalDebugSortKernels.cxx:15: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGlobalDebugSortKernels.cxx:16: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGlobalDebugSortKernels.cxx:17: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGlobalDebugSortKernels.cxx:18: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/GPUTPCGlobalDebugSortKernels.h`

```text
GPU/GPUTracking/Merger/GPUTPCGlobalDebugSortKernels.h:18: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGlobalDebugSortKernels.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/GPUTPCGlobalDebugSortKernels.h:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Merger/macros/checkPropagation.C`

```text
GPU/GPUTracking/Merger/macros/checkPropagation.C:13: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/GPUTracking/Merger/macros/checkPropagation.C:14: Wrong include format for external header TFile.h [wrong-format-external]
GPU/GPUTracking/Merger/macros/checkPropagation.C:15: Wrong include format for external header TMath.h [wrong-format-external]
GPU/GPUTracking/Merger/macros/checkPropagation.C:16: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/GPUTracking/Merger/macros/checkPropagation.C:17: Wrong include format for external header TH1F.h [wrong-format-external]
GPU/GPUTracking/Merger/macros/checkPropagation.C:18: Incomplete absolute path GPUCommonConstants.h to GPU/Common/GPUCommonConstants.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/macros/checkPropagation.C:19: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
GPU/GPUTracking/Merger/macros/checkPropagation.C:20: Incomplete relative path GPUTPCGMPhysicalTrackModel.h to GPU/GPUTracking/Merger/GPUTPCGMPhysicalTrackModel.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Refit/GPUTrackParamConvert.h`

```text
GPU/GPUTracking/Refit/GPUTrackParamConvert.h:18: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackParamConvert.h:19: Incomplete absolute path GPUTPCGMTrackParam.h to GPU/GPUTracking/Merger/GPUTPCGMTrackParam.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackParamConvert.h:20: Incomplete absolute path GPUTPCGMMergedTrack.h to GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackParamConvert.h:21: Incomplete absolute path GPUTPCGMPropagator.h to GPU/GPUTracking/Merger/GPUTPCGMPropagator.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Refit/GPUTrackingRefit.cxx`

```text
GPU/GPUTracking/Refit/GPUTrackingRefit.cxx:18: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackingRefit.cxx:19: Incomplete absolute path GPUTPCGMTrackParam.h to GPU/GPUTracking/Merger/GPUTPCGMTrackParam.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackingRefit.cxx:20: Incomplete absolute path GPUTPCGMMergedTrack.h to GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackingRefit.cxx:21: Incomplete absolute path GPUTPCGMPropagator.h to GPU/GPUTracking/Merger/GPUTPCGMPropagator.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackingRefit.cxx:22: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackingRefit.cxx:24: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackingRefit.cxx:27: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/Refit/GPUTrackingRefit.cxx:28: Incomplete absolute path GPUCommonArray.h to GPU/Common/GPUCommonArray.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackingRefit.cxx:29: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Refit/GPUTrackingRefit.h`

```text
GPU/GPUTracking/Refit/GPUTrackingRefit.h:18: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackingRefit.h:19: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Refit/GPUTrackingRefitKernel.cxx`

```text
GPU/GPUTracking/Refit/GPUTrackingRefitKernel.cxx:15: Incomplete absolute path GPUROOTDump.h to GPU/GPUTracking/Debug/GPUROOTDump.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Refit/GPUTrackingRefitKernel.h`

```text
GPU/GPUTracking/Refit/GPUTrackingRefitKernel.h:18: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/Refit/GPUTrackingRefitKernel.h:19: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCCreateOccupancyMap.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCCreateOccupancyMap.cxx:16: Incomplete absolute path GPUTPCClusterOccupancyMap.h to GPU/GPUTracking/DataTypes/GPUTPCClusterOccupancyMap.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCCreateOccupancyMap.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCCreateOccupancyMap.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCCreateOccupancyMap.h:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCCreateTrackingData.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCCreateTrackingData.cxx:17: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCCreateTrackingData.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCCreateTrackingData.h:20: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCCreateTrackingData.h:21: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCDef.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCDef.h:19: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCExtrapolationTracking.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCExtrapolationTracking.cxx:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCExtrapolationTracking.cxx:21: Wrong include format for external header GPUParam.inc [wrong-format-external]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCExtrapolationTracking.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCExtrapolationTracking.h:18: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCExtrapolationTracking.h:19: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCGrid.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCGrid.cxx:16: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCNeighboursCleaner.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCNeighboursCleaner.cxx:17: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCNeighboursCleaner.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCNeighboursCleaner.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCNeighboursCleaner.h:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCNeighboursFinder.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCNeighboursFinder.cxx:19: Incomplete absolute path GPUDefMacros.h to GPU/GPUTracking/Definitions/GPUDefMacros.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCNeighboursFinder.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCNeighboursFinder.h:20: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCNeighboursFinder.h:21: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCSectorDebugSortKernels.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCSectorDebugSortKernels.cxx:15: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCSectorDebugSortKernels.cxx:18: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCSectorDebugSortKernels.cxx:19: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCSectorDebugSortKernels.cxx:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCSectorDebugSortKernels.cxx:21: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCSectorDebugSortKernels.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCSectorDebugSortKernels.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCSectorDebugSortKernels.h:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCStartHitsFinder.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCStartHitsFinder.cxx:17: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCStartHitsFinder.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCStartHitsFinder.h:20: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCStartHitsFinder.h:21: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCStartHitsSorter.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCStartHitsSorter.cxx:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCStartHitsSorter.cxx:20: Incomplete absolute path GPUDefMacros.h to GPU/GPUTracking/Definitions/GPUDefMacros.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCStartHitsSorter.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCStartHitsSorter.h:20: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCStartHitsSorter.h:21: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTrackParam.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTrackParam.cxx:17: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTrackParam.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTrackParam.h:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTracker.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTracker.cxx:18: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTracker.cxx:20: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTracker.cxx:22: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/SectorTracker/GPUTPCTracker.cxx:23: Incomplete absolute path GPUTPCConvertImpl.h to GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTracker.cxx:24: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
GPU/GPUTracking/SectorTracker/GPUTPCTracker.cxx:32: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTracker.cxx:33: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTracker.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTracker.h:28: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTrackerDump.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTrackerDump.cxx:16: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackerDump.cxx:19: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.cxx:15: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.cxx:18: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.cxx:19: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.cxx:20: Incomplete absolute path GPUTPCConvertImpl.h to GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.cxx:21: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.cxx:22: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.cxx:25: Incomplete relative path utils/vecpod.h to GPU/GPUTracking/utils/vecpod.h [incomplete-relative-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.cxx:28: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.h:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.h:21: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.h:22: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.cxx:25: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.cxx:26: Incomplete absolute path CalibdEdxContainer.h to GPU/GPUTracking/DataTypes/CalibdEdxContainer.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.cxx:27: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.cxx:28: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:20: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:21: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTrackletSelector.cxx`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTrackletSelector.cxx:20: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTrackletSelector.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTrackletSelector.h:20: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletSelector.h:21: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/Standalone/Benchmark/standalone.cxx`

```text
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:15: Incomplete relative path utils/qconfig.h to GPU/GPUTracking/utils/qconfig.h [incomplete-relative-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:16: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:17: Incomplete absolute path GPUReconstructionTimeframe.h to GPU/GPUTracking/Base/GPUReconstructionTimeframe.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:18: Incomplete absolute path GPUReconstructionConvert.h to GPU/GPUTracking/Base/GPUReconstructionConvert.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:19: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:20: Wrong include format for external header GPUChainTrackingGetters.inc [wrong-format-external]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:21: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:22: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:23: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:24: Incomplete relative path display/GPUDisplayInterface.h to GPU/GPUTracking/display/GPUDisplayInterface.h [incomplete-relative-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:25: Incomplete absolute path genEvents.h to GPU/GPUTracking/qa/genEvents.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:27: Incomplete absolute path GPUTPCGMMergedTrack.h to GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:28: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:29: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:31: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:32: Incomplete absolute path GPUChainITS.h to GPU/GPUTracking/Global/GPUChainITS.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:36: Incomplete absolute path CalibdEdxContainer.h to GPU/GPUTracking/DataTypes/CalibdEdxContainer.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:37: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:38: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:39: Incomplete absolute path TPCZSLinkMapping.h to GPU/GPUTracking/DataTypes/TPCZSLinkMapping.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:66: Incomplete relative path utils/timer.h to GPU/GPUTracking/utils/timer.h [incomplete-relative-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:67: Incomplete relative path utils/qmaths_helpers.h to GPU/GPUTracking/utils/qmaths_helpers.h [incomplete-relative-path]
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:68: Incomplete relative path utils/vecpod.h to GPU/GPUTracking/utils/vecpod.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/Standalone/tools/GPUExtractPbPbCollision.h`

```text
GPU/GPUTracking/Standalone/tools/GPUExtractPbPbCollision.h:0: Unused header [unused]
```

#### `GPU/GPUTracking/Standalone/tools/createGeo.C`

```text
GPU/GPUTracking/Standalone/tools/createGeo.C:20: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/tools/createGeo.C:21: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/tools/createGeo.C:22: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/tools/createGeo.C:23: Wrong include format for external header GPUChainTrackingGetters.inc [wrong-format-external]
```

#### `GPU/GPUTracking/Standalone/tools/createLUT.C`

```text
GPU/GPUTracking/Standalone/tools/createLUT.C:18: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/tools/createLUT.C:19: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/tools/createLUT.C:20: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/Standalone/tools/createLUT.C:21: Wrong include format for external header GPUChainTrackingGetters.inc [wrong-format-external]
```

#### `GPU/GPUTracking/Standalone/tools/dumpGPUDefParam.C`

```text
GPU/GPUTracking/Standalone/tools/dumpGPUDefParam.C:27: Wrong include format for external header GPUDefParametersLoad.inc [wrong-format-external]
```

#### `GPU/GPUTracking/Standalone/tools/dumpTRDClusterMatrices.C`

```text
GPU/GPUTracking/Standalone/tools/dumpTRDClusterMatrices.C:12: Wrong include format for external header AliCDBManager.h [wrong-format-external]
GPU/GPUTracking/Standalone/tools/dumpTRDClusterMatrices.C:13: Wrong include format for external header AliGeomManager.h [wrong-format-external]
GPU/GPUTracking/Standalone/tools/dumpTRDClusterMatrices.C:14: Wrong include format for external header AliTRDgeometry.h [wrong-format-external]
GPU/GPUTracking/Standalone/tools/dumpTRDClusterMatrices.C:16: Wrong include format for external header TGeoMatrix.h [wrong-format-external]
```

#### `GPU/GPUTracking/TPCClusterFinder/CfArray2D.h`

```text
GPU/GPUTracking/TPCClusterFinder/CfArray2D.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/CfChargePos.h`

```text
GPU/GPUTracking/TPCClusterFinder/CfChargePos.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/CfChargePos.h:20: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/CfConsts.h`

```text
GPU/GPUTracking/TPCClusterFinder/CfConsts.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/CfFragment.h`

```text
GPU/GPUTracking/TPCClusterFinder/CfFragment.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/CfFragment.h:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/CfUtils.h`

```text
GPU/GPUTracking/TPCClusterFinder/CfUtils.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/CfUtils.h:19: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/ClusterAccumulator.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/ClusterAccumulator.cxx:17: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/ClusterAccumulator.cxx:18: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/ClusterAccumulator.h`

```text
GPU/GPUTracking/TPCClusterFinder/ClusterAccumulator.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChainContext.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChainContext.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChainContext.h:19: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChargeMapFiller.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChargeMapFiller.cxx:18: Incomplete absolute path TPCPadGainCalib.h to GPU/GPUTracking/DataTypes/TPCPadGainCalib.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChargeMapFiller.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChargeMapFiller.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChargeMapFiller.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFChargeMapFiller.h:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFCheckPadBaseline.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFCheckPadBaseline.cxx:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFCheckPadBaseline.cxx:20: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFCheckPadBaseline.cxx:24: Incomplete relative path utils/VcShim.h to GPU/GPUTracking/utils/VcShim.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFCheckPadBaseline.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFCheckPadBaseline.h:27: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFCheckPadBaseline.h:28: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFCheckPadBaseline.h:29: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFCheckPadBaseline.h:31: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFClusterizer.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFClusterizer.cxx:21: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFClusterizer.cxx:28: Wrong include format for external header GPUTPCCFClusterizer.inc [wrong-format-external]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFClusterizer.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFClusterizer.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFClusterizer.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFClusterizer.h:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.cxx:16: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.cxx:22: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.cxx:23: Incomplete absolute path TPCPadGainCalib.h to GPU/GPUTracking/DataTypes/TPCPadGainCalib.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.cxx:24: Incomplete absolute path TPCZSLinkMapping.h to GPU/GPUTracking/DataTypes/TPCZSLinkMapping.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.cxx:25: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDecodeZS.h:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDeconvolution.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDeconvolution.cxx:19: Incomplete absolute path GPUDefMacros.h to GPU/GPUTracking/Definitions/GPUDefMacros.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDeconvolution.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDeconvolution.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDeconvolution.h:20: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFDeconvolution.h:21: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFGather.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFGather.h:18: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFGather.h:19: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFMCLabelFlattener.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFMCLabelFlattener.cxx:18: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFMCLabelFlattener.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFMCLabelFlattener.h:18: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFMCLabelFlattener.h:20: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFMCLabelFlattener.h:22: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFNoiseSuppression.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFNoiseSuppression.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFNoiseSuppression.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFNoiseSuppression.h:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFPeakFinder.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFPeakFinder.cxx:20: Incomplete absolute path TPCPadGainCalib.h to GPU/GPUTracking/DataTypes/TPCPadGainCalib.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFPeakFinder.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFPeakFinder.h:18: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFPeakFinder.h:19: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFPeakFinder.h:21: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFStreamCompaction.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFStreamCompaction.cxx:16: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCCFStreamCompaction.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFStreamCompaction.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFStreamCompaction.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCCFStreamCompaction.h:20: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.cxx:16: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.cxx:17: Incomplete absolute path GPUMemorySizeScalers.h to GPU/GPUTracking/DataTypes/GPUMemorySizeScalers.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.cxx:18: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.cxx:19: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.cxx:20: Wrong include format for external header GPUDefParametersRuntime.h [wrong-format-external]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.h:18: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.h:19: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinder.h:20: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinderDump.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinderDump.cxx:16: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCClusterFinderDump.cxx:19: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizer.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizer.cxx:15: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizer.cxx:18: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizer.cxx:19: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizer.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizer.h:19: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerHost.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerHost.cxx:15: Wrong include format for project header CommonUtils/StringUtils.h [wrong-format-local]
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerHost.cxx:19: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerHost.cxx:21: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerHost.cxx:22: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerHost.cxx:24: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerKernels.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerKernels.cxx:15: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerKernels.cxx:18: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerKernels.cxx:20: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerKernels.cxx:44: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerKernels.cxx:49: Wrong include format for external header GPUTPCCFClusterizer.inc [wrong-format-external]
```

#### `GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerKernels.h`

```text
GPU/GPUTracking/TPCClusterFinder/GPUTPCNNClusterizerKernels.h:19: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/MCLabelAccumulator.cxx`

```text
GPU/GPUTracking/TPCClusterFinder/MCLabelAccumulator.cxx:17: Incomplete absolute path GPUHostDataTypes.h to GPU/GPUTracking/DataTypes/GPUHostDataTypes.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/MCLabelAccumulator.h`

```text
GPU/GPUTracking/TPCClusterFinder/MCLabelAccumulator.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCClusterFinder/PackedCharge.h`

```text
GPU/GPUTracking/TPCClusterFinder/PackedCharge.h:18: Incomplete absolute path clusterFinderDefs.h to GPU/GPUTracking/Definitions/clusterFinderDefs.h [incomplete-absolute-path]
GPU/GPUTracking/TPCClusterFinder/PackedCharge.h:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h`

```text
GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h:19: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h:20: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TRDTracking/GPUTRDGeometry.h`

```text
GPU/GPUTracking/TRDTracking/GPUTRDGeometry.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDGeometry.h:21: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDGeometry.h:25: Incomplete absolute path GPUCommonTransform3D.h to GPU/Common/GPUCommonTransform3D.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h`

```text
GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h:22: Incomplete absolute path GPUTPCGMMergedTrack.h to GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h:23: Incomplete absolute path GPUTPCGMTrackParam.h to GPU/GPUTracking/Merger/GPUTPCGMTrackParam.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h:24: Incomplete absolute path GPUTRDDef.h to GPU/GPUTracking/DataTypes/GPUTRDDef.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h:35: Incomplete absolute path GPUTRDInterfaceO2Track.h to GPU/GPUTracking/DataTypes/GPUTRDInterfaceO2Track.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h:87: Incomplete absolute path GPUTPCGMPropagator.h to GPU/GPUTracking/Merger/GPUTPCGMPropagator.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h:88: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h:89: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TRDTracking/GPUTRDTracker.cxx`

```text
GPU/GPUTracking/TRDTracking/GPUTRDTracker.cxx:23: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.cxx:24: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.cxx:25: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.cxx:26: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.cxx:33: Incomplete absolute path GPUMemoryResource.h to GPU/GPUTracking/Base/GPUMemoryResource.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.cxx:34: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.cxx:38: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TRDTracking/GPUTRDTracker.h`

```text
GPU/GPUTracking/TRDTracking/GPUTRDTracker.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.h:21: Incomplete absolute path GPUProcessor.h to GPU/GPUTracking/Base/GPUProcessor.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.h:22: Incomplete absolute path GPUTRDDef.h to GPU/GPUTracking/DataTypes/GPUTRDDef.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.h:23: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.h:24: Incomplete absolute path GPUTRDTrack.h to GPU/GPUTracking/DataTypes/GPUTRDTrack.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTracker.h:26: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TRDTracking/GPUTRDTrackerKernels.cxx`

```text
GPU/GPUTracking/TRDTracking/GPUTRDTrackerKernels.cxx:17: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/GPUTRDTrackerKernels.cxx:19: Incomplete absolute path GPUReconstructionThreading.h to GPU/GPUTracking/Base/GPUReconstructionThreading.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TRDTracking/GPUTRDTrackerKernels.h`

```text
GPU/GPUTracking/TRDTracking/GPUTRDTrackerKernels.h:18: Incomplete absolute path GPUGeneralKernels.h to GPU/GPUTracking/Base/GPUGeneralKernels.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h`

```text
GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h:20: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C`

```text
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:25: Wrong include format for external header TROOT.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:26: Wrong include format for external header TStyle.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:27: Wrong include format for external header TFile.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:28: Wrong include format for external header TTree.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:29: Wrong include format for external header TVectorF.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:30: Wrong include format for external header TMath.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:31: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:32: Wrong include format for external header TStatToolkit.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:33: Wrong include format for external header TString.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:34: Wrong include format for external header TH1.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:35: Wrong include format for external header TH2.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:36: Wrong include format for external header TF1.h [wrong-format-external]
GPU/GPUTracking/TRDTracking/macros/checkDbgOutput.C:37: Wrong include format for external header TLegend.h [wrong-format-external]
```

#### `GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C`

```text
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:16: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:17: Incomplete absolute path GPUReconstruction.h to GPU/GPUTracking/Base/GPUReconstruction.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:18: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:19: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:20: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:21: Incomplete absolute path GPUTRDDef.h to GPU/GPUTracking/DataTypes/GPUTRDDef.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:22: Incomplete absolute path GPUTRDTrack.h to GPU/GPUTracking/DataTypes/GPUTRDTrack.h [incomplete-absolute-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:23: Incomplete relative path GPUTRDTracker.h to GPU/GPUTracking/TRDTracking/GPUTRDTracker.h [incomplete-relative-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:24: Incomplete relative path GPUTRDTrackletWord.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h [incomplete-relative-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:25: Incomplete relative path GPUTRDInterfaces.h to GPU/GPUTracking/TRDTracking/GPUTRDInterfaces.h [incomplete-relative-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:26: Incomplete relative path GPUTRDGeometry.h to GPU/GPUTracking/TRDTracking/GPUTRDGeometry.h [incomplete-relative-path]
GPU/GPUTracking/TRDTracking/macros/run_trd_tracker.C:27: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/dEdx/GPUdEdx.cxx`

```text
GPU/GPUTracking/dEdx/GPUdEdx.cxx:16: Incomplete absolute path GPUdEdxInfo.h to GPU/GPUTracking/DataTypes/GPUdEdxInfo.h [incomplete-absolute-path]
GPU/GPUTracking/dEdx/GPUdEdx.cxx:17: Incomplete absolute path GPUCommonAlgorithm.h to GPU/Common/GPUCommonAlgorithm.h [incomplete-absolute-path]
GPU/GPUTracking/dEdx/GPUdEdx.cxx:18: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/dEdx/GPUdEdx.h`

```text
GPU/GPUTracking/dEdx/GPUdEdx.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/dEdx/GPUdEdx.h:20: Incomplete absolute path GPUDef.h to GPU/GPUTracking/Definitions/GPUDef.h [incomplete-absolute-path]
GPU/GPUTracking/dEdx/GPUdEdx.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/dEdx/GPUdEdx.h:22: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/dEdx/GPUdEdx.h:23: Incomplete absolute path GPUdEdxInfo.h to GPU/GPUTracking/DataTypes/GPUdEdxInfo.h [incomplete-absolute-path]
GPU/GPUTracking/dEdx/GPUdEdx.h:25: Incomplete absolute path CalibdEdxContainer.h to GPU/GPUTracking/DataTypes/CalibdEdxContainer.h [incomplete-absolute-path]
GPU/GPUTracking/dEdx/GPUdEdx.h:26: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/dEdx/GPUdEdx.h:27: Incomplete absolute path GPUDebugStreamer.h to GPU/Common/GPUDebugStreamer.h [incomplete-absolute-path]
GPU/GPUTracking/dEdx/GPUdEdx.h:28: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/3rdparty/GL/gl3w.h`

```text
GPU/GPUTracking/display/3rdparty/GL/gl3w.h:32: Incomplete relative path GL/glcorearb.h to GPU/GPUTracking/display/3rdparty/GL/glcorearb.h [incomplete-relative-path]
GPU/GPUTracking/display/3rdparty/GL/gl3w.h:32: Wrong include format for project header GL/glcorearb.h [wrong-format-local]
```

#### `GPU/GPUTracking/display/3rdparty/GL/glcorearb.h`

```text
GPU/GPUTracking/display/3rdparty/GL/glcorearb.h:82: Incomplete relative path KHR/khrplatform.h to GPU/GPUTracking/display/3rdparty/KHR/khrplatform.h [incomplete-relative-path]
GPU/GPUTracking/display/3rdparty/GL/glcorearb.h:82: Wrong include format for project header KHR/khrplatform.h [wrong-format-local]
```

#### `GPU/GPUTracking/display/3rdparty/HandMadeMath/HandMadeMathImpl.cxx`

```text
GPU/GPUTracking/display/3rdparty/HandMadeMath/HandMadeMathImpl.cxx:2: Incomplete relative path HandMadeMath.h to GPU/GPUTracking/display/3rdparty/HandMadeMath.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/display/3rdparty/gl3w.c`

```text
GPU/GPUTracking/display/3rdparty/gl3w.c:29: Wrong include format for project header GL/gl3w.h [wrong-format-local]
```

#### `GPU/GPUTracking/display/GPUDisplay.cxx`

```text
GPU/GPUTracking/display/GPUDisplay.cxx:16: Wrong include format for external header frontend/GPUDisplayInfo.inc [wrong-format-external]
GPU/GPUTracking/display/GPUDisplay.cxx:18: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:19: Incomplete absolute path HandMadeMath.h to GPU/GPUTracking/display/3rdparty/HandMadeMath.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:29: Explicit relative path ../utils/linux_helpers.h [explicit-relative-path]
GPU/GPUTracking/display/GPUDisplay.cxx:32: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:33: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:34: Incomplete absolute path GPUTPCTrackingData.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:35: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:36: Incomplete absolute path GPUTPCTrack.h to GPU/GPUTracking/SectorTracker/GPUTPCTrack.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:37: Incomplete absolute path GPUTPCTracker.h to GPU/GPUTracking/SectorTracker/GPUTPCTracker.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:38: Incomplete absolute path GPUTPCGMMergedTrack.h to GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:39: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:40: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.cxx:44: Wrong include format for external header helpers/GPUDisplayColors.inc [wrong-format-external]
```

#### `GPU/GPUTracking/display/GPUDisplay.h`

```text
GPU/GPUTracking/display/GPUDisplay.h:21: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplay.h:30: Incomplete relative path utils/timer.h to GPU/GPUTracking/utils/timer.h [incomplete-relative-path]
GPU/GPUTracking/display/GPUDisplay.h:31: Incomplete relative path utils/vecpod.h to GPU/GPUTracking/utils/vecpod.h [incomplete-relative-path]
GPU/GPUTracking/display/GPUDisplay.h:32: Incomplete relative path utils/qsem.h to GPU/GPUTracking/utils/qsem.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/display/GPUDisplayInterface.cxx`

```text
GPU/GPUTracking/display/GPUDisplayInterface.cxx:16: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/display/GPUDisplayInterface.cxx:17: Incomplete relative path utils/qlibload.h to GPU/GPUTracking/utils/qlibload.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/display/backend/GPUDisplayBackend.cxx`

```text
GPU/GPUTracking/display/backend/GPUDisplayBackend.cxx:16: Incomplete relative path helpers/GPUDisplayMagneticField.h to GPU/GPUTracking/display/helpers/GPUDisplayMagneticField.h [incomplete-relative-path]
GPU/GPUTracking/display/backend/GPUDisplayBackend.cxx:38: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/backend/GPUDisplayBackend.cxx:39: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackend.cxx:40: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/backend/GPUDisplayBackend.h`

```text
GPU/GPUTracking/display/backend/GPUDisplayBackend.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackend.h:19: Explicit relative path ../utils/vecpod.h [explicit-relative-path]
GPU/GPUTracking/display/backend/GPUDisplayBackend.h:19: Incomplete relative path ../utils/vecpod.h to GPU/GPUTracking/utils/vecpod.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/display/backend/GPUDisplayBackendNone.cxx`

```text
GPU/GPUTracking/display/backend/GPUDisplayBackendNone.cxx:15: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx`

```text
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:16: Incomplete absolute path GL/gl3w.h to GPU/GPUTracking/display/3rdparty/GL/gl3w.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:25: Incomplete absolute path HandMadeMath.h to GPU/GPUTracking/display/3rdparty/HandMadeMath.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:27: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:29: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:30: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:31: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:32: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:39: Wrong include format for external header GPUDisplayLoadShaders.h [wrong-format-external]
```

#### `GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx`

```text
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx:18: Incomplete absolute path HandMadeMath.h to GPU/GPUTracking/display/3rdparty/HandMadeMath.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx:22: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx:23: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx:24: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx:32: Wrong include format for external header GPUDisplayLoadShaders.h [wrong-format-external]
```

#### `GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.h`

```text
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.h:24: Incomplete relative path utils/vecpod.h to GPU/GPUTracking/utils/vecpod.h [incomplete-relative-path]
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.h:24: Wrong include format for project header utils/vecpod.h [wrong-format-local]
```

#### `GPU/GPUTracking/display/filterMacros/TRDCandidate.C`

```text
GPU/GPUTracking/display/filterMacros/TRDCandidate.C:12: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
GPU/GPUTracking/display/filterMacros/TRDCandidate.C:13: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/filterMacros/filterGPUTrack.C`

```text
GPU/GPUTracking/display/filterMacros/filterGPUTrack.C:12: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
GPU/GPUTracking/display/filterMacros/filterGPUTrack.C:13: Incomplete absolute path GPUTPCGMMergedTrack.h to GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/filterMacros/filterTPCTrack.C`

```text
GPU/GPUTracking/display/filterMacros/filterTPCTrack.C:12: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/filterMacros/hasTRD.C`

```text
GPU/GPUTracking/display/filterMacros/hasTRD.C:12: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontend.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontend.cxx:16: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/frontend/GPUDisplayFrontend.cxx:42: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontend.h`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontend.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/display/frontend/GPUDisplayFrontend.h:19: Incomplete relative path GPUDisplayInterface.h to GPU/GPUTracking/display/GPUDisplayInterface.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontendGlfw.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontendGlfw.cxx:16: Incomplete relative path backend/GPUDisplayBackend.h to GPU/GPUTracking/display/backend/GPUDisplayBackend.h [incomplete-relative-path]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendGlfw.cxx:18: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontendGlut.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontendGlut.cxx:17: Incomplete relative path backend/GPUDisplayBackend.h to GPU/GPUTracking/display/backend/GPUDisplayBackend.h [incomplete-relative-path]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendGlut.cxx:19: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx:16: Incomplete relative path backend/GPUDisplayBackend.h to GPU/GPUTracking/display/backend/GPUDisplayBackend.h [incomplete-relative-path]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx:18: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx:19: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx:36: Wrong include format for external header xdg-shell-client-protocol.h [wrong-format-external]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx:37: Wrong include format for external header xdg-decoration-client-protocol.h [wrong-format-external]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx:38: Wrong include format for external header viewporter-client-protocol.h [wrong-format-external]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx:39: Wrong include format for external header cursor-shape-client-protocol.h [wrong-format-external]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.h`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.h:20: Wrong include format for external header xdg-shell-client-protocol.h [wrong-format-external]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.h:21: Wrong include format for external header fractional-scale-client-protocol.h [wrong-format-external]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontendWindows.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWindows.cxx:20: Incomplete relative path backend/GPUDisplayBackend.h to GPU/GPUTracking/display/backend/GPUDisplayBackend.h [incomplete-relative-path]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWindows.cxx:22: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontendX11.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontendX11.cxx:17: Incomplete relative path backend/GPUDisplayBackend.h to GPU/GPUTracking/display/backend/GPUDisplayBackend.h [incomplete-relative-path]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendX11.cxx:19: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayGUI.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayGUI.cxx:17: Wrong include format for external header ui_GPUDisplayGUI.h [wrong-format-external]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayGUIChannel.h`

```text
GPU/GPUTracking/display/frontend/GPUDisplayGUIChannel.h:18: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayGUIWrapper.h`

```text
GPU/GPUTracking/display/frontend/GPUDisplayGUIWrapper.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayKeys.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayKeys.cxx:15: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/frontend/GPUDisplayKeys.cxx:16: Wrong include format for external header frontend/GPUDisplayInfo.inc [wrong-format-external]
```

#### `GPU/GPUTracking/display/helpers/GPUDisplayAnimation.cxx`

```text
GPU/GPUTracking/display/helpers/GPUDisplayAnimation.cxx:15: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/helpers/GPUDisplayAnimation.cxx:16: Wrong include format for external header frontend/GPUDisplayInfo.inc [wrong-format-external]
GPU/GPUTracking/display/helpers/GPUDisplayAnimation.cxx:17: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayAnimation.cxx:18: Incomplete absolute path HandMadeMath.h to GPU/GPUTracking/display/3rdparty/HandMadeMath.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/helpers/GPUDisplayBackendOpenGLMagneticField.cxx`

```text
GPU/GPUTracking/display/helpers/GPUDisplayBackendOpenGLMagneticField.cxx:16: Incomplete absolute path GL/gl3w.h to GPU/GPUTracking/display/3rdparty/GL/gl3w.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayBackendOpenGLMagneticField.cxx:25: Incomplete absolute path HandMadeMath.h to GPU/GPUTracking/display/3rdparty/HandMadeMath.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayBackendOpenGLMagneticField.cxx:27: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayBackendOpenGLMagneticField.cxx:29: Incomplete relative path backend/GPUDisplayBackendOpenGL.h to GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.h [incomplete-relative-path]
GPU/GPUTracking/display/helpers/GPUDisplayBackendOpenGLMagneticField.cxx:30: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/helpers/GPUDisplayBackendOpenGLMagneticField.cxx:31: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayBackendOpenGLMagneticField.cxx:36: Wrong include format for external header GPUDisplayLoadShaders.h [wrong-format-external]
```

#### `GPU/GPUTracking/display/helpers/GPUDisplayHelpers.cxx`

```text
GPU/GPUTracking/display/helpers/GPUDisplayHelpers.cxx:15: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/helpers/GPUDisplayHelpers.cxx:16: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayHelpers.cxx:17: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayHelpers.cxx:18: Incomplete absolute path GPUParam.h to GPU/GPUTracking/Base/GPUParam.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayHelpers.cxx:24: Wrong include format for external header oneapi/tbb.h [wrong-format-external]
```

#### `GPU/GPUTracking/display/helpers/GPUDisplayInterpolation.cxx`

```text
GPU/GPUTracking/display/helpers/GPUDisplayInterpolation.cxx:16: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/helpers/GPUDisplayInterpolation.cxx:17: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/helpers/GPUDisplayLoader.cxx`

```text
GPU/GPUTracking/display/helpers/GPUDisplayLoader.cxx:15: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/helpers/GPUDisplayLoader.cxx:16: Incomplete relative path frontend/GPUDisplayFrontend.h to GPU/GPUTracking/display/frontend/GPUDisplayFrontend.h [incomplete-relative-path]
GPU/GPUTracking/display/helpers/GPUDisplayLoader.cxx:17: Incomplete relative path GPUDisplayInterface.h to GPU/GPUTracking/display/GPUDisplayInterface.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/display/helpers/GPUDisplayMagneticField.cxx`

```text
GPU/GPUTracking/display/helpers/GPUDisplayMagneticField.cxx:16: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/helpers/GPUDisplayMagneticField.h`

```text
GPU/GPUTracking/display/helpers/GPUDisplayMagneticField.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayMagneticField.h:24: Wrong include format for project header Field/MagneticField.h [wrong-format-local]
```

#### `GPU/GPUTracking/display/helpers/GPUDisplayQuaternion.cxx`

```text
GPU/GPUTracking/display/helpers/GPUDisplayQuaternion.cxx:15: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/display/helpers/GPUDisplayROOT.cxx`

```text
GPU/GPUTracking/display/helpers/GPUDisplayROOT.cxx:16: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/GPUTracking/display/helpers/GPUDisplayROOT.cxx:19: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/helpers/GPUDisplayROOT.cxx:20: Incomplete absolute path GPULogging.h to GPU/GPUTracking/Definitions/GPULogging.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayROOT.cxx:21: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayROOT.cxx:22: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/display/helpers/GPUDisplayROOT.cxx:26: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/GPUTracking/display/helpers/GPUDisplayROOT.cxx:27: Wrong include format for external header TROOT.h [wrong-format-external]
GPU/GPUTracking/display/helpers/GPUDisplayROOT.cxx:28: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/GPUTracking/display/helpers/GPUDisplayROOT.cxx:29: Wrong include format for external header TMethodCall.h [wrong-format-external]
```

#### `GPU/GPUTracking/display/helpers/field-uniform-exporter.cxx`

```text
GPU/GPUTracking/display/helpers/field-uniform-exporter.cxx:18: Wrong include format for project header Field/MagneticField.h [wrong-format-local]
```

#### `GPU/GPUTracking/display/render/GPUDisplayDraw.cxx`

```text
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:16: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:19: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:20: Incomplete absolute path GPUTRDGeometry.h to GPU/GPUTracking/TRDTracking/GPUTRDGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:21: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:22: Incomplete absolute path GPUTRDTracker.h to GPU/GPUTracking/TRDTracking/GPUTRDTracker.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:23: Incomplete absolute path GPUTRDTrackletWord.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:24: Incomplete absolute path GPUQA.h to GPU/GPUTracking/qa/GPUQA.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:25: Incomplete absolute path GPUTPCConvertImpl.h to GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:26: Incomplete absolute path GPUTPCGMPropagator.h to GPU/GPUTracking/Merger/GPUTPCGMPropagator.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:27: Incomplete absolute path GPUTPCMCInfo.h to GPU/GPUTracking/SectorTracker/GPUTPCMCInfo.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:28: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:29: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:30: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayDraw.cxx:37: Incomplete absolute path GPUTrackParamConvert.h to GPU/GPUTracking/Refit/GPUTrackParamConvert.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/display/render/GPUDisplayImportEvent.cxx`

```text
GPU/GPUTracking/display/render/GPUDisplayImportEvent.cxx:16: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/GPUTracking/display/render/GPUDisplayImportEvent.cxx:19: Incomplete relative path GPUDisplay.h to GPU/GPUTracking/display/GPUDisplay.h [incomplete-relative-path]
GPU/GPUTracking/display/render/GPUDisplayImportEvent.cxx:20: Wrong include format for external header frontend/GPUDisplayInfo.inc [wrong-format-external]
GPU/GPUTracking/display/render/GPUDisplayImportEvent.cxx:21: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayImportEvent.cxx:22: Incomplete absolute path GPUTPCConvertImpl.h to GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayImportEvent.cxx:23: Incomplete absolute path GPUTRDGeometry.h to GPU/GPUTracking/TRDTracking/GPUTRDGeometry.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayImportEvent.cxx:24: Incomplete absolute path GPUTRDTrackletWord.h to GPU/GPUTracking/TRDTracking/GPUTRDTrackletWord.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayImportEvent.cxx:25: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/display/render/GPUDisplayImportEvent.cxx:26: Wrong include format for external header GPUParam.inc [wrong-format-external]
```

#### `GPU/GPUTracking/qa/GPUQA.cxx`

```text
GPU/GPUTracking/qa/GPUQA.cxx:18: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:20: Wrong include format for external header TH1F.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:21: Wrong include format for external header TH2F.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:22: Wrong include format for external header TH1D.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:23: Wrong include format for external header TGraphAsymmErrors.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:24: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:25: Wrong include format for external header TPad.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:26: Wrong include format for external header TLegend.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:27: Wrong include format for external header TColor.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:28: Wrong include format for external header TPaveText.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:29: Wrong include format for external header TF1.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:30: Wrong include format for external header TFile.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:31: Wrong include format for external header TTree.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:32: Wrong include format for external header TStyle.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:33: Wrong include format for external header TLatex.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:34: Wrong include format for external header TObjArray.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:38: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:39: Incomplete absolute path GPUTPCTrackingData.h to GPU/GPUTracking/SectorTracker/GPUTPCTrackingData.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:40: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:41: Wrong include format for external header GPUChainTrackingGetters.inc [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:42: Incomplete absolute path GPUTPCTrack.h to GPU/GPUTracking/SectorTracker/GPUTPCTrack.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:43: Incomplete absolute path GPUTPCTracker.h to GPU/GPUTracking/SectorTracker/GPUTPCTracker.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:44: Incomplete absolute path GPUTPCGMMergedTrack.h to GPU/GPUTracking/Merger/GPUTPCGMMergedTrack.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:45: Incomplete absolute path GPUTPCGMPropagator.h to GPU/GPUTracking/Merger/GPUTPCGMPropagator.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:46: Incomplete absolute path AliHLTTPCClusterMCData.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCClusterMCData.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:47: Incomplete absolute path GPUTPCMCInfo.h to GPU/GPUTracking/SectorTracker/GPUTPCMCInfo.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:48: Incomplete absolute path GPUO2DataTypes.h to GPU/GPUTracking/DataTypes/GPUO2DataTypes.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:49: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:50: Incomplete absolute path GPUTPCClusterRejection.h to GPU/GPUTracking/DataCompression/GPUTPCClusterRejection.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:51: Incomplete absolute path GPUTPCConvertImpl.h to GPU/GPUTracking/TPCConvert/GPUTPCConvertImpl.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:52: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:53: Incomplete absolute path GPUROOTDump.h to GPU/GPUTracking/Debug/GPUROOTDump.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:56: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:57: Incomplete absolute path GPUDefMacros.h to GPU/GPUTracking/Definitions/GPUDefMacros.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.cxx:68: Wrong include format for external header TPDGCode.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:69: Wrong include format for external header TParticlePDG.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:70: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
GPU/GPUTracking/qa/GPUQA.cxx:78: Incomplete relative path utils/timer.h to GPU/GPUTracking/utils/timer.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/qa/GPUQA.h`

```text
GPU/GPUTracking/qa/GPUQA.h:18: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.h:19: Incomplete absolute path GPUDataTypesQA.h to GPU/GPUTracking/DataTypes/GPUDataTypesQA.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.h:65: Incomplete absolute path GPUTPCDef.h to GPU/GPUTracking/SectorTracker/GPUTPCDef.h [incomplete-absolute-path]
GPU/GPUTracking/qa/GPUQA.h:66: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/qa/GPUQAHelper.h`

```text
GPU/GPUTracking/qa/GPUQAHelper.h:23: Incomplete absolute path AliHLTTPCClusterMCData.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCClusterMCData.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/qa/genEvents.cxx`

```text
GPU/GPUTracking/qa/genEvents.cxx:20: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/GPUTracking/qa/genEvents.cxx:21: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/GPUTracking/qa/genEvents.cxx:22: Wrong include format for external header TH1F.h [wrong-format-external]
GPU/GPUTracking/qa/genEvents.cxx:23: Wrong include format for external header TFile.h [wrong-format-external]
GPU/GPUTracking/qa/genEvents.cxx:24: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/GPUTracking/qa/genEvents.cxx:25: Wrong include format for external header TPad.h [wrong-format-external]
GPU/GPUTracking/qa/genEvents.cxx:32: Incomplete absolute path GPUTPCClusterData.h to GPU/GPUTracking/SectorTracker/GPUTPCClusterData.h [incomplete-absolute-path]
GPU/GPUTracking/qa/genEvents.cxx:33: Incomplete absolute path GPUTPCMCInfo.h to GPU/GPUTracking/SectorTracker/GPUTPCMCInfo.h [incomplete-absolute-path]
GPU/GPUTracking/qa/genEvents.cxx:34: Incomplete absolute path AliHLTTPCClusterMCData.h to GPU/GPUTracking/HLTHeaders/AliHLTTPCClusterMCData.h [incomplete-absolute-path]
GPU/GPUTracking/qa/genEvents.cxx:35: Wrong include format for external header GPUParam.inc [wrong-format-external]
GPU/GPUTracking/qa/genEvents.cxx:36: Incomplete absolute path GPUTPCGMPhysicalTrackModel.h to GPU/GPUTracking/Merger/GPUTPCGMPhysicalTrackModel.h [incomplete-absolute-path]
GPU/GPUTracking/qa/genEvents.cxx:37: Incomplete absolute path GPUTPCGMPropagator.h to GPU/GPUTracking/Merger/GPUTPCGMPropagator.h [incomplete-absolute-path]
GPU/GPUTracking/qa/genEvents.cxx:38: Incomplete absolute path GPUTPCGMMerger.h to GPU/GPUTracking/Merger/GPUTPCGMMerger.h [incomplete-absolute-path]
GPU/GPUTracking/qa/genEvents.cxx:39: Incomplete absolute path GPUChainTracking.h to GPU/GPUTracking/Global/GPUChainTracking.h [incomplete-absolute-path]
GPU/GPUTracking/qa/genEvents.cxx:40: Incomplete absolute path GPUConstantMem.h to GPU/GPUTracking/Base/GPUConstantMem.h [incomplete-absolute-path]
GPU/GPUTracking/qa/genEvents.cxx:41: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/qa/genEvents.h`

```text
GPU/GPUTracking/qa/genEvents.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/qconfigoptions.h`

```text
GPU/GPUTracking/qconfigoptions.h:15: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
GPU/GPUTracking/qconfigoptions.h:17: Incomplete absolute path GPUSettingsList.h to GPU/GPUTracking/Definitions/GPUSettingsList.h [incomplete-absolute-path]
```

#### `GPU/GPUTracking/utils/qconfig_wrapinclude.h`

```text
GPU/GPUTracking/utils/qconfig_wrapinclude.h:56: Incomplete relative path qconfigoptions.h to GPU/GPUTracking/qconfigoptions.h [incomplete-relative-path]
```

#### `GPU/GPUTracking/utils/threadserver.h`

```text
GPU/GPUTracking/utils/threadserver.h:20: Wrong include format for external header sched_affinity_win32_wrapper.h [wrong-format-external]
```

#### `GPU/GPUbenchmark/Shared/Utils.h`

```text
GPU/GPUbenchmark/Shared/Utils.h:19: Wrong include format for external header hip/hip_runtime.h [wrong-format-external]
```

#### `GPU/GPUbenchmark/cuda/Kernels.cu`

```text
GPU/GPUbenchmark/cuda/Kernels.cu:15: Explicit relative path ../Shared/Kernels.h [explicit-relative-path]
```

#### `GPU/GPUbenchmark/cuda/benchmark.cu`

```text
GPU/GPUbenchmark/cuda/benchmark.cu:16: Explicit relative path ../Shared/Kernels.h [explicit-relative-path]
```

#### `GPU/TPCFastTransformation/ChebyshevFit1D.cxx`

```text
GPU/TPCFastTransformation/ChebyshevFit1D.cxx:20: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/ChebyshevFit1D.h`

```text
GPU/TPCFastTransformation/ChebyshevFit1D.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/CorrectionMapsHelper.cxx`

```text
GPU/TPCFastTransformation/CorrectionMapsHelper.cxx:13: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastSpaceChargeCorrection.cxx`

```text
GPU/TPCFastTransformation/TPCFastSpaceChargeCorrection.cxx:18: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastSpaceChargeCorrection.cxx:24: Incomplete absolute path Spline2DHelper.h to GPU/Utils/Spline2DHelper.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastSpaceChargeCorrection.h`

```text
GPU/TPCFastTransformation/TPCFastSpaceChargeCorrection.h:20: Incomplete absolute path Spline2D.h to GPU/Utils/Spline2D.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastSpaceChargeCorrection.h:22: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastSpaceChargeCorrection.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastSpaceChargeCorrection.h:24: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastSpaceChargeCorrection.h:26: Incomplete absolute path GPUCommonArray.h to GPU/Common/GPUCommonArray.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastSpaceChargeCorrectionMap.cxx`

```text
GPU/TPCFastTransformation/TPCFastSpaceChargeCorrectionMap.cxx:18: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastSpaceChargeCorrectionMap.h`

```text
GPU/TPCFastTransformation/TPCFastSpaceChargeCorrectionMap.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastSpaceChargeCorrectionMap.h:21: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastTransform.cxx`

```text
GPU/TPCFastTransformation/TPCFastTransform.cxx:18: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransform.cxx:22: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransform.cxx:27: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransform.cxx:28: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastTransform.h`

```text
GPU/TPCFastTransformation/TPCFastTransform.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransform.h:22: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransform.h:25: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransform.h:26: Incomplete absolute path GPUDebugStreamer.h to GPU/Common/GPUDebugStreamer.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastTransformGeo.cxx`

```text
GPU/TPCFastTransformation/TPCFastTransformGeo.cxx:18: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformGeo.cxx:19: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformGeo.cxx:20: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastTransformGeo.h`

```text
GPU/TPCFastTransformation/TPCFastTransformGeo.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformGeo.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformGeo.h:25: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformGeo.h:26: Incomplete absolute path GPUCommonArray.h to GPU/Common/GPUCommonArray.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastTransformGeoPOD.h`

```text
GPU/TPCFastTransformation/TPCFastTransformGeoPOD.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformGeoPOD.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformGeoPOD.h:22: Incomplete absolute path GPUTPCGeometry.h to GPU/GPUTracking/DataTypes/GPUTPCGeometry.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastTransformPOD.cxx`

```text
GPU/TPCFastTransformation/TPCFastTransformPOD.cxx:21: Incomplete absolute path GPUDebugStreamer.h to GPU/Common/GPUDebugStreamer.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformPOD.cxx:22: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastTransformPOD.h`

```text
GPU/TPCFastTransformation/TPCFastTransformPOD.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformPOD.h:22: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformPOD.h:29: Incomplete absolute path GPUCommonAlignedAlloc.h to GPU/Common/GPUCommonAlignedAlloc.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/TPCFastTransformQA.cxx`

```text
GPU/TPCFastTransformation/TPCFastTransformQA.cxx:18: Wrong include format for external header TPCFastTransformManager.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.cxx:20: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformQA.cxx:22: Wrong include format for external header AliTPCTransform.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.cxx:23: Wrong include format for external header AliTPCParam.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.cxx:24: Wrong include format for external header AliTPCRecoParam.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.cxx:25: Wrong include format for external header AliTPCcalibDB.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.cxx:26: Wrong include format for external header AliHLTTPCGeometry.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.cxx:27: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.cxx:28: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.cxx:29: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/TPCFastTransformQA.h`

```text
GPU/TPCFastTransformation/TPCFastTransformQA.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformQA.h:21: Wrong include format for external header TPCFastTransformManager.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.h:22: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/TPCFastTransformation/TPCFastTransformQA.h:27: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.h:28: Wrong include format for external header TString.h [wrong-format-external]
GPU/TPCFastTransformation/TPCFastTransformQA.h:29: Wrong include format for external header AliTPCTransform.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/devtools/ChebFitTest.C`

```text
GPU/TPCFastTransformation/devtools/ChebFitTest.C:7: Wrong include format for external header GPU/ChebyshevFit1D.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/ChebFitTest.C:8: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/ChebFitTest.C:9: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/ChebFitTest.C:10: Wrong include format for external header TH1.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/ChebFitTest.C:11: Wrong include format for external header TLegend.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/ChebFitTest.C:12: Wrong include format for external header TLine.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/ChebFitTest.C:13: Wrong include format for external header TMarker.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/ChebFitTest.C:14: Wrong include format for external header TMath.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/ChebFitTest.C:15: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/ChebFitTest.C:16: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/ChebFitTest.C:17: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/devtools/IrregularSpline1D.cxx`

```text
GPU/TPCFastTransformation/devtools/IrregularSpline1D.cxx:18: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/devtools/IrregularSpline1D.h`

```text
GPU/TPCFastTransformation/devtools/IrregularSpline1D.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/TPCFastTransformation/devtools/IrregularSpline1D.h:21: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
GPU/TPCFastTransformation/devtools/IrregularSpline1D.h:22: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/devtools/IrregularSpline1DTest.C`

```text
GPU/TPCFastTransformation/devtools/IrregularSpline1DTest.C:16: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline1DTest.C:17: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline1DTest.C:18: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline1DTest.C:19: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline1DTest.C:20: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline1DTest.C:21: Wrong include format for external header TH1.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline1DTest.C:22: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/devtools/IrregularSpline2D3D.cxx`

```text
GPU/TPCFastTransformation/devtools/IrregularSpline2D3D.cxx:18: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/devtools/IrregularSpline2D3D.h`

```text
GPU/TPCFastTransformation/devtools/IrregularSpline2D3D.h:21: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3D.h:22: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibrator.cxx`

```text
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibrator.cxx:20: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibrator.h`

```text
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibrator.h:21: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C`

```text
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:31: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:32: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:33: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:34: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:35: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:36: Wrong include format for external header TH1.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:37: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:38: Wrong include format for external header TGraph2D.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:39: Wrong include format for external header TStyle.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:40: Wrong include format for external header algorithm [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:43: Wrong include format for external header GPU/IrregularSpline2D3D.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:44: Wrong include format for external header GPU/SemiregularSpline2D3D.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DCalibratorTest.C:45: Wrong include format for external header GPU/IrregularSpline2D3DCalibrator.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C`

```text
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C:23: Wrong include format for external header GPU/IrregularSpline2D3D.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C:24: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C:25: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C:26: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C:27: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C:28: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C:29: Wrong include format for external header TH1.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C:30: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C:31: Wrong include format for external header TGraph2D.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/IrregularSpline2D3DTest.C:32: Wrong include format for external header TStyle.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/devtools/RegularSpline1D.h`

```text
GPU/TPCFastTransformation/devtools/RegularSpline1D.h:21: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/devtools/RegularSpline1DTest.C`

```text
GPU/TPCFastTransformation/devtools/RegularSpline1DTest.C:24: Wrong include format for external header GPU/RegularSpline1D.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/RegularSpline1DTest.C:25: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/RegularSpline1DTest.C:26: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/RegularSpline1DTest.C:27: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/RegularSpline1DTest.C:28: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/RegularSpline1DTest.C:29: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/RegularSpline1DTest.C:30: Wrong include format for external header TH1.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/RegularSpline1DTest.C:31: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/devtools/SemiregularSpline2D3D.h`

```text
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3D.h:21: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3D.h:24: Incomplete absolute path FlatObject.h to GPU/Utils/FlatObject.h [incomplete-absolute-path]
```

#### `GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C`

```text
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C:24: Wrong include format for external header GPU/SemiregularSpline2D3D.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C:25: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C:26: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C:27: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C:28: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C:29: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C:30: Wrong include format for external header TH1.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C:31: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C:32: Wrong include format for external header TGraph2D.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/SemiregularSpline2D3DTest.C:33: Wrong include format for external header TStyle.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/devtools/loadlibs.C`

```text
GPU/TPCFastTransformation/devtools/loadlibs.C:10: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/devtools/loadlibs.C:11: Wrong include format for external header TROOT.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/macro/SplineDemo.C`

```text
GPU/TPCFastTransformation/macro/SplineDemo.C:7: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:8: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:9: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:10: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:11: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:12: Wrong include format for external header TH1.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:13: Wrong include format for external header TMath.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:14: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:15: Wrong include format for external header TLegend.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:16: Wrong include format for external header TMarker.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:17: Wrong include format for external header TLine.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:18: Wrong include format for external header GPU/Spline1D.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:19: Wrong include format for external header GPU/IrregularSpline1D.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:20: Wrong include format for external header GPU/Spline1DHelperOld.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:21: Wrong include format for external header Math/Functor.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineDemo.C:22: Wrong include format for external header Math/ChebyshevApprox.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C`

```text
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:10: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:11: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:12: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:13: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:14: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:15: Wrong include format for external header TH1.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:16: Wrong include format for external header TMath.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:17: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:18: Wrong include format for external header TLegend.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:19: Wrong include format for external header TMarker.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:20: Wrong include format for external header TLine.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:21: Wrong include format for external header GPU/Spline1D.h [wrong-format-external]
GPU/TPCFastTransformation/macro/SplineRecoveryDemo.C:22: Wrong include format for external header GPU/Spline1DHelper.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/macro/TPCFastTransformInit.C`

```text
GPU/TPCFastTransformation/macro/TPCFastTransformInit.C:28: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInit.C:29: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInit.C:30: Wrong include format for external header TTree.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInit.C:31: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInit.C:32: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInit.C:36: Wrong include format for external header GPU/TPCFastTransform.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/macro/TPCFastTransformInitCPM.C`

```text
GPU/TPCFastTransformation/macro/TPCFastTransformInitCPM.C:31: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInitCPM.C:32: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInitCPM.C:33: Wrong include format for external header TTree.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInitCPM.C:34: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInitCPM.C:35: Wrong include format for external header TMath.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInitCPM.C:36: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/TPCFastTransformation/macro/TPCFastTransformInitCPM.C:42: Wrong include format for external header GPU/TPCFastTransform.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/macro/fastTransformQA.C`

```text
GPU/TPCFastTransformation/macro/fastTransformQA.C:2: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/macro/fastTransformQA.C:3: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/macro/fastTransformQA.C:4: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/TPCFastTransformation/macro/fastTransformQA.C:5: Wrong include format for external header TSystem.h [wrong-format-external]
GPU/TPCFastTransformation/macro/fastTransformQA.C:6: Wrong include format for external header TH1.h [wrong-format-external]
GPU/TPCFastTransformation/macro/fastTransformQA.C:7: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/macro/generateTPCCorrectionNTuple.C`

```text
GPU/TPCFastTransformation/macro/generateTPCCorrectionNTuple.C:23: Wrong include format for external header TFile.h [wrong-format-external]
GPU/TPCFastTransformation/macro/generateTPCCorrectionNTuple.C:24: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/TPCFastTransformation/macro/generateTPCCorrectionNTuple.C:25: Wrong include format for external header TH3.h [wrong-format-external]
GPU/TPCFastTransformation/macro/generateTPCCorrectionNTuple.C:28: Wrong include format for external header GPU/TPCFastTransform.h [wrong-format-external]
```

#### `GPU/TPCFastTransformation/test/testMultivarPolynomials.cxx`

```text
GPU/TPCFastTransformation/test/testMultivarPolynomials.cxx:20: Incomplete absolute path MultivariatePolynomial.h to GPU/Utils/MultivariatePolynomial.h [incomplete-absolute-path]
GPU/TPCFastTransformation/test/testMultivarPolynomials.cxx:21: Wrong include format for external header NDPiecewisePolynomials.inc [wrong-format-external]
```

#### `GPU/TPCFastTransformation/test/testSplines.cxx`

```text
GPU/TPCFastTransformation/test/testSplines.cxx:20: Incomplete absolute path Spline1D.h to GPU/Utils/Spline1D.h [incomplete-absolute-path]
GPU/TPCFastTransformation/test/testSplines.cxx:21: Incomplete absolute path Spline2D.h to GPU/Utils/Spline2D.h [incomplete-absolute-path]
```

#### `GPU/Utils/BandMatrixSolver.cxx`

```text
GPU/Utils/BandMatrixSolver.cxx:18: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/Utils/BandMatrixSolver.h`

```text
GPU/Utils/BandMatrixSolver.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/Utils/BandMatrixSolver.h:21: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `GPU/Utils/FlatObject.h`

```text
GPU/Utils/FlatObject.h:27: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/Utils/FlatObject.h:28: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
GPU/Utils/FlatObject.h:29: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/Utils/GPUCommonBitSet.h`

```text
GPU/Utils/GPUCommonBitSet.h:24: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/Utils/GPUCommonBitSet.h:25: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
GPU/Utils/GPUCommonBitSet.h:26: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/Utils/MultivariatePolynomial.h`

```text
GPU/Utils/MultivariatePolynomial.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/Utils/MultivariatePolynomial.h:19: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/Utils/MultivariatePolynomialHelper.cxx`

```text
GPU/Utils/MultivariatePolynomialHelper.cxx:16: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/Utils/MultivariatePolynomialHelper.cxx:18: Wrong include format for external header TLinearFitter.h [wrong-format-external]
```

#### `GPU/Utils/MultivariatePolynomialHelper.h`

```text
GPU/Utils/MultivariatePolynomialHelper.h:18: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/Utils/NDPiecewisePolynomials.h`

```text
GPU/Utils/NDPiecewisePolynomials.h:18: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/Utils/NDPiecewisePolynomials.h:21: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline1DHelper.cxx`

```text
GPU/Utils/Spline1DHelper.cxx:20: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/Utils/Spline1DHelper.cxx:22: Wrong include format for external header TMath.h [wrong-format-external]
GPU/Utils/Spline1DHelper.cxx:23: Wrong include format for external header TMatrixD.h [wrong-format-external]
GPU/Utils/Spline1DHelper.cxx:24: Wrong include format for external header TVectorD.h [wrong-format-external]
GPU/Utils/Spline1DHelper.cxx:25: Wrong include format for external header TDecompBK.h [wrong-format-external]
GPU/Utils/Spline1DHelper.cxx:28: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/Utils/Spline1DHelper.cxx:29: Wrong include format for external header TMath.h [wrong-format-external]
GPU/Utils/Spline1DHelper.cxx:30: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/Utils/Spline1DHelper.cxx:31: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/Utils/Spline1DHelper.cxx:32: Wrong include format for external header TFile.h [wrong-format-external]
GPU/Utils/Spline1DHelper.cxx:33: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline1DHelper.h`

```text
GPU/Utils/Spline1DHelper.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/Utils/Spline1DHelper.h:21: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline1DHelperOld.cxx`

```text
GPU/Utils/Spline1DHelperOld.cxx:18: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/Utils/Spline1DHelperOld.cxx:19: Wrong include format for external header TMath.h [wrong-format-external]
GPU/Utils/Spline1DHelperOld.cxx:20: Wrong include format for external header TMatrixD.h [wrong-format-external]
GPU/Utils/Spline1DHelperOld.cxx:21: Wrong include format for external header TVectorD.h [wrong-format-external]
GPU/Utils/Spline1DHelperOld.cxx:22: Wrong include format for external header TDecompBK.h [wrong-format-external]
GPU/Utils/Spline1DHelperOld.cxx:25: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/Utils/Spline1DHelperOld.cxx:26: Wrong include format for external header TMath.h [wrong-format-external]
GPU/Utils/Spline1DHelperOld.cxx:27: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/Utils/Spline1DHelperOld.cxx:28: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/Utils/Spline1DHelperOld.cxx:29: Wrong include format for external header TFile.h [wrong-format-external]
GPU/Utils/Spline1DHelperOld.cxx:30: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline1DHelperOld.h`

```text
GPU/Utils/Spline1DHelperOld.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/Utils/Spline1DHelperOld.h:24: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline1DSpec.cxx`

```text
GPU/Utils/Spline1DSpec.cxx:24: Wrong include format for external header TFile.h [wrong-format-external]
GPU/Utils/Spline1DSpec.cxx:25: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline1DSpec.h`

```text
GPU/Utils/Spline1DSpec.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline2D.h`

```text
GPU/Utils/Spline2D.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline2DHelper.cxx`

```text
GPU/Utils/Spline2DHelper.cxx:21: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/Utils/Spline2DHelper.cxx:22: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
GPU/Utils/Spline2DHelper.cxx:24: Wrong include format for external header TMath.h [wrong-format-external]
GPU/Utils/Spline2DHelper.cxx:25: Wrong include format for external header TMatrixD.h [wrong-format-external]
GPU/Utils/Spline2DHelper.cxx:26: Wrong include format for external header TVectorD.h [wrong-format-external]
GPU/Utils/Spline2DHelper.cxx:27: Wrong include format for external header TDecompBK.h [wrong-format-external]
GPU/Utils/Spline2DHelper.cxx:30: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/Utils/Spline2DHelper.cxx:31: Wrong include format for external header TMath.h [wrong-format-external]
GPU/Utils/Spline2DHelper.cxx:32: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/Utils/Spline2DHelper.cxx:33: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/Utils/Spline2DHelper.cxx:34: Wrong include format for external header TFile.h [wrong-format-external]
GPU/Utils/Spline2DHelper.cxx:35: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline2DHelper.h`

```text
GPU/Utils/Spline2DHelper.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/Utils/Spline2DHelper.h:24: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline2DSpec.cxx`

```text
GPU/Utils/Spline2DSpec.cxx:18: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/Utils/Spline2DSpec.cxx:26: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/Utils/Spline2DSpec.cxx:27: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/Utils/Spline2DSpec.cxx:28: Wrong include format for external header TMath.h [wrong-format-external]
GPU/Utils/Spline2DSpec.cxx:30: Wrong include format for external header TFile.h [wrong-format-external]
GPU/Utils/Spline2DSpec.cxx:31: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/Utils/Spline2DSpec.h`

```text
GPU/Utils/Spline2DSpec.h:22: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/Utils/SplineHelper.cxx`

```text
GPU/Utils/SplineHelper.cxx:22: Wrong include format for external header TMath.h [wrong-format-external]
GPU/Utils/SplineHelper.cxx:23: Wrong include format for external header TMatrixD.h [wrong-format-external]
GPU/Utils/SplineHelper.cxx:24: Wrong include format for external header TVectorD.h [wrong-format-external]
GPU/Utils/SplineHelper.cxx:25: Wrong include format for external header TDecompBK.h [wrong-format-external]
GPU/Utils/SplineHelper.cxx:28: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/Utils/SplineHelper.cxx:29: Wrong include format for external header TMath.h [wrong-format-external]
GPU/Utils/SplineHelper.cxx:30: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/Utils/SplineHelper.cxx:31: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/Utils/SplineHelper.cxx:32: Wrong include format for external header TFile.h [wrong-format-external]
GPU/Utils/SplineHelper.cxx:33: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/Utils/SplineHelper.h`

```text
GPU/Utils/SplineHelper.h:23: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/Utils/SplineHelper.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/Utils/SplineHelper.h:25: Wrong include format for external header TString.h [wrong-format-external]
```

#### `GPU/Utils/SplineSpec.cxx`

```text
GPU/Utils/SplineSpec.cxx:18: Wrong include format for external header Rtypes.h [wrong-format-external]
GPU/Utils/SplineSpec.cxx:26: Wrong include format for external header TRandom.h [wrong-format-external]
GPU/Utils/SplineSpec.cxx:27: Wrong include format for external header Riostream.h [wrong-format-external]
GPU/Utils/SplineSpec.cxx:28: Wrong include format for external header TMath.h [wrong-format-external]
GPU/Utils/SplineSpec.cxx:30: Wrong include format for external header TCanvas.h [wrong-format-external]
GPU/Utils/SplineSpec.cxx:31: Wrong include format for external header TNtuple.h [wrong-format-external]
GPU/Utils/SplineSpec.cxx:32: Wrong include format for external header TFile.h [wrong-format-external]
GPU/Utils/SplineSpec.cxx:33: Incomplete absolute path GPUCommonMath.h to GPU/Common/GPUCommonMath.h [incomplete-absolute-path]
```

#### `GPU/Utils/SplineSpec.h`

```text
GPU/Utils/SplineSpec.h:22: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
```

#### `GPU/Utils/SymMatrixSolver.cxx`

```text
GPU/Utils/SymMatrixSolver.cxx:18: Incomplete absolute path GPUCommonLogger.h to GPU/Common/GPUCommonLogger.h [incomplete-absolute-path]
```

#### `GPU/Utils/SymMatrixSolver.h`

```text
GPU/Utils/SymMatrixSolver.h:20: Incomplete absolute path GPUCommonDef.h to GPU/Common/GPUCommonDef.h [incomplete-absolute-path]
GPU/Utils/SymMatrixSolver.h:21: Incomplete absolute path GPUCommonRtypes.h to GPU/Common/GPUCommonRtypes.h [incomplete-absolute-path]
```

#### `GPU/Workflow/helper/include/GPUWorkflowHelper/GPUWorkflowHelper.h`

```text
GPU/Workflow/helper/include/GPUWorkflowHelper/GPUWorkflowHelper.h:17: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
```

#### `GPU/Workflow/include/GPUWorkflow/GPUWorkflowSpec.h`

```text
GPU/Workflow/include/GPUWorkflow/GPUWorkflowSpec.h:25: Incomplete absolute path GPUCommonAlignedAlloc.h to GPU/Common/GPUCommonAlignedAlloc.h [incomplete-absolute-path]
```

#### `GPU/Workflow/include/GPUWorkflow/O2GPUDPLDisplay.h`

```text
GPU/Workflow/include/GPUWorkflow/O2GPUDPLDisplay.h:15: Incomplete absolute path GPUCommonAlignedAlloc.h to GPU/Common/GPUCommonAlignedAlloc.h [incomplete-absolute-path]
```

#### `GPU/Workflow/src/GPUWorkflowITS.cxx`

```text
GPU/Workflow/src/GPUWorkflowITS.cxx:16: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
```

#### `GPU/Workflow/src/GPUWorkflowInternal.h`

```text
GPU/Workflow/src/GPUWorkflowInternal.h:18: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
```

#### `GPU/Workflow/src/GPUWorkflowPipeline.cxx`

```text
GPU/Workflow/src/GPUWorkflowPipeline.cxx:16: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowPipeline.cxx:17: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowPipeline.cxx:18: Incomplete absolute path GPUDataTypesIO.h to GPU/GPUTracking/DataTypes/GPUDataTypesIO.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowPipeline.cxx:19: Incomplete absolute path GPUSettings.h to GPU/GPUTracking/DataTypes/GPUSettings.h [incomplete-absolute-path]
```

#### `GPU/Workflow/src/GPUWorkflowSpec.cxx`

```text
GPU/Workflow/src/GPUWorkflowSpec.cxx:19: Incomplete absolute path GPUO2ConfigurableParam.h to GPU/GPUTracking/DataTypes/GPUO2ConfigurableParam.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:54: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:55: Incomplete absolute path GPUO2InterfaceQA.h to GPU/GPUTracking/Interface/GPUO2InterfaceQA.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:56: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:57: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:58: Incomplete absolute path CalibdEdxContainer.h to GPU/GPUTracking/DataTypes/CalibdEdxContainer.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:59: Incomplete absolute path ORTRootSerializer.h to GPU/GPUTracking/DataTypes/ORTRootSerializer.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:60: Incomplete absolute path GPUNewCalibValues.h to GPU/GPUTracking/DataTypes/GPUNewCalibValues.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:61: Incomplete absolute path TPCPadGainCalib.h to GPU/GPUTracking/DataTypes/TPCPadGainCalib.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:62: Incomplete absolute path TPCZSLinkMapping.h to GPU/GPUTracking/DataTypes/TPCZSLinkMapping.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:63: Incomplete absolute path display/GPUDisplayInterface.h to GPU/GPUTracking/display/GPUDisplayInterface.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:75: Incomplete absolute path GPUTRDRecoParam.h to GPU/GPUTracking/DataTypes/GPUTRDRecoParam.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:78: Incomplete absolute path GPUReconstructionConvert.h to GPU/GPUTracking/Base/GPUReconstructionConvert.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowSpec.cxx:83: Incomplete absolute path GPUDataTypesQA.h to GPU/GPUTracking/DataTypes/GPUDataTypesQA.h [incomplete-absolute-path]
```

#### `GPU/Workflow/src/GPUWorkflowTPC.cxx`

```text
GPU/Workflow/src/GPUWorkflowTPC.cxx:46: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowTPC.cxx:47: Incomplete absolute path GPUO2InterfaceQA.h to GPU/GPUTracking/Interface/GPUO2InterfaceQA.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowTPC.cxx:48: Incomplete absolute path GPUO2Interface.h to GPU/GPUTracking/Interface/GPUO2Interface.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowTPC.cxx:49: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowTPC.cxx:50: Incomplete absolute path CalibdEdxContainer.h to GPU/GPUTracking/DataTypes/CalibdEdxContainer.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowTPC.cxx:51: Incomplete absolute path ORTRootSerializer.h to GPU/GPUTracking/DataTypes/ORTRootSerializer.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowTPC.cxx:52: Incomplete absolute path GPUNewCalibValues.h to GPU/GPUTracking/DataTypes/GPUNewCalibValues.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowTPC.cxx:53: Incomplete absolute path TPCPadGainCalib.h to GPU/GPUTracking/DataTypes/TPCPadGainCalib.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowTPC.cxx:54: Incomplete absolute path TPCZSLinkMapping.h to GPU/GPUTracking/DataTypes/TPCZSLinkMapping.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowTPC.cxx:55: Incomplete absolute path display/GPUDisplayInterface.h to GPU/GPUTracking/display/GPUDisplayInterface.h [incomplete-absolute-path]
GPU/Workflow/src/GPUWorkflowTPC.cxx:78: Incomplete absolute path GPUReconstructionConvert.h to GPU/GPUTracking/Base/GPUReconstructionConvert.h [incomplete-absolute-path]
```

#### `GPU/Workflow/src/O2GPUDPLDisplay.cxx`

```text
GPU/Workflow/src/O2GPUDPLDisplay.cxx:24: Incomplete absolute path GPUO2InterfaceDisplay.h to GPU/GPUTracking/Interface/GPUO2InterfaceDisplay.h [incomplete-absolute-path]
GPU/Workflow/src/O2GPUDPLDisplay.cxx:25: Incomplete absolute path GPUO2InterfaceUtils.h to GPU/GPUTracking/Interface/GPUO2InterfaceUtils.h [incomplete-absolute-path]
GPU/Workflow/src/O2GPUDPLDisplay.cxx:26: Incomplete absolute path GPUO2InterfaceConfiguration.h to GPU/GPUTracking/Interface/GPUO2InterfaceConfiguration.h [incomplete-absolute-path]
GPU/Workflow/src/O2GPUDPLDisplay.cxx:28: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

### Generators

#### `Generators/include/Generators/AODToHepMC.h`

```text
Generators/include/Generators/AODToHepMC.h:16: Wrong include format for project header Framework/AnalysisDataModel.h [wrong-format-local]
Generators/include/Generators/AODToHepMC.h:17: Wrong include format for project header Framework/AnalysisManagers.h [wrong-format-local]
Generators/include/Generators/AODToHepMC.h:18: Wrong include format for project header Framework/Configurable.h [wrong-format-local]
```

#### `Generators/include/Generators/BoxGenerator.h`

```text
Generators/include/Generators/BoxGenerator.h:18: Wrong include format for external header TParticle.h [wrong-format-external]
Generators/include/Generators/BoxGenerator.h:20: Wrong include format for project header Generators/BoxGunParam.h [wrong-format-local]
Generators/include/Generators/BoxGenerator.h:23: Wrong include format for project header SimulationDataFormat/MCGenProperties.h [wrong-format-local]
```

#### `Generators/include/Generators/DecayerPythia8.h`

```text
Generators/include/Generators/DecayerPythia8.h:17: Wrong include format for external header TVirtualMCDecayer.h [wrong-format-external]
Generators/include/Generators/DecayerPythia8.h:18: Wrong include format for external header Pythia8/Pythia.h [wrong-format-external]
```

#### `Generators/include/Generators/EventDecayer.h`

```text
Generators/include/Generators/EventDecayer.h:15: Wrong include format for external header Pythia8/Pythia.h [wrong-format-external]
```

#### `Generators/include/Generators/FlowMapper.h`

```text
Generators/include/Generators/FlowMapper.h:15: Wrong include format for external header TH1D.h [wrong-format-external]
Generators/include/Generators/FlowMapper.h:16: Wrong include format for external header TH3D.h [wrong-format-external]
Generators/include/Generators/FlowMapper.h:17: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `Generators/include/Generators/Generator.h`

```text
Generators/include/Generators/Generator.h:17: Wrong include format for external header FairGenerator.h [wrong-format-external]
Generators/include/Generators/Generator.h:18: Wrong include format for external header TParticle.h [wrong-format-external]
```

#### `Generators/include/Generators/GeneratorFileOrCmd.h`

```text
Generators/include/Generators/GeneratorFileOrCmd.h:16: Wrong include format for project header Generators/GeneratorFileOrCmdParam.h [wrong-format-local]
```

#### `Generators/include/Generators/GeneratorFromFile.h`

```text
Generators/include/Generators/GeneratorFromFile.h:17: Wrong include format for external header FairGenerator.h [wrong-format-external]
```

#### `Generators/include/Generators/GeneratorGeantinos.h`

```text
Generators/include/Generators/GeneratorGeantinos.h:25: Wrong include format for external header FairGenerator.h [wrong-format-external]
```

#### `Generators/include/Generators/GeneratorHybrid.h`

```text
Generators/include/Generators/GeneratorHybrid.h:19: Wrong include format for project header Generators/GeneratorPythia8.h [wrong-format-local]
Generators/include/Generators/GeneratorHybrid.h:20: Wrong include format for project header Generators/GeneratorHepMC.h [wrong-format-local]
Generators/include/Generators/GeneratorHybrid.h:21: Wrong include format for project header Generators/GeneratorFromFile.h [wrong-format-local]
Generators/include/Generators/GeneratorHybrid.h:33: Wrong include format for external header FairGenerator.h [wrong-format-external]
Generators/include/Generators/GeneratorHybrid.h:34: Wrong include format for project header DetectorsBase/Stack.h [wrong-format-local]
Generators/include/Generators/GeneratorHybrid.h:35: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
Generators/include/Generators/GeneratorHybrid.h:40: Wrong include format for external header TBufferJSON.h [wrong-format-external]
```

#### `Generators/include/Generators/GeneratorPythia8.h`

```text
Generators/include/Generators/GeneratorPythia8.h:18: Wrong include format for external header Pythia8/Pythia.h [wrong-format-external]
```

#### `Generators/include/Generators/GeneratorService.h`

```text
Generators/include/Generators/GeneratorService.h:19: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
Generators/include/Generators/GeneratorService.h:20: Wrong include format for project header SimulationDataFormat/MCTrack.h [wrong-format-local]
Generators/include/Generators/GeneratorService.h:21: Wrong include format for project header Generators/PrimaryGenerator.h [wrong-format-local]
Generators/include/Generators/GeneratorService.h:22: Wrong include format for project header DetectorsBase/Stack.h [wrong-format-local]
Generators/include/Generators/GeneratorService.h:23: Wrong include format for project header MemoryResources/MemoryResources.h [wrong-format-local]
```

#### `Generators/include/Generators/GeneratorTParticle.h`

```text
Generators/include/Generators/GeneratorTParticle.h:16: Wrong include format for project header Generators/Generator.h [wrong-format-local]
Generators/include/Generators/GeneratorTParticle.h:17: Wrong include format for project header Generators/GeneratorFileOrCmd.h [wrong-format-local]
Generators/include/Generators/GeneratorTParticle.h:18: Wrong include format for project header Generators/GeneratorTParticleParam.h [wrong-format-local]
```

#### `Generators/include/Generators/PrimaryGenerator.h`

```text
Generators/include/Generators/PrimaryGenerator.h:17: Wrong include format for external header FairPrimaryGenerator.h [wrong-format-external]
```

#### `Generators/include/Generators/TPCLoopers.h`

```text
Generators/include/Generators/TPCLoopers.h:21: Wrong include format for external header TRandom3.h [wrong-format-external]
Generators/include/Generators/TPCLoopers.h:22: Wrong include format for project header SimulationDataFormat/DigitizationContext.h [wrong-format-local]
Generators/include/Generators/TPCLoopers.h:23: Wrong include format for external header TParticle.h [wrong-format-external]
```

#### `Generators/include/Generators/Trigger.h`

```text
Generators/include/Generators/Trigger.h:18: Wrong include format for external header TParticle.h [wrong-format-external]
```

#### `Generators/share/egconfig/pythia8_userhooks_charm.C`

```text
Generators/share/egconfig/pythia8_userhooks_charm.C:14: Wrong include format for external header Pythia8/Pythia.h [wrong-format-external]
```

#### `Generators/share/external/extgen.C`

```text
Generators/share/external/extgen.C:11: Wrong include format for external header FairGenerator.h [wrong-format-external]
Generators/share/external/extgen.C:12: Wrong include format for external header FairPrimaryGenerator.h [wrong-format-external]
```

#### `Generators/share/external/tgenerator.C`

```text
Generators/share/external/tgenerator.C:6: Wrong include format for external header TGenerator.h [wrong-format-external]
Generators/share/external/tgenerator.C:7: Wrong include format for external header FairGenerator.h [wrong-format-external]
```

#### `Generators/share/external/trigger_mpi.C`

```text
Generators/share/external/trigger_mpi.C:9: Wrong include format for external header Pythia8/Pythia.h [wrong-format-external]
```

#### `Generators/share/external/trigger_multiplicity.C`

```text
Generators/share/external/trigger_multiplicity.C:9: Wrong include format for external header TParticle.h [wrong-format-external]
Generators/share/external/trigger_multiplicity.C:10: Wrong include format for external header TParticlePDG.h [wrong-format-external]
```

#### `Generators/src/BoxGenerator.cxx`

```text
Generators/src/BoxGenerator.cxx:15: Wrong include format for external header TRandom.h [wrong-format-external]
Generators/src/BoxGenerator.cxx:16: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `Generators/src/DecayerPythia8.cxx`

```text
Generators/src/DecayerPythia8.cxx:17: Wrong include format for external header TLorentzVector.h [wrong-format-external]
Generators/src/DecayerPythia8.cxx:18: Wrong include format for external header TClonesArray.h [wrong-format-external]
Generators/src/DecayerPythia8.cxx:19: Wrong include format for external header TParticle.h [wrong-format-external]
Generators/src/DecayerPythia8.cxx:20: Wrong include format for external header TString.h [wrong-format-external]
Generators/src/DecayerPythia8.cxx:21: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `Generators/src/FlowMapper.cxx`

```text
Generators/src/FlowMapper.cxx:13: Wrong include format for external header TH1D.h [wrong-format-external]
Generators/src/FlowMapper.cxx:14: Wrong include format for external header TH3D.h [wrong-format-external]
Generators/src/FlowMapper.cxx:15: Wrong include format for external header TF1.h [wrong-format-external]
```

#### `Generators/src/Generator.cxx`

```text
Generators/src/Generator.cxx:20: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
Generators/src/Generator.cxx:21: Wrong include format for external header FairPrimaryGenerator.h [wrong-format-external]
Generators/src/Generator.cxx:24: Wrong include format for external header TClonesArray.h [wrong-format-external]
Generators/src/Generator.cxx:25: Wrong include format for external header TParticle.h [wrong-format-external]
Generators/src/Generator.cxx:26: Wrong include format for external header TString.h [wrong-format-external]
Generators/src/Generator.cxx:27: Wrong include format for external header TSystem.h [wrong-format-external]
Generators/src/Generator.cxx:28: Wrong include format for external header TGrid.h [wrong-format-external]
```

#### `Generators/src/GeneratorFactory.cxx`

```text
Generators/src/GeneratorFactory.cxx:14: Wrong include format for project header SimulationDataFormat/O2DatabasePDG.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:15: Wrong include format for project header Generators/GeneratorFactory.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:16: Wrong include format for external header FairGenerator.h [wrong-format-external]
Generators/src/GeneratorFactory.cxx:17: Wrong include format for project header Generators/BoxGenerator.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:19: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:20: Wrong include format for project header SimConfig/G4Params.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:21: Wrong include format for project header Generators/GeneratorFromFile.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:22: Wrong include format for project header Generators/GeneratorTParticle.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:23: Wrong include format for project header Generators/GeneratorTParticleParam.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:25: Wrong include format for project header Generators/GeneratorPythia8.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:26: Wrong include format for project header Generators/GeneratorPythia8Param.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:28: Wrong include format for project header Generators/GeneratorTGenerator.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:29: Wrong include format for project header Generators/GeneratorExternalParam.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:32: Wrong include format for project header Generators/GeneratorHepMC.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:33: Wrong include format for project header Generators/GeneratorHepMCParam.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:36: Wrong include format for project header Generators/GeneratorHybrid.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:37: Wrong include format for project header Generators/GeneratorHybridParam.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:44: Wrong include format for project header Generators/PrimaryGenerator.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:45: Wrong include format for project header Generators/BoxGunParam.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:46: Wrong include format for project header Generators/TriggerParticle.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:47: Wrong include format for project header Generators/TriggerExternalParam.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:48: Wrong include format for project header Generators/TriggerParticleParam.h [wrong-format-local]
Generators/src/GeneratorFactory.cxx:51: Wrong include format for external header TRandom.h [wrong-format-external]
```

#### `Generators/src/GeneratorFileOrCmd.cxx`

```text
Generators/src/GeneratorFileOrCmd.cxx:29: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
```

#### `Generators/src/GeneratorHepMC.cxx`

```text
Generators/src/GeneratorHepMC.cxx:19: Wrong include format for external header HepMC3/ReaderFactory.h [wrong-format-external]
Generators/src/GeneratorHepMC.cxx:20: Wrong include format for external header HepMC3/ReaderAscii.h [wrong-format-external]
Generators/src/GeneratorHepMC.cxx:21: Wrong include format for external header HepMC3/ReaderAsciiHepMC2.h [wrong-format-external]
Generators/src/GeneratorHepMC.cxx:22: Wrong include format for external header HepMC3/GenEvent.h [wrong-format-external]
Generators/src/GeneratorHepMC.cxx:23: Wrong include format for external header HepMC3/GenParticle.h [wrong-format-external]
Generators/src/GeneratorHepMC.cxx:24: Wrong include format for external header HepMC3/GenVertex.h [wrong-format-external]
Generators/src/GeneratorHepMC.cxx:25: Wrong include format for external header HepMC3/FourVector.h [wrong-format-external]
Generators/src/GeneratorHepMC.cxx:26: Wrong include format for external header HepMC3/Version.h [wrong-format-external]
Generators/src/GeneratorHepMC.cxx:27: Wrong include format for external header TParticle.h [wrong-format-external]
Generators/src/GeneratorHepMC.cxx:28: Wrong include format for external header TRandom.h [wrong-format-external]
Generators/src/GeneratorHepMC.cxx:31: Wrong include format for external header FairPrimaryGenerator.h [wrong-format-external]
```

#### `Generators/src/GeneratorHybrid.cxx`

```text
Generators/src/GeneratorHybrid.cxx:19: Wrong include format for project header CommonUtils/FileSystemUtils.h [wrong-format-local]
Generators/src/GeneratorHybrid.cxx:21: Wrong include format for external header TGrid.h [wrong-format-external]
```

#### `Generators/src/GeneratorPythia8.cxx`

```text
Generators/src/GeneratorPythia8.cxx:18: Wrong include format for external header TParticle.h [wrong-format-external]
Generators/src/GeneratorPythia8.cxx:19: Wrong include format for external header TF1.h [wrong-format-external]
Generators/src/GeneratorPythia8.cxx:20: Wrong include format for external header TRandom.h [wrong-format-external]
Generators/src/GeneratorPythia8.cxx:25: Wrong include format for external header Pythia8/HIInfo.h [wrong-format-external]
Generators/src/GeneratorPythia8.cxx:27: Wrong include format for external header Pythia8/HIUserHooks.h [wrong-format-external]
Generators/src/GeneratorPythia8.cxx:29: Wrong include format for external header Pythia8Plugins/PowhegHooks.h [wrong-format-external]
Generators/src/GeneratorPythia8.cxx:30: Wrong include format for external header TString.h [wrong-format-external]
Generators/src/GeneratorPythia8.cxx:31: Wrong include format for external header TSystem.h [wrong-format-external]
Generators/src/GeneratorPythia8.cxx:33: Wrong include format for project header CommonUtils/ConfigurationMacroHelper.h [wrong-format-local]
Generators/src/GeneratorPythia8.cxx:35: Wrong include format for project header CommonUtils/FileSystemUtils.h [wrong-format-local]
```

#### `Generators/src/GeneratorTGenerator.cxx`

```text
Generators/src/GeneratorTGenerator.cxx:17: Wrong include format for external header FairPrimaryGenerator.h [wrong-format-external]
Generators/src/GeneratorTGenerator.cxx:18: Wrong include format for external header TGenerator.h [wrong-format-external]
Generators/src/GeneratorTGenerator.cxx:19: Wrong include format for external header TClonesArray.h [wrong-format-external]
Generators/src/GeneratorTGenerator.cxx:20: Wrong include format for external header TParticle.h [wrong-format-external]
Generators/src/GeneratorTGenerator.cxx:21: Wrong include format for external header TMCProcess.h [wrong-format-external]
```

#### `Generators/src/GeneratorTParticle.cxx`

```text
Generators/src/GeneratorTParticle.cxx:13: Wrong include format for project header Generators/GeneratorTParticle.h [wrong-format-local]
Generators/src/GeneratorTParticle.cxx:14: Wrong include format for project header Generators/GeneratorTParticleParam.h [wrong-format-local]
Generators/src/GeneratorTParticle.cxx:15: Wrong include format for project header SimulationDataFormat/MCGenProperties.h [wrong-format-local]
Generators/src/GeneratorTParticle.cxx:16: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
```

#### `Generators/src/PrimaryGenerator.cxx`

```text
Generators/src/PrimaryGenerator.cxx:15: Wrong include format for project header Generators/PrimaryGeneratorParam.h [wrong-format-local]
Generators/src/PrimaryGenerator.cxx:24: Wrong include format for external header FairGenericStack.h [wrong-format-external]
Generators/src/PrimaryGenerator.cxx:25: Wrong include format for external header TFile.h [wrong-format-external]
Generators/src/PrimaryGenerator.cxx:26: Wrong include format for external header TTree.h [wrong-format-external]
Generators/src/PrimaryGenerator.cxx:28: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
Generators/src/PrimaryGenerator.cxx:29: Wrong include format for external header TVirtualMC.h [wrong-format-external]
```

#### `Generators/src/TPCLoopers.cxx`

```text
Generators/src/TPCLoopers.cxx:18: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
Generators/src/TPCLoopers.cxx:19: Wrong include format for external header TF1.h [wrong-format-external]
Generators/src/TPCLoopers.cxx:24: Wrong include format for project header SimulationDataFormat/ParticleStatus.h [wrong-format-local]
Generators/src/TPCLoopers.cxx:28: Wrong include format for external header TDatabasePDG.h [wrong-format-external]
```

#### `Generators/src/TriggerParticle.cxx`

```text
Generators/src/TriggerParticle.cxx:15: Wrong include format for external header TClonesArray.h [wrong-format-external]
Generators/src/TriggerParticle.cxx:16: Wrong include format for external header TParticle.h [wrong-format-external]
```

#### `Generators/test/test_EventDecayer.cxx`

```text
Generators/test/test_EventDecayer.cxx:16: Wrong include format for project header Generators/EventDecayer.h [wrong-format-local]
Generators/test/test_EventDecayer.cxx:17: Wrong include format for project header Generators/EventDecayerParam.h [wrong-format-local]
Generators/test/test_EventDecayer.cxx:18: Wrong include format for project header SimulationDataFormat/MCUtils.h [wrong-format-local]
Generators/test/test_EventDecayer.cxx:19: Wrong include format for project header SimulationDataFormat/MCGenProperties.h [wrong-format-local]
Generators/test/test_EventDecayer.cxx:20: Wrong include format for project header SimulationDataFormat/ParticleStatus.h [wrong-format-local]
Generators/test/test_EventDecayer.cxx:21: Wrong include format for project header SimulationDataFormat/O2DatabasePDG.h [wrong-format-local]
Generators/test/test_EventDecayer.cxx:22: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
```

#### `Generators/test/test_GeneratorEventDecayer.cxx`

```text
Generators/test/test_GeneratorEventDecayer.cxx:16: Wrong include format for project header Generators/GeneratorService.h [wrong-format-local]
Generators/test/test_GeneratorEventDecayer.cxx:17: Wrong include format for project header SimulationDataFormat/MCTrack.h [wrong-format-local]
Generators/test/test_GeneratorEventDecayer.cxx:18: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
Generators/test/test_GeneratorEventDecayer.cxx:19: Wrong include format for project header SimulationDataFormat/MCGenProperties.h [wrong-format-local]
Generators/test/test_GeneratorEventDecayer.cxx:20: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
```

#### `Generators/test/test_GeneratorHepMCIndexed.cxx`

```text
Generators/test/test_GeneratorHepMCIndexed.cxx:29: Wrong include format for project header Generators/GeneratorService.h [wrong-format-local]
Generators/test/test_GeneratorHepMCIndexed.cxx:30: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
Generators/test/test_GeneratorHepMCIndexed.cxx:31: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
Generators/test/test_GeneratorHepMCIndexed.cxx:32: Wrong include format for project header SimulationDataFormat/MCTrack.h [wrong-format-local]
```

#### `Generators/test/test_GeneratorPythia8Param.cxx`

```text
Generators/test/test_GeneratorPythia8Param.cxx:16: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
Generators/test/test_GeneratorPythia8Param.cxx:17: Wrong include format for project header Generators/GeneratorPythia8Param.h [wrong-format-local]
Generators/test/test_GeneratorPythia8Param.cxx:20: Wrong include format for project header Generators/GeneratorFromFile.h [wrong-format-local]
```

#### `Generators/test/test_GeneratorService.cxx`

```text
Generators/test/test_GeneratorService.cxx:16: Wrong include format for project header Generators/GeneratorService.h [wrong-format-local]
Generators/test/test_GeneratorService.cxx:17: Wrong include format for project header SimulationDataFormat/MCTrack.h [wrong-format-local]
Generators/test/test_GeneratorService.cxx:18: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
Generators/test/test_GeneratorService.cxx:19: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
```

### Steer

#### `Steer/DigitizerWorkflow/src/CPVDigitizerSpec.cxx`

```text
Steer/DigitizerWorkflow/src/CPVDigitizerSpec.cxx:18: Wrong include format for external header TStopwatch.h [wrong-format-external]
Steer/DigitizerWorkflow/src/CPVDigitizerSpec.cxx:20: Wrong include format for external header TChain.h [wrong-format-external]
```

#### `Steer/DigitizerWorkflow/src/CTPDigitizerSpec.cxx`

```text
Steer/DigitizerWorkflow/src/CTPDigitizerSpec.cxx:17: Wrong include format for external header Framework//Task.h [wrong-format-external]
```

#### `Steer/DigitizerWorkflow/src/FDDDigitizerSpec.cxx`

```text
Steer/DigitizerWorkflow/src/FDDDigitizerSpec.cxx:13: Wrong include format for external header TChain.h [wrong-format-external]
```

#### `Steer/DigitizerWorkflow/src/GRPUpdaterSpec.cxx`

```text
Steer/DigitizerWorkflow/src/GRPUpdaterSpec.cxx:21: Wrong include format for project header DataFormatsParameters/GRPLHCIFData.h [wrong-format-local]
```

#### `Steer/DigitizerWorkflow/src/HMPIDDigitizerSpec.cxx`

```text
Steer/DigitizerWorkflow/src/HMPIDDigitizerSpec.cxx:19: Wrong include format for external header TStopwatch.h [wrong-format-external]
Steer/DigitizerWorkflow/src/HMPIDDigitizerSpec.cxx:21: Wrong include format for external header TChain.h [wrong-format-external]
Steer/DigitizerWorkflow/src/HMPIDDigitizerSpec.cxx:22: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Steer/DigitizerWorkflow/src/HMPIDDigitizerSpec.cxx:23: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
Steer/DigitizerWorkflow/src/HMPIDDigitizerSpec.cxx:32: Wrong include format for project header SimConfig/DigiParams.h [wrong-format-local]
```

#### `Steer/DigitizerWorkflow/src/MCHDigitizerSpec.cxx`

```text
Steer/DigitizerWorkflow/src/MCHDigitizerSpec.cxx:30: Wrong include format for external header TChain.h [wrong-format-external]
Steer/DigitizerWorkflow/src/MCHDigitizerSpec.cxx:31: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Steer/DigitizerWorkflow/src/MCHDigitizerSpec.cxx:32: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
```

#### `Steer/DigitizerWorkflow/src/MCTruthReaderSpec.h`

```text
Steer/DigitizerWorkflow/src/MCTruthReaderSpec.h:20: Wrong include format for project header SimulationDataFormat/ConstMCTruthContainer.h [wrong-format-local]
Steer/DigitizerWorkflow/src/MCTruthReaderSpec.h:21: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Steer/DigitizerWorkflow/src/MCTruthReaderSpec.h:25: Wrong include format for external header TTree.h [wrong-format-external]
Steer/DigitizerWorkflow/src/MCTruthReaderSpec.h:26: Wrong include format for external header TFile.h [wrong-format-external]
Steer/DigitizerWorkflow/src/MCTruthReaderSpec.h:27: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Steer/DigitizerWorkflow/src/MCTruthSourceSpec.cxx`

```text
Steer/DigitizerWorkflow/src/MCTruthSourceSpec.cxx:17: Wrong include format for project header SimulationDataFormat/ConstMCTruthContainer.h [wrong-format-local]
Steer/DigitizerWorkflow/src/MCTruthSourceSpec.cxx:18: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
```

#### `Steer/DigitizerWorkflow/src/MCTruthWriterSpec.cxx`

```text
Steer/DigitizerWorkflow/src/MCTruthWriterSpec.cxx:17: Wrong include format for project header SimulationDataFormat/ConstMCTruthContainer.h [wrong-format-local]
Steer/DigitizerWorkflow/src/MCTruthWriterSpec.cxx:18: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Steer/DigitizerWorkflow/src/MCTruthWriterSpec.cxx:22: Wrong include format for external header TTree.h [wrong-format-external]
Steer/DigitizerWorkflow/src/MCTruthWriterSpec.cxx:23: Wrong include format for external header TFile.h [wrong-format-external]
Steer/DigitizerWorkflow/src/MCTruthWriterSpec.cxx:24: Wrong include format for external header TString.h [wrong-format-external]
```

#### `Steer/DigitizerWorkflow/src/MIDDigitizerSpec.cxx`

```text
Steer/DigitizerWorkflow/src/MIDDigitizerSpec.cxx:13: Wrong include format for external header TChain.h [wrong-format-external]
```

#### `Steer/DigitizerWorkflow/src/PHOSDigitizerSpec.cxx`

```text
Steer/DigitizerWorkflow/src/PHOSDigitizerSpec.cxx:19: Wrong include format for external header TStopwatch.h [wrong-format-external]
Steer/DigitizerWorkflow/src/PHOSDigitizerSpec.cxx:21: Wrong include format for external header TChain.h [wrong-format-external]
Steer/DigitizerWorkflow/src/PHOSDigitizerSpec.cxx:29: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
```

#### `Steer/DigitizerWorkflow/src/SimReaderSpec.cxx`

```text
Steer/DigitizerWorkflow/src/SimReaderSpec.cxx:24: Wrong include format for project header DataFormatsParameters/GRPLHCIFData.h [wrong-format-local]
Steer/DigitizerWorkflow/src/SimReaderSpec.cxx:26: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
```

#### `Steer/DigitizerWorkflow/src/TOFDigitizerSpec.cxx`

```text
Steer/DigitizerWorkflow/src/TOFDigitizerSpec.cxx:19: Wrong include format for external header TStopwatch.h [wrong-format-external]
Steer/DigitizerWorkflow/src/TOFDigitizerSpec.cxx:21: Wrong include format for external header TChain.h [wrong-format-external]
Steer/DigitizerWorkflow/src/TOFDigitizerSpec.cxx:25: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Steer/DigitizerWorkflow/src/TOFDigitizerSpec.cxx:26: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
```

#### `Steer/DigitizerWorkflow/src/TPCDigitizerSpec.cxx`

```text
Steer/DigitizerWorkflow/src/TPCDigitizerSpec.cxx:27: Wrong include format for external header TStopwatch.h [wrong-format-external]
Steer/DigitizerWorkflow/src/TPCDigitizerSpec.cxx:29: Wrong include format for external header TChain.h [wrong-format-external]
Steer/DigitizerWorkflow/src/TPCDigitizerSpec.cxx:30: Wrong include format for project header SimulationDataFormat/MCCompLabel.h [wrong-format-local]
Steer/DigitizerWorkflow/src/TPCDigitizerSpec.cxx:31: Wrong include format for project header SimulationDataFormat/ConstMCTruthContainer.h [wrong-format-local]
Steer/DigitizerWorkflow/src/TPCDigitizerSpec.cxx:32: Wrong include format for project header SimulationDataFormat/IOMCTruthContainerView.h [wrong-format-local]
```

#### `Steer/DigitizerWorkflow/src/ZDCDigitizerSpec.cxx`

```text
Steer/DigitizerWorkflow/src/ZDCDigitizerSpec.cxx:26: Wrong include format for external header TStopwatch.h [wrong-format-external]
Steer/DigitizerWorkflow/src/ZDCDigitizerSpec.cxx:28: Wrong include format for external header TChain.h [wrong-format-external]
Steer/DigitizerWorkflow/src/ZDCDigitizerSpec.cxx:29: Wrong include format for project header SimulationDataFormat/MCTruthContainer.h [wrong-format-local]
```

#### `Steer/include/Steer/HitProcessingManager.h`

```text
Steer/include/Steer/HitProcessingManager.h:25: Wrong include format for external header TChain.h [wrong-format-external]
```

#### `Steer/include/Steer/O2MCApplication.h`

```text
Steer/include/Steer/O2MCApplication.h:15: Wrong include format for external header FairMCApplication.h [wrong-format-external]
Steer/include/Steer/O2MCApplication.h:17: Wrong include format for external header Rtypes.h [wrong-format-external]
Steer/include/Steer/O2MCApplication.h:21: Wrong include format for project header DetectorsBase/Stack.h [wrong-format-local]
Steer/include/Steer/O2MCApplication.h:22: Wrong include format for project header SimulationDataFormat/PrimaryChunk.h [wrong-format-local]
```

#### `Steer/include/Steer/O2MCApplicationBase.h`

```text
Steer/include/Steer/O2MCApplicationBase.h:23: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Steer/include/Steer/O2MCApplicationEvalMat.h`

```text
Steer/include/Steer/O2MCApplicationEvalMat.h:22: Wrong include format for project header Steer/O2MCApplicationBase.h [wrong-format-local]
Steer/include/Steer/O2MCApplicationEvalMat.h:23: Wrong include format for project header Steer/MaterialBudgetMap.h [wrong-format-local]
Steer/include/Steer/O2MCApplicationEvalMat.h:24: Wrong include format for external header Rtypes.h [wrong-format-external]
```

#### `Steer/include/Steer/O2RunSim.h`

```text
Steer/include/Steer/O2RunSim.h:18: Wrong include format for external header FairRunSim.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:19: Wrong include format for external header Rtypes.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:22: Wrong include format for external header FairBaseParSet.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:23: Wrong include format for external header FairGeoParSet.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:24: Wrong include format for external header FairField.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:25: Wrong include format for external header FairFileHeader.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:26: Wrong include format for external header FairGeoInterface.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:27: Wrong include format for external header FairGeoLoader.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:29: Wrong include format for external header FairMCEventHeader.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:30: Wrong include format for external header FairMesh.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:31: Wrong include format for external header FairModule.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:32: Wrong include format for external header FairParSet.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:33: Wrong include format for external header FairPrimaryGenerator.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:34: Wrong include format for external header FairRootManager.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:35: Wrong include format for external header FairRunIdGenerator.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:36: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:37: Wrong include format for external header FairTask.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:38: Wrong include format for external header FairTrajFilter.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:39: Wrong include format for external header TRandom.h [wrong-format-external]
Steer/include/Steer/O2RunSim.h:41: Wrong include format for project header Steer/O2MCApplication.h [wrong-format-local]
Steer/include/Steer/O2RunSim.h:43: Wrong include format for project header Steer/O2MCApplicationEvalMat.h [wrong-format-local]
```

#### `Steer/src/CollisionContextTool.cxx`

```text
Steer/src/CollisionContextTool.cxx:15: Wrong include format for project header Algorithm/RangeTokenizer.h [wrong-format-local]
Steer/src/CollisionContextTool.cxx:31: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
```

#### `Steer/src/MaterialBudgetMap.cxx`

```text
Steer/src/MaterialBudgetMap.cxx:35: Wrong include format for external header TH2.h [wrong-format-external]
Steer/src/MaterialBudgetMap.cxx:36: Wrong include format for external header TMath.h [wrong-format-external]
Steer/src/MaterialBudgetMap.cxx:37: Wrong include format for external header TString.h [wrong-format-external]
Steer/src/MaterialBudgetMap.cxx:38: Wrong include format for external header TVirtualMC.h [wrong-format-external]
Steer/src/MaterialBudgetMap.cxx:39: Wrong include format for external header TFile.h [wrong-format-external]
Steer/src/MaterialBudgetMap.cxx:40: Wrong include format for project header Generators/GeneratorGeantinos.h [wrong-format-local]
```

#### `Steer/src/O2MCApplication.cxx`

```text
Steer/src/O2MCApplication.cxx:14: Wrong include format for project header Steer/O2MCApplication.h [wrong-format-local]
Steer/src/O2MCApplication.cxx:19: Wrong include format for project header SimulationDataFormat/PrimaryChunk.h [wrong-format-local]
Steer/src/O2MCApplication.cxx:22: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
Steer/src/O2MCApplication.cxx:23: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
Steer/src/O2MCApplication.cxx:26: Wrong include format for project header CommonUtils/ShmManager.h [wrong-format-local]
Steer/src/O2MCApplication.cxx:28: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
Steer/src/O2MCApplication.cxx:32: Wrong include format for project header CommonUtils/NameConf.h [wrong-format-local]
Steer/src/O2MCApplication.cxx:33: Wrong include format for project header CommonUtils/ConfigurationMacroHelper.h [wrong-format-local]
Steer/src/O2MCApplication.cxx:36: Wrong include format for project header CommonUtils/FileSystemUtils.h [wrong-format-local]
Steer/src/O2MCApplication.cxx:46: Wrong include format for project header DetectorsBase/O2Tessellated.h [wrong-format-local]
```

#### `Steer/src/O2MCApplicationEvalMat.cxx`

```text
Steer/src/O2MCApplicationEvalMat.cxx:12: Wrong include format for project header Steer/O2MCApplicationEvalMat.h [wrong-format-local]
Steer/src/O2MCApplicationEvalMat.cxx:13: Wrong include format for project header SimConfig/MatMapParams.h [wrong-format-local]
Steer/src/O2MCApplicationEvalMat.cxx:14: Wrong include format for project header Generators/GeneratorGeantinos.h [wrong-format-local]
```

### Utilities

#### `Utilities/DataCompression/test/test_DataDeflater.cxx`

```text
Utilities/DataCompression/test/test_DataDeflater.cxx:40: Explicit relative path ../include/DataCompression/DataDeflater.h [explicit-relative-path]
Utilities/DataCompression/test/test_DataDeflater.cxx:41: Explicit relative path ../include/DataCompression/TruncatedPrecisionConverter.h [explicit-relative-path]
```

#### `Utilities/DataCompression/test/test_HuffmanCodec.cxx`

```text
Utilities/DataCompression/test/test_HuffmanCodec.cxx:29: Explicit relative path ../include/DataCompression/dc_primitives.h [explicit-relative-path]
Utilities/DataCompression/test/test_HuffmanCodec.cxx:30: Explicit relative path ../include/DataCompression/HuffmanCodec.h [explicit-relative-path]
```

#### `Utilities/DataCompression/test/test_dc_primitives.cxx`

```text
Utilities/DataCompression/test/test_dc_primitives.cxx:21: Explicit relative path ../include/DataCompression/dc_primitives.h [explicit-relative-path]
```

#### `Utilities/DataSampling/src/DataSamplingConditionRandom.cxx`

```text
Utilities/DataSampling/src/DataSamplingConditionRandom.cxx:22: Wrong include format for external header PCG/pcg_random.hpp [wrong-format-external]
```

#### `Utilities/EPNMonitoring/src/EPNstderrMonitor.cxx`

```text
Utilities/EPNMonitoring/src/EPNstderrMonitor.cxx:18: Wrong include format for external header InfoLogger/InfoLogger.hxx [wrong-format-external]
```

#### `Utilities/Mergers/include/Mergers/FullHistoryMerger.h`

```text
Utilities/Mergers/include/Mergers/FullHistoryMerger.h:23: Wrong include format for project header Framework/Task.h [wrong-format-local]
```

#### `Utilities/Mergers/include/Mergers/MergerInfrastructureBuilder.h`

```text
Utilities/Mergers/include/Mergers/MergerInfrastructureBuilder.h:22: Wrong include format for project header Framework/WorkflowSpec.h [wrong-format-local]
```

#### `Utilities/Mergers/include/Mergers/ObjectStore.h`

```text
Utilities/Mergers/include/Mergers/ObjectStore.h:23: Wrong include format for project header Headers/DataHeader.h [wrong-format-local]
```

#### `Utilities/Mergers/src/MergerBuilder.cxx`

```text
Utilities/Mergers/src/MergerBuilder.cxx:19: Wrong include format for project header Framework/CompletionPolicyHelpers.h [wrong-format-local]
Utilities/Mergers/src/MergerBuilder.cxx:20: Wrong include format for project header Framework/CompletionPolicy.h [wrong-format-local]
Utilities/Mergers/src/MergerBuilder.cxx:22: Wrong include format for project header Mergers/FullHistoryMerger.h [wrong-format-local]
```

#### `Utilities/Mergers/test/common.h`

```text
Utilities/Mergers/test/common.h:18: Wrong include format for project header Framework/CallbackService.h [wrong-format-local]
```

#### `Utilities/Mergers/test/customTopologyCommon.h`

```text
Utilities/Mergers/test/customTopologyCommon.h:21: Wrong include format for project header Framework/CompletionPolicy.h [wrong-format-local]
Utilities/Mergers/test/customTopologyCommon.h:22: Wrong include format for project header Framework/CompletionPolicyHelpers.h [wrong-format-local]
Utilities/Mergers/test/customTopologyCommon.h:23: Wrong include format for project header Framework/ControlService.h [wrong-format-local]
Utilities/Mergers/test/customTopologyCommon.h:24: Wrong include format for project header Mergers/CustomMergeableObject.h [wrong-format-local]
Utilities/Mergers/test/customTopologyCommon.h:25: Wrong include format for project header Mergers/MergerBuilder.h [wrong-format-local]
Utilities/Mergers/test/customTopologyCommon.h:26: Wrong include format for project header Mergers/MergerInfrastructureBuilder.h [wrong-format-local]
Utilities/Mergers/test/customTopologyCommon.h:36: Wrong include format for project header Framework/runDataProcessing.h [wrong-format-local]
```

#### `Utilities/Mergers/test/histosTopologyCommon.h`

```text
Utilities/Mergers/test/histosTopologyCommon.h:24: Wrong include format for project header Framework/CompletionPolicy.h [wrong-format-local]
Utilities/Mergers/test/histosTopologyCommon.h:25: Wrong include format for project header Framework/CompletionPolicy.h [wrong-format-local]
Utilities/Mergers/test/histosTopologyCommon.h:26: Wrong include format for project header Framework/CompletionPolicy.h [wrong-format-local]
Utilities/Mergers/test/histosTopologyCommon.h:27: Wrong include format for project header Framework/CompletionPolicyHelpers.h [wrong-format-local]
Utilities/Mergers/test/histosTopologyCommon.h:28: Wrong include format for project header Framework/ControlService.h [wrong-format-local]
Utilities/Mergers/test/histosTopologyCommon.h:29: Wrong include format for project header Mergers/MergerInfrastructureBuilder.h [wrong-format-local]
Utilities/Mergers/test/histosTopologyCommon.h:30: Wrong include format for project header Mergers/MergerBuilder.h [wrong-format-local]
Utilities/Mergers/test/histosTopologyCommon.h:40: Wrong include format for project header Framework/runDataProcessing.h [wrong-format-local]
```

#### `Utilities/Mergers/test/mergersBenchmarkTopology.cxx`

```text
Utilities/Mergers/test/mergersBenchmarkTopology.cxx:21: Wrong include format for project header Framework/CompletionPolicy.h [wrong-format-local]
```

#### `Utilities/Mergers/test/multinodeBenchmarkMergers.cxx`

```text
Utilities/Mergers/test/multinodeBenchmarkMergers.cxx:20: Wrong include format for project header Framework/CompletionPolicy.h [wrong-format-local]
```

#### `Utilities/Mergers/test/multinodeBenchmarkProducers.cxx`

```text
Utilities/Mergers/test/multinodeBenchmarkProducers.cxx:18: Wrong include format for project header Framework/ConfigParamSpec.h [wrong-format-local]
Utilities/Mergers/test/multinodeBenchmarkProducers.cxx:34: Wrong include format for project header Framework/runDataProcessing.h [wrong-format-local]
```

#### `Utilities/Mergers/test/vectorTopologyCommon.h`

```text
Utilities/Mergers/test/vectorTopologyCommon.h:24: Wrong include format for project header Framework/CompletionPolicy.h [wrong-format-local]
Utilities/Mergers/test/vectorTopologyCommon.h:25: Wrong include format for project header Framework/CompletionPolicy.h [wrong-format-local]
Utilities/Mergers/test/vectorTopologyCommon.h:26: Wrong include format for project header Framework/CompletionPolicy.h [wrong-format-local]
Utilities/Mergers/test/vectorTopologyCommon.h:27: Wrong include format for project header Framework/CompletionPolicyHelpers.h [wrong-format-local]
Utilities/Mergers/test/vectorTopologyCommon.h:28: Wrong include format for project header Framework/ControlService.h [wrong-format-local]
Utilities/Mergers/test/vectorTopologyCommon.h:29: Wrong include format for project header Mergers/MergerInfrastructureBuilder.h [wrong-format-local]
Utilities/Mergers/test/vectorTopologyCommon.h:30: Wrong include format for project header Mergers/MergerBuilder.h [wrong-format-local]
Utilities/Mergers/test/vectorTopologyCommon.h:31: Wrong include format for project header Mergers/ObjectStore.h [wrong-format-local]
Utilities/Mergers/test/vectorTopologyCommon.h:41: Wrong include format for project header Framework/runDataProcessing.h [wrong-format-local]
```

#### `Utilities/rANS/include/rANS/internal/decode/Decoder.h`

```text
Utilities/rANS/include/rANS/internal/decode/Decoder.h:19: Wrong include format for project header rANS/internal/containers/RenormedHistogram.h [wrong-format-local]
Utilities/rANS/include/rANS/internal/decode/Decoder.h:20: Wrong include format for project header rANS/internal/containers/LowRangeDecoderTable.h [wrong-format-local]
Utilities/rANS/include/rANS/internal/decode/Decoder.h:21: Wrong include format for project header rANS/internal/containers/HighRangeDecoderTable.h [wrong-format-local]
Utilities/rANS/include/rANS/internal/decode/Decoder.h:22: Wrong include format for project header rANS/internal/decode/DecoderConcept.h [wrong-format-local]
```

#### `Utilities/rANS/run/bin-encode-decode.cxx`

```text
Utilities/rANS/run/bin-encode-decode.cxx:16: Wrong include format for project header rANS/factory.h [wrong-format-local]
Utilities/rANS/run/bin-encode-decode.cxx:17: Wrong include format for project header rANS/histogram.h [wrong-format-local]
Utilities/rANS/run/bin-encode-decode.cxx:18: Wrong include format for project header rANS/encode.h [wrong-format-local]
Utilities/rANS/run/bin-encode-decode.cxx:19: Wrong include format for project header rANS/decode.h [wrong-format-local]
```

### build

#### `build/version/O2Version.cxx`

```text
build/version/O2Version.cxx:12: Incomplete absolute path O2Version.h to version/O2Version.h [incomplete-absolute-path]
```

### macro

#### `macro/SetIncludePath.C`

```text
macro/SetIncludePath.C:4: Wrong include format for external header TString.h [wrong-format-external]
macro/SetIncludePath.C:5: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `macro/analyzeDigitLabels.C`

```text
macro/analyzeDigitLabels.C:2: Wrong include format for external header TFile.h [wrong-format-external]
macro/analyzeDigitLabels.C:3: Wrong include format for external header TTree.h [wrong-format-external]
macro/analyzeDigitLabels.C:4: Wrong include format for external header TString.h [wrong-format-external]
```

#### `macro/analyzeHits.C`

```text
macro/analyzeHits.C:2: Wrong include format for external header TFile.h [wrong-format-external]
macro/analyzeHits.C:3: Wrong include format for external header TTree.h [wrong-format-external]
macro/analyzeHits.C:4: Wrong include format for external header TString.h [wrong-format-external]
macro/analyzeHits.C:11: Wrong include format for external header HMPIDBase/Hit.h [wrong-format-external]
```

#### `macro/analyzeOriginHits.C`

```text
macro/analyzeOriginHits.C:14: Wrong include format for external header TFile.h [wrong-format-external]
macro/analyzeOriginHits.C:15: Wrong include format for external header TTree.h [wrong-format-external]
macro/analyzeOriginHits.C:16: Wrong include format for external header TH1F.h [wrong-format-external]
macro/analyzeOriginHits.C:17: Wrong include format for external header TGeoManager.h [wrong-format-external]
macro/analyzeOriginHits.C:18: Wrong include format for external header TGeoNode.h [wrong-format-external]
macro/analyzeOriginHits.C:19: Wrong include format for external header TVector3.h [wrong-format-external]
```

#### `macro/build_geometry.C`

```text
macro/build_geometry.C:26: Wrong include format for project header Field/MagneticField.h [wrong-format-local]
macro/build_geometry.C:27: Wrong include format for project header MFTSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:28: Wrong include format for project header MCHSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:29: Wrong include format for project header MIDSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:30: Wrong include format for project header EMCALSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:31: Wrong include format for project header TOFSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:32: Wrong include format for project header TRDSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:33: Wrong include format for project header FT0Simulation/Detector.h [wrong-format-local]
macro/build_geometry.C:34: Wrong include format for project header FV0Simulation/Detector.h [wrong-format-local]
macro/build_geometry.C:35: Wrong include format for project header FDDSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:36: Wrong include format for project header HMPIDSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:37: Wrong include format for project header PHOSSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:38: Wrong include format for project header CPVSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:39: Wrong include format for project header ZDCSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:40: Wrong include format for project header FOCALSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:41: Wrong include format for project header ExternalDetectors/ExternalDetector.h [wrong-format-local]
macro/build_geometry.C:42: Wrong include format for project header DetectorsPassive/Cave.h [wrong-format-local]
macro/build_geometry.C:43: Wrong include format for project header DetectorsPassive/FrameStructure.h [wrong-format-local]
macro/build_geometry.C:44: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
macro/build_geometry.C:50: Wrong include format for project header DetectorsBase/SimFieldUtils.h [wrong-format-local]
macro/build_geometry.C:51: Wrong include format for project header SimConfig/SimDLLoader.h [wrong-format-local]
macro/build_geometry.C:55: Wrong include format for project header FCTSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:56: Wrong include format for project header IOTOFSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:57: Wrong include format for project header RICHSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:58: Wrong include format for project header ECalSimulation/Detector.h [wrong-format-local]
macro/build_geometry.C:59: Wrong include format for project header FT3Simulation/Detector.h [wrong-format-local]
macro/build_geometry.C:60: Wrong include format for project header FD3Simulation/Detector.h [wrong-format-local]
macro/build_geometry.C:61: Wrong include format for project header MI3Simulation/Detector.h [wrong-format-local]
macro/build_geometry.C:62: Wrong include format for project header Alice3DetectorsPassive/Pipe.h [wrong-format-local]
macro/build_geometry.C:63: Wrong include format for project header Alice3DetectorsPassive/Absorber.h [wrong-format-local]
macro/build_geometry.C:64: Wrong include format for project header Alice3DetectorsPassive/Magnet.h [wrong-format-local]
macro/build_geometry.C:67: Wrong include format for project header DetectorsPassive/ExternalModule.h [wrong-format-local]
```

#### `macro/checkTOFMatching.C`

```text
macro/checkTOFMatching.C:13: Wrong include format for external header TFile.h [wrong-format-external]
macro/checkTOFMatching.C:14: Wrong include format for external header TF1.h [wrong-format-external]
macro/checkTOFMatching.C:15: Wrong include format for external header TTree.h [wrong-format-external]
macro/checkTOFMatching.C:16: Wrong include format for external header TH1F.h [wrong-format-external]
macro/checkTOFMatching.C:17: Wrong include format for external header TH2F.h [wrong-format-external]
macro/checkTOFMatching.C:18: Wrong include format for external header TLine.h [wrong-format-external]
macro/checkTOFMatching.C:19: Wrong include format for external header TProfile.h [wrong-format-external]
macro/checkTOFMatching.C:20: Wrong include format for external header TMath.h [wrong-format-external]
macro/checkTOFMatching.C:21: Wrong include format for external header TCanvas.h [wrong-format-external]
```

#### `macro/convert_onnx_to_root_serialized.C`

```text
macro/convert_onnx_to_root_serialized.C:18: Incomplete absolute path ORTRootSerializer.h to GPU/GPUTracking/DataTypes/ORTRootSerializer.h [incomplete-absolute-path]
macro/convert_onnx_to_root_serialized.C:21: Wrong include format for external header TFile.h [wrong-format-external]
```

#### `macro/duplicateHits.C`

```text
macro/duplicateHits.C:2: Wrong include format for external header TFile.h [wrong-format-external]
macro/duplicateHits.C:3: Wrong include format for external header TTree.h [wrong-format-external]
macro/duplicateHits.C:4: Wrong include format for external header TString.h [wrong-format-external]
```

#### `macro/load_all_libs.C`

```text
macro/load_all_libs.C:3: Wrong include format for external header TSystem.h [wrong-format-external]
```

#### `macro/migrateSimFiles.C`

```text
macro/migrateSimFiles.C:14: Wrong include format for project header DetectorsCommonDataFormats/DetectorNameConf.h [wrong-format-local]
macro/migrateSimFiles.C:15: Wrong include format for project header DetectorsCommonDataFormats/DetID.h [wrong-format-local]
macro/migrateSimFiles.C:16: Wrong include format for project header DetectorsCommonDataFormats/SimTraits.h [wrong-format-local]
```

#### `macro/o2sim.C`

```text
macro/o2sim.C:12: Wrong include format for external header build_geometry.C [wrong-format-external]
macro/o2sim.C:14: Wrong include format for project header Generators/PrimaryGenerator.h [wrong-format-local]
macro/o2sim.C:15: Wrong include format for project header Generators/GeneratorFactory.h [wrong-format-local]
macro/o2sim.C:16: Wrong include format for project header Generators/Generator.h [wrong-format-local]
macro/o2sim.C:20: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
macro/o2sim.C:21: Wrong include format for project header SimConfig/SimParams.h [wrong-format-local]
macro/o2sim.C:22: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
macro/o2sim.C:23: Wrong include format for project header CommonUtils/RngHelper.h [wrong-format-local]
macro/o2sim.C:30: Wrong include format for external header FairParRootFileIo.h [wrong-format-external]
macro/o2sim.C:31: Wrong include format for external header FairSystemInfo.h [wrong-format-external]
macro/o2sim.C:32: Wrong include format for project header SimSetup/SimSetup.h [wrong-format-local]
macro/o2sim.C:33: Wrong include format for project header Steer/O2RunSim.h [wrong-format-local]
macro/o2sim.C:34: Wrong include format for project header DetectorsBase/MaterialManager.h [wrong-format-local]
macro/o2sim.C:35: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
macro/o2sim.C:36: Wrong include format for project header CommonUtils/NameConf.h [wrong-format-local]
macro/o2sim.C:43: Wrong include format for external header migrateSimFiles.C [wrong-format-external]
```

#### `macro/runTPCRefit.C`

```text
macro/runTPCRefit.C:16: Wrong include format for external header TSystem.h [wrong-format-external]
macro/runTPCRefit.C:18: Wrong include format for external header TROOT.h [wrong-format-external]
macro/runTPCRefit.C:20: Incomplete absolute path GPUO2InterfaceRefit.h to GPU/GPUTracking/Interface/GPUO2InterfaceRefit.h [incomplete-absolute-path]
macro/runTPCRefit.C:32: Incomplete absolute path TPCFastTransformPOD.h to GPU/TPCFastTransformation/TPCFastTransformPOD.h [incomplete-absolute-path]
```

#### `macro/run_clus_emcal.C`

```text
macro/run_clus_emcal.C:2: Wrong include format for external header TStopwatch.h [wrong-format-external]
```

#### `macro/run_clus_tof.C`

```text
macro/run_clus_tof.C:18: Wrong include format for external header FairRunAna.h [wrong-format-external]
macro/run_clus_tof.C:19: Wrong include format for external header FairFileSource.h [wrong-format-external]
macro/run_clus_tof.C:20: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
macro/run_clus_tof.C:21: Wrong include format for external header FairParRootFileIo.h [wrong-format-external]
macro/run_clus_tof.C:22: Wrong include format for external header FairSystemInfo.h [wrong-format-external]
macro/run_clus_tof.C:23: Wrong include format for external header TFile.h [wrong-format-external]
macro/run_clus_tof.C:24: Wrong include format for external header TTree.h [wrong-format-external]
macro/run_clus_tof.C:25: Wrong include format for external header TBranch.h [wrong-format-external]
```

#### `macro/run_clus_tpc.C`

```text
macro/run_clus_tpc.C:4: Wrong include format for external header Rtypes.h [wrong-format-external]
macro/run_clus_tpc.C:5: Wrong include format for external header TString.h [wrong-format-external]
macro/run_clus_tpc.C:6: Wrong include format for external header TStopwatch.h [wrong-format-external]
macro/run_clus_tpc.C:7: Wrong include format for external header TGeoManager.h [wrong-format-external]
macro/run_clus_tpc.C:10: Wrong include format for external header FairRunAna.h [wrong-format-external]
macro/run_clus_tpc.C:11: Wrong include format for external header FairFileSource.h [wrong-format-external]
macro/run_clus_tpc.C:12: Wrong include format for external header FairSystemInfo.h [wrong-format-external]
macro/run_clus_tpc.C:13: Wrong include format for external header FairRuntimeDb.h [wrong-format-external]
macro/run_clus_tpc.C:14: Wrong include format for external header FairParRootFileIo.h [wrong-format-external]
```

### run

#### `run/O2HitMerger.cxx`

```text
run/O2HitMerger.cxx:21: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
run/O2HitMerger.cxx:22: Wrong include format for project header DetectorsBase/Stack.h [wrong-format-local]
run/O2HitMerger.cxx:23: Wrong include format for project header SimulationDataFormat/PrimaryChunk.h [wrong-format-local]
run/O2HitMerger.cxx:24: Wrong include format for project header DetectorsCommonDataFormats/DetID.h [wrong-format-local]
run/O2HitMerger.cxx:25: Wrong include format for project header DetectorsCommonDataFormats/DetectorNameConf.h [wrong-format-local]
run/O2HitMerger.cxx:40: Wrong include format for external header FairSystemInfo.h [wrong-format-external]
run/O2HitMerger.cxx:43: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
run/O2HitMerger.cxx:44: Wrong include format for project header TPCSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:45: Wrong include format for project header ITSSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:46: Wrong include format for project header MFTSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:47: Wrong include format for project header EMCALSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:48: Wrong include format for project header TOFSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:49: Wrong include format for project header TRDSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:50: Wrong include format for project header FT0Simulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:51: Wrong include format for project header FV0Simulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:52: Wrong include format for project header FDDSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:53: Wrong include format for project header HMPIDSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:54: Wrong include format for project header PHOSSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:55: Wrong include format for project header CPVSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:56: Wrong include format for project header MCHSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:57: Wrong include format for project header MIDSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:58: Wrong include format for project header ZDCSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:59: Wrong include format for project header FOCALSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:60: Wrong include format for project header ExternalDetectors/ExternalDetector.h [wrong-format-local]
run/O2HitMerger.cxx:75: Wrong include format for project header TRKSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:76: Wrong include format for project header FT3Simulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:77: Wrong include format for project header FCTSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:78: Wrong include format for project header ITS3Simulation/DescriptorInnerBarrelITS3.h [wrong-format-local]
run/O2HitMerger.cxx:79: Wrong include format for project header IOTOFSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:80: Wrong include format for project header RICHSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:81: Wrong include format for project header ECalSimulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:82: Wrong include format for project header MI3Simulation/Detector.h [wrong-format-local]
run/O2HitMerger.cxx:83: Wrong include format for project header FD3Simulation/Detector.h [wrong-format-local]
```

#### `run/O2HitMerger.h`

```text
run/O2HitMerger.h:29: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
run/O2HitMerger.h:30: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
run/O2HitMerger.h:31: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
run/O2HitMerger.h:32: Wrong include format for project header SimulationDataFormat/MCTrack.h [wrong-format-local]
run/O2HitMerger.h:33: Wrong include format for project header SimulationDataFormat/PrimaryChunk.h [wrong-format-local]
run/O2HitMerger.h:34: Wrong include format for project header SimulationDataFormat/TrackReference.h [wrong-format-local]
```

#### `run/O2PrimaryServerDevice.cxx`

```text
run/O2PrimaryServerDevice.cxx:18: Wrong include format for project header Generators/GeneratorFactory.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:20: Wrong include format for project header DetectorsBase/Stack.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:21: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:22: Wrong include format for project header SimulationDataFormat/DigitizationContext.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:25: Wrong include format for project header SimulationDataFormat/PrimaryChunk.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:26: Wrong include format for project header Generators/GeneratorFromFile.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:27: Wrong include format for project header Generators/PrimaryGenerator.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:28: Wrong include format for project header Generators/Generator.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:29: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:30: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:31: Wrong include format for project header CommonUtils/RngHelper.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:32: Wrong include format for project header DetectorsBase/SimFieldUtils.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:33: Wrong include format for project header Field/MagneticField.h [wrong-format-local]
run/O2PrimaryServerDevice.cxx:45: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
```

#### `run/O2PrimaryServerDevice.h`

```text
run/O2PrimaryServerDevice.h:18: Wrong include format for project header DetectorsBase/Stack.h [wrong-format-local]
run/O2PrimaryServerDevice.h:19: Wrong include format for project header Generators/PrimaryGenerator.h [wrong-format-local]
run/O2PrimaryServerDevice.h:20: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
run/O2PrimaryServerDevice.h:21: Wrong include format for project header SimulationDataFormat/DigitizationContext.h [wrong-format-local]
run/O2PrimaryServerDevice.h:22: Wrong include format for project header SimulationDataFormat/MCEventHeader.h [wrong-format-local]
```

#### `run/O2PrimaryServerDeviceRunner.cxx`

```text
run/O2PrimaryServerDeviceRunner.cxx:16: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
```

#### `run/O2SimDevice.cxx`

```text
run/O2SimDevice.cxx:15: Explicit relative path ../macro/o2sim.C [explicit-relative-path]
run/O2SimDevice.cxx:15: Not a header suffix in ../macro/o2sim.C [suspicious-suffix]
run/O2SimDevice.cxx:15: Wrong include format for external header ../macro/o2sim.C [wrong-format-external]
run/O2SimDevice.cxx:16: Wrong include format for external header TVirtualMC.h [wrong-format-external]
run/O2SimDevice.cxx:20: Wrong include format for project header DetectorsBase/Stack.h [wrong-format-local]
run/O2SimDevice.cxx:21: Wrong include format for project header DetectorsBase/VMCSeederService.h [wrong-format-local]
run/O2SimDevice.cxx:22: Wrong include format for project header SimulationDataFormat/PrimaryChunk.h [wrong-format-local]
run/O2SimDevice.cxx:24: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
```

#### `run/O2SimDeviceRunner.cxx`

```text
run/O2SimDeviceRunner.cxx:16: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
run/O2SimDeviceRunner.cxx:17: Wrong include format for project header Steer/O2MCApplication.h [wrong-format-local]
run/O2SimDeviceRunner.cxx:36: Wrong include format for external header rapidjson/document.h [wrong-format-external]
run/O2SimDeviceRunner.cxx:37: Wrong include format for external header rapidjson/stringbuffer.h [wrong-format-external]
run/O2SimDeviceRunner.cxx:38: Wrong include format for external header rapidjson/filereadstream.h [wrong-format-external]
```

#### `run/PrimaryServerState.cxx`

```text
run/PrimaryServerState.cxx:13: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
```

#### `run/checkStack.cxx`

```text
run/checkStack.cxx:21: Wrong include format for external header TFile.h [wrong-format-external]
run/checkStack.cxx:22: Wrong include format for external header TTree.h [wrong-format-external]
```

#### `run/dpl_eventgen.cxx`

```text
run/dpl_eventgen.cxx:12: Explicit relative path ../Framework/Core/src/ArrowSupport.h [explicit-relative-path]
run/dpl_eventgen.cxx:14: Wrong include format for external header Monitoring/Monitoring.h [wrong-format-external]
run/dpl_eventgen.cxx:18: Wrong include format for project header Generators/GeneratorService.h [wrong-format-local]
run/dpl_eventgen.cxx:19: Wrong include format for project header Generators/Generator.h [wrong-format-local]
run/dpl_eventgen.cxx:20: Wrong include format for project header CommonUtils/ConfigurableParam.h [wrong-format-local]
run/dpl_eventgen.cxx:21: Wrong include format for project header CommonUtils/RngHelper.h [wrong-format-local]
run/dpl_eventgen.cxx:23: Wrong include format for project header DetectorsCommonDataFormats/DetectorNameConf.h [wrong-format-local]
run/dpl_eventgen.cxx:24: Wrong include format for project header DetectorsBase/Detector.h [wrong-format-local]
```

#### `run/g4DetermineUnknownPdgProperties.cxx`

```text
run/g4DetermineUnknownPdgProperties.cxx:17: Wrong include format for external header G4ParticleTable.hh [wrong-format-external]
run/g4DetermineUnknownPdgProperties.cxx:18: Wrong include format for external header G4IonTable.hh [wrong-format-external]
run/g4DetermineUnknownPdgProperties.cxx:20: Wrong include format for external header TGeant4.h [wrong-format-external]
run/g4DetermineUnknownPdgProperties.cxx:21: Wrong include format for external header TG4RunConfiguration.h [wrong-format-external]
run/g4DetermineUnknownPdgProperties.cxx:22: Wrong include format for external header TG4G3Units.h [wrong-format-external]
```

#### `run/o2aod_mc_to_hepmc.cxx`

```text
run/o2aod_mc_to_hepmc.cxx:14: Wrong include format for project header Framework/AnalysisHelpers.h [wrong-format-local]
run/o2aod_mc_to_hepmc.cxx:15: Wrong include format for project header Framework/AnalysisTask.h [wrong-format-local]
run/o2aod_mc_to_hepmc.cxx:16: Wrong include format for project header Generators/AODToHepMC.h [wrong-format-local]
run/o2aod_mc_to_hepmc.cxx:174: Wrong include format for project header Framework/runDataProcessing.h [wrong-format-local]
```

#### `run/o2sim.cxx`

```text
run/o2sim.cxx:12: Explicit relative path ../macro/o2sim.C [explicit-relative-path]
run/o2sim.cxx:12: Not a header suffix in ../macro/o2sim.C [suspicious-suffix]
run/o2sim.cxx:12: Wrong include format for external header ../macro/o2sim.C [wrong-format-external]
run/o2sim.cxx:13: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
```

#### `run/o2sim_evalmat.cxx`

```text
run/o2sim_evalmat.cxx:12: Explicit relative path ../macro/o2sim.C [explicit-relative-path]
run/o2sim_evalmat.cxx:12: Not a header suffix in ../macro/o2sim.C [suspicious-suffix]
run/o2sim_evalmat.cxx:12: Wrong include format for external header ../macro/o2sim.C [wrong-format-external]
run/o2sim_evalmat.cxx:13: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
run/o2sim_evalmat.cxx:14: Wrong include format for project header SimConfig/MatMapParams.h [wrong-format-local]
```

#### `run/o2sim_g4_particle_table.cxx`

```text
run/o2sim_g4_particle_table.cxx:19: Wrong include format for external header G4ParticleTable.hh [wrong-format-external]
run/o2sim_g4_particle_table.cxx:20: Wrong include format for external header G4ParticleDefinition.hh [wrong-format-external]
run/o2sim_g4_particle_table.cxx:21: Wrong include format for external header G4Version.hh [wrong-format-external]
run/o2sim_g4_particle_table.cxx:22: Wrong include format for external header CLHEP/Units/PhysicalConstants.h [wrong-format-external]
run/o2sim_g4_particle_table.cxx:24: Wrong include format for external header TGeant4.h [wrong-format-external]
run/o2sim_g4_particle_table.cxx:25: Wrong include format for external header TG4RunConfiguration.h [wrong-format-external]
```

#### `run/o2sim_hepmc_publisher.cxx`

```text
run/o2sim_hepmc_publisher.cxx:12: Explicit relative path ../Framework/Core/src/ArrowSupport.h [explicit-relative-path]
run/o2sim_hepmc_publisher.cxx:14: Wrong include format for external header Monitoring/Monitoring.h [wrong-format-external]
run/o2sim_hepmc_publisher.cxx:19: Wrong include format for external header HepMC3/GenEvent.h [wrong-format-external]
run/o2sim_hepmc_publisher.cxx:20: Wrong include format for external header HepMC3/GenParticle.h [wrong-format-external]
run/o2sim_hepmc_publisher.cxx:21: Wrong include format for external header HepMC3/GenVertex.h [wrong-format-external]
run/o2sim_hepmc_publisher.cxx:22: Wrong include format for external header HepMC3/ReaderAscii.h [wrong-format-external]
run/o2sim_hepmc_publisher.cxx:23: Wrong include format for external header HepMC3/ReaderAsciiHepMC2.h [wrong-format-external]
```

#### `run/o2sim_kine_publisher.cxx`

```text
run/o2sim_kine_publisher.cxx:12: Explicit relative path ../Framework/Core/src/ArrowSupport.h [explicit-relative-path]
run/o2sim_kine_publisher.cxx:14: Wrong include format for external header Monitoring/Monitoring.h [wrong-format-external]
```

#### `run/o2sim_mbudget.cxx`

```text
run/o2sim_mbudget.cxx:12: Explicit relative path ../macro/o2sim.C [explicit-relative-path]
run/o2sim_mbudget.cxx:12: Not a header suffix in ../macro/o2sim.C [suspicious-suffix]
run/o2sim_mbudget.cxx:12: Wrong include format for external header ../macro/o2sim.C [wrong-format-external]
run/o2sim_mbudget.cxx:13: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
```

#### `run/o2sim_mctracks_proxy.cxx`

```text
run/o2sim_mctracks_proxy.cxx:14: Explicit relative path ../Framework/Core/src/ArrowSupport.h [explicit-relative-path]
run/o2sim_mctracks_proxy.cxx:27: Wrong include format for project header CommonUtils/FileSystemUtils.h [wrong-format-local]
```

#### `run/o2sim_mctracks_to_aod.cxx`

```text
run/o2sim_mctracks_to_aod.cxx:13: Explicit relative path ../Detectors/AOD/include/AODProducerWorkflow/AODMcProducerHelpers.h [explicit-relative-path]
run/o2sim_mctracks_to_aod.cxx:14: Wrong include format for project header Framework/AnalysisTask.h [wrong-format-local]
run/o2sim_mctracks_to_aod.cxx:15: Wrong include format for project header SimulationDataFormat/InteractionSampler.h [wrong-format-local]
run/o2sim_mctracks_to_aod.cxx:16: Wrong include format for project header Framework/runDataProcessing.h [wrong-format-local]
```

#### `run/o2sim_parallel.cxx`

```text
run/o2sim_parallel.cxx:26: Wrong include format for project header SimConfig/SimConfig.h [wrong-format-local]
run/o2sim_parallel.cxx:32: Wrong include format for external header TStopwatch.h [wrong-format-external]
run/o2sim_parallel.cxx:35: Wrong include format for external header TFile.h [wrong-format-external]
run/o2sim_parallel.cxx:36: Wrong include format for external header TTree.h [wrong-format-external]
run/o2sim_parallel.cxx:40: Incomplete absolute path O2Version.h to version/O2Version.h [incomplete-absolute-path]
run/o2sim_parallel.cxx:49: Wrong include format for project header CommonUtils/FileSystemUtils.h [wrong-format-local]
run/o2sim_parallel.cxx:50: Wrong include format for project header CCDB/BasicCCDBManager.h [wrong-format-local]
```
