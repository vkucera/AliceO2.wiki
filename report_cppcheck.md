# Report from Cppcheck

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `accessMoved`                         | 8 |
| `arrayIndexOutOfBounds`               | 2 |
| `assertWithSideEffect`                | 1 |
| `bufferAccessOutOfBounds`             | 6 |
| `clarifyStatement`                    | 2 |
| `compareBoolExpressionWithInt`        | 1 |
| `comparePointers`                     | 4 |
| `constStatement`                      | 4 |
| `containerOutOfBounds`                | 39 |
| `ctunullpointer`                      | 2 |
| `dangerousTypeCast`                   | 309 |
| `danglingLifetime`                    | 2 |
| `danglingTempReference`               | 3 |
| `derefInvalidIteratorRedundantCheck`  | 3 |
| `doubleFree`                          | 1 |
| `duplInheritedMember`                 | 90 |
| `funcArgOrderDifferent`               | 1 |
| `identicalConditionAfterEarlyExit`    | 5 |
| `identicalInnerCondition`             | 8 |
| `ignoredReturnValue`                  | 3 |
| `incorrectCharBooleanError`           | 1 |
| `incorrectLogicOperator`              | 2 |
| `incorrectStringBooleanError`         | 1 |
| `internalAstError`                    | 10 |
| `invalidContainer`                    | 2 |
| `invalidPrintfArgType_float`          | 1 |
| `invalidPrintfArgType_sint`           | 22 |
| `invalidPrintfArgType_uint`           | 10 |
| `invalidscanf`                        | 2 |
| `leakReturnValNotUsed`                | 5 |
| `legacyUninitvar`                     | 10 |
| `memleak`                             | 1 |
| `memleakOnRealloc`                    | 3 |
| `memsetZeroBytes`                     | 1 |
| `mismatchAllocDealloc`                | 1 |
| `missingReturn`                       | 1 |
| `negativeContainerIndex`              | 1 |
| `negativeIndex`                       | 2 |
| `noCopyConstructor`                   | 10 |
| `noOperatorEq`                        | 10 |
| `nullPointer`                         | 9 |
| `nullPointerArithmeticOutOfMemory`    | 1 |
| `nullPointerArithmeticRedundantCheck` | 2 |
| `nullPointerDefaultArg`               | 1 |
| `nullPointerOutOfMemory`              | 71 |
| `nullPointerOutOfResources`           | 39 |
| `nullPointerRedundantCheck`           | 49 |
| `operatorEqVarError`                  | 56 |
| `overlappingStrcmp`                   | 2 |
| `pointerSize`                         | 1 |
| `preprocessorErrorDirective`          | 2 |
| `resourceLeak`                        | 1 |
| `sameIteratorExpression`              | 1 |
| `throwInEntryPoint`                   | 15 |
| `throwInNoexceptFunction`             | 5 |
| `uninitMemberVar`                     | 1113 |
| `uninitMemberVarPrivate`              | 2 |
| `uninitvar`                           | 34 |
| `unknownEvaluationOrder`              | 4 |
| `uselessAssignmentPtrArg`             | 3 |
| `wrongPrintfScanfArgNum`              | 5 |
| `zerodivcond`                         | 2 |
| total                                 | 2008 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`Algorithm`](#algorithm)                   | 3 | 1.2 |
| [`CCDB`](#ccdb)                             | 23 | 3.95 |
| [`Common`](#common)                         | 36 | 1.6 |
| [`DataFormats`](#dataformats)               | 175 | 3.44 |
| [`Detectors`](#detectors)                   | 1214 | 2.1 |
| [`EventVisualisation`](#eventvisualisation) | 30 | 4 |
| [`Framework`](#framework)                   | 263 | 2.54 |
| [`GPU`](#gpu)                               | 214 | 2.54 |
| [`Generators`](#generators)                 | 2 | 0.288 |
| [`Steer`](#steer)                           | 4 | 0.529 |
| [`Utilities`](#utilities)                   | 33 | 1.47 |
| [`macro`](#macro)                           | 6 | 1.41 |
| [`run`](#run)                               | 5 | 1.34 |
| total                                       | 2008 | 2.23 |

## Issues

### Algorithm

#### `Algorithm/include/Algorithm/RangeTokenizer.h`

```text
Algorithm/include/Algorithm/RangeTokenizer.h:73:42: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
```

#### `Algorithm/include/Algorithm/TableView.h`

```text
Algorithm/include/Algorithm/TableView.h:273:16: warning: The class 'outerIterator' defines member function with name 'operator++' also defined in its parent class 'iterator'. [duplInheritedMember]
Algorithm/include/Algorithm/TableView.h:122:49: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

### CCDB

#### `CCDB/include/CCDB/CcdbApi.h`

```text
CCDB/include/CCDB/CcdbApi.h:368:5: warning: Member variable 'RequestContext::timestamp' is not initialized in the constructor. [uninitMemberVar]
CCDB/include/CCDB/CcdbApi.h:368:5: warning: Member variable 'RequestContext::considerSnapshot' is not initialized in the constructor. [uninitMemberVar]
```

#### `CCDB/src/CCDBDownloader.cxx`

```text
CCDB/src/CCDBDownloader.cxx:338:3: warning: If memory allocation fails, then there is a possible null pointer dereference: context [nullPointerOutOfMemory]
CCDB/src/CCDBDownloader.cxx:339:3: warning: If memory allocation fails, then there is a possible null pointer dereference: context [nullPointerOutOfMemory]
CCDB/src/CCDBDownloader.cxx:340:3: warning: If memory allocation fails, then there is a possible null pointer dereference: context [nullPointerOutOfMemory]
CCDB/src/CCDBDownloader.cxx:342:45: warning: If memory allocation fails, then there is a possible null pointer dereference: context [nullPointerOutOfMemory]
CCDB/src/CCDBDownloader.cxx:343:29: warning: If memory allocation fails, then there is a possible null pointer dereference: context [nullPointerOutOfMemory]
CCDB/src/CCDBDownloader.cxx:344:3: warning: If memory allocation fails, then there is a possible null pointer dereference: context [nullPointerOutOfMemory]
```

#### `CCDB/src/CcdbApi.cxx`

```text
CCDB/src/CcdbApi.cxx:2152:5: warning: Class 'CCDBSemaphore' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
CCDB/src/CcdbApi.cxx:2152:5: warning: Class 'CCDBSemaphore' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `CCDB/test/testBasicCCDBManager.cxx`

```text
CCDB/test/testBasicCCDBManager.cxx:87:41: warning: Either the condition 'objA' is redundant or there is possible null pointer dereference: objA. [nullPointerRedundantCheck]
CCDB/test/testBasicCCDBManager.cxx:97:57: warning: Either the condition 'objA' is redundant or there is possible null pointer dereference: objA. [nullPointerRedundantCheck]
CCDB/test/testBasicCCDBManager.cxx:107:62: warning: Either the condition 'objA' is redundant or there is possible null pointer dereference: objA. [nullPointerRedundantCheck]
CCDB/test/testBasicCCDBManager.cxx:113:88: warning: Either the condition 'objA' is redundant or there is possible null pointer dereference: objA. [nullPointerRedundantCheck]
CCDB/test/testBasicCCDBManager.cxx:119:88: warning: Either the condition 'objA' is redundant or there is possible null pointer dereference: objA. [nullPointerRedundantCheck]
CCDB/test/testBasicCCDBManager.cxx:123:73: warning: Either the condition 'objA' is redundant or there is possible null pointer dereference: objA. [nullPointerRedundantCheck]
CCDB/test/testBasicCCDBManager.cxx:127:80: warning: Either the condition 'objB' is redundant or there is possible null pointer dereference: objB. [nullPointerRedundantCheck]
CCDB/test/testBasicCCDBManager.cxx:133:66: warning: Either the condition 'objB' is redundant or there is possible null pointer dereference: objB. [nullPointerRedundantCheck]
CCDB/test/testBasicCCDBManager.cxx:153:60: warning: Either the condition 'objA' is redundant or there is possible null pointer dereference: objA. [nullPointerRedundantCheck]
CCDB/test/testBasicCCDBManager.cxx:157:65: warning: Either the condition 'objA' is redundant or there is possible null pointer dereference: objA. [nullPointerRedundantCheck]
```

#### `CCDB/test/testCcdbApi.cxx`

```text
CCDB/test/testCcdbApi.cxx:582:16: error: inconclusive: Out of bounds access in 'contexts.at(i)', if 'contexts' size is 1 and 'i' is 4 [containerOutOfBounds]
CCDB/test/testCcdbApi.cxx:583:16: error: inconclusive: Out of bounds access in 'contexts.at(i)', if 'contexts' size is 1 and 'i' is 4 [containerOutOfBounds]
CCDB/test/testCcdbApi.cxx:584:16: error: inconclusive: Out of bounds access in 'contexts.at(i)', if 'contexts' size is 1 and 'i' is 4 [containerOutOfBounds]
```

### Common

#### `Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h`

```text
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:39:3: warning: Member variable 'FwdTrackCovI::sxx' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:39:3: warning: Member variable 'FwdTrackCovI::syy' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:39:3: warning: Member variable 'FwdTrackCovI::sxy' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:39:3: warning: Member variable 'FwdTrackCovI::szz' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:60:3: warning: Member variable 'FwdTrackDeriv::dxdz' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:60:3: warning: Member variable 'FwdTrackDeriv::dydz' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:60:3: warning: Member variable 'FwdTrackDeriv::d2xdz2' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:60:3: warning: Member variable 'FwdTrackDeriv::d2ydz2' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:104:3: warning: Member variable 'FwdDCAFitterN::mNIters' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:104:3: warning: Member variable 'FwdDCAFitterN::mTrPropDone' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:105:3: warning: Member variable 'FwdDCAFitterN::mNIters' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:105:3: warning: Member variable 'FwdDCAFitterN::mTrPropDone' is not initialized in the constructor. [uninitMemberVar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:841:22: warning: Uninitialized variable: finalZ [uninitvar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:986:9: warning: Uninitialized variable: posX [uninitvar]
Common/DCAFitter/include/DCAFitter/FwdDCAFitterN.h:994:9: warning: Uninitialized variable: posY [uninitvar]
```

#### `Common/Field/src/MagneticWrapperChebyshev.cxx`

```text
Common/Field/src/MagneticWrapperChebyshev.cxx:1398:11: warning: If resource allocation fails, then there is a possible null pointer dereference: stream [nullPointerOutOfResources]
Common/Field/src/MagneticWrapperChebyshev.cxx:1399:11: warning: If resource allocation fails, then there is a possible null pointer dereference: stream [nullPointerOutOfResources]
```

#### `Common/MathUtils/include/MathUtils/Chebyshev3D.h`

```text
Common/MathUtils/include/MathUtils/Chebyshev3D.h:174:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Common/MathUtils/include/MathUtils/Chebyshev3D.h:179:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Common/MathUtils/include/MathUtils/Chebyshev3D.h:184:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Common/MathUtils/include/MathUtils/Chebyshev3D.h:189:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Common/Utils/include/CommonUtils/RootSerializableKeyValueStore.h`

```text
Common/Utils/include/CommonUtils/RootSerializableKeyValueStore.h:46:7: error: Non-local variable 'bufferptr' will use pointer to local variable 'buffer'. [danglingLifetime]
Common/Utils/include/CommonUtils/RootSerializableKeyValueStore.h:47:14: warning: Return value of function buffer.release() is not used. [ignoredReturnValue]
Common/Utils/include/CommonUtils/RootSerializableKeyValueStore.h:68:7: error: Mismatching allocation and deallocation: SerializedInfo::bufferptr [mismatchAllocDealloc]
Common/Utils/include/CommonUtils/RootSerializableKeyValueStore.h:253:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Common/Utils/src/ConfigurableParamHelper.cxx`

```text
Common/Utils/src/ConfigurableParamHelper.cxx:190:13: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Common/Utils/src/ConfigurableParamHelper.cxx:410:30: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Common/Utils/src/ConfigurableParamHelper.cxx:411:36: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Common/Utils/src/ConfigurableParamHelper.cxx:455:30: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Common/Utils/src/ConfigurableParamHelper.cxx:456:36: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Common/Utils/src/ConfigurableParamHelper.cxx:141:47: warning: The expression 'strcmp(tname,"std::string") != 0' is suspicious. It overlaps 'strcmp(tname,"string") == 0'. [overlappingStrcmp]
Common/Utils/src/ConfigurableParamHelper.cxx:282:45: warning: The expression 'strcmp(tname,"std::string") != 0' is suspicious. It overlaps 'strcmp(tname,"string") == 0'. [overlappingStrcmp]
```

#### `Common/Utils/src/FileFetcher.cxx`

```text
Common/Utils/src/FileFetcher.cxx:107:17: warning: Either the condition 'line.empty()' is redundant or expression 'line[0]' causes access out of bounds. [containerOutOfBounds]
```

#### `Common/Utils/src/TreeMergerTool.cxx`

```text
Common/Utils/src/TreeMergerTool.cxx:199:20: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Common/Utils/test/testMemFileHelper.cxx`

```text
Common/Utils/test/testMemFileHelper.cxx:34:39: warning: If resource allocation fails, then there is a possible null pointer dereference: fp [nullPointerOutOfResources]
Common/Utils/test/testMemFileHelper.cxx:35:10: warning: If resource allocation fails, then there is a possible null pointer dereference: fp [nullPointerOutOfResources]
```

### DataFormats

#### `DataFormats/Calibration/include/DataFormatsCalibration/MeanVertexObject.h`

```text
DataFormats/Calibration/include/DataFormatsCalibration/MeanVertexObject.h:93:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `DataFormats/Detectors/CPV/include/DataFormatsCPV/CalibParams.h`

```text
DataFormats/Detectors/CPV/include/DataFormatsCPV/CalibParams.h:38:3: warning: Member variable 'CalibParams::mGainCalib' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/CPV/include/DataFormatsCPV/Pedestals.h`

```text
DataFormats/Detectors/CPV/include/DataFormatsCPV/Pedestals.h:38:3: warning: Member variable 'Pedestals::mPedestals' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CPV/include/DataFormatsCPV/Pedestals.h:38:3: warning: Member variable 'Pedestals::mPedSigmas' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/CTP/include/DataFormatsCTP/Configuration.h`

```text
DataFormats/Detectors/CTP/include/DataFormatsCTP/Configuration.h:84:3: warning: Member variable 'CTPDetector::HBaccepted' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h`

```text
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:40:3: warning: Member variable 'CTPScalerRaw::classIndex' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:40:3: warning: Member variable 'CTPScalerRaw::lmBefore' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:40:3: warning: Member variable 'CTPScalerRaw::lmAfter' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:40:3: warning: Member variable 'CTPScalerRaw::l0Before' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:40:3: warning: Member variable 'CTPScalerRaw::l0After' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:40:3: warning: Member variable 'CTPScalerRaw::l1Before' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:40:3: warning: Member variable 'CTPScalerRaw::l1After' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:53:3: warning: Member variable 'CTPScalerO2::classIndex' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:53:3: warning: Member variable 'CTPScalerO2::lmBefore' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:53:3: warning: Member variable 'CTPScalerO2::lmAfter' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:53:3: warning: Member variable 'CTPScalerO2::l0Before' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:53:3: warning: Member variable 'CTPScalerO2::l0After' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:53:3: warning: Member variable 'CTPScalerO2::l1Before' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:53:3: warning: Member variable 'CTPScalerO2::l1After' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:67:3: warning: Member variable 'CTPScalerRecordRaw::epochTime' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/CTP/include/DataFormatsCTP/Scalers.h:77:3: warning: Member variable 'CTPScalerRecordO2::epochTime' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetMatrixCache.h`

```text
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetMatrixCache.h:143:16: warning: The class 'DetMatrixCacheIndirect' defines member function with name 'getMatrixT2L' also defined in its parent class 'DetMatrixCache'. [duplInheritedMember]
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetMatrixCache.h:144:16: warning: The class 'DetMatrixCacheIndirect' defines member function with name 'getMatrixT2G' also defined in its parent class 'DetMatrixCache'. [duplInheritedMember]
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetMatrixCache.h:145:16: warning: The class 'DetMatrixCacheIndirect' defines member function with name 'getMatrixL2G' also defined in its parent class 'DetMatrixCache'. [duplInheritedMember]
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetMatrixCache.h:146:16: warning: The class 'DetMatrixCacheIndirect' defines member function with name 'getMatrixT2GRot' also defined in its parent class 'DetMatrixCache'. [duplInheritedMember]
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetMatrixCache.h:148:8: warning: The class 'DetMatrixCacheIndirect' defines member function with name 'isBuilt' also defined in its parent class 'DetMatrixCache'. [duplInheritedMember]
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/DetMatrixCache.h:149:7: warning: The class 'DetMatrixCacheIndirect' defines member function with name 'getSize' also defined in its parent class 'DetMatrixCache'. [duplInheritedMember]
```

#### `DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/EncodedBlocks.h`

```text
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/EncodedBlocks.h:1158:19: warning: Either the condition 'buffer' is redundant or there is possible null pointer dereference: buffer. [nullPointerRedundantCheck]
DataFormats/Detectors/Common/include/DetectorsCommonDataFormats/EncodedBlocks.h:1158:19: warning: Null pointer dereference: buffer [ctunullpointer]
```

#### `DataFormats/Detectors/Common/test/testCTFEntropyCoder.cxx`

```text
DataFormats/Detectors/Common/test/testCTFEntropyCoder.cxx:252:7: error: Unhandled exception thrown in function declared not to throw exceptions. [throwInNoexceptFunction]
DataFormats/Detectors/Common/test/testCTFEntropyCoder.cxx:272:7: error: Unhandled exception thrown in function declared not to throw exceptions. [throwInNoexceptFunction]
DataFormats/Detectors/Common/test/testCTFEntropyCoder.cxx:94:7: error: Unhandled exception thrown in function declared not to throw exceptions. [throwInNoexceptFunction]
```

#### `DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/EMCALChannelData.h`

```text
DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/EMCALChannelData.h:34:3: warning: Member variable 'EMCALChannelData::mEMCALCellID' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/EMCALChannelData.h:34:3: warning: Member variable 'EMCALChannelData::mTimestamp' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/EMCALChannelData.h:34:3: warning: Member variable 'EMCALChannelData::mFlags' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/ErrorTypeFEE.h`

```text
DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/ErrorTypeFEE.h:66:3: warning: Member variable 'ErrorTypeFEE::mSubspecification' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/EMCAL/include/DataFormatsEMCAL/ErrorTypeFEE.h:66:3: warning: Member variable 'ErrorTypeFEE::mHardwareAddress' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/FIT/FDD/include/DataFormatsFDD/Digit.h`

```text
DataFormats/Detectors/FIT/FDD/include/DataFormatsFDD/Digit.h:94:3: warning: Member variable 'TriggersExt::mTriggerWords' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/FT0CalibrationInfoObject.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/FT0CalibrationInfoObject.h:25:3: warning: Member variable 'FT0CalibrationInfoObject::mChannelIndex' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/FT0CalibrationInfoObject.h:25:3: warning: Member variable 'FT0CalibrationInfoObject::mTime' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/FT0CalibrationInfoObject.h:25:3: warning: Member variable 'FT0CalibrationInfoObject::mAmp' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/FT0CalibrationInfoObject.h:25:3: warning: Member variable 'FT0CalibrationInfoObject::mTimeStamp' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/GlobalOffsetsInfoObject.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/GlobalOffsetsInfoObject.h:25:3: warning: Member variable 'GlobalOffsetsInfoObject::mT0AC' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/GlobalOffsetsInfoObject.h:25:3: warning: Member variable 'GlobalOffsetsInfoObject::mTimeStamp' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RecoCalibInfoObject.h`

```text
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RecoCalibInfoObject.h:25:3: warning: Member variable 'RecoCalibInfoObject::mT0A' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RecoCalibInfoObject.h:25:3: warning: Member variable 'RecoCalibInfoObject::mT0C' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/FIT/FT0/include/DataFormatsFT0/RecoCalibInfoObject.h:25:3: warning: Member variable 'RecoCalibInfoObject::mT0AC' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/FV0CalibrationInfoObject.h`

```text
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/FV0CalibrationInfoObject.h:25:3: warning: Member variable 'FV0CalibrationInfoObject::mChannelIndex' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/FV0CalibrationInfoObject.h:25:3: warning: Member variable 'FV0CalibrationInfoObject::mTime' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/FV0CalibrationInfoObject.h:25:3: warning: Member variable 'FV0CalibrationInfoObject::mCharge' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/FV0CalibrationInfoObject.h:25:3: warning: Member variable 'FV0CalibrationInfoObject::mTimeStamp' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/Hit.h`

```text
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/Hit.h:33:3: warning: Member variable 'Hit::mEnergyStart' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/FIT/FV0/include/DataFormatsFV0/Hit.h:33:3: warning: Member variable 'Hit::mParticlePdg' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/HMPID/src/Cluster.cxx`

```text
DataFormats/Detectors/HMPID/src/Cluster.cxx:249:17: warning: Uninitialized variable: i [uninitvar]
```

#### `DataFormats/Detectors/ITSMFT/common/include/DataFormatsITSMFT/CompCluster.h`

```text
DataFormats/Detectors/ITSMFT/common/include/DataFormatsITSMFT/CompCluster.h:119:8: warning: The class 'CompClusterExt' defines member function with name 'print' also defined in its parent class 'CompCluster'. [duplInheritedMember]
DataFormats/Detectors/ITSMFT/common/include/DataFormatsITSMFT/CompCluster.h:120:15: warning: The class 'CompClusterExt' defines member function with name 'asString' also defined in its parent class 'CompCluster'. [duplInheritedMember]
```

#### `DataFormats/Detectors/ITSMFT/common/src/ClusterTopology.cxx`

```text
DataFormats/Detectors/ITSMFT/common/src/ClusterTopology.cxx:66:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/Digit.h`

```text
DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/Digit.h:33:3: warning: Member variable 'Digit::mTFtime' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/Digit.h:33:3: warning: Member variable 'Digit::mNofSamples' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/Digit.h:33:3: warning: Member variable 'Digit::mIsSaturated' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/Digit.h:33:3: warning: Member variable 'Digit::mDetID' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/Digit.h:33:3: warning: Member variable 'Digit::mPadID' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/MUON/MCH/include/DataFormatsMCH/Digit.h:33:3: warning: Member variable 'Digit::mADC' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/MUON/MCH/src/convert-bad-channels.cxx`

```text
DataFormats/Detectors/MUON/MCH/src/convert-bad-channels.cxx:85:10: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `DataFormats/Detectors/MUON/MID/include/DataFormatsMID/MCClusterLabel.h`

```text
DataFormats/Detectors/MUON/MID/include/DataFormatsMID/MCClusterLabel.h:33:3: warning: Member variable 'MCClusterLabel::mFiredCathodes' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/PHOS/include/DataFormatsPHOS/CalibParams.h`

```text
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/CalibParams.h:37:3: warning: Member variable 'CalibParams::mGainCalib' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/CalibParams.h:37:3: warning: Member variable 'CalibParams::mHGLGRatio' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/CalibParams.h:37:3: warning: Member variable 'CalibParams::mHGTimeCalib' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/CalibParams.h:37:3: warning: Member variable 'CalibParams::mLGTimeCalib' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/PHOS/include/DataFormatsPHOS/Pedestals.h`

```text
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/Pedestals.h:47:3: warning: Member variable 'Pedestals::mHGPedestals' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/Pedestals.h:47:3: warning: Member variable 'Pedestals::mLGPedestals' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/Pedestals.h:47:3: warning: Member variable 'Pedestals::mHGRMS' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/Pedestals.h:47:3: warning: Member variable 'Pedestals::mLGRMS' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/PHOS/include/DataFormatsPHOS/TriggerMap.h`

```text
DataFormats/Detectors/PHOS/include/DataFormatsPHOS/TriggerMap.h:38:3: warning: Member variable 'TriggerMap::mVersion' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOF.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOF.h:28:3: warning: Member variable 'CalibInfoTOF::mTOFChIndex' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOF.h:28:3: warning: Member variable 'CalibInfoTOF::mTimestamp' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOF.h:28:3: warning: Member variable 'CalibInfoTOF::mDeltaTimePi' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOF.h:28:3: warning: Member variable 'CalibInfoTOF::mTot' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOF.h:28:3: warning: Member variable 'CalibInfoTOF::mFlags' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOF.h:28:3: warning: Member variable 'CalibInfoTOF::mMask' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOFshort.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOFshort.h:28:3: warning: Member variable 'CalibInfoTOFshort::mTimestamp' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOFshort.h:28:3: warning: Member variable 'CalibInfoTOFshort::mDeltaTimePi' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOFshort.h:28:3: warning: Member variable 'CalibInfoTOFshort::mTot' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOFshort.h:28:3: warning: Member variable 'CalibInfoTOFshort::mFlags' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/CalibInfoTOFshort.h:28:3: warning: Member variable 'CalibInfoTOFshort::mMask' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/TOF/include/DataFormatsTOF/Cluster.h`

```text
DataFormats/Detectors/TOF/include/DataFormatsTOF/Cluster.h:55:3: warning: Member variable 'Cluster::mTimeRaw' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/Cluster.h:55:3: warning: Member variable 'Cluster::mTime' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/Cluster.h:55:3: warning: Member variable 'Cluster::mTot' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/Cluster.h:55:3: warning: Member variable 'Cluster::mL0L1Latency' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/Cluster.h:55:3: warning: Member variable 'Cluster::mDeltaBC' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TOF/include/DataFormatsTOF/Cluster.h:55:3: warning: Member variable 'Cluster::mEntryInTree' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/TOF/src/Cluster.cxx`

```text
DataFormats/Detectors/TOF/src/Cluster.cxx:72:9: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:52:3: warning: Member variable 'CalibdEdxCorrection::mParams' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:52:3: warning: Member variable 'CalibdEdxCorrection::mChi2' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:52:3: warning: Member variable 'CalibdEdxCorrection::mEntries' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:46:3: warning: Member variable 'CalibdEdxCorrection::mParams' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:46:3: warning: Member variable 'CalibdEdxCorrection::mChi2' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:46:3: warning: Member variable 'CalibdEdxCorrection::mEntries' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:50:3: warning: Member variable 'CalibdEdxCorrection::mParams' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:50:3: warning: Member variable 'CalibdEdxCorrection::mChi2' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TPC/include/DataFormatsTPC/CalibdEdxCorrection.h:50:3: warning: Member variable 'CalibdEdxCorrection::mEntries' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/IDC.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/IDC.h:92:30: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
DataFormats/Detectors/TPC/include/DataFormatsTPC/IDC.h:101:22: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `DataFormats/Detectors/TPC/include/DataFormatsTPC/ZeroSuppressionLinkBased.h`

```text
DataFormats/Detectors/TPC/include/DataFormatsTPC/ZeroSuppressionLinkBased.h:226:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
DataFormats/Detectors/TPC/include/DataFormatsTPC/ZeroSuppressionLinkBased.h:226:25: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/CompressedDigit.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/CompressedDigit.h:34:3: warning: Member variable 'CompressedDigit::mHeader' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/CompressedDigit.h:34:3: warning: Member variable 'CompressedDigit::mADC' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mDet' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mAdcSum' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mAdcRms' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mAdcMaxA' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mAdcMaxB' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mAdcSumEoverT' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mAdcIntegral' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mAdcSumTruncated' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mRow' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mCol' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mDeltaRow' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mDeltaCol' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mDeltaTime' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mClusterSize' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mTimeMaxA' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mTimeMaxB' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrCluster.h:30:3: warning: Member variable 'KrCluster::mTimeRms' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/KrClusterTriggerRecord.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/KrClusterTriggerRecord.h:33:3: warning: Member variable 'KrClusterTriggerRecord::mNClusters' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/TRD/include/DataFormatsTRD/LinkRecord.h`

```text
DataFormats/Detectors/TRD/include/DataFormatsTRD/LinkRecord.h:35:3: warning: Member variable 'LinkRecord::mLinkId' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/Upgrades/ALICE3/FD3/include/DataFormatsFD3/Hit.h`

```text
DataFormats/Detectors/Upgrades/ALICE3/FD3/include/DataFormatsFD3/Hit.h:33:3: warning: Member variable 'Hit::mEnergyStart' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/Upgrades/ALICE3/FD3/include/DataFormatsFD3/Hit.h:33:3: warning: Member variable 'Hit::mParticlePdg' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Detectors/ZDC/include/DataFormatsZDC/RecEventAux.h`

```text
DataFormats/Detectors/ZDC/include/DataFormatsZDC/RecEventAux.h:48:3: warning: Member variable 'RecEventAux::flags' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/ZDC/include/DataFormatsZDC/RecEventAux.h:48:3: warning: Member variable 'RecEventAux::pattern' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/ZDC/include/DataFormatsZDC/RecEventAux.h:48:3: warning: Member variable 'RecEventAux::err' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/ZDC/include/DataFormatsZDC/RecEventAux.h:48:3: warning: Member variable 'RecEventAux::tdcVal' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Detectors/ZDC/include/DataFormatsZDC/RecEventAux.h:48:3: warning: Member variable 'RecEventAux::tdcAmp' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Headers/include/Headers/DataHeader.h`

```text
DataFormats/Headers/include/Headers/DataHeader.h:630:29: warning: The struct 'DataHeader' defines member variable with name 'sVersion' also defined in its parent struct 'BaseHeader'. [duplInheritedMember]
DataFormats/Headers/include/Headers/DataHeader.h:631:43: warning: The struct 'DataHeader' defines member variable with name 'sHeaderType' also defined in its parent struct 'BaseHeader'. [duplInheritedMember]
DataFormats/Headers/include/Headers/DataHeader.h:632:52: warning: The struct 'DataHeader' defines member variable with name 'sSerializationMethod' also defined in its parent struct 'BaseHeader'. [duplInheritedMember]
```

#### `DataFormats/Headers/include/Headers/NameHeader.h`

```text
DataFormats/Headers/include/Headers/NameHeader.h:65:9: error: Array 'name[2147483648]' accessed at index -1, which is out of bounds. [negativeIndex]
DataFormats/Headers/include/Headers/NameHeader.h:51:5: warning: memset() called to fill 0 bytes. [memsetZeroBytes]
```

#### `DataFormats/Headers/include/Headers/TimeStamp.h`

```text
DataFormats/Headers/include/Headers/TimeStamp.h:122:3: warning: Member variable 'TimeStamp::mTimeStamp64' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Headers/include/Headers/TimeStamp.h:122:3: warning: Member variable 'TimeStamp::mUnit' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Headers/include/Headers/TimeStamp.h:122:3: warning: Member variable 'TimeStamp::mBCNumber' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Headers/include/Headers/TimeStamp.h:122:3: warning: Member variable 'TimeStamp::mSubTicks' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Headers/include/Headers/TimeStamp.h:122:3: warning: Member variable 'TimeStamp::mPeriod' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Headers/include/Headers/TimeStamp.h:122:3: warning: Member variable 'TimeStamp::mTicks' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Headers/include/Headers/TimeStamp.h:123:3: warning: Member variable 'TimeStamp::mBCNumber' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Headers/include/Headers/TimeStamp.h:123:3: warning: Member variable 'TimeStamp::mSubTicks' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Headers/include/Headers/TimeStamp.h:123:3: warning: Member variable 'TimeStamp::mPeriod' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Headers/include/Headers/TimeStamp.h:123:3: warning: Member variable 'TimeStamp::mTicks' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/MemoryResources/test/test_observer_ptr.cxx`

```text
DataFormats/MemoryResources/test/test_observer_ptr.cxx:120:22: error: Comparing pointers that point to different objects [comparePointers]
DataFormats/MemoryResources/test/test_observer_ptr.cxx:121:22: error: Comparing pointers that point to different objects [comparePointers]
DataFormats/MemoryResources/test/test_observer_ptr.cxx:122:22: error: Comparing pointers that point to different objects [comparePointers]
DataFormats/MemoryResources/test/test_observer_ptr.cxx:123:22: error: Comparing pointers that point to different objects [comparePointers]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mIdxHMPClus' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mMipX' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mMipY' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mTrkX' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mTrkY' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mTrkTheta' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mTrkPhi' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mCkovAngle' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mIdxPhotClus' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mHMPqn' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoHMP.h:37:3: warning: Member variable 'MatchInfoHMP::mHmpMom' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoTOF.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoTOF.h:32:3: warning: Member variable 'MatchInfoTOF::mIdLocal' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoTOF.h:32:3: warning: Member variable 'MatchInfoTOF::mChi2' is not initialized in the constructor. [uninitMemberVar]
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoTOF.h:32:3: warning: Member variable 'MatchInfoTOF::mIdxTOFCl' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoTOFReco.h`

```text
DataFormats/Reconstruction/include/ReconstructionDataFormats/MatchInfoTOFReco.h:40:3: warning: Member variable 'MatchInfoTOFReco::mTrackType' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/TimeFrame/include/TimeFrame/TimeFrame.h`

```text
DataFormats/TimeFrame/include/TimeFrame/TimeFrame.h:40:3: warning: Member variable 'TimeFrame::mEpnId' is not initialized in the constructor. [uninitMemberVar]
DataFormats/TimeFrame/include/TimeFrame/TimeFrame.h:44:3: warning: Member variable 'TimeFrame::mEpnId' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/common/include/CommonDataFormat/InteractionRecord.h`

```text
DataFormats/common/include/CommonDataFormat/InteractionRecord.h:309:8: warning: The struct 'InteractionTimeRecord' defines member function with name 'setFromNS' also defined in its parent struct 'InteractionRecord'. [duplInheritedMember]
DataFormats/common/include/CommonDataFormat/InteractionRecord.h:315:8: warning: The struct 'InteractionTimeRecord' defines member function with name 'clear' also defined in its parent struct 'InteractionRecord'. [duplInheritedMember]
DataFormats/common/include/CommonDataFormat/InteractionRecord.h:363:8: warning: The struct 'InteractionTimeRecord' defines member function with name 'print' also defined in its parent struct 'InteractionRecord'. [duplInheritedMember]
DataFormats/common/include/CommonDataFormat/InteractionRecord.h:364:15: warning: The struct 'InteractionTimeRecord' defines member function with name 'asString' also defined in its parent struct 'InteractionRecord'. [duplInheritedMember]
```

#### `DataFormats/simulation/include/SimulationDataFormat/BaseHits.h`

```text
DataFormats/simulation/include/SimulationDataFormat/BaseHits.h:55:3: warning: Member variable 'BasicXYZVHit::mDetectorID' is not initialized in the constructor. [uninitMemberVar]
```

#### `DataFormats/simulation/include/SimulationDataFormat/DigitizationContext.h`

```text
DataFormats/simulation/include/SimulationDataFormat/DigitizationContext.h:57:3: warning: Member variable 'DigitizationContext::mMuBC' is not initialized in the constructor. [uninitMemberVar]
```

### Detectors

#### `Detectors/AOD/include/AODProducerWorkflow/AODProducerWorkflowSpec.h`

```text
Detectors/AOD/include/AODProducerWorkflow/AODProducerWorkflowSpec.h:53:3: warning: Member variable 'BunchCrossings::mWindowSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/AOD/include/AODProducerWorkflow/AODProducerWorkflowSpec.h:218:3: warning: Member variable 'AODProducerWorkflowDPL::mZDCEnergyMap' is not initialized in the constructor. [uninitMemberVar]
Detectors/AOD/include/AODProducerWorkflow/AODProducerWorkflowSpec.h:218:3: warning: Member variable 'AODProducerWorkflowDPL::mZDCTDCMap' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/AOD/src/AODProducerWorkflowSpec.cxx`

```text
Detectors/AOD/src/AODProducerWorkflowSpec.cxx:1965:33: warning: Possible null pointer dereference: mcReader [nullPointer]
```

#### `Detectors/Align/include/Align/AlignableSensorTOF.h`

```text
Detectors/Align/include/Align/AlignableSensorTOF.h:35:3: warning: Member variable 'AlignableSensorTOF::mSector' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Align/include/Align/AlignmentTrack.h`

```text
Detectors/Align/include/Align/AlignmentTrack.h:71:44: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/Align/include/Align/Controller.h`

```text
Detectors/Align/include/Align/Controller.h:247:53: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/Align/src/AlignableDetector.cxx`

```text
Detectors/Align/src/AlignableDetector.cxx:144:5: warning: Either the condition '!vol' is redundant or there is possible null pointer dereference: vol. [nullPointerRedundantCheck]
Detectors/Align/src/AlignableDetector.cxx:198:8: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/Align/src/AlignableSensorITS.cxx`

```text
Detectors/Align/src/AlignableSensorITS.cxx:78:28: warning: Either the condition '!m' is redundant or there is possible null pointer dereference: m. [nullPointerRedundantCheck]
Detectors/Align/src/AlignableSensorITS.cxx:99:24: warning: Either the condition '!malgSens' is redundant or there is possible null pointer dereference: malgSens. [nullPointerRedundantCheck]
```

#### `Detectors/Align/src/Controller.cxx`

```text
Detectors/Align/src/Controller.cxx:1241:11: warning: If resource allocation fails, then there is a possible null pointer dereference: parFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1280:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1281:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1283:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1287:13: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1289:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1290:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1297:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1298:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1300:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1302:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1304:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:1307:11: warning: If resource allocation fails, then there is a possible null pointer dereference: strFl [nullPointerOutOfResources]
Detectors/Align/src/Controller.cxx:238:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/Align/src/Controller.cxx:475:8: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/Base/include/DetectorsBase/CTFCoderBase.h`

```text
Detectors/Base/include/DetectorsBase/CTFCoderBase.h:61:3: warning: Member variable 'CTFCoderBase::mOpType' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Base/include/DetectorsBase/MatLayerCylSet.h`

```text
Detectors/Base/include/DetectorsBase/MatLayerCylSet.h:55:3: warning: Member variable 'MatLayerCylSet::mLayerVoxelLU' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Base/test/buildMatBudLUT.C`

```text
Detectors/Base/test/buildMatBudLUT.C:137:38: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/Base/test/buildMatBudLUT.C:161:38: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVBadMapCalibDevice.h`

```text
Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVBadMapCalibDevice.h:37:12: warning: Member variable 'CPVBadMapCalibDevice::mMapDiff' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVGainCalibDevice.h`

```text
Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVGainCalibDevice.h:36:12: warning: Member variable 'CPVGainCalibDevice::mGainRatio' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVPedestalCalibDevice.h`

```text
Detectors/CPV/calib/CPVCalibWorkflow/include/CPVCalibWorkflow/CPVPedestalCalibDevice.h:37:12: warning: Member variable 'CPVPedestalCalibDevice::mPedDiff' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/CPV/reconstruction/include/CPVReconstruction/Clusterer.h`

```text
Detectors/CPV/reconstruction/include/CPVReconstruction/Clusterer.h:30:3: warning: Member variable 'Clusterer::mFirstDigitInEvent' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/reconstruction/include/CPVReconstruction/Clusterer.h:30:3: warning: Member variable 'Clusterer::mLastDigitInEvent' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/CPV/reconstruction/include/CPVReconstruction/RawDecoder.h`

```text
Detectors/CPV/reconstruction/include/CPVReconstruction/RawDecoder.h:28:3: warning: Member variable 'RawDecoderError::ccId' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/reconstruction/include/CPVReconstruction/RawDecoder.h:28:3: warning: Member variable 'RawDecoderError::dil' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/reconstruction/include/CPVReconstruction/RawDecoder.h:28:3: warning: Member variable 'RawDecoderError::gas' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/reconstruction/include/CPVReconstruction/RawDecoder.h:28:3: warning: Member variable 'RawDecoderError::pad' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/reconstruction/include/CPVReconstruction/RawDecoder.h:50:3: warning: Member variable 'BCRecord::bc' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/reconstruction/include/CPVReconstruction/RawDecoder.h:50:3: warning: Member variable 'BCRecord::firstDigit' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/reconstruction/include/CPVReconstruction/RawDecoder.h:50:3: warning: Member variable 'BCRecord::lastDigit' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/CPV/simulation/include/CPVSimulation/Digitizer.h`

```text
Detectors/CPV/simulation/include/CPVSimulation/Digitizer.h:31:3: warning: Member variable 'Digitizer::mDigitThresholds' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h`

```text
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNModules' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNumberOfCPVPadsPhi' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNumberOfCPVPadsZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCPVPadSizePhi' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCPVPadSizeZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCPVBoxSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCPVActiveSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNumberOfCPVChipsPhi' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNumberOfCPVChipsZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mGassiplexChipSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCPVGasThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCPVTextoliteThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCPVCuNiFoilThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFTPosition' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCPVFrameSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mIPtoCPVSurface' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mModuleAngle' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCPVAngle' is not initialized in the constructor. [uninitMemberVar]
Detectors/CPV/simulation/include/CPVSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mModuleCenter' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/CTF/workflow/src/CTFReaderSpec.cxx`

```text
Detectors/CTF/workflow/src/CTFReaderSpec.cxx:573:23: error: Using reference to dangling temporary. [danglingTempReference]
```

#### `Detectors/CTF/workflow/src/CTFWriterSpec.cxx`

```text
Detectors/CTF/workflow/src/CTFWriterSpec.cxx:102:28: error: Unhandled exception thrown in function declared not to throw exceptions. [throwInNoexceptFunction]
```

#### `Detectors/CTP/simulation/src/Digitizer.cxx`

```text
Detectors/CTP/simulation/src/Digitizer.cxx:153:23: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
```

#### `Detectors/CTP/workflowScalers/include/CTPWorkflowScalers/RunManager.h`

```text
Detectors/CTP/workflowScalers/include/CTPWorkflowScalers/RunManager.h:30:3: warning: Member variable 'CTPActiveRun::timeStart' is not initialized in the constructor. [uninitMemberVar]
Detectors/CTP/workflowScalers/include/CTPWorkflowScalers/RunManager.h:30:3: warning: Member variable 'CTPActiveRun::timeStop' is not initialized in the constructor. [uninitMemberVar]
Detectors/CTP/workflowScalers/include/CTPWorkflowScalers/RunManager.h:48:3: warning: Member variable 'CTPRunManager::mCounters' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Calibration/include/DetectorsCalibration/Utils.h`

```text
Detectors/Calibration/include/DetectorsCalibration/Utils.h:59:11: warning: Either the condition 'lower==vect.end()' is redundant or there is possible dereference of an invalid iterator: lower. [derefInvalidIteratorRedundantCheck]
```

#### `Detectors/Calibration/testMacros/populateCCDB.C`

```text
Detectors/Calibration/testMacros/populateCCDB.C:83:12: warning: Either the condition 'str.empty()' is redundant or expression 'str[0]' causes access out of bounds. [containerOutOfBounds]
```

#### `Detectors/DCS/include/DetectorsDCS/Clock.h`

```text
Detectors/DCS/include/DetectorsDCS/Clock.h:88:17: error: Buffer is accessed out of bounds: buffer [bufferAccessOutOfBounds]
Detectors/DCS/include/DetectorsDCS/Clock.h:105:17: error: Buffer is accessed out of bounds: buffer [bufferAccessOutOfBounds]
Detectors/DCS/include/DetectorsDCS/Clock.h:124:17: error: Buffer is accessed out of bounds: buffer [bufferAccessOutOfBounds]
```

#### `Detectors/DCS/include/DetectorsDCS/DataPointCompositeObject.h`

```text
Detectors/DCS/include/DetectorsDCS/DataPointCompositeObject.h:129:41: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointCompositeObject.h:263:23: error: Buffer is accessed out of bounds: buffer [bufferAccessOutOfBounds]
```

#### `Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h`

```text
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:81:13: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:82:6: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:112:13: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:113:6: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:127:18: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:127:32: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:128:6: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:142:20: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:142:33: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:164:30: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:175:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointIdentifier.h:197:43: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/DCS/include/DetectorsDCS/DataPointValue.h`

```text
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:340:12: error: Buffer is accessed out of bounds: (void*)&payload_pt1 [bufferAccessOutOfBounds]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:424:16: error: Buffer is accessed out of bounds: (void*)&payload_pt1 [bufferAccessOutOfBounds]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:414:22: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:414:43: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:415:22: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:415:43: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:416:22: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:416:43: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:417:22: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:417:43: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:418:22: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:418:43: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:419:22: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:419:43: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:420:22: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/DCS/include/DetectorsDCS/DataPointValue.h:420:43: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/DCS/testWorkflow/src/DCSDataReplaySpec.cxx`

```text
Detectors/DCS/testWorkflow/src/DCSDataReplaySpec.cxx:58:18: warning: Member variable 'DCSDataReplayer::mAlias' is not initialized in the constructor. [uninitMemberVar]
Detectors/DCS/testWorkflow/src/DCSDataReplaySpec.cxx:58:18: warning: Member variable 'DCSDataReplayer::mMaxTF' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/DCS/testWorkflow/src/DCSRandomDataGeneratorSpec.cxx`

```text
Detectors/DCS/testWorkflow/src/DCSRandomDataGeneratorSpec.cxx:123:25: warning: Member variable 'DCSRandomDataGenerator::mMaxTF' is not initialized in the constructor. [uninitMemberVar]
Detectors/DCS/testWorkflow/src/DCSRandomDataGeneratorSpec.cxx:123:25: warning: Member variable 'DCSRandomDataGenerator::mMaxCyclesNoFullMap' is not initialized in the constructor. [uninitMemberVar]
Detectors/DCS/testWorkflow/src/DCSRandomDataGeneratorSpec.cxx:123:25: warning: Member variable 'DCSRandomDataGenerator::mDeltaFraction' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/base/include/EMCALBase/ClusterFactory.h`

```text
Detectors/EMCAL/base/include/EMCALBase/ClusterFactory.h:194:3: warning: Member variable 'ClusterFactory::mLoolUpTowerToIndex' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/base/include/EMCALBase/Geometry.h`

```text
Detectors/EMCAL/base/include/EMCALBase/Geometry.h:47:3: warning: Member variable 'Geometry::SMODULEMATRIX' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/base/include/EMCALBase/NonlinearityHandler.h`

```text
Detectors/EMCAL/base/include/EMCALBase/NonlinearityHandler.h:97:3: warning: Member variable 'NonlinearityHandler::mNonlinearityParam' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/base/include/EMCALBase/ShishKebabTrd1Module.h`

```text
Detectors/EMCAL/base/include/EMCALBase/ShishKebabTrd1Module.h:58:25: warning: Member variable 'ShishKebabTrd1Module::mGeometry' is not assigned a value in 'ShishKebabTrd1Module::operator='. [operatorEqVarError]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/EMCALChannelScaleFactors.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/EMCALChannelScaleFactors.h:59:3: warning: Member variable 'EnergyIntervals::Elow' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/EMCALChannelScaleFactors.h:59:3: warning: Member variable 'EnergyIntervals::Ehigh' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/FeeDCS.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/FeeDCS.h:36:3: warning: Member variable 'FeeDCS::mSRUFWversion' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/FeeDCS.h:36:3: warning: Member variable 'FeeDCS::mSRUcfg' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/GainCalibrationFactors.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/GainCalibrationFactors.h:49:3: warning: Member variable 'GainCalibrationFactors::mGainCalibFactors' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/Pedestal.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/Pedestal.h:51:3: warning: Member variable 'Pedestal::mPedestalValuesHG' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/Pedestal.h:51:3: warning: Member variable 'Pedestal::mPedestalValuesLG' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/Pedestal.h:51:3: warning: Member variable 'Pedestal::mPedestalValuesLEDMONHG' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/Pedestal.h:51:3: warning: Member variable 'Pedestal::mPedestalValuesLEDMONLG' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/TempCalibParamSM.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/TempCalibParamSM.h:50:3: warning: Member variable 'TempCalibParamSM::mTempCalibParamsPerSM' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/TempCalibrationParams.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/TempCalibrationParams.h:54:3: warning: Member variable 'TempCalibrationParams::mTempCalibParamsSlope' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/TempCalibrationParams.h:54:3: warning: Member variable 'TempCalibrationParams::mTempCalibParamsA0' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/TimeCalibParamL1Phase.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/TimeCalibParamL1Phase.h:50:3: warning: Member variable 'TimeCalibParamL1Phase::mTimeCalibParamsL1Phase' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/TimeCalibrationParams.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/TimeCalibrationParams.h:53:3: warning: Member variable 'TimeCalibrationParams::mTimeCalibParamsHG' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/TimeCalibrationParams.h:53:3: warning: Member variable 'TimeCalibrationParams::mTimeCalibParamsLG' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/TimeCalibrationSlewingParams.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/TimeCalibrationSlewingParams.h:38:3: warning: Member variable 'TimeCalibrationSlewingParams::arrParams' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/TriggerSTUDCS.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/TriggerSTUDCS.h:36:3: warning: Member variable 'TriggerSTUDCS::mGammaHigh' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/TriggerSTUDCS.h:36:3: warning: Member variable 'TriggerSTUDCS::mJetHigh' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/TriggerSTUDCS.h:36:3: warning: Member variable 'TriggerSTUDCS::mGammaLow' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/TriggerSTUDCS.h:36:3: warning: Member variable 'TriggerSTUDCS::mJetLow' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calib/include/EMCALCalib/TriggerSTUDCS.h:36:3: warning: Member variable 'TriggerSTUDCS::mPHOSScale' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calib/include/EMCALCalib/TriggerTRUDCS.h`

```text
Detectors/EMCAL/calib/include/EMCALCalib/TriggerTRUDCS.h:36:3: warning: Member variable 'TriggerTRUDCS::mMaskReg' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALCalibExtractor.h`

```text
Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALCalibExtractor.h:71:3: warning: Member variable 'EMCALCalibExtractor::mBadCellFracSM' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALChannelData.h`

```text
Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALChannelData.h:64:3: warning: Member variable 'EMCALChannelData::mGainCalibFactors' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALChannelData.h:64:3: warning: Member variable 'EMCALChannelData::mArrGainCalibFactors' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALPedestalHelper.h`

```text
Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALPedestalHelper.h:37:3: warning: Member variable 'EMCALPedestalHelper::fMeanPed' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALTempCalibExtractor.h`

```text
Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALTempCalibExtractor.h:39:3: warning: Member variable 'EMCALTempCalibExtractor::mGainCalibFactors' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALTimeCalibData.h`

```text
Detectors/EMCAL/calibration/include/EMCALCalibration/EMCALTimeCalibData.h:54:3: warning: Member variable 'EMCALTimeCalibData::mGainCalibFactors' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/calibration/src/EMCALCalibExtractor.cxx`

```text
Detectors/EMCAL/calibration/src/EMCALCalibExtractor.cxx:76:11: warning: Uninitialized variable: vecCol [uninitvar]
Detectors/EMCAL/calibration/src/EMCALCalibExtractor.cxx:85:11: warning: Uninitialized variable: vecRow [uninitvar]
```

#### `Detectors/EMCAL/calibration/testWorkflow/EMCALChannelCalibratorSpec.h`

```text
Detectors/EMCAL/calibration/testWorkflow/EMCALChannelCalibratorSpec.h:82:3: warning: Member variable 'EMCALChannelCalibDevice::timeMeas' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/AltroDecoder.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/AltroDecoder.h:169:3: warning: Member variable 'MinorAltroDecodingError::mErrorType' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/AltroDecoder.h:169:3: warning: Member variable 'MinorAltroDecodingError::mChannelHeader' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/AltroDecoder.h:169:3: warning: Member variable 'MinorAltroDecodingError::mPayloadWord' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/Channel.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/Channel.h:68:3: warning: Member variable 'Channel::mBadChannel' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/Channel.h:73:3: warning: Member variable 'Channel::mBadChannel' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/DigitReader.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/DigitReader.h:35:3: warning: Member variable 'DigitReader::mCurrentEntry' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RawBuffer.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RawBuffer.h:32:3: warning: Member variable 'RawBuffer::mDataWords' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RawPayload.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RawPayload.h:40:3: warning: Member variable 'RawPayload::mNumberOfPages' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RawReaderMemory.h`

```text
Detectors/EMCAL/reconstruction/include/EMCALReconstruction/RawReaderMemory.h:50:5: warning: Member variable 'MinorError::mFEEID' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/Detector.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/Detector.h:62:3: warning: Member variable 'Detector::mHits' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/simulation/include/EMCALSimulation/Detector.h:62:3: warning: Member variable 'Detector::mGeometry' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/simulation/include/EMCALSimulation/Detector.h:62:3: warning: Member variable 'Detector::mCurrentSuperparent' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/Digitizer.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/Digitizer.h:53:3: warning: Member variable 'Digitizer::mTimeBCns' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/simulation/include/EMCALSimulation/DigitizerTRU.h`

```text
Detectors/EMCAL/simulation/include/EMCALSimulation/DigitizerTRU.h:55:3: warning: Member variable 'DigitizerTRU::mAmplitudeInTimeBins' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/simulation/include/EMCALSimulation/DigitizerTRU.h:55:3: warning: Member variable 'DigitizerTRU::mFeeDCS' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/workflow/include/EMCALWorkflow/CalibLoader.h`

```text
Detectors/EMCAL/workflow/include/EMCALWorkflow/CalibLoader.h:53:3: warning: Member variable 'CalibLoader::mRecoParam' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/workflow/include/EMCALWorkflow/CalibLoader.h:53:3: warning: Member variable 'CalibLoader::mSimParam' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/workflow/include/EMCALWorkflow/EMCALDigitizerSpec.h`

```text
Detectors/EMCAL/workflow/include/EMCALWorkflow/EMCALDigitizerSpec.h:60:3: warning: Member variable 'DigitizerSpec::mCTPConfig' is not initialized in the constructor. [uninitMemberVar]
Detectors/EMCAL/workflow/include/EMCALWorkflow/EMCALDigitizerSpec.h:60:3: warning: Member variable 'DigitizerSpec::mcReader' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/EMCAL/workflow/include/EMCALWorkflow/OfflineCalibSpec.h`

```text
Detectors/EMCAL/workflow/include/EMCALWorkflow/OfflineCalibSpec.h:50:3: warning: Member variable 'OfflineCalibSpec::mGainCalibFactors' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FIT/FDD/workflow/include/FDDWorkflow/RawReaderFDD.h`

```text
Detectors/FIT/FDD/workflow/include/FDDWorkflow/RawReaderFDD.h:45:3: warning: Member variable 'RawReaderFDD::mDumpData' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FIT/FT0/simulation/include/FT0Simulation/Detector.h`

```text
Detectors/FIT/FT0/simulation/include/FT0Simulation/Detector.h:67:3: warning: Member variable 'Detector::mTrackIdTop' is not initialized in the constructor. [uninitMemberVar]
Detectors/FIT/FT0/simulation/include/FT0Simulation/Detector.h:67:3: warning: Member variable 'Detector::mTrackIdMCPtop' is not initialized in the constructor. [uninitMemberVar]
Detectors/FIT/FT0/simulation/include/FT0Simulation/Detector.h:67:3: warning: Member variable 'Detector::mSim2LUT' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/RawReaderFT0.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/RawReaderFT0.h:46:3: warning: Member variable 'RawReaderFT0::mDumpData' is not initialized in the constructor. [uninitMemberVar]
Detectors/FIT/FT0/workflow/include/FT0Workflow/RawReaderFT0.h:103:3: warning: Member variable 'RawReaderFT0ext::mDumpData' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h`

```text
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h:49:3: warning: Member variable 'RecoQCworkflow::mFileOut' is not initialized in the constructor. [uninitMemberVar]
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h:49:3: warning: Member variable 'RecoQCworkflow::mHisto' is not initialized in the constructor. [uninitMemberVar]
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h:49:3: warning: Member variable 'RecoQCworkflow::mVertexComp' is not initialized in the constructor. [uninitMemberVar]
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h:49:3: warning: Member variable 'RecoQCworkflow::mVertexT0' is not initialized in the constructor. [uninitMemberVar]
Detectors/FIT/FT0/workflow/include/FT0Workflow/RecoQCworkflow.h:49:3: warning: Member variable 'RecoQCworkflow::mPV' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FIT/FV0/base/include/FV0Base/Geometry.h`

```text
Detectors/FIT/FV0/base/include/FV0Base/Geometry.h:80:3: warning: Member variable 'Geometry::mCellCenter' is not initialized in the constructor. [uninitMemberVar]
Detectors/FIT/FV0/base/include/FV0Base/Geometry.h:80:3: warning: Member variable 'Geometry::mReadoutCenter' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FIT/common/dcsmonitoring/include/FITDCSMonitoring/FITDCSDataProcessor.h`

```text
Detectors/FIT/common/dcsmonitoring/include/FITDCSMonitoring/FITDCSDataProcessor.h:45:3: warning: Member variable 'FITDCSDataProcessor::mDPsUpdateInterval' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FIT/common/dcsmonitoring/include/FITDCSMonitoring/FITDCSDataReader.h`

```text
Detectors/FIT/common/dcsmonitoring/include/FITDCSMonitoring/FITDCSDataReader.h:46:3: warning: Member variable 'FITDCSDataReader::dpValueConverter' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FIT/macros/readFT0digits2.C`

```text
Detectors/FIT/macros/readFT0digits2.C:323:16: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/FIT/macros/readFT0digits2.C:378:17: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/FIT/macros/readFT0digits2.C:380:17: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/FIT/macros/readFV0digits.C`

```text
Detectors/FIT/macros/readFV0digits.C:342:17: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/FIT/macros/readFV0digits.C:344:17: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/FIT/macros/readFV0hits.C`

```text
Detectors/FIT/macros/readFV0hits.C:343:18: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/FIT/raw/include/FITRaw/DataBlockBase.h`

```text
Detectors/FIT/raw/include/FITRaw/DataBlockBase.h:130:3: warning: Member variable 'DataBlockWrapper::mNelements' is not initialized in the constructor. [uninitMemberVar]
Detectors/FIT/raw/include/FITRaw/DataBlockBase.h:130:3: warning: Member variable 'DataBlockWrapper::mIsIncorrect' is not initialized in the constructor. [uninitMemberVar]
Detectors/FIT/raw/include/FITRaw/DataBlockBase.h:155:33: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/FIT/raw/include/FITRaw/DataBlockBase.h:180:28: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/FIT/raw/include/FITRaw/RawWriterFIT.h`

```text
Detectors/FIT/raw/include/FITRaw/RawWriterFIT.h:199:3: warning: Member variable 'DigitToRawConfig::mDataFormat' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FOCAL/base/include/FOCALBase/Geometry.h`

```text
Detectors/FOCAL/base/include/FOCALBase/Geometry.h:68:3: warning: Member variable 'Geometry::mPixelLayerLocations' is not initialized in the constructor. [uninitMemberVar]
Detectors/FOCAL/base/include/FOCALBase/Geometry.h:68:3: warning: Member variable 'Geometry::mSegments' is not initialized in the constructor. [uninitMemberVar]
Detectors/FOCAL/base/include/FOCALBase/Geometry.h:68:3: warning: Member variable 'Geometry::mNumberOfLayersInSegments' is not initialized in the constructor. [uninitMemberVar]
Detectors/FOCAL/base/include/FOCALBase/Geometry.h:68:3: warning: Member variable 'Geometry::mLocalLayerZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/FOCAL/base/include/FOCALBase/Geometry.h:68:3: warning: Member variable 'Geometry::mLocalSegmentsZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/FOCAL/base/include/FOCALBase/Geometry.h:68:3: warning: Member variable 'Geometry::mLayerThickness' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PadData.h`

```text
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PadData.h:33:5: warning: Member variable 'IndexException::mIndex' is not initialized in the constructor. [uninitMemberVar]
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PadData.h:33:5: warning: Member variable 'IndexException::mMaxIndex' is not initialized in the constructor. [uninitMemberVar]
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PadData.h:131:5: warning: Member variable 'IndexException::mIndex' is not initialized in the constructor. [uninitMemberVar]
Detectors/FOCAL/reconstruction/include/FOCALReconstruction/PadData.h:131:5: warning: Member variable 'IndexException::mMaxIndex' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/FOCAL/simulation/include/FOCALSimulation/Detector.h`

```text
Detectors/FOCAL/simulation/include/FOCALSimulation/Detector.h:72:3: warning: Member variable 'Detector::mGeometry' is not initialized in the constructor. [uninitMemberVar]
Detectors/FOCAL/simulation/include/FOCALSimulation/Detector.h:72:3: warning: Member variable 'Detector::mHits' is not initialized in the constructor. [uninitMemberVar]
Detectors/FOCAL/simulation/include/FOCALSimulation/Detector.h:72:3: warning: Member variable 'Detector::mCurrentSuperparent' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ForwardAlign/include/ForwardAlign/MatrixSq.h`

```text
Detectors/ForwardAlign/include/ForwardAlign/MatrixSq.h:111:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h`

```text
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNLocPar' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNGloPar' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNGloParIni' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNGloSize' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNLocEquations' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fIter' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fMaxIter' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNStdDev' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNGloConstraints' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNLagrangeConstraints' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNLocFits' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNLocFitsRejected' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNGloFix' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fGloSolveStatus' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fChi2CutFactor' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fChi2CutRef' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fResCutInit' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fResCut' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fMinPntValid' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fNGroupsSet' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fMatCLoc' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fMatCGlo' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fMatCGloLoc' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fRecChi2File' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fTreeChi2' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fSumChi2' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fRecNDoF' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fRecord' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fCurrRecDataID' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fCurrRecConstrID' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fMinRecordLength' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fSelFirst' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fSelLast' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fRejRunList' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fAccRunList' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fAccRunListWgh' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fRunWgh' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fWghScl' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fRecordWriter' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fConstraintsRecWriter' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fRecordReader' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
Detectors/ForwardAlign/include/ForwardAlign/MillePede2.h:56:15: warning: Member variable 'MillePede2::fConstraintsRecReader' is not assigned a value in 'MillePede2::operator='. [operatorEqVarError]
```

#### `Detectors/ForwardAlign/include/ForwardAlign/RectMatrix.h`

```text
Detectors/ForwardAlign/include/ForwardAlign/RectMatrix.h:76:10: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ForwardAlign/include/ForwardAlign/RectMatrix.h:82:10: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ForwardAlign/include/ForwardAlign/SymBDMatrix.h`

```text
Detectors/ForwardAlign/include/ForwardAlign/SymBDMatrix.h:157:10: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ForwardAlign/include/ForwardAlign/SymMatrix.h`

```text
Detectors/ForwardAlign/include/ForwardAlign/SymMatrix.h:106:48: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ForwardAlign/include/ForwardAlign/SymMatrix.h:140:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ForwardAlign/include/ForwardAlign/SymMatrix.h:238:10: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/GRP/workflows/src/create-grp-ecs.cxx`

```text
Detectors/GRP/workflows/src/create-grp-ecs.cxx:328:16: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `Detectors/GlobalTracking/src/MatchTOF.cxx`

```text
Detectors/GlobalTracking/src/MatchTOF.cxx:1276:30: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1278:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1322:61: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1322:132: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1322:203: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1333:34: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1334:19: error: Out of bounds access in expression 'trkLTInt[ibc]' because 'trkLTInt' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1359:32: error: Out of bounds access in expression 'trkLTInt[ibc]' because 'trkLTInt' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1372:28: error: Out of bounds access in expression 'trkLTInt[ibc]' because 'trkLTInt' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1374:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1375:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1376:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1377:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1378:16: error: Out of bounds access in expression 'detId[ibc]' because 'detId' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1379:19: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1380:19: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1381:19: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1383:17: error: Out of bounds access in expression 'Zshift[ibc]' because 'Zshift' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1385:32: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1403:17: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1403:58: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1404:17: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1404:58: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1405:17: error: Out of bounds access in expression 'deltaPos[ibc]' because 'deltaPos' is empty. [containerOutOfBounds]
Detectors/GlobalTracking/src/MatchTOF.cxx:1405:58: error: Out of bounds access in expression 'nStepsInsideSameStrip[ibc]' because 'nStepsInsideSameStrip' is empty. [containerOutOfBounds]
```

#### `Detectors/GlobalTracking/src/MatchTPCITS.cxx`

```text
Detectors/GlobalTracking/src/MatchTPCITS.cxx:2554:9: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
```

#### `Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mIsTPC' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mIsTPCTRD' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mIsITSTPCTRD' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mIsITSTPC' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHTimePi' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHTimeKa' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHTimePr' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHMass' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHMassExpPi' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHMassExpKa' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHMassExpPr' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHBetavsP' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHTimePivsP' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHTimeKvsP' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHTimePrvsP' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mPBetavsPExpPi' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mPBetavsPExpKa' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mPBetavsPExpPr' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHMassvsP' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mPMassvsPExpPi' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mPMassvsPExpKa' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mPMassvsPExpPr' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHTimevsResEvtimePi' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mHEventTimevsResEvtime' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mFout' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mTree' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFEventTimeChecker.cxx:97:3: warning: Member variable 'TOFEventTimeChecker::mCh' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/GlobalTrackingWorkflow/src/TOFMatchChecker.cxx`

```text
Detectors/GlobalTrackingWorkflow/src/TOFMatchChecker.cxx:58:3: warning: Member variable 'TOFMatchChecker::mIsTPC' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFMatchChecker.cxx:58:3: warning: Member variable 'TOFMatchChecker::mIsTPCTRD' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFMatchChecker.cxx:58:3: warning: Member variable 'TOFMatchChecker::mIsITSTPCTRD' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/src/TOFMatchChecker.cxx:58:3: warning: Member variable 'TOFMatchChecker::mIsITSTPC' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/GlobalTrackingWorkflow/study/src/SVStudy.cxx`

```text
Detectors/GlobalTrackingWorkflow/study/src/SVStudy.cxx:74:3: warning: Member variable 'SVStudySpec::mNTPCOccBinLengthInv' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/GlobalTrackingWorkflow/study/src/TrackMCStudy.cxx`

```text
Detectors/GlobalTrackingWorkflow/study/src/TrackMCStudy.cxx:683:20: warning: Uninitialized variable: svID [uninitvar]
```

#### `Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx`

```text
Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx:73:3: warning: Member variable 'TrackingStudySpec::mNTPCOccBinLengthInv' is not initialized in the constructor. [uninitMemberVar]
Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx:494:17: warning: Either the condition 'tpcTr' is redundant or there is possible null pointer dereference: tpcTr. [nullPointerRedundantCheck]
Detectors/GlobalTrackingWorkflow/study/src/TrackingStudy.cxx:501:46: warning: Either the condition 'tpcTr' is redundant or there is possible null pointer dereference: tpcTr. [nullPointerRedundantCheck]
```

#### `Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h`

```text
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::mFirstTime' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::xP' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::yP' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::photEn' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::lambda' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::refArgon' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::refFreon' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::cellArgon' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::cellFreon' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::aTransRad' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::aTransSiO2' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::aTransGap' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::aCsIQE' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::aTotConvolution' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::hvFirstTime' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::hvLastTime' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::chPrFirstTime' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::chPrLastTime' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::envPrFirstTime' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::envPrLastTime' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::timeTinFirst' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::timeTinLast' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::timeToutFirst' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/calibration/include/HMPIDCalibration/HMPIDDCSProcessor.h:63:3: warning: Member variable 'HMPIDDCSProcessor::timeToutLast' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/calibration/src/HMPIDDCSProcessor.cxx`

```text
Detectors/HMPID/calibration/src/HMPIDDCSProcessor.cxx:785:9: warning: Either the condition 'pQthre!=nullptr' is redundant or there is possible null pointer dereference: pQthre. [nullPointerRedundantCheck]
Detectors/HMPID/calibration/src/HMPIDDCSProcessor.cxx:820:3: warning: Either the condition 'pPhotMean!=nullptr' is redundant or there is possible null pointer dereference: pPhotMean. [nullPointerRedundantCheck]
```

#### `Detectors/HMPID/reconstruction/src/HmpidDecoder.cxx`

```text
Detectors/HMPID/reconstruction/src/HmpidDecoder.cxx:361:36: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/HMPID/reconstruction/src/HmpidDecoder.cxx:435:95: error: Expression '((eq->mBusyTimeAverage*eq->mBusyTimeSamples)+eq->mBusyTimeValue)/(++(eq->mBusyTimeSamples))' depends on order of evaluation of side effects [unknownEvaluationOrder]
```

#### `Detectors/HMPID/reconstruction/src/HmpidDecoder2.cxx`

```text
Detectors/HMPID/reconstruction/src/HmpidDecoder2.cxx:304:95: warning: Logical disjunction always evaluates to true: row <= 490 || row > 10. [incorrectLogicOperator]
Detectors/HMPID/reconstruction/src/HmpidDecoder2.cxx:380:36: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/HMPID/reconstruction/src/HmpidDecoder2.cxx:441:95: error: Expression '((eq->mBusyTimeAverage*eq->mBusyTimeSamples)+eq->mBusyTimeValue)/(++(eq->mBusyTimeSamples))' depends on order of evaluation of side effects [unknownEvaluationOrder]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/ClustersReaderSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/ClustersReaderSpec.h:44:3: warning: Member variable 'ClusterReaderTask::mClustersReceived' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec.h:30:3: warning: Member variable 'DataDecoderTask::mDeco' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec.h:30:3: warning: Member variable 'DataDecoderTask::mTotalDigits' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec.h:30:3: warning: Member variable 'DataDecoderTask::mTotalFrames' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec.h:30:3: warning: Member variable 'DataDecoderTask::mFastAlgorithm' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec2.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec2.h:30:3: warning: Member variable 'DataDecoderTask2::mDeco' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec2.h:30:3: warning: Member variable 'DataDecoderTask2::mTotalDigits' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec2.h:30:3: warning: Member variable 'DataDecoderTask2::mTotalFrames' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec2.h:30:3: warning: Member variable 'DataDecoderTask2::mProduceResults' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DataDecoderSpec2.h:30:3: warning: Member variable 'DataDecoderTask2::mFastAlgorithm' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsReaderSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsReaderSpec.h:42:3: warning: Member variable 'DigitReader::mDigitsReceived' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToClustersSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToClustersSpec.h:40:3: warning: Member variable 'DigitsToClustersTask::mDigitsReceived' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToClustersSpec.h:40:3: warning: Member variable 'DigitsToClustersTask::mClustersReceived' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToRawSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToRawSpec.h:34:3: warning: Member variable 'DigitsToRawSpec::mFastAlgorithm' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToRawSpec.h:34:3: warning: Member variable 'DigitsToRawSpec::mDigitsReceived' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToRawSpec.h:34:3: warning: Member variable 'DigitsToRawSpec::mEventsReceived' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToRawSpec.h:34:3: warning: Member variable 'DigitsToRawSpec::mCod' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsToRawSpec.h:34:3: warning: Member variable 'DigitsToRawSpec::mDigTree' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsWriterSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsWriterSpec.h:43:3: warning: Member variable 'DigitsToRootTask::mfileOut' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DigitsWriterSpec.h:43:3: warning: Member variable 'DigitsToRootTask::mTheTree' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/DumpDigitsSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/DumpDigitsSpec.h:36:3: warning: Member variable 'DumpDigitsTask::mOrbit' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DumpDigitsSpec.h:36:3: warning: Member variable 'DumpDigitsTask::mBc' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/DumpDigitsSpec.h:36:3: warning: Member variable 'DumpDigitsTask::mDigitsReceived' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/PedestalsCalculationSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/PedestalsCalculationSpec.h:31:3: warning: Member variable 'PedestalsCalculationTask::mDeco' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/PedestalsCalculationSpec.h:31:3: warning: Member variable 'PedestalsCalculationTask::mTotalDigits' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/PedestalsCalculationSpec.h:31:3: warning: Member variable 'PedestalsCalculationTask::mTotalFrames' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/PedestalsCalculationSpec.h:31:3: warning: Member variable 'PedestalsCalculationTask::mSigmaCut' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/PedestalsCalculationSpec.h:31:3: warning: Member variable 'PedestalsCalculationTask::mWriteToFiles' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/PedestalsCalculationSpec.h:31:3: warning: Member variable 'PedestalsCalculationTask::mWriteToDB' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/PedestalsCalculationSpec.h:31:3: warning: Member variable 'PedestalsCalculationTask::mWriteToDCSDB' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/PedestalsCalculationSpec.h:31:3: warning: Member variable 'PedestalsCalculationTask::mDcsCcdbAliveHours' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/PedestalsCalculationSpec.h:31:3: warning: Member variable 'PedestalsCalculationTask::mFastAlgorithm' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/RawToDigitsSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/RawToDigitsSpec.h:37:3: warning: Member variable 'RawToDigitsTask::mDecod' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/RawToDigitsSpec.h:37:3: warning: Member variable 'RawToDigitsTask::mDigitsReceived' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/RawToDigitsSpec.h:37:3: warning: Member variable 'RawToDigitsTask::mFramesReceived' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/RawToDigitsSpec.h:37:3: warning: Member variable 'RawToDigitsTask::mTotalDigits' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/RawToDigitsSpec.h:37:3: warning: Member variable 'RawToDigitsTask::mTotalFrames' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/RawToDigitsSpec.h:37:3: warning: Member variable 'RawToDigitsTask::mFastAlgorithm' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/include/HMPIDWorkflow/WriteRawFileSpec.h`

```text
Detectors/HMPID/workflow/include/HMPIDWorkflow/WriteRawFileSpec.h:32:3: warning: Member variable 'WriteRawFileTask::mDigitsReceived' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/WriteRawFileSpec.h:32:3: warning: Member variable 'WriteRawFileTask::mFramesReceived' is not initialized in the constructor. [uninitMemberVar]
Detectors/HMPID/workflow/include/HMPIDWorkflow/WriteRawFileSpec.h:32:3: warning: Member variable 'WriteRawFileTask::mCod' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/HMPID/workflow/src/RawToDigitsSpec.cxx`

```text
Detectors/HMPID/workflow/src/RawToDigitsSpec.cxx:128:31: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/HMPID/workflow/src/RawToDigitsSpec.cxx:188:27: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/HMPID/workflow/src/ReadRawFileSpec.cxx`

```text
Detectors/HMPID/workflow/src/ReadRawFileSpec.cxx:108:5: error: Common realloc mistake: 'outBuffer' nulled but not freed upon failure [memleakOnRealloc]
```

#### `Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h`

```text
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mIndexPush' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mResetCommand' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mNEvent' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mEventPerPush' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mEventRegistered' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mTotalPixelSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mErrors' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mFileDone' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mFileID' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mRunNumber' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mTrackError' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mIndexPushEx' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mFileRemain' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mFileInfo' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mNewFileInj' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/QC/TestDataReaderWorkflow/include/ITSQCDataReaderWorkflow/TestDataReader.h:64:3: warning: Member variable 'TestDataReader::mMaxPixelSize' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/ITS/macros/test/CheckClusterShape.C`

```text
Detectors/ITSMFT/ITS/macros/test/CheckClusterShape.C:128:9: error: inconclusive: Using iterator to local container 'v' that may be invalid. [invalidContainer]
```

#### `Detectors/ITSMFT/ITS/macros/test/CheckClusters.C`

```text
Detectors/ITSMFT/ITS/macros/test/CheckClusters.C:88:3: warning: Either the condition 'hitTree' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
Detectors/ITSMFT/ITS/macros/test/CheckClusters.C:89:20: warning: Either the condition 'hitTree' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
Detectors/ITSMFT/ITS/macros/test/CheckClusters.C:90:21: warning: Either the condition 'hitTree' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/src/AnomalyStudy.cxx`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/src/AnomalyStudy.cxx:39:3: warning: Member variable 'AnomalyStudy::mGeom' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:62:3: warning: Member variable 'EfficiencyStudy::b' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:62:3: warning: Member variable 'EfficiencyStudy::mGeometry' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:62:3: warning: Member variable 'EfficiencyStudy::mClustersMCLCont' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:2480:51: warning: Uninitialized variable: totNClusters [uninitvar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:2481:56: warning: Uninitialized variable: nDuplClusters [uninitvar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:2472:7: error: Uninitialized variable: totNClusters [legacyUninitvar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/Efficiency.cxx:2431:9: error: Uninitialized variable: nDuplClusters [legacyUninitvar]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/src/PIDStudy.cxx`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/src/PIDStudy.cxx:90:3: warning: Member variable 'PIDStudy::mBBres' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackCheck.cxx`

```text
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackCheck.cxx:71:3: warning: Member variable 'TrackCheckStudy::mGeometry' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackCheck.cxx:71:3: warning: Member variable 'TrackCheckStudy::mClustersMCLCont' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackCheck.cxx:71:3: warning: Member variable 'TrackCheckStudy::ProcessName' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackCheck.cxx:71:3: warning: Member variable 'TrackCheckStudy::sigma' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackCheck.cxx:71:3: warning: Member variable 'TrackCheckStudy::sigmaerr' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackCheck.cxx:71:3: warning: Member variable 'TrackCheckStudy::meanPt' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/postprocessing/studies/src/TrackCheck.cxx:71:3: warning: Member variable 'TrackCheckStudy::aa' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/ITS/reconstruction/include/ITSReconstruction/ClustererTask.h`

```text
Detectors/ITSMFT/ITS/reconstruction/include/ITSReconstruction/ClustererTask.h:56:55: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ITSMFT/ITS/simulation/src/Detector.cxx`

```text
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:818:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ITSMFT/ITS/simulation/src/Detector.cxx:833:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ITSMFT/ITS/simulation/src/V3Services.cxx`

```text
Detectors/ITSMFT/ITS/simulation/src/V3Services.cxx:1943:19: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ITSMFT/ITS/simulation/src/V3Services.cxx:1947:19: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ITSMFT/ITS/simulation/src/digi2raw.cxx`

```text
Detectors/ITSMFT/ITS/simulation/src/digi2raw.cxx:94:3: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h`

```text
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mClusterExternalIndicesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mIndexTablesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mTrackletsLookupTablesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mCellsLookupTablesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mNeighboursCellDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mNeighboursCellLookupTablesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mRoadsLookupTablesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mCellsDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mNeighboursCellDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mNeighboursCellLookupTablesDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mCUBTmpBufferDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mFoundTrackletsDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mNFoundCellsDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mLinesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mNFoundLinesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mNExclusiveFoundLinesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mUsedTrackletsDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mNTrackletsPerClusterDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameChunk.h:63:3: warning: Member variable 'GpuTimeFrameChunk::mClusteredLinesDevice' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h`

```text
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNTracklets' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNCells' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNNeighbours' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mIndexTableUtilsDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mMultMaskDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mPrimaryVerticesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mROFramesPVDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mClustersIndexTablesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mUsedClustersDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mROFramesClustersDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mClustersDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mUnsortedClustersDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mClustersIndexTablesDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mUsedClustersDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mROFramesClustersDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mTrackletsLUTDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mCellsLUTDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNeighboursLUTDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mCellsDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNeighboursIndexTablesDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mCellSeedsDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mCellSeedsChi2Device' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mCellSeedsChi2DeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mRoadsDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mTrackITSExtDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNeighboursDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mTrackingFrameInfoDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNTrackletsPerROFDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNTrackletsPerClusterDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNTrackletsPerClusterSumDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mUsedTrackletsDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNLinesPerClusterDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNLinesPerClusterSumDevice' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNTrackletsPerROFDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNTrackletsPerClusterDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mNTrackletsPerClusterSumDeviceArray' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TimeFrameGPU.h:34:3: warning: Member variable 'TimeFrameGPU::mLinesDevice' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackerTraitsGPU.h`

```text
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackerTraitsGPU.h:28:3: warning: Member variable 'TrackerTraitsGPU::mDeviceIndexTableUtils' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/GPU/ITStrackingGPU/TrackerTraitsGPU.h:28:3: warning: Member variable 'TrackerTraitsGPU::mTimeFrameGPU' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/TimeFrame.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TimeFrame.h:71:3: warning: Member variable 'TimeFrame::mMinR' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TimeFrame.h:71:3: warning: Member variable 'TimeFrame::mMaxR' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackingInterface.h`

```text
Detectors/ITSMFT/ITS/tracking/include/ITStracking/TrackingInterface.h:45:3: warning: Member variable 'ITSTrackingInterface::mMeanVertex' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/ITS/workflow/src/DCSGeneratorSpec.cxx`

```text
Detectors/ITSMFT/ITS/workflow/src/DCSGeneratorSpec.cxx:68:22: warning: Member variable 'ITSDCSDataGenerator::mMaxCyclesNoFullMap' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/MFT/assessment/include/MFTAssessment/MFTAssessment.h`

```text
Detectors/ITSMFT/MFT/assessment/include/MFTAssessment/MFTAssessment.h:63:3: warning: Member variable 'MFTAssessment::mUnusedChips' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/MFT/assessment/include/MFTAssessment/MFTAssessment.h:63:3: warning: Member variable 'MFTAssessment::mLastTrackType' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/MFT/base/src/HalfSegmentation.cxx`

```text
Detectors/ITSMFT/MFT/base/src/HalfSegmentation.cxx:84:10: error: Memory pointed to by 'geomFile' is freed twice. [doubleFree]
```

#### `Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx`

```text
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:5883:14: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:5911:14: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:6035:14: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
Detectors/ITSMFT/MFT/base/src/HeatExchanger.cxx:6064:14: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
```

#### `Detectors/ITSMFT/MFT/condition/include/MFTCondition/DCSConfigReader.h`

```text
Detectors/ITSMFT/MFT/condition/include/MFTCondition/DCSConfigReader.h:36:3: warning: Member variable 'DCSConfigReader::mDCSUtils' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/MFT/condition/include/MFTCondition/MFTDCSProcessor.h`

```text
Detectors/ITSMFT/MFT/condition/include/MFTCondition/MFTDCSProcessor.h:80:3: warning: Member variable 'MFTDCSProcessor::mStartTF' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/MFT/condition/include/MFTCondition/MFTDCSProcessor.h:80:3: warning: Member variable 'MFTDCSProcessor::mThresholdAnalogCurrent' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/MFT/condition/include/MFTCondition/MFTDCSProcessor.h:80:3: warning: Member variable 'MFTDCSProcessor::mThresholdBackBiasCurrent' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/MFT/condition/include/MFTCondition/MFTDCSProcessor.h:80:3: warning: Member variable 'MFTDCSProcessor::mThresholdDigitalCurrent' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/MFT/condition/include/MFTCondition/MFTDCSProcessor.h:80:3: warning: Member variable 'MFTDCSProcessor::mThresholdBackBiasVoltage' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/MFT/condition/include/MFTCondition/MFTDCSProcessor.h:80:3: warning: Member variable 'MFTDCSProcessor::mThresholdRULV' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C`

```text
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:458:61: error: Array 'ZoneLadderIDmin[4][10]' accessed at index ZoneLadderIDmin[4][*], which is out of bounds. [arrayIndexOutOfBounds]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:458:91: error: Array 'ZoneLadderIDmax[4][10]' accessed at index ZoneLadderIDmax[4][*], which is out of bounds. [arrayIndexOutOfBounds]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:203:11: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:214:13: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:233:11: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:234:10: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:255:11: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:269:11: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:270:11: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:271:11: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:273:11: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:294:13: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:303:11: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:310:11: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
Detectors/ITSMFT/MFT/macros/mapping/extractMFTMapping.C:315:11: warning: If resource allocation fails, then there is a possible null pointer dereference: srcFile [nullPointerOutOfResources]
```

#### `Detectors/ITSMFT/MFT/simulation/src/digi2raw.cxx`

```text
Detectors/ITSMFT/MFT/simulation/src/digi2raw.cxx:94:3: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `Detectors/ITSMFT/MFT/workflow/src/TrackerSpec.cxx`

```text
Detectors/ITSMFT/MFT/workflow/src/TrackerSpec.cxx:263:13: warning: In expression like '*A++' the result of '*' is unused. Did you intend to write '(*A)++;'? [clarifyStatement]
Detectors/ITSMFT/MFT/workflow/src/TrackerSpec.cxx:321:13: warning: In expression like '*A++' the result of '*' is unused. Did you intend to write '(*A)++;'? [clarifyStatement]
```

#### `Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/DigitPixelReader.h`

```text
Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/DigitPixelReader.h:39:3: warning: Member variable 'DigitPixelReader::mMaxBCSeparationToSquash' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/GBTLink.h`

```text
Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/GBTLink.h:167:35: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/GBTLink.h:172:69: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/GBTLink.h:172:111: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/PixelData.h`

```text
Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/PixelData.h:116:46: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/RawPixelReader.h`

```text
Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/RawPixelReader.h:824:16: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/RawPixelReader.h:893:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ITSMFT/common/reconstruction/include/ITSMFTReconstruction/RawPixelReader.h:1161:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/AlpideSimResponse.h`

```text
Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/AlpideSimResponse.h:40:3: warning: Member variable 'AlpideRespSimMat::data' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/Digitizer.h`

```text
Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/Digitizer.h:51:3: warning: Member variable 'Digitizer::mCollisionTimeWrtROF' is not initialized in the constructor. [uninitMemberVar]
Detectors/ITSMFT/common/simulation/include/ITSMFTSimulation/Digitizer.h:51:3: warning: Member variable 'Digitizer::mAlpSimResp' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/Common/src/subsysname.h`

```text
Detectors/MUON/Common/src/subsysname.h:24:2: error: #error "Must define one and only one of MUON_SUBSYSTEM_MCH or MUON_SUBSYSTEM_MID" [preprocessorErrorDirective]
```

#### `Detectors/MUON/MCH/Align/src/AlignRecordSpec.cxx`

```text
Detectors/MUON/MCH/Align/src/AlignRecordSpec.cxx:82:3: warning: Member variable 'AlignRecordTask::grpmag' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Align/src/AlignRecordSpec.cxx:82:3: warning: Member variable 'AlignRecordTask::geo' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/Base/include/MCHBase/DecoderError.h`

```text
Detectors/MUON/MCH/Base/include/MCHBase/DecoderError.h:32:3: warning: Member variable 'DecoderError::mSolarID' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Base/include/MCHBase/DecoderError.h:32:3: warning: Member variable 'DecoderError::mChipID' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Base/include/MCHBase/DecoderError.h:32:3: warning: Member variable 'DecoderError::mError' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalData.h`

```text
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalData.h:116:3: warning: Member variable 'PedestalDataIterator < PedestalChannel >::mData' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalData.h:116:3: warning: Member variable 'PedestalDataIterator < PedestalChannel >::mCol' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalData.h:116:3: warning: Member variable 'PedestalDataIterator < PedestalChannel >::mRow' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalData.h:116:3: warning: Member variable 'PedestalDataIterator < const PedestalChannel >::mData' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalData.h:116:3: warning: Member variable 'PedestalDataIterator < const PedestalChannel >::mCol' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalData.h:116:3: warning: Member variable 'PedestalDataIterator < const PedestalChannel >::mRow' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalDigit.h`

```text
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalDigit.h:38:3: warning: Member variable 'PedestalDigit::mSamples' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalDigit.h:38:3: warning: Member variable 'PedestalDigit::mSolarId' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalDigit.h:38:3: warning: Member variable 'PedestalDigit::mDsId' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Calibration/include/MCHCalibration/PedestalDigit.h:38:3: warning: Member variable 'PedestalDigit::mChannel' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/Calibration/src/BadChannelCalibrationDevice.h`

```text
Detectors/MUON/MCH/Calibration/src/BadChannelCalibrationDevice.h:40:12: warning: Member variable 'BadChannelCalibrationDevice::mTimeStamp' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/Clustering/src/ClusterPEM.cxx`

```text
Detectors/MUON/MCH/Clustering/src/ClusterPEM.cxx:906:14: warning: Either the condition 'k<0' is redundant or the array 'projCh1[2147483648]' is accessed at index -1, which is out of bounds. [negativeIndex]
Detectors/MUON/MCH/Clustering/src/ClusterPEM.cxx:3531:24: warning: Uninitialized variable: lapl [uninitvar]
```

#### `Detectors/MUON/MCH/Clustering/src/InspectModel.cxx`

```text
Detectors/MUON/MCH/Clustering/src/InspectModel.cxx:273:50: warning: Function 'savePadToCathGroup' argument order different: declaration 'cath0Grp, mapCath1PadIdxToPadIdx, nCath0, cath1Grp, mapCath0PadIdxToPadIdx, nCath1' definition 'cath0Grp, mapCath0PadIdxToPadIdx, nCath0, cath1Grp, mapCath1PadIdxToPadIdx, nCath1' [funcArgOrderDifferent]
```

#### `Detectors/MUON/MCH/Clustering/src/PadsPEM.cxx`

```text
Detectors/MUON/MCH/Clustering/src/PadsPEM.cxx:1876:5: warning: Either the condition 'localMax!=nullptr' is redundant or there is possible null pointer dereference: localMax. [nullPointerRedundantCheck]
```

#### `Detectors/MUON/MCH/Clustering/src/mathUtil.h`

```text
Detectors/MUON/MCH/Clustering/src/mathUtil.h:528:5: warning: Assignment of function parameter has no effect outside the function. Did you forget dereferencing it? [uselessAssignmentPtrArg]
Detectors/MUON/MCH/Clustering/src/mathUtil.h:536:5: warning: Assignment of function parameter has no effect outside the function. Did you forget dereferencing it? [uselessAssignmentPtrArg]
Detectors/MUON/MCH/Clustering/src/mathUtil.h:544:5: warning: Assignment of function parameter has no effect outside the function. Did you forget dereferencing it? [uselessAssignmentPtrArg]
```

#### `Detectors/MUON/MCH/Clustering/src/mathieson.cxx`

```text
Detectors/MUON/MCH/Clustering/src/mathieson.cxx:60:3: warning: Struct 'SplineCoef' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
Detectors/MUON/MCH/Clustering/src/mathieson.cxx:60:3: warning: Struct 'SplineCoef' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `Detectors/MUON/MCH/Clustering/src/mathiesonFit.cxx`

```text
Detectors/MUON/MCH/Clustering/src/mathiesonFit.cxx:200:23: error: Uninitialized variable: sumNormalizedZ[0] [legacyUninitvar]
```

#### `Detectors/MUON/MCH/Clustering/src/poissonEM.cxx`

```text
Detectors/MUON/MCH/Clustering/src/poissonEM.cxx:399:7: warning: Uninitialized variable: qPixCut [uninitvar]
Detectors/MUON/MCH/Clustering/src/poissonEM.cxx:405:58: warning: Uninitialized variable: qPadPrediction [uninitvar]
```

#### `Detectors/MUON/MCH/Conditions/src/bad-channels-ccdb.cxx`

```text
Detectors/MUON/MCH/Conditions/src/bad-channels-ccdb.cxx:150:47: warning: Either the condition 'badChannels==nullptr' is redundant or there is possible null pointer dereference: badChannels. [nullPointerRedundantCheck]
```

#### `Detectors/MUON/MCH/Contour/include/MCHContour/SegmentTree.h`

```text
Detectors/MUON/MCH/Contour/include/MCHContour/SegmentTree.h:157:10: warning: Class 'Node' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
Detectors/MUON/MCH/Contour/include/MCHContour/SegmentTree.h:157:10: warning: Class 'Node' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitIOV0.cxx`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitIOV0.cxx:70:22: warning: The class 'DigitSamplerV0' defines member function with name 'rewind' also defined in its parent struct 'DigitSamplerImpl'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitIOV0.h`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitIOV0.h:37:8: warning: The class 'DigitSamplerV0' defines member function with name 'rewind' also defined in its parent struct 'DigitSamplerImpl'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitIOV1.cxx`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitIOV1.cxx:74:22: warning: The class 'DigitSamplerV1' defines member function with name 'rewind' also defined in its parent struct 'DigitSamplerImpl'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitIOV1.h`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitIOV1.h:30:8: warning: The class 'DigitSamplerV1' defines member function with name 'rewind' also defined in its parent struct 'DigitSamplerImpl'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitIOV2.cxx`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitIOV2.cxx:79:22: warning: The class 'DigitSamplerV2' defines member function with name 'rewind' also defined in its parent struct 'DigitSamplerImpl'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitIOV2.h`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitIOV2.h:37:8: warning: The class 'DigitSamplerV2' defines member function with name 'rewind' also defined in its parent struct 'DigitSamplerImpl'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitIOV3.cxx`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitIOV3.cxx:97:22: warning: The class 'DigitSamplerV3' defines member function with name 'rewind' also defined in its parent struct 'DigitSamplerImpl'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitIOV3.h`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitIOV3.h:30:8: warning: The class 'DigitSamplerV3' defines member function with name 'rewind' also defined in its parent struct 'DigitSamplerImpl'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitIOV4.cxx`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitIOV4.cxx:99:22: warning: The class 'DigitSamplerV4' defines member function with name 'rewind' also defined in its parent struct 'DigitSamplerImpl'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitIOV4.h`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitIOV4.h:30:8: warning: The class 'DigitSamplerV4' defines member function with name 'rewind' also defined in its parent struct 'DigitSamplerImpl'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/DigitSink.cxx`

```text
Detectors/MUON/MCH/DevIO/Digits/DigitSink.cxx:135:12: warning: Member variable 'DigitSink::mMaxSize' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/DevIO/Digits/digits-random-generator-workflow.cxx`

```text
Detectors/MUON/MCH/DevIO/Digits/digits-random-generator-workflow.cxx:88:8: warning: The class 'DigitGenerator' defines member function with name 'init' also defined in its parent class 'DigitIOBaseTask'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/digits-sampler-workflow.cxx`

```text
Detectors/MUON/MCH/DevIO/Digits/digits-sampler-workflow.cxx:54:8: warning: The class 'DigitSamplerTask' defines member function with name 'init' also defined in its parent class 'DigitIOBaseTask'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/DevIO/Digits/digits-sink-workflow.cxx`

```text
Detectors/MUON/MCH/DevIO/Digits/digits-sink-workflow.cxx:67:8: warning: The class 'DigitsSinkTask' defines member function with name 'init' also defined in its parent class 'DigitIOBaseTask'. [duplInheritedMember]
```

#### `Detectors/MUON/MCH/Evaluation/src/CompareTask.cxx`

```text
Detectors/MUON/MCH/Evaluation/src/CompareTask.cxx:33:14: warning: Member variable 'CompareTask::mApplyTrackSelection' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Evaluation/src/CompareTask.cxx:33:14: warning: Member variable 'CompareTask::mPrecision' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Evaluation/src/CompareTask.cxx:33:14: warning: Member variable 'CompareTask::mPrintDiff' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Evaluation/src/CompareTask.cxx:33:14: warning: Member variable 'CompareTask::mPrintAll' is not initialized in the constructor. [uninitMemberVar]
Detectors/MUON/MCH/Evaluation/src/CompareTask.cxx:33:14: warning: Member variable 'CompareTask::mNofDifferences' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/Geometry/Transformer/src/ClusterTransformerSpec.cxx`

```text
Detectors/MUON/MCH/Geometry/Transformer/src/ClusterTransformerSpec.cxx:80:29: style: Same iterators expression are used for algorithm. [sameIteratorExpression]
```

#### `Detectors/MUON/MCH/Geometry/Transformer/src/convert-geometry.cxx`

```text
Detectors/MUON/MCH/Geometry/Transformer/src/convert-geometry.cxx:206:23: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `Detectors/MUON/MCH/GlobalMapping/src/global-mapper.cxx`

```text
Detectors/MUON/MCH/GlobalMapping/src/global-mapper.cxx:270:5: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `Detectors/MUON/MCH/Mapping/cli/export-to-tree.cxx`

```text
Detectors/MUON/MCH/Mapping/cli/export-to-tree.cxx:121:27: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `Detectors/MUON/MCH/Mapping/test/src/InputDocument.h`

```text
Detectors/MUON/MCH/Mapping/test/src/InputDocument.h:24:7: warning: Class 'InputDocument < rapidjson :: FileReadStream >' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
Detectors/MUON/MCH/Mapping/test/src/InputDocument.h:24:7: warning: Class 'InputDocument < rapidjson :: FileReadStream >' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
Detectors/MUON/MCH/Mapping/test/src/InputDocument.h:24:7: warning: Class 'InputDocument' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
Detectors/MUON/MCH/Mapping/test/src/InputDocument.h:24:7: warning: Class 'InputDocument' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `Detectors/MUON/MCH/Mapping/test/src/TestParameters.cxx`

```text
Detectors/MUON/MCH/Mapping/test/src/TestParameters.cxx:77:10: warning: Uninitialized variable: r [uninitvar]
```

#### `Detectors/MUON/MCH/Raw/Decoder/src/BareGBTDecoder.h`

```text
Detectors/MUON/MCH/Raw/Decoder/src/BareGBTDecoder.h:85:28: warning: Member variable 'BareGBTDecoder::mOrbit' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/Raw/Decoder/src/PayloadDecoder.h`

```text
Detectors/MUON/MCH/Raw/Decoder/src/PayloadDecoder.h:56:20: warning: Member variable 'PayloadDecoder::mOrbit' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/Raw/Encoder/Digit/digits-to-raw.cxx`

```text
Detectors/MUON/MCH/Raw/Encoder/Digit/digits-to-raw.cxx:116:5: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `Detectors/MUON/MCH/Raw/Encoder/Payload/BareElinkEncoder.h`

```text
Detectors/MUON/MCH/Raw/Encoder/Payload/BareElinkEncoder.h:106:38: warning: Member variable 'ElinkEncoder::mElinkId' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/Workflow/src/DataDecoderSpec.cxx`

```text
Detectors/MUON/MCH/Workflow/src/DataDecoderSpec.cxx:74:3: warning: Member variable 'DataDecoderTask::mErrorLogFrequency' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/MUON/MCH/Workflow/src/cru-page-reader-workflow.cxx`

```text
Detectors/MUON/MCH/Workflow/src/cru-page-reader-workflow.cxx:305:9: error: Common realloc mistake: 'outBuf' nulled but not freed upon failure [memleakOnRealloc]
Detectors/MUON/MCH/Workflow/src/cru-page-reader-workflow.cxx:552:7: error: Common realloc mistake: 'buf' nulled but not freed upon failure [memleakOnRealloc]
Detectors/MUON/MCH/Workflow/src/cru-page-reader-workflow.cxx:79:18: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/MUON/MCH/Workflow/src/cru-page-reader-workflow.cxx:105:18: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/MUON/MCH/Workflow/src/cru-page-reader-workflow.cxx:121:18: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/MUON/MCH/Workflow/src/cru-page-reader-workflow.cxx:210:18: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSBadMapCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSBadMapCalibDevice.h:35:12: warning: Member variable 'PHOSBadMapCalibDevice::mBadMapDiff' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSHGLGRatioCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSHGLGRatioCalibDevice.h:43:12: warning: Member variable 'PHOSHGLGRatioCalibDevice::mRatioDiff' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSPedestalCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSPedestalCalibDevice.h:35:12: warning: Member variable 'PHOSPedestalCalibDevice::mPedDiff' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSRunbyrunCalibDevice.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/PHOSRunbyrunCalibDevice.h:37:3: warning: Member variable 'PHOSRunbyrunCalibDevice::mRunByRun' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/PHOS/calib/include/PHOSCalibWorkflow/TurnOnHistos.h`

```text
Detectors/PHOS/calib/include/PHOSCalibWorkflow/TurnOnHistos.h:42:3: warning: Member variable 'TurnOnHistos::mGoodMap' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/calib/include/PHOSCalibWorkflow/TurnOnHistos.h:42:3: warning: Member variable 'TurnOnHistos::mNoisyMap' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/PHOS/reconstruction/include/PHOSReconstruction/AltroDecoder.h`

```text
Detectors/PHOS/reconstruction/include/PHOSReconstruction/AltroDecoder.h:89:3: warning: Member variable 'AltroDecoder::mddl' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/AltroDecoder.h:89:3: warning: Member variable 'AltroDecoder::mTRUDigits' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h`

```text
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mFirstElememtInEvent' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mLastElementInEvent' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mxMax' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mzMax' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::meMax' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mxMaxPrev' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mzMaxPrev' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mdx' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mdz' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mdxprev' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mdzprev' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mA' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mxB' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mzB' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mfijx' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mfijz' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mfijr' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mfij' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/reconstruction/include/PHOSReconstruction/Clusterer.h:34:3: warning: Member variable 'Clusterer::mMaxAt' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/PHOS/reconstruction/include/PHOSReconstruction/RawBuffer.h`

```text
Detectors/PHOS/reconstruction/include/PHOSReconstruction/RawBuffer.h:32:3: warning: Member variable 'RawBuffer::mDataWords' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/PHOS/reconstruction/include/PHOSReconstruction/RawPayload.h`

```text
Detectors/PHOS/reconstruction/include/PHOSReconstruction/RawPayload.h:40:3: warning: Member variable 'RawPayload::mNumberOfPages' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h`

```text
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNModules' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAngle' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mPHOSAngle' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mPHOSParams' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mPHOSATBParams' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCrystalShift' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCryCellShift' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mModuleCenter' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mModuleAngle' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mStripHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAirCellHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mWrappedHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mSupportPlateHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mSupportPlateInHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCrystalHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAirGapLed' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mStripWallWidthOut' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mStripWallWidthIn' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mTyvecThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mTSupport1HalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mTSupport2HalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mPreampHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mPinDiodeHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mOuterThermoParams' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCoolerHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAirGapHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mInnerThermoHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAlCoverParams' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFiberGlassHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mInnerThermoWidthX' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mInnerThermoWidthY' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mInnerThermoWidthZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAirGapWidthX' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAirGapWidthY' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAirGapWidthZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCoolerWidthX' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCoolerWidthY' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCoolerWidthZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAlCoverThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mOuterThermoWidthXUp' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mOuterThermoWidthXLow' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mOuterThermoWidthY' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mOuterThermoWidthZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAlFrontCoverX' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAlFrontCoverZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFiberGlassSup2X' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFiberGlassSup1X' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFrameHeight' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFrameThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAirSpaceFeeX' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAirSpaceFeeZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mAirSpaceFeeY' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mTCables2HalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mTCables1HalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mWarmUpperThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mWarmBottomThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mWarmAlCoverWidthX' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mWarmAlCoverWidthY' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mWarmAlCoverWidthZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mWarmAlCoverHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mWarmThermoHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFiberGlassSup1Y' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFiberGlassSup2Y' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mTSupportDist' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mTSupport1Thickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mTSupport2Thickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mTSupport1Width' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mTSupport2Width' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFrameXHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFrameZHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFrameXPosition' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFrameZPosition' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFGupXHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFGupXPosition' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFGupZHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFGupZPosition' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFGlowXHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFGlowXPosition' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFGlowZHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFGlowZPosition' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFEEAirHalfSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mFEEAirPosition' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mEMCParams' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mIPtoOuterCoverDistance' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mIPtoCrystalSurface' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mSupportPlateThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mzAirTightBoxToTopModuleDist' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mATBoxWall' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNCellsXInStrip' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNCellsZInStrip' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNStripX' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNStripZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNTSupports' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNPhi' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mNz' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mRailOuterSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mRailPart1' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mRailPart2' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mRailPart3' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mRailPos' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mRailLength' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mDistanceBetwRails' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mRailsDistanceFromIP' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mRailRoadSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCradleWallThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mModuleCraddleGap' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCradleWall' is not initialized in the constructor. [uninitMemberVar]
Detectors/PHOS/simulation/include/PHOSSimulation/GeometryParams.h:29:3: warning: Member variable 'GeometryParams::mCradleWheel' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/PHOS/workflow/include/PHOSWorkflow/ClusterizerSpec.h`

```text
Detectors/PHOS/workflow/include/PHOSWorkflow/ClusterizerSpec.h:43:3: warning: Member variable 'ClusterizerSpec::mL1phase' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Passive/src/Compensator.cxx`

```text
Detectors/Passive/src/Compensator.cxx:337:10: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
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

#### `Detectors/Raw/TFReaderDD/src/TFReaderSpec.cxx`

```text
Detectors/Raw/TFReaderDD/src/TFReaderSpec.cxx:329:104: warning: Either the condition 'mFileFetcher' is redundant or there is possible null pointer dereference: mFileFetcher. [nullPointerRedundantCheck]
```

#### `Detectors/Raw/src/rawfileSplit.cxx`

```text
Detectors/Raw/src/rawfileSplit.cxx:197:13: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `Detectors/TOF/base/include/TOFBase/CalibTOFapi.h`

```text
Detectors/TOF/base/include/TOFBase/CalibTOFapi.h:42:3: warning: Member variable 'CalibTOFapi::mTimeStamp' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/base/include/TOFBase/Digit.h`

```text
Detectors/TOF/base/include/TOFBase/Digit.h:33:3: warning: Member variable 'Digit::mTDC' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/base/include/TOFBase/Digit.h:33:3: warning: Member variable 'Digit::mTOT' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/base/src/Utils.cxx`

```text
Detectors/TOF/base/src/Utils.cxx:358:10: warning: fscanf() without field width limits can crash with huge input data. [invalidscanf]
```

#### `Detectors/TOF/calibration/include/TOFCalibration/TOFCalibCollector.h`

```text
Detectors/TOF/calibration/include/TOFCalibration/TOFCalibCollector.h:74:3: warning: Member variable 'TOFCalibCollector::mEntries' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/calibration/include/TOFCalibration/TOFChannelCalibrator.h`

```text
Detectors/TOF/calibration/include/TOFCalibration/TOFChannelCalibrator.h:65:3: warning: Member variable 'TOFChannelData::mV2Bin' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/calibration/include/TOFCalibration/TOFChannelCalibrator.h:65:3: warning: Member variable 'TOFChannelData::mChannelDist' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/calibration/include/TOFCalibration/TOFFEElightConfig.h`

```text
Detectors/TOF/calibration/include/TOFCalibration/TOFFEElightConfig.h:55:3: warning: Member variable 'TOFFEEmapHVConfig::mHVstat' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/calibration/src/TOFChannelCalibrator.cxx`

```text
Detectors/TOF/calibration/src/TOFChannelCalibrator.cxx:751:19: warning: If resource allocation fails, then there is a possible null pointer dereference: f [nullPointerOutOfResources]
Detectors/TOF/calibration/src/TOFChannelCalibrator.cxx:753:16: warning: If resource allocation fails, then there is a possible null pointer dereference: f [nullPointerOutOfResources]
```

#### `Detectors/TOF/calibration/testWorkflow/DataGeneratorSpec.h`

```text
Detectors/TOF/calibration/testWorkflow/DataGeneratorSpec.h:96:3: warning: Member variable 'TFProcessorCalibInfoTOF::mChannelShifts' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/compression/include/TOFCompression/Compressor.h`

```text
Detectors/TOF/compression/include/TOFCompression/Compressor.h:37:3: warning: Member variable 'Compressor::mDecoderBufferSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/compression/include/TOFCompression/Compressor.h:37:3: warning: Member variable 'Compressor::mDecoderRDH' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/compression/include/TOFCompression/Compressor.h:37:3: warning: Member variable 'Compressor::mEncoderBufferSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/compression/include/TOFCompression/Compressor.h:37:3: warning: Member variable 'Compressor::mEncoderBufferSizeInt' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/compression/include/TOFCompression/Compressor.h:37:3: warning: Member variable 'Compressor::mEncoderRDH' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/compression/include/TOFCompression/Compressor.h:37:3: warning: Member variable 'Compressor::mEventCounter' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/compression/include/TOFCompression/Compressor.h:37:3: warning: Member variable 'Compressor::mFatalCounter' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/compression/include/TOFCompression/Compressor.h:37:3: warning: Member variable 'Compressor::mErrorCounter' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/compression/include/TOFCompression/Compressor.h:37:18: warning: Class 'Compressor' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
Detectors/TOF/compression/include/TOFCompression/Compressor.h:37:18: warning: Class 'Compressor' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `Detectors/TOF/compression/include/TOFCompression/CompressorTask.h`

```text
Detectors/TOF/compression/include/TOFCompression/CompressorTask.h:36:3: warning: Member variable 'CompressorTask::mOutputBufferSize' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/compression/src/Compressor.cxx`

```text
Detectors/TOF/compression/src/Compressor.cxx:764:5: warning: %u in format string (no. 3) requires 'unsigned int' but the argument type is 'signed int'. [invalidPrintfArgType_uint]
Detectors/TOF/compression/src/Compressor.cxx:822:9: warning: %u in format string (no. 2) requires 'unsigned int' but the argument type is 'signed int'. [invalidPrintfArgType_uint]
Detectors/TOF/compression/src/Compressor.cxx:1414:5: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
Detectors/TOF/compression/src/Compressor.cxx:1418:7: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
```

#### `Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C`

```text
Detectors/TOF/prototyping/ConvertRun2CalibrationToO2.C:75:28: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TOF/reconstruction/include/TOFReconstruction/Clusterer.h`

```text
Detectors/TOF/reconstruction/include/TOFReconstruction/Clusterer.h:42:3: warning: Member variable 'Clusterer::mContributingDigit' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/reconstruction/include/TOFReconstruction/Clusterer.h:42:3: warning: Member variable 'Clusterer::mNumberOfContributingDigits' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/reconstruction/include/TOFReconstruction/Clusterer.h:42:3: warning: Member variable 'Clusterer::mIsNoisy' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/reconstruction/include/TOFReconstruction/CosmicProcessor.h`

```text
Detectors/TOF/reconstruction/include/TOFReconstruction/CosmicProcessor.h:35:3: warning: Member variable 'CosmicProcessor::mCounters' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/reconstruction/include/TOFReconstruction/DecoderBase.h`

```text
Detectors/TOF/reconstruction/include/TOFReconstruction/DecoderBase.h:39:3: warning: Member variable 'DecoderBaseT::mDecoderBufferSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/reconstruction/include/TOFReconstruction/DecoderBase.h:39:3: warning: Member variable 'DecoderBaseT::mDecoderRDH' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/reconstruction/include/TOFReconstruction/DecoderBase.h:39:3: warning: Member variable 'DecoderBaseT::mDecoderSaveBuffer' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/reconstruction/src/Encoder.cxx`

```text
Detectors/TOF/reconstruction/src/Encoder.cxx:396:12: warning: Uninitialized variable: bcFirstWin [uninitvar]
```

#### `Detectors/TOF/simulation/include/TOFSimulation/Detector.h`

```text
Detectors/TOF/simulation/include/TOFSimulation/Detector.h:72:3: warning: Member variable 'Detector::mHits' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TOF/workflow/src/file-proxy.cxx`

```text
Detectors/TOF/workflow/src/file-proxy.cxx:39:3: warning: Member variable 'FileProxyTask::mBuffer' is not initialized in the constructor. [uninitMemberVar]
Detectors/TOF/workflow/src/file-proxy.cxx:195:19: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFDigitWriterSplitterSpec.h`

```text
Detectors/TOF/workflowIO/include/TOFWorkflowIO/TOFDigitWriterSplitterSpec.h:84:5: error: Non-local variable 'mPHeader' will use pointer to local variable 'header'. [danglingLifetime]
```

#### `Detectors/TOF/workflowIO/src/CalibInfoReaderSpec.cxx`

```text
Detectors/TOF/workflowIO/src/CalibInfoReaderSpec.cxx:57:57: warning: fscanf() without field width limits can crash with huge input data. [invalidscanf]
```

#### `Detectors/TPC/base/include/TPCBase/CalArray.h`

```text
Detectors/TPC/base/include/TPCBase/CalArray.h:48:3: warning: Member variable 'CalArray::mPadSubsetNumber' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TPC/base/src/ModelGEM.cxx`

```text
Detectors/TPC/base/src/ModelGEM.cxx:136:15: error: Out of bounds access in 'NumElectrons[NumOfGEMs]', if 'NumElectrons' size is 4 and 'NumOfGEMs' is 4 [containerOutOfBounds]
Detectors/TPC/base/src/ModelGEM.cxx:151:37: error: Out of bounds access in 'NumElectrons[NumOfGEMs]', if 'NumElectrons' size is 4 and 'NumOfGEMs' is 4 [containerOutOfBounds]
```

#### `Detectors/TPC/base/src/Utils.cxx`

```text
Detectors/TPC/base/src/Utils.cxx:61:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TPC/calibration/SpacePoints/include/SpacePoints/ResidualAggregator.h`

```text
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/ResidualAggregator.h:42:3: warning: Member variable 'ResidualsContainer::timeMS' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/ResidualAggregator.h:104:3: warning: Member variable 'ResidualAggregator::mOrbitResetTime' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackInterpolation.h`

```text
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackInterpolation.h:106:3: warning: Member variable 'TrackDataCompact::idxFirstResidual' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackInterpolation.h:106:3: warning: Member variable 'TrackDataCompact::nResiduals' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackInterpolation.h:106:3: warning: Member variable 'TrackDataCompact::sourceId' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackInterpolation.h:169:3: warning: Member variable 'TrackInterpolation::mGeoTRD' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/calibration/SpacePoints/include/SpacePoints/TrackInterpolation.h:169:3: warning: Member variable 'TrackInterpolation::mBz' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TPC/calibration/macro/drawPulser.C`

```text
Detectors/TPC/calibration/macro/drawPulser.C:242:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TPC/calibration/src/IDCCCDBHelper.cxx`

```text
Detectors/TPC/calibration/src/IDCCCDBHelper.cxx:787:10: warning: Uninitialized variable: median [uninitvar]
```

#### `Detectors/TPC/calibration/src/IDCDrawHelper.cxx`

```text
Detectors/TPC/calibration/src/IDCDrawHelper.cxx:84:61: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TPC/calibration/src/IDCFactorization.cxx`

```text
Detectors/TPC/calibration/src/IDCFactorization.cxx:1193:10: error: Uninitialized variable: median [uninitvar]
```

#### `Detectors/TPC/dcs/src/DCSSpec.cxx`

```text
Detectors/TPC/dcs/src/DCSSpec.cxx:56:3: warning: Member variable 'DCSDevice::mCCDBupdateInterval' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/dcs/src/DCSSpec.cxx:56:3: warning: Member variable 'DCSDevice::mFitInterval' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TPC/monitor/src/SimpleEventDisplay.cxx`

```text
Detectors/TPC/monitor/src/SimpleEventDisplay.cxx:99:11: warning: Identical condition 'row<0', second condition is always false [identicalConditionAfterEarlyExit]
Detectors/TPC/monitor/src/SimpleEventDisplay.cxx:99:22: warning: Identical condition 'pad<0', second condition is always false [identicalConditionAfterEarlyExit]
```

#### `Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx`

```text
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:611:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/monitor/src/SimpleEventDisplayGUI.cxx:622:18: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TPC/qc/include/TPCQC/IDCsVsSACs.h`

```text
Detectors/TPC/qc/include/TPCQC/IDCsVsSACs.h:42:3: warning: Member variable 'IDCsVsSACs::mCCDBHelper' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/qc/include/TPCQC/IDCsVsSACs.h:42:3: warning: Member variable 'IDCsVsSACs::mSacCCDBHelper' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TPC/qc/macro/runPID.C`

```text
Detectors/TPC/qc/macro/runPID.C:108:58: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:109:58: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:110:52: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:111:55: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:112:54: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:113:54: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:114:55: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:115:65: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:116:65: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:117:63: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:118:63: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:120:56: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:121:59: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:123:52: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:124:52: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:126:55: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:127:55: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:129:58: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:130:58: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:132:58: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:133:58: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:135:58: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:136:58: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:138:58: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/qc/macro/runPID.C:139:58: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TPC/reconstruction/include/TPCReconstruction/Clusterer.h`

```text
Detectors/TPC/reconstruction/include/TPCReconstruction/Clusterer.h:39:3: warning: Member variable 'Clusterer::mNoiseObject' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/Clusterer.h:39:3: warning: Member variable 'Clusterer::mPedestalObject' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TPC/reconstruction/include/TPCReconstruction/KrBoxClusterFinder.h`

```text
Detectors/TPC/reconstruction/include/TPCReconstruction/KrBoxClusterFinder.h:118:12: warning: Member variable 'KrBoxClusterFinder::mMaxClusterSizeRow' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/KrBoxClusterFinder.h:118:12: warning: Member variable 'KrBoxClusterFinder::mMaxClusterSizePad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/KrBoxClusterFinder.h:120:12: warning: Member variable 'KrBoxClusterFinder::mMaxClusterSizeRow' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/KrBoxClusterFinder.h:120:12: warning: Member variable 'KrBoxClusterFinder::mMaxClusterSizePad' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h`

```text
Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h:63:5: warning: Member variable 'Header::dataType' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h:63:5: warning: Member variable 'Header::reserved_01' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h:63:5: warning: Member variable 'Header::headerVersion' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h:63:5: warning: Member variable 'Header::nWords' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h:63:5: warning: Member variable 'Header::timeStamp_w' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h:63:5: warning: Member variable 'Header::eventCount_w' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h:63:5: warning: Member variable 'Header::reserved_2_w' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/reconstruction/include/TPCReconstruction/RawReader.h:147:78: warning: Either the condition 'mEvents.size()==0' is redundant or expression 'mEvents.begin()' causes access out of bounds. [containerOutOfBounds]
```

#### `Detectors/TPC/reconstruction/src/GBTFrameContainer.cxx`

```text
Detectors/TPC/reconstruction/src/GBTFrameContainer.cxx:107:17: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/GBTFrameContainer.cxx:110:19: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/GBTFrameContainer.cxx:116:17: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/GBTFrameContainer.cxx:123:15: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/GBTFrameContainer.cxx:150:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/GBTFrameContainer.cxx:164:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/GBTFrameContainer.cxx:217:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TPC/reconstruction/src/RawProcessingHelpers.cxx`

```text
Detectors/TPC/reconstruction/src/RawProcessingHelpers.cxx:63:16: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/RawProcessingHelpers.cxx:63:52: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/RawProcessingHelpers.cxx:74:32: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/RawProcessingHelpers.cxx:83:32: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/RawProcessingHelpers.cxx:91:31: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/RawProcessingHelpers.cxx:95:34: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/RawProcessingHelpers.cxx:95:72: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/RawProcessingHelpers.cxx:102:16: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/RawProcessingHelpers.cxx:102:52: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TPC/reconstruction/src/RawReader.cxx`

```text
Detectors/TPC/reconstruction/src/RawReader.cxx:269:13: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/reconstruction/src/RawReader.cxx:366:13: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TPC/simworkflow/src/ChunkedDigitPublisher.cxx`

```text
Detectors/TPC/simworkflow/src/ChunkedDigitPublisher.cxx:200:19: warning: Possible null pointer dereference: chunk [nullPointer]
```

#### `Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C`

```text
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:484:11: warning: Either the condition '!map' is redundant or there is possible null pointer dereference: map. [nullPointerRedundantCheck]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:888:27: warning: Either the condition 'hSC==nullptr' is redundant or there is possible null pointer dereference: hSC. [nullPointerRedundantCheck]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:889:25: warning: Either the condition 'hSC==nullptr' is redundant or there is possible null pointer dereference: hSC. [nullPointerRedundantCheck]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:890:22: warning: Either the condition 'hSC==nullptr' is redundant or there is possible null pointer dereference: hSC. [nullPointerRedundantCheck]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:891:23: warning: Either the condition 'hSC==nullptr' is redundant or there is possible null pointer dereference: hSC. [nullPointerRedundantCheck]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:892:22: warning: Either the condition 'hSC==nullptr' is redundant or there is possible null pointer dereference: hSC. [nullPointerRedundantCheck]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:893:21: warning: Either the condition 'hSC==nullptr' is redundant or there is possible null pointer dereference: hSC. [nullPointerRedundantCheck]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:894:20: warning: Either the condition 'hSC==nullptr' is redundant or there is possible null pointer dereference: hSC. [nullPointerRedundantCheck]
Detectors/TPC/spacecharge/macro/createSCHistosFromHits.C:895:20: warning: Either the condition 'hSC==nullptr' is redundant or there is possible null pointer dereference: hSC. [nullPointerRedundantCheck]
```

#### `Detectors/TPC/workflow/src/CalibProcessingHelper.cxx`

```text
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:342:50: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:349:20: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:349:56: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:373:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:376:46: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:384:30: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:393:30: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:401:29: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:403:32: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:403:70: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TPC/workflow/src/CalibProcessingHelper.cxx:429:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TPC/workflow/src/TPCRefitter.cxx`

```text
Detectors/TPC/workflow/src/TPCRefitter.cxx:66:3: warning: Member variable 'TPCRefitterSpec::mVdriftTB' is not initialized in the constructor. [uninitMemberVar]
Detectors/TPC/workflow/src/TPCRefitter.cxx:66:3: warning: Member variable 'TPCRefitterSpec::mTPCTBBias' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TPC/workflow/src/ZSSpec.cxx`

```text
Detectors/TPC/workflow/src/ZSSpec.cxx:283:50: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TPC/workflow/src/convertDigitsToRawZS.cxx`

```text
Detectors/TPC/workflow/src/convertDigitsToRawZS.cxx:292:3: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `Detectors/TPC/workflow/test/test_TPCWorkflow.cxx`

```text
Detectors/TPC/workflow/test/test_TPCWorkflow.cxx:50:12: warning: Return value of function testTree.release() is not used. [ignoredReturnValue]
```

#### `Detectors/TRD/base/include/TRDBase/Calibrations.h`

```text
Detectors/TRD/base/include/TRDBase/Calibrations.h:55:3: warning: Member variable 'Calibrations::mTimeStamp' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/Calibrations.h:55:3: warning: Member variable 'Calibrations::mChamberCalibrations' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/Calibrations.h:55:3: warning: Member variable 'Calibrations::mLocalGainFactor' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/Calibrations.h:55:3: warning: Member variable 'Calibrations::mPadNoise' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/Calibrations.h:55:3: warning: Member variable 'Calibrations::mChamberStatus' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/Calibrations.h:55:3: warning: Member variable 'Calibrations::mPadStatus' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/Calibrations.h:55:3: warning: Member variable 'Calibrations::mCalOnlineGainTables' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/base/include/TRDBase/GeometryFlat.h`

```text
Detectors/TRD/base/include/TRDBase/GeometryFlat.h:38:3: warning: Member variable 'GeometryFlat::mMatrixIndirection' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/base/include/TRDBase/PadPlane.h`

```text
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mLayer' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mStack' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mLength' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mWidth' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mLengthRim' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mWidthRim' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mLengthOPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mWidthOPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mLengthIPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mWidthIPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mRowSpacing' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mColSpacing' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mNrows' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mNcols' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mTiltingAngle' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mTiltingTan' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mPadRow' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mPadCol' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mPadRowSMOffset' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mAnodeWireOffset' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mInverseLengthIPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mInverseLengthOPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mInverseWidthIPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:36:3: warning: Member variable 'PadPlane::mInverseWidthOPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mLength' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mWidth' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mLengthRim' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mWidthRim' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mLengthOPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mWidthOPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mLengthIPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mWidthIPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mRowSpacing' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mColSpacing' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mNrows' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mNcols' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mTiltingAngle' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mTiltingTan' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mPadRow' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mPadCol' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mPadRowSMOffset' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mAnodeWireOffset' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mInverseLengthIPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mInverseLengthOPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mInverseWidthIPad' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/base/include/TRDBase/PadPlane.h:37:3: warning: Member variable 'PadPlane::mInverseWidthOPad' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/base/include/TRDBase/TrackletTransformer.h`

```text
Detectors/TRD/base/include/TRDBase/TrackletTransformer.h:28:3: warning: Member variable 'TrackletTransformer::mXAnode' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/CalibratorGain.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/CalibratorGain.h:48:3: warning: Member variable 'CalibratorGain::mFitResults' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/CalibratorVdExB.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/CalibratorVdExB.h:63:3: warning: Member variable 'CalibratorVdExB::mFitFunctor' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/CalibratorVdExB.h:63:3: warning: Member variable 'CalibratorVdExB::mParamsStart' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/DCSProcessor.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/DCSProcessor.h:50:3: warning: Member variable 'DCSProcessor::mTRDDCSFedChamberStatus' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/DCSProcessor.h:50:3: warning: Member variable 'DCSProcessor::mGasStartTS' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/DCSProcessor.h:50:3: warning: Member variable 'DCSProcessor::mVoltagesStartTS' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/DCSProcessor.h:50:3: warning: Member variable 'DCSProcessor::mCurrentsStartTS' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/DCSProcessor.h:50:3: warning: Member variable 'DCSProcessor::mEnvStartTS' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/DCSProcessor.h:50:3: warning: Member variable 'DCSProcessor::mFedChamberStatusStartTS' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/DCSProcessor.h:50:3: warning: Member variable 'DCSProcessor::mFedCFGtagStartTS' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/KrClusterFinder.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/KrClusterFinder.h:42:3: warning: Member variable 'KrClusterFinder::mLandauChi2Functor' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h:35:3: warning: Member variable 'PadCalibCCDBBuilder::mDet' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h:35:3: warning: Member variable 'PadCalibCCDBBuilder::mCol' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h:35:3: warning: Member variable 'PadCalibCCDBBuilder::mRow' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h:35:3: warning: Member variable 'PadCalibCCDBBuilder::mAdc' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h:35:3: warning: Member variable 'PadCalibCCDBBuilder::mChi' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h:35:3: warning: Member variable 'PadCalibCCDBBuilder::mSgm' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/PadCalibCCDBBuilder.h:35:3: warning: Member variable 'PadCalibCCDBBuilder::mAmp' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h:57:3: warning: Member variable 'T0Fit::mFitFunctor' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h:57:3: warning: Member variable 'T0Fit::mParamsStart' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/calibration/include/TRDCalibration/T0Fit.h:57:3: warning: Member variable 'T0Fit::t0_chambers' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/calibration/include/TRDCalibration/TrackBasedCalib.h`

```text
Detectors/TRD/calibration/include/TRDCalibration/TrackBasedCalib.h:49:3: warning: Member variable 'TrackBasedCalib::bz' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/macros/CheckNoiseRun.C`

```text
Detectors/TRD/macros/CheckNoiseRun.C:466:3: error: Return value of allocation function 'MakeRunSummary' is not stored. [leakReturnValNotUsed]
Detectors/TRD/macros/CheckNoiseRun.C:471:7: error: Return value of allocation function 'MakeClassSummary' is not stored. [leakReturnValNotUsed]
Detectors/TRD/macros/CheckNoiseRun.C:473:5: error: Return value of allocation function 'MakeClassSummary' is not stored. [leakReturnValNotUsed]
Detectors/TRD/macros/CheckNoiseRun.C:474:5: error: Return value of allocation function 'MakeClassSummary' is not stored. [leakReturnValNotUsed]
Detectors/TRD/macros/CheckNoiseRun.C:475:5: error: Return value of allocation function 'MakeClassSummary' is not stored. [leakReturnValNotUsed]
```

#### `Detectors/TRD/macros/ParseTrapRawOutput.C`

```text
Detectors/TRD/macros/ParseTrapRawOutput.C:32:17: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TRD/macros/convertRun2ToRun3Digits.C`

```text
Detectors/TRD/macros/convertRun2ToRun3Digits.C:105:10: warning: Either the condition 'reader' is redundant or there is possible null pointer dereference: reader. [nullPointerRedundantCheck]
Detectors/TRD/macros/convertRun2ToRun3Digits.C:82:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TRD/macros/convertRun2ToRun3Digits.C:90:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TRD/pid/include/TRDPID/PIDBase.h`

```text
Detectors/TRD/pid/include/TRDPID/PIDBase.h:52:3: warning: Member variable 'PIDBase::mLocalGain' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/qc/include/TRDQC/CoordinateTransformer.h`

```text
Detectors/TRD/qc/include/TRDQC/CoordinateTransformer.h:36:3: warning: Member variable 'ChamberSpacePoint::mX' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/qc/include/TRDQC/CoordinateTransformer.h:36:3: warning: Member variable 'ChamberSpacePoint::mY' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/qc/include/TRDQC/CoordinateTransformer.h:36:3: warning: Member variable 'ChamberSpacePoint::mZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/qc/include/TRDQC/CoordinateTransformer.h:36:3: warning: Member variable 'ChamberSpacePoint::mInDrift' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/qc/include/TRDQC/CoordinateTransformer.h:36:3: warning: Member variable 'ChamberSpacePoint::mID' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/qc/include/TRDQC/CoordinateTransformer.h:36:3: warning: Member variable 'ChamberSpacePoint::mPadrow' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/qc/include/TRDQC/CoordinateTransformer.h:36:3: warning: Member variable 'ChamberSpacePoint::mPadcol' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/qc/include/TRDQC/CoordinateTransformer.h:36:3: warning: Member variable 'ChamberSpacePoint::mTimebin' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/reconstruction/include/TRDReconstruction/CruRawReader.h`

```text
Detectors/TRD/reconstruction/include/TRDReconstruction/CruRawReader.h:44:3: warning: Member variable 'CruRawReader::mHBFPayload' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/reconstruction/include/TRDReconstruction/CruRawReader.h:44:3: warning: Member variable 'CruRawReader::mDataBufferSize' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/reconstruction/include/TRDReconstruction/CruRawReader.h:44:3: warning: Member variable 'CruRawReader::mPreviousHalfCRUHeaderSet' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/reconstruction/include/TRDReconstruction/CruRawReader.h:44:3: warning: Member variable 'CruRawReader::mPreviousDigitHCHeadersvnver' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/reconstruction/include/TRDReconstruction/CruRawReader.h:44:3: warning: Member variable 'CruRawReader::mPreviousDigitHCHeadersvnrver' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/reconstruction/include/TRDReconstruction/CruRawReader.h:44:3: warning: Member variable 'CruRawReader::mCRUEndpoint' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/reconstruction/include/TRDReconstruction/CruRawReader.h:44:3: warning: Member variable 'CruRawReader::mCRUID' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/reconstruction/include/TRDReconstruction/CruRawReader.h:44:3: warning: Member variable 'CruRawReader::mCurrentHalfCRULinkLengths' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/reconstruction/include/TRDReconstruction/CruRawReader.h:44:3: warning: Member variable 'CruRawReader::mCurrentHalfCRULinkErrorFlags' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/reconstruction/src/CruRawReader.cxx`

```text
Detectors/TRD/reconstruction/src/CruRawReader.cxx:203:61: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TRD/simulation/include/TRDSimulation/DiffAndTimeStructEstimator.h`

```text
Detectors/TRD/simulation/include/TRDSimulation/DiffAndTimeStructEstimator.h:31:3: warning: Member variable 'DiffusionAndTimeStructEstimator::mTimeStruct1' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/simulation/include/TRDSimulation/DiffAndTimeStructEstimator.h:31:3: warning: Member variable 'DiffusionAndTimeStructEstimator::mTimeStruct2' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/simulation/include/TRDSimulation/DiffAndTimeStructEstimator.h:31:3: warning: Member variable 'DiffusionAndTimeStructEstimator::mVDlo' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/simulation/include/TRDSimulation/DiffAndTimeStructEstimator.h:31:3: warning: Member variable 'DiffusionAndTimeStructEstimator::mVDhi' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/simulation/include/TRDSimulation/DiffAndTimeStructEstimator.h:31:3: warning: Member variable 'DiffusionAndTimeStructEstimator::mInvBinWidth' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/simulation/include/TRDSimulation/Trap2CRU.h`

```text
Detectors/TRD/simulation/include/TRDSimulation/Trap2CRU.h:38:3: warning: Member variable 'Trap2CRU::mDigitsFile' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/simulation/include/TRDSimulation/Trap2CRU.h:38:3: warning: Member variable 'Trap2CRU::mDigitsTree' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/simulation/include/TRDSimulation/Trap2CRU.h:38:3: warning: Member variable 'Trap2CRU::mTrackletsFile' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/simulation/include/TRDSimulation/Trap2CRU.h:38:3: warning: Member variable 'Trap2CRU::mTrackletsTree' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/simulation/include/TRDSimulation/TrapSimulator.h`

```text
Detectors/TRD/simulation/include/TRDSimulation/TrapSimulator.h:104:3: warning: Member variable 'TrapSimulator::mMcmHeaderEmpty' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/simulation/include/TRDSimulation/TrapSimulator.h:104:3: warning: Member variable 'TrapSimulator::mTrkltWordEmpty' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/simulation/include/TRDSimulation/TrapSimulator.h:104:3: warning: Member variable 'TrapSimulator::mMCMT' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/simulation/include/TRDSimulation/TrapSimulator.h:104:3: warning: Member variable 'TrapSimulator::mInternalFilterRegisters' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/TRD/simulation/src/Trap2CRU.cxx`

```text
Detectors/TRD/simulation/src/Trap2CRU.cxx:462:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TRD/simulation/src/Trap2CRU.cxx:464:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TRD/simulation/src/Trap2CRU.cxx:472:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TRD/simulation/src/Trap2CRU.cxx:474:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/TRD/simulation/src/Trap2CRU.cxx:693:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/TRD/workflow/include/TRDWorkflow/TRDEventDisplayFeedSpec.h`

```text
Detectors/TRD/workflow/include/TRDWorkflow/TRDEventDisplayFeedSpec.h:36:3: warning: Member variable 'TRDEventDisplayFeedSpec::mGeo' is not initialized in the constructor. [uninitMemberVar]
Detectors/TRD/workflow/include/TRDWorkflow/TRDEventDisplayFeedSpec.h:36:3: warning: Member variable 'TRDEventDisplayFeedSpec::mBz' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Upgrades/ALICE3/ECal/base/include/ECalBase/Hit.h`

```text
Detectors/Upgrades/ALICE3/ECal/base/include/ECalBase/Hit.h:31:3: warning: Member variable 'Hit::mCellID' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h`

```text
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mNumberOfRingsA' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mNumberOfRingsC' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mNumberOfSectors' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mDzScint' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mDzPlate' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mEtaMaxA' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mEtaMaxC' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mEtaMinA' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mEtaMinC' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mZA' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mZC' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mPlateBehindA' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mFullContainer' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/FD3/simulation/include/FD3Simulation/Detector.h:50:3: warning: Member variable 'Detector::mTrackData' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Upgrades/ALICE3/FT3/simulation/src/FT3Module.cxx`

```text
Detectors/Upgrades/ALICE3/FT3/simulation/src/FT3Module.cxx:49:30: error: Uninitialized variable: gGeoManager [legacyUninitvar]
Detectors/Upgrades/ALICE3/FT3/simulation/src/FT3Module.cxx:86:30: error: Uninitialized variable: gGeoManager [legacyUninitvar]
```

#### `Detectors/Upgrades/ALICE3/IOTOF/simulation/include/IOTOFSimulation/Layer.h`

```text
Detectors/Upgrades/ALICE3/IOTOF/simulation/include/IOTOFSimulation/Layer.h:25:3: warning: Member variable 'Layer::mInnerRadius' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/IOTOF/simulation/include/IOTOFSimulation/Layer.h:25:3: warning: Member variable 'Layer::mOuterRadius' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/IOTOF/simulation/include/IOTOFSimulation/Layer.h:25:3: warning: Member variable 'Layer::mZLength' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/IOTOF/simulation/include/IOTOFSimulation/Layer.h:25:3: warning: Member variable 'Layer::mX2X0' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/IOTOF/simulation/include/IOTOFSimulation/Layer.h:25:3: warning: Member variable 'Layer::mChipThickness' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h`

```text
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:112:3: warning: Member variable 'MIDLayer::mRadius' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:112:3: warning: Member variable 'MIDLayer::mLength' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:112:3: warning: Member variable 'MIDLayer::mNumber' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:112:3: warning: Member variable 'MIDLayer::mNStaves' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:86:5: warning: Member variable 'Stave::mRadDistance' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:86:5: warning: Member variable 'Stave::mRotAngle' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:86:5: warning: Member variable 'Stave::mLength' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:86:5: warning: Member variable 'Stave::mWidth' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:86:5: warning: Member variable 'Stave::mThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:86:5: warning: Member variable 'Stave::mLayer' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:86:5: warning: Member variable 'Stave::mNumber' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:86:5: warning: Member variable 'Stave::mNModulesZ' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:58:7: warning: Member variable 'Module::mBarSpacing' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:58:7: warning: Member variable 'Module::mBarWidth' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:58:7: warning: Member variable 'Module::mBarLength' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:58:7: warning: Member variable 'Module::mBarThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:58:7: warning: Member variable 'Module::mZOffset' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:58:7: warning: Member variable 'Module::mNBars' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:58:7: warning: Member variable 'Module::mLayer' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:58:7: warning: Member variable 'Module::mStave' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:58:7: warning: Member variable 'Module::mNumber' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:31:9: warning: Member variable 'Sensor::mModuleOffset' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:31:9: warning: Member variable 'Sensor::mWidth' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:31:9: warning: Member variable 'Sensor::mLength' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:31:9: warning: Member variable 'Sensor::mThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:31:9: warning: Member variable 'Sensor::mSpacing' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:31:9: warning: Member variable 'Sensor::mLayer' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:31:9: warning: Member variable 'Sensor::mStave' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:31:9: warning: Member variable 'Sensor::mModule' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/MID/simulation/include/MI3Simulation/MIDLayer.h:31:9: warning: Member variable 'Sensor::mNumber' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h`

```text
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:28:3: warning: Member variable 'Ring::mPosId' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:28:3: warning: Member variable 'Ring::mNTiles' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:28:3: warning: Member variable 'Ring::mRRad' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:28:3: warning: Member variable 'Ring::mRPhot' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:28:3: warning: Member variable 'Ring::mRadThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:28:3: warning: Member variable 'Ring::mPhotThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:75:3: warning: Member variable 'FWDRich::mRmin' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:75:3: warning: Member variable 'FWDRich::mRmax' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:75:3: warning: Member variable 'FWDRich::mZAerogelMin' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:75:3: warning: Member variable 'FWDRich::mDZAerogel' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:75:3: warning: Member variable 'FWDRich::mZArgonMin' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:75:3: warning: Member variable 'FWDRich::mDZArgon' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:75:3: warning: Member variable 'FWDRich::mZSiliconMin' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:75:3: warning: Member variable 'FWDRich::mDZSilicon' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:110:3: warning: Member variable 'BWDRich::mRmin' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:110:3: warning: Member variable 'BWDRich::mRmax' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:110:3: warning: Member variable 'BWDRich::mZAerogelMin' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:110:3: warning: Member variable 'BWDRich::mDZAerogel' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:110:3: warning: Member variable 'BWDRich::mZArgonMin' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:110:3: warning: Member variable 'BWDRich::mDZArgon' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:110:3: warning: Member variable 'BWDRich::mZSiliconMin' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/RICH/simulation/include/RICHSimulation/RICHRing.h:110:3: warning: Member variable 'BWDRich::mDZSilicon' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h`

```text
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mLayerNumber' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mInnerRadius' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mOuterRadius' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mNumberOfModules' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mX2X0' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mChipWidth' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mChipLength' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mChipThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mDeadzoneWidth' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mSensorThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKLayer.h:28:3: warning: Member variable 'TRKLayer::mHalfNumberOfChips' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKServices.h`

```text
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKServices.h:48:3: warning: Member variable 'TRKServices::mColdPlateRMin' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKServices.h:48:3: warning: Member variable 'TRKServices::mColdPlateZLength' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKServices.h:48:3: warning: Member variable 'TRKServices::mColdPlateThickness' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ALICE3/TRK/simulation/include/TRKSimulation/TRKServices.h:48:3: warning: Member variable 'TRKServices::mColdPlateX0' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Upgrades/ALICE3/TRK/simulation/src/TRKLayer.cxx`

```text
Detectors/Upgrades/ALICE3/TRK/simulation/src/TRKLayer.cxx:260:10: error: Uninitialized variable: halfStaveVol [legacyUninitvar]
```

#### `Detectors/Upgrades/ALICE3/macros/plotHits.C`

```text
Detectors/Upgrades/ALICE3/macros/plotHits.C:50:3: warning: Possible null pointer dereference: trkTree [nullPointer]
Detectors/Upgrades/ALICE3/macros/plotHits.C:54:3: warning: Possible null pointer dereference: ft3Tree [nullPointer]
Detectors/Upgrades/ALICE3/macros/plotHits.C:58:3: warning: Possible null pointer dereference: tf3Tree [nullPointer]
Detectors/Upgrades/ALICE3/macros/plotHits.C:60:56: warning: Possible null pointer dereference: trkTree [nullPointer]
```

#### `Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h`

```text
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mEvent' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mTrackID' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mType' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mDetID' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mLayerID' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mSensorID' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mRadius' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mPhi' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mU' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mV' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mPhiBorder1' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:69:5: warning: Member variable 'WorkingHit::mPhiBorder2' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:134:5: warning: Member variable 'StraightLine::mD' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:134:5: warning: Member variable 'StraightLine::mSensorID' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:134:5: warning: Member variable 'StraightLine::mRadius' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:134:5: warning: Member variable 'StraightLine::mPhiTot' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:134:5: warning: Member variable 'StraightLine::mPhi1' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:158:5: warning: Member variable 'Propagator::mBz' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:158:5: warning: Member variable 'Propagator::mSensorID' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:158:5: warning: Member variable 'Propagator::mRadius' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:158:5: warning: Member variable 'Propagator::mPhiTot' is not initialized in the constructor. [uninitMemberVar]
Detectors/Upgrades/ITS3/alignment/include/ITS3Align/MisalignmentHits.h:158:5: warning: Member variable 'Propagator::mPhi1' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/Upgrades/ITS3/alignment/src/MisalignmentManager.cxx`

```text
Detectors/Upgrades/ITS3/alignment/src/MisalignmentManager.cxx:69:35: warning: Either the condition 'origFile==nullptr' is redundant or there is possible null pointer dereference: origFile. [nullPointerRedundantCheck]
```

#### `Detectors/Upgrades/ITS3/macros/test/CheckClustersITS3.C`

```text
Detectors/Upgrades/ITS3/macros/test/CheckClustersITS3.C:82:3: warning: Either the condition 'hitTree!=nullptr' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
Detectors/Upgrades/ITS3/macros/test/CheckClustersITS3.C:83:20: warning: Either the condition 'hitTree!=nullptr' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
Detectors/Upgrades/ITS3/macros/test/CheckClustersITS3.C:84:21: warning: Either the condition 'hitTree!=nullptr' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
```

#### `Detectors/Upgrades/ITS3/macros/test/CompareClustersAndDigits.C`

```text
Detectors/Upgrades/ITS3/macros/test/CompareClustersAndDigits.C:112:3: warning: Either the condition 'hitTree!=nullptr' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
Detectors/Upgrades/ITS3/macros/test/CompareClustersAndDigits.C:113:20: warning: Either the condition 'hitTree!=nullptr' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
Detectors/Upgrades/ITS3/macros/test/CompareClustersAndDigits.C:114:21: warning: Either the condition 'hitTree!=nullptr' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
```

#### `Detectors/Upgrades/ITS3/macros/test/CompareClustersAndDigitsOnChip.C`

```text
Detectors/Upgrades/ITS3/macros/test/CompareClustersAndDigitsOnChip.C:206:3: warning: Either the condition 'hitTree!=nullptr' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
Detectors/Upgrades/ITS3/macros/test/CompareClustersAndDigitsOnChip.C:207:20: warning: Either the condition 'hitTree!=nullptr' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
Detectors/Upgrades/ITS3/macros/test/CompareClustersAndDigitsOnChip.C:208:21: warning: Either the condition 'hitTree!=nullptr' is redundant or there is possible null pointer dereference: hitTree. [nullPointerRedundantCheck]
```

#### `Detectors/Upgrades/ITS3/macros/test/buildMatBudLUT.C`

```text
Detectors/Upgrades/ITS3/macros/test/buildMatBudLUT.C:137:38: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/Upgrades/ITS3/macros/test/buildMatBudLUT.C:161:38: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h`

```text
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:39:3: warning: Member variable 'FwdTrackCovI::sxx' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:39:3: warning: Member variable 'FwdTrackCovI::syy' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:39:3: warning: Member variable 'FwdTrackCovI::sxy' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:39:3: warning: Member variable 'FwdTrackCovI::szz' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:60:3: warning: Member variable 'FwdTrackDeriv::dxdz' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:60:3: warning: Member variable 'FwdTrackDeriv::dydz' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:60:3: warning: Member variable 'FwdTrackDeriv::d2xdz2' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:60:3: warning: Member variable 'FwdTrackDeriv::d2ydz2' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:104:3: warning: Member variable 'FwdDCAFitterN::mNIters' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:104:3: warning: Member variable 'FwdDCAFitterN::mTrPropDone' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:105:3: warning: Member variable 'FwdDCAFitterN::mNIters' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:105:3: warning: Member variable 'FwdDCAFitterN::mTrPropDone' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:841:22: warning: Uninitialized variable: finalZ [uninitvar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:986:9: warning: Uninitialized variable: posX [uninitvar]
Detectors/Vertexing/include/DetectorsVertexing/FwdDCAFitterN.h:994:9: warning: Uninitialized variable: posY [uninitvar]
```

#### `Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h`

```text
Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h:196:3: warning: Member variable 'TrackVF::x' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h:196:3: warning: Member variable 'TrackVF::y' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h:196:3: warning: Member variable 'TrackVF::z' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h:196:3: warning: Member variable 'TrackVF::tgP' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h:196:3: warning: Member variable 'TrackVF::tgL' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h:196:3: warning: Member variable 'TrackVF::cosAlp' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h:196:3: warning: Member variable 'TrackVF::sinAlp' is not initialized in the constructor. [uninitMemberVar]
Detectors/Vertexing/include/DetectorsVertexing/PVertexerHelpers.h:196:3: warning: Member variable 'TrackVF::entry' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ZDC/calib/include/ZDCCalib/WaveformCalibQueue.h`

```text
Detectors/ZDC/calib/include/ZDCCalib/WaveformCalibQueue.h:36:3: warning: Member variable 'WaveformCalibQueue::mTimeLow' is not initialized in the constructor. [uninitMemberVar]
Detectors/ZDC/calib/include/ZDCCalib/WaveformCalibQueue.h:36:3: warning: Member variable 'WaveformCalibQueue::mTimeHigh' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ZDC/calib/include/ZDCCalib/ZDCDCSProcessor.h`

```text
Detectors/ZDC/calib/include/ZDCCalib/ZDCDCSProcessor.h:92:3: warning: Member variable 'ZDCDCSProcessor::mStartTF' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ZDC/calib/src/NoiseCalibEPN.cxx`

```text
Detectors/ZDC/calib/src/NoiseCalibEPN.cxx:33:11: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ZDC/calib/src/NoiseCalibEPN.cxx:202:11: warning: %u in format string (no. 1) requires 'unsigned int' but the argument type is 'const char *'. [invalidPrintfArgType_uint]
Detectors/ZDC/calib/src/NoiseCalibEPN.cxx:202:11: warning: %u in format string (no. 2) requires 'unsigned int' but the argument type is 'const char *'. [invalidPrintfArgType_uint]
Detectors/ZDC/calib/src/NoiseCalibEPN.cxx:202:11: error: printf format string requires 11 parameters but only 9 are given. [wrongPrintfScanfArgNum]
```

#### `Detectors/ZDC/raw/src/RawReaderZDC.cxx`

```text
Detectors/ZDC/raw/src/RawReaderZDC.cxx:51:66: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ZDC/reconstruction/include/ZDCReconstruction/CTFCoder.h`

```text
Detectors/ZDC/reconstruction/include/ZDCReconstruction/CTFCoder.h:233:55: error: Expression '(uint32_t(*channelsHLIt++)<<16)+*channelsHLIt++' depends on order of evaluation of side effects [unknownEvaluationOrder]
Detectors/ZDC/reconstruction/include/ZDCReconstruction/CTFCoder.h:234:55: error: Expression '(uint32_t(*triggersHLIt++)<<16)+*triggersHLIt++' depends on order of evaluation of side effects [unknownEvaluationOrder]
```

#### `Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h`

```text
Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h:66:3: warning: Member variable 'DigiReco::mTS' is not initialized in the constructor. [uninitMemberVar]
Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h:66:3: warning: Member variable 'DigiReco::mOffset' is not initialized in the constructor. [uninitMemberVar]
Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h:66:3: warning: Member variable 'DigiReco::mSource' is not initialized in the constructor. [uninitMemberVar]
Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h:66:3: warning: Member variable 'DigiReco::mNbun' is not initialized in the constructor. [uninitMemberVar]
Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h:66:3: warning: Member variable 'DigiReco::mNsam' is not initialized in the constructor. [uninitMemberVar]
Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h:66:3: warning: Member variable 'DigiReco::mNtot' is not initialized in the constructor. [uninitMemberVar]
Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h:66:3: warning: Member variable 'DigiReco::mIlast' is not initialized in the constructor. [uninitMemberVar]
Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h:66:3: warning: Member variable 'DigiReco::mNint' is not initialized in the constructor. [uninitMemberVar]
Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h:66:3: warning: Member variable 'DigiReco::mFirstSample' is not initialized in the constructor. [uninitMemberVar]
Detectors/ZDC/reconstruction/include/ZDCReconstruction/DigiReco.h:66:3: warning: Member variable 'DigiReco::mLastSample' is not initialized in the constructor. [uninitMemberVar]
```

#### `Detectors/ZDC/reconstruction/src/DigiParser.cxx`

```text
Detectors/ZDC/reconstruction/src/DigiParser.cxx:42:11: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Detectors/ZDC/reconstruction/src/DigiReco.cxx`

```text
Detectors/ZDC/reconstruction/src/DigiReco.cxx:51:11: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:2025:35: error: Using iterator to local container 'tdc' that may be invalid. [invalidContainer]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:1233:11: warning: %u in format string (no. 5) requires 'unsigned int' but the argument type is 'signed int'. [invalidPrintfArgType_uint]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:1239:11: warning: %u in format string (no. 5) requires 'unsigned int' but the argument type is 'signed int'. [invalidPrintfArgType_uint]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:1244:11: warning: %u in format string (no. 5) requires 'unsigned int' but the argument type is 'signed int'. [invalidPrintfArgType_uint]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:1244:11: error: printf format string requires 19 parameters but only 11 are given. [wrongPrintfScanfArgNum]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:1348:11: warning: %u in format string (no. 5) requires 'unsigned int' but the argument type is 'signed int'. [invalidPrintfArgType_uint]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:1354:11: warning: %u in format string (no. 5) requires 'unsigned int' but the argument type is 'signed int'. [invalidPrintfArgType_uint]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:1359:11: warning: %u in format string (no. 5) requires 'unsigned int' but the argument type is 'signed int'. [invalidPrintfArgType_uint]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:1359:11: error: printf format string requires 19 parameters but only 11 are given. [wrongPrintfScanfArgNum]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:2078:9: warning: printf format string requires 8 parameters but 11 are given. [wrongPrintfScanfArgNum]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:2329:13: warning: %f in format string (no. 4) requires 'double' but the argument type is 'signed short'. [invalidPrintfArgType_float]
Detectors/ZDC/reconstruction/src/DigiReco.cxx:2329:13: warning: printf format string requires 4 parameters but 5 are given. [wrongPrintfScanfArgNum]
```

#### `Detectors/ZDC/simulation/src/Digits2Raw.cxx`

```text
Detectors/ZDC/simulation/src/Digits2Raw.cxx:517:9: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
Detectors/ZDC/simulation/src/Digits2Raw.cxx:520:9: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
Detectors/ZDC/simulation/src/Digits2Raw.cxx:523:9: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
Detectors/ZDC/simulation/src/Digits2Raw.cxx:535:11: warning: %d in format string (no. 3) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
```

### EventVisualisation

#### `EventVisualisation/Base/include/EventVisualisationBase/ConfigurationManager.h`

```text
EventVisualisation/Base/include/EventVisualisationBase/ConfigurationManager.h:99:3: warning: Member variable 'ConfigurationManager::mSettingsLoadCounter' is not initialized in the constructor. [uninitMemberVarPrivate]
```

#### `EventVisualisation/DataConverter/include/EventVisualisationDataConverter/VisualisationEventOpenGLSerializer.h`

```text
EventVisualisation/DataConverter/include/EventVisualisationDataConverter/VisualisationEventOpenGLSerializer.h:32:57: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/include/EventVisualisationDataConverter/VisualisationEventOpenGLSerializer.h:33:47: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx`

```text
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:328:3: warning: If memory allocation fails, then there is a possible null pointer dereference: result [nullPointerOutOfMemory]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:329:3: warning: If memory allocation fails, then there is a possible null pointer dereference: result [nullPointerOutOfMemory]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:330:3: warning: If memory allocation fails, then there is a possible null pointer dereference: result [nullPointerOutOfMemory]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:331:3: warning: If memory allocation fails, then there is a possible null pointer dereference: result [nullPointerOutOfMemory]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:332:24: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:339:24: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:427:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:429:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:433:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:435:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:437:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:439:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:441:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:443:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:449:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:453:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:455:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/DataConverter/src/VisualisationEventOpenGLSerializer.cxx:461:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `EventVisualisation/DataConverter/src/converter.cxx`

```text
EventVisualisation/DataConverter/src/converter.cxx:164:77: error: Uninitialized variable: port [uninitvar]
EventVisualisation/DataConverter/src/converter.cxx:164:250: error: Uninitialized variable: limit [uninitvar]
EventVisualisation/DataConverter/src/converter.cxx:164:334: error: Uninitialized variable: folderMode [uninitvar]
EventVisualisation/DataConverter/src/converter.cxx:164:421: error: Uninitialized variable: continuousMode [uninitvar]
```

#### `EventVisualisation/View/src/Screenshot.cxx`

```text
EventVisualisation/View/src/Screenshot.cxx:150:20: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/View/src/Screenshot.cxx:159:20: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
EventVisualisation/View/src/Screenshot.cxx:164:20: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `EventVisualisation/Workflow/include/EveWorkflow/EveConfiguration.h`

```text
EventVisualisation/Workflow/include/EveWorkflow/EveConfiguration.h:67:3: warning: Member variable 'EveConfiguration::configProcessing' is not initialized in the constructor. [uninitMemberVar]
```

#### `EventVisualisation/Workflow/include/EveWorkflow/O2DPLDisplay.h`

```text
EventVisualisation/Workflow/include/EveWorkflow/O2DPLDisplay.h:57:3: warning: Member variable 'O2DPLDisplaySpec::mPrimaryVertexTriggers' is not initialized in the constructor. [uninitMemberVar]
```

### Framework

#### `Framework/AODMerger/src/aodMerger.cxx`

```text
Framework/AODMerger/src/aodMerger.cxx:425:5: warning: Possible null pointer dereference: outputDir [nullPointer]
```

#### `Framework/AnalysisSupport/src/DataInputDirector.cxx`

```text
Framework/AnalysisSupport/src/DataInputDirector.cxx:414:3: warning: Member variable 'CalculateDelta::stop' is not initialized in the constructor. [uninitMemberVar]
```

#### `Framework/AnalysisSupport/src/RNTuplePlugin.cxx`

```text
Framework/AnalysisSupport/src/RNTuplePlugin.cxx:747:29: error: Out of bounds access in expression 'offsets[readEntries+readLast]' because 'offsets' is empty. [containerOutOfBounds]
Framework/AnalysisSupport/src/RNTuplePlugin.cxx:747:63: error: Out of bounds access in expression 'offsets[readEntries]' because 'offsets' is empty. [containerOutOfBounds]
```

#### `Framework/AnalysisSupport/src/TTreePlugin.cxx`

```text
Framework/AnalysisSupport/src/TTreePlugin.cxx:381:3: warning: Member variable 'SingleTreeFileSystem::mTotUncompressedSize' is not initialized in the constructor. [uninitMemberVar]
Framework/AnalysisSupport/src/TTreePlugin.cxx:381:3: warning: Member variable 'SingleTreeFileSystem::mTotCompressedSize' is not initialized in the constructor. [uninitMemberVar]
```

#### `Framework/Core/include/Framework/ASoA.h`

```text
Framework/Core/include/Framework/ASoA.h:1722:1: error: Found an exit path from function with non-void return type that has missing return statement [missingReturn]
Framework/Core/include/Framework/ASoA.h:521:3: warning: Member variable 'ColumnIterator::mCurrent' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/ASoA.h:521:3: warning: Member variable 'ColumnIterator::mCurrentPos' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/ASoA.h:521:3: warning: Member variable 'ColumnIterator::mLast' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/ASoA.h:521:3: warning: Member variable 'ColumnIterator::mColumn' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/ASoA.h:521:3: warning: Member variable 'ColumnIterator::mFirstIndex' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/ASoA.h:521:3: warning: Member variable 'ColumnIterator::mCurrentChunk' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/ASoA.h:521:3: warning: Member variable 'ColumnIterator::mOffset' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/ASoA.h:3935:12: warning: The class 'Filtered' defines member function with name 'begin' also defined in its parent class 'FilteredBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3940:18: warning: The class 'Filtered' defines member function with name 'begin' also defined in its parent class 'FilteredBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:4041:23: warning: The class 'Filtered' defines member function with name 'rawIteratorAt' also defined in its parent class 'FilteredBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:4048:8: warning: The class 'Filtered' defines member function with name 'rawSlice' also defined in its parent class 'FilteredBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:4056:8: warning: The class 'Filtered' defines member function with name 'emptySlice' also defined in its parent class 'FilteredBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:4061:8: warning: The class 'Filtered' defines member function with name 'sliceByCached' also defined in its parent class 'FilteredBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:4066:8: warning: The class 'Filtered' defines member function with name 'sliceByCachedUnsorted' also defined in its parent class 'FilteredBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:4072:8: warning: The class 'Filtered' defines member function with name 'sliceBy' also defined in its parent class 'FilteredBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:4078:8: warning: The class 'Filtered' defines member function with name 'sliceBy' also defined in its parent class 'FilteredBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3373:31: warning: The struct 'JoinFull' defines member variable with name 'originals' also defined in its parent class 'Table'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3374:31: warning: The struct 'JoinFull' defines member variable with name 'originalLabels' also defined in its parent class 'Table'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3384:12: warning: The struct 'JoinFull' defines member function with name 'begin' also defined in its parent class 'Table'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3389:18: warning: The struct 'JoinFull' defines member function with name 'begin' also defined in its parent class 'Table'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3394:8: warning: The struct 'JoinFull' defines member function with name 'sliceByCached' also defined in its parent class 'Table'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3399:8: warning: The struct 'JoinFull' defines member function with name 'sliceByCachedUnsorted' also defined in its parent class 'Table'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3405:8: warning: The struct 'JoinFull' defines member function with name 'sliceBy' also defined in its parent class 'Table'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3410:12: warning: The struct 'JoinFull' defines member function with name 'rawIteratorAt' also defined in its parent class 'Table'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3417:12: warning: The struct 'JoinFull' defines member function with name 'iteratorAt' also defined in its parent class 'Table'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3422:8: warning: The struct 'JoinFull' defines member function with name 'rawSlice' also defined in its parent class 'Table'. [duplInheritedMember]
Framework/Core/include/Framework/ASoA.h:3427:8: warning: The struct 'JoinFull' defines member function with name 'emptySlice' also defined in its parent class 'Table'. [duplInheritedMember]
```

#### `Framework/Core/include/Framework/ASoAHelpers.h`

```text
Framework/Core/include/Framework/ASoAHelpers.h:1030:3: warning: Member variable 'CombinationsBlockFullSameIndexPolicy::mBeginIndex' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/ASoAHelpers.h:217:8: warning: The struct 'CombinationsUpperIndexPolicy' defines member function with name 'addOne' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:261:8: warning: The struct 'CombinationsStrictlyUpperIndexPolicy' defines member function with name 'setTables' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:298:8: warning: The struct 'CombinationsStrictlyUpperIndexPolicy' defines member function with name 'addOne' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:332:8: warning: The struct 'CombinationsFullIndexPolicy' defines member function with name 'addOne' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:373:8: warning: The struct 'CombinationsBlockIndexPolicyBase' defines member function with name 'setTables' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:490:8: warning: The struct 'CombinationsBlockUpperIndexPolicy' defines member function with name 'setTables' also defined in its parent struct 'CombinationsBlockIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:495:8: warning: The struct 'CombinationsBlockUpperIndexPolicy' defines member function with name 'setTables' also defined in its parent struct 'CombinationsBlockIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:490:8: warning: The struct 'CombinationsBlockUpperIndexPolicy' defines member function with name 'setTables' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:513:8: warning: The struct 'CombinationsBlockUpperIndexPolicy' defines member function with name 'addOne' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:605:8: warning: The struct 'CombinationsBlockFullIndexPolicy' defines member function with name 'setTables' also defined in its parent struct 'CombinationsBlockIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:610:8: warning: The struct 'CombinationsBlockFullIndexPolicy' defines member function with name 'setTables' also defined in its parent struct 'CombinationsBlockIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:605:8: warning: The struct 'CombinationsBlockFullIndexPolicy' defines member function with name 'setTables' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:628:8: warning: The struct 'CombinationsBlockFullIndexPolicy' defines member function with name 'addOne' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:851:8: warning: The struct 'CombinationsBlockUpperSameIndexPolicy' defines member function with name 'setRanges' also defined in its parent struct 'CombinationsBlockSameIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:840:8: warning: The struct 'CombinationsBlockUpperSameIndexPolicy' defines member function with name 'setTables' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:865:8: warning: The struct 'CombinationsBlockUpperSameIndexPolicy' defines member function with name 'addOne' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:954:8: warning: The struct 'CombinationsBlockStrictlyUpperSameIndexPolicy' defines member function with name 'setRanges' also defined in its parent struct 'CombinationsBlockSameIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:939:8: warning: The struct 'CombinationsBlockStrictlyUpperSameIndexPolicy' defines member function with name 'setTables' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:968:8: warning: The struct 'CombinationsBlockStrictlyUpperSameIndexPolicy' defines member function with name 'addOne' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:1055:8: warning: The struct 'CombinationsBlockFullSameIndexPolicy' defines member function with name 'setRanges' also defined in its parent struct 'CombinationsBlockSameIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:1044:8: warning: The struct 'CombinationsBlockFullSameIndexPolicy' defines member function with name 'setTables' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
Framework/Core/include/Framework/ASoAHelpers.h:1070:8: warning: The struct 'CombinationsBlockFullSameIndexPolicy' defines member function with name 'addOne' also defined in its parent struct 'CombinationsIndexPolicyBase'. [duplInheritedMember]
```

#### `Framework/Core/include/Framework/BinningPolicy.h`

```text
Framework/Core/include/Framework/BinningPolicy.h:191:21: warning: Identical condition 'N==2', second condition is always false [identicalConditionAfterEarlyExit]
```

#### `Framework/Core/include/Framework/Condition.h`

```text
Framework/Core/include/Framework/Condition.h:24:3: warning: Member variable 'Condition::instance' is not initialized in the constructor. [uninitMemberVar]
```

#### `Framework/Core/include/Framework/DataDescriptorMatcher.inc`

```text
Framework/Core/include/Framework/DataDescriptorMatcher.inc:30:25: warning: Member variable 'VariableContext::mElements' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/DataDescriptorMatcher.inc:30:25: warning: Member variable 'VariableContext::mUpdates' is not initialized in the constructor. [uninitMemberVar]
```

#### `Framework/Core/include/Framework/EmptyFragment.h`

```text
Framework/Core/include/Framework/EmptyFragment.h:27:3: warning: Member variable 'EmptyFragment::mRows' is not initialized in the constructor. [uninitMemberVar]
```

#### `Framework/Core/include/Framework/GroupSlicer.h`

```text
Framework/Core/include/Framework/GroupSlicer.h:41:5: warning: Member variable 'GroupSlicerIterator::mGt' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/GroupSlicer.h:41:5: warning: Member variable 'GroupSlicerIterator::mAt' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/GroupSlicer.h:41:5: warning: Member variable 'GroupSlicerIterator::mSlices' is not initialized in the constructor. [uninitMemberVar]
```

#### `Framework/Core/include/Framework/StepTHn.h`

```text
Framework/Core/include/Framework/StepTHn.h:106:34: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Framework/Core/include/Framework/TableBuilder.h`

```text
Framework/Core/include/Framework/TableBuilder.h:661:3: warning: Member variable 'TableBuilder::mFinalizer' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/include/Framework/TableBuilder.h:661:3: warning: Member variable 'TableBuilder::mDestructor' is not initialized in the constructor. [uninitMemberVar]
```

#### `Framework/Core/include/Framework/Variant.h`

```text
Framework/Core/include/Framework/Variant.h:261:30: warning: Redundant code: Found unused cast of expression 'store'. [constStatement]
```

#### `Framework/Core/src/DPLWebSocket.cxx`

```text
Framework/Core/src/DPLWebSocket.cxx:117:12: warning: Struct 'GUIWebSocketHandler' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
Framework/Core/src/DPLWebSocket.cxx:117:12: warning: Struct 'GUIWebSocketHandler' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
Framework/Core/src/DPLWebSocket.cxx:359:3: warning: If memory allocation fails, then there is a possible null pointer dereference: write_req [nullPointerOutOfMemory]
Framework/Core/src/DPLWebSocket.cxx:371:3: warning: If memory allocation fails, then there is a possible null pointer dereference: write_req [nullPointerOutOfMemory]
Framework/Core/src/DPLWebSocket.cxx:383:3: warning: If memory allocation fails, then there is a possible null pointer dereference: error_rep [nullPointerOutOfMemory]
Framework/Core/src/DPLWebSocket.cxx:562:3: warning: If memory allocation fails, then there is a possible null pointer dereference: write_req [nullPointerOutOfMemory]
Framework/Core/src/DPLWebSocket.cxx:574:3: warning: If memory allocation fails, then there is a possible null pointer dereference: write_req [nullPointerOutOfMemory]
Framework/Core/src/DPLWebSocket.cxx:67:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:72:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:128:28: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:143:21: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:148:21: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:284:22: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:360:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:372:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:384:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:404:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:412:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:438:17: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:563:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/DPLWebSocket.cxx:575:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Framework/Core/src/DataAllocator.cxx`

```text
Framework/Core/src/DataAllocator.cxx:146:3: warning: Either the condition 'cdh' is redundant or there is possible null pointer dereference: dh. [nullPointerRedundantCheck]
Framework/Core/src/DataAllocator.cxx:148:160: warning: Either the condition 'cdh' is redundant or there is possible null pointer dereference: dh. [nullPointerRedundantCheck]
Framework/Core/src/DataAllocator.cxx:169:21: warning: Access of moved variable '('. [accessMoved]
```

#### `Framework/Core/src/DataDescriptorQueryBuilder.cxx`

```text
Framework/Core/src/DataDescriptorQueryBuilder.cxx:130:13: error: Uninitialized variable: currentNumber [uninitvar]
```

#### `Framework/Core/src/DataProcessingDevice.cxx`

```text
Framework/Core/src/DataProcessingDevice.cxx:698:7: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:699:7: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:700:7: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:701:7: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:702:7: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:704:7: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:705:7: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:706:7: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:707:7: warning: If memory allocation fails, then there is a possible null pointer dereference: poller [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:753:9: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:754:9: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:755:9: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:756:9: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:757:9: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:758:9: warning: If memory allocation fails, then there is a possible null pointer dereference: pCtx [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:759:9: warning: If memory allocation fails, then there is a possible null pointer dereference: poller [nullPointerOutOfMemory]
Framework/Core/src/DataProcessingDevice.cxx:2147:21: error: Uninitialized variable: pi [legacyUninitvar]
```

#### `Framework/Core/src/DeviceConfigInfo.cxx`

```text
Framework/Core/src/DeviceConfigInfo.cxx:110:16: warning: Either the condition 'next==nullptr' is redundant or there is pointer arithmetic with NULL pointer. [nullPointerArithmeticRedundantCheck]
```

#### `Framework/Core/src/DeviceMetricsHelper.cxx`

```text
Framework/Core/src/DeviceMetricsHelper.cxx:223:16: warning: Either the condition 'next==nullptr' is redundant or there is pointer arithmetic with NULL pointer. [nullPointerArithmeticRedundantCheck]
```

#### `Framework/Core/src/DeviceSpecHelpers.cxx`

```text
Framework/Core/src/DeviceSpecHelpers.cxx:140:7: warning: If memory allocation fails, then there is a possible null pointer dereference: timer [nullPointerOutOfMemory]
Framework/Core/src/DeviceSpecHelpers.cxx:1420:5: warning: If memory allocation fails, then there is a possible null pointer dereference: argv [nullPointerOutOfMemory]
Framework/Core/src/DeviceSpecHelpers.cxx:1423:7: warning: If memory allocation fails, then there is a possible null pointer dereference: argv [nullPointerOutOfMemory]
Framework/Core/src/DeviceSpecHelpers.cxx:1425:5: warning: If memory allocation fails, then there is a possible null pointer dereference: argv [nullPointerOutOfMemory]
Framework/Core/src/DeviceSpecHelpers.cxx:1453:41: warning: If memory allocation fails, then there is a possible null pointer dereference: argv [nullPointerOutOfMemory]
Framework/Core/src/DeviceSpecHelpers.cxx:478:33: warning: Either the condition 'it!=timeframeOutputs.end()' is redundant or there is possible dereference of an invalid iterator: it+1. [derefInvalidIteratorRedundantCheck]
Framework/Core/src/DeviceSpecHelpers.cxx:480:24: warning: Either the condition 'it!=timeframeOutputs.end()' is redundant or there is possible dereference of an invalid iterator: it+1. [derefInvalidIteratorRedundantCheck]
```

#### `Framework/Core/src/ExpressionJSONHelpers.cxx`

```text
Framework/Core/src/ExpressionJSONHelpers.cxx:100:3: warning: Member variable 'ExpressionReader::hash' is not initialized in the constructor. [uninitMemberVar]
Framework/Core/src/ExpressionJSONHelpers.cxx:100:3: warning: Member variable 'ExpressionReader::index' is not initialized in the constructor. [uninitMemberVar]
```

#### `Framework/Core/src/FreePortFinder.cxx`

```text
Framework/Core/src/FreePortFinder.cxx:39:24: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Framework/Core/src/HTTPParser.cxx`

```text
Framework/Core/src/HTTPParser.cxx:91:12: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/src/HTTPParser.cxx:92:5: warning: If memory allocation fails, then there is a possible null pointer dereference: header [nullPointerOutOfMemory]
Framework/Core/src/HTTPParser.cxx:93:5: warning: If memory allocation fails, then there is a possible null pointer dereference: header [nullPointerOutOfMemory]
Framework/Core/src/HTTPParser.cxx:30:15: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:41:13: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:67:34: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:81:35: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:90:34: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:98:32: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:103:7: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:146:34: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:163:42: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:167:41: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:180:23: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/HTTPParser.cxx:254:42: error: Out of bounds access in expression 'parser->states.back()' because 'parser->states' is empty. [containerOutOfBounds]
```

#### `Framework/Core/src/IndexJSONHelpers.cxx`

```text
Framework/Core/src/IndexJSONHelpers.cxx:47:3: warning: Member variable 'IndexRecordsReader::pos' is not initialized in the constructor. [uninitMemberVar]
```

#### `Framework/Core/src/LifetimeHelpers.cxx`

```text
Framework/Core/src/LifetimeHelpers.cxx:498:45: warning: Access of moved variable 'header'. [accessMoved]
```

#### `Framework/Core/src/TMessageSerializer.cxx`

```text
Framework/Core/src/TMessageSerializer.cxx:30:15: warning: Size of pointer 'data' used instead of size of its data. [pointerSize]
```

#### `Framework/Core/src/WSDriverClient.cxx`

```text
Framework/Core/src/WSDriverClient.cxx:261:3: warning: If memory allocation fails, then there is a possible null pointer dereference: connection [nullPointerOutOfMemory]
Framework/Core/src/WSDriverClient.cxx:268:7: warning: If memory allocation fails, then there is a possible null pointer dereference: this->mAwakeMainThread [nullPointerOutOfMemory]
Framework/Core/src/WSDriverClient.cxx:265:38: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Framework/Core/src/runDataProcessing.cxx`

```text
Framework/Core/src/runDataProcessing.cxx:613:5: warning: If memory allocation fails, then there is a possible null pointer dereference: req [nullPointerOutOfMemory]
Framework/Core/src/runDataProcessing.cxx:1537:16: warning: If memory allocation fails, then there is a possible null pointer dereference: serverContext.asyncLogProcessing [nullPointerOutOfMemory]
Framework/Core/src/runDataProcessing.cxx:473:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/runDataProcessing.cxx:483:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/runDataProcessing.cxx:519:25: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/runDataProcessing.cxx:520:37: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/runDataProcessing.cxx:521:19: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/src/runDataProcessing.cxx:523:14: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Framework/Core/test/benchmark_InputRecord.cxx`

```text
Framework/Core/test/benchmark_InputRecord.cxx:61:12: warning: If memory allocation fails, then there is a possible null pointer dereference: header [nullPointerOutOfMemory]
Framework/Core/test/benchmark_InputRecord.cxx:62:12: warning: If memory allocation fails, then there is a possible null pointer dereference: payload [nullPointerOutOfMemory]
```

#### `Framework/Core/test/test_CCDBFetcher.cxx`

```text
Framework/Core/test/test_CCDBFetcher.cxx:38:11: warning: Unused variable value 'payloadSize' [constStatement]
```

#### `Framework/Core/test/test_DataAllocator.cxx`

```text
Framework/Core/test/test_DataAllocator.cxx:97:57: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Core/test/test_DataAllocator.cxx:102:53: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Framework/Core/test/test_HTTPParser.cxx`

```text
Framework/Core/test/test_HTTPParser.cxx:99:40: warning: If memory allocation fails, then there is a possible null pointer dereference: request [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:111:40: warning: If memory allocation fails, then there is a possible null pointer dereference: request [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:128:40: warning: If memory allocation fails, then there is a possible null pointer dereference: request [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:136:41: warning: If memory allocation fails, then there is a possible null pointer dereference: request2 [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:153:40: warning: If memory allocation fails, then there is a possible null pointer dereference: request [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:171:40: warning: If memory allocation fails, then there is a possible null pointer dereference: request [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:183:53: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:186:38: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:189:40: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:190:81: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:196:53: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:203:7: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer2 [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:205:5: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer2 [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:210:12: warning: If memory allocation fails, then there is a possible null pointer dereference: multiBuffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:217:81: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:218:81: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer2 [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:224:53: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:232:81: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:238:53: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:246:81: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:252:53: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:262:81: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:269:53: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:291:53: warning: If memory allocation fails, then there is a possible null pointer dereference: buffer [nullPointerOutOfMemory]
Framework/Core/test/test_HTTPParser.cxx:211:24: error: If memory allocation fails: pointer addition with NULL pointer. [nullPointerArithmeticOutOfMemory]
```

#### `Framework/Core/test/test_InputRecord.cxx`

```text
Framework/Core/test/test_InputRecord.cxx:70:12: warning: If memory allocation fails, then there is a possible null pointer dereference: header [nullPointerOutOfMemory]
Framework/Core/test/test_InputRecord.cxx:71:12: warning: If memory allocation fails, then there is a possible null pointer dereference: payload [nullPointerOutOfMemory]
```

#### `Framework/Core/test/test_MessageSet.cxx`

```text
Framework/Core/test/test_MessageSet.cxx:83:26: warning: Access of moved variable 'msg'. [accessMoved]
Framework/Core/test/test_MessageSet.cxx:83:42: warning: Access of moved variable 'msg2'. [accessMoved]
Framework/Core/test/test_MessageSet.cxx:104:25: warning: Access of moved variable 'msg'. [accessMoved]
Framework/Core/test/test_MessageSet.cxx:104:41: warning: Access of moved variable 'msg2'. [accessMoved]
Framework/Core/test/test_MessageSet.cxx:107:26: warning: Access of moved variable 'msg'. [accessMoved]
Framework/Core/test/test_MessageSet.cxx:107:42: warning: Access of moved variable 'msg2'. [accessMoved]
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

#### `Framework/DataInspector/src/DISocket.h`

```text
Framework/DataInspector/src/DISocket.h:79:48: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx`

```text
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:3206:53: warning: Assert statement calls a function which may have desired side effects: 'stream'. [assertWithSideEffect]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:5179:34: warning: Either the condition 'parent' is redundant or there is possible null pointer dereference: parent. [nullPointerRedundantCheck]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:1878:0: warning: Redundant code: Found unused function. [constStatement]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:5943:0: warning: Redundant code: Found unused function. [constStatement]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:9951:42: warning: Conversion of char literal '1' to bool always evaluates to true. [incorrectCharBooleanError]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:630:42: error: Null pointer dereference [nullPointer]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:637:42: error: Null pointer dereference [nullPointer]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.cxx:4621:30: error: Null pointer dereference: input [ctunullpointer]
```

#### `Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp`

```text
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:5414:9: warning: Member variable 'ITransientExpression::m_isBinaryExpression' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:5414:9: warning: Member variable 'ITransientExpression::m_result' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3683:9: warning: Member variable 'Optional < ColourMode >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3686:9: warning: Member variable 'Optional < ColourMode >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3688:9: warning: Member variable 'Optional < ColourMode >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3702:9: warning: Member variable 'Optional < ColourMode >::storage' is not initialized in the copy constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3704:9: warning: Member variable 'Optional < ColourMode >::storage' is not initialized in the move constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3683:9: warning: Member variable 'Optional < std :: string >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3686:9: warning: Member variable 'Optional < std :: string >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3688:9: warning: Member variable 'Optional < std :: string >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3702:9: warning: Member variable 'Optional < std :: string >::storage' is not initialized in the copy constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3704:9: warning: Member variable 'Optional < std :: string >::storage' is not initialized in the move constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3683:9: warning: Member variable 'Optional < ReporterSpec >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3686:9: warning: Member variable 'Optional < ReporterSpec >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3688:9: warning: Member variable 'Optional < ReporterSpec >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3702:9: warning: Member variable 'Optional < ReporterSpec >::storage' is not initialized in the copy constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3704:9: warning: Member variable 'Optional < ReporterSpec >::storage' is not initialized in the move constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3683:9: warning: Member variable 'Optional < unsigned int >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3686:9: warning: Member variable 'Optional < unsigned int >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3688:9: warning: Member variable 'Optional < unsigned int >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3702:9: warning: Member variable 'Optional < unsigned int >::storage' is not initialized in the copy constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3704:9: warning: Member variable 'Optional < unsigned int >::storage' is not initialized in the move constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3683:9: warning: Member variable 'Optional < AssertionResult >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3686:9: warning: Member variable 'Optional < AssertionResult >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3688:9: warning: Member variable 'Optional < AssertionResult >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3702:9: warning: Member variable 'Optional < AssertionResult >::storage' is not initialized in the copy constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3704:9: warning: Member variable 'Optional < AssertionResult >::storage' is not initialized in the move constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3683:9: warning: Member variable 'Optional < AssertionStats >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3686:9: warning: Member variable 'Optional < AssertionStats >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3688:9: warning: Member variable 'Optional < AssertionStats >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3702:9: warning: Member variable 'Optional < AssertionStats >::storage' is not initialized in the copy constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3704:9: warning: Member variable 'Optional < AssertionStats >::storage' is not initialized in the move constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3683:9: warning: Member variable 'Optional < BenchmarkStats < std :: chrono :: duration < double , std :: nano > > >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3686:9: warning: Member variable 'Optional < BenchmarkStats < std :: chrono :: duration < double , std :: nano > > >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3688:9: warning: Member variable 'Optional < BenchmarkStats < std :: chrono :: duration < double , std :: nano > > >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3702:9: warning: Member variable 'Optional < BenchmarkStats < std :: chrono :: duration < double , std :: nano > > >::storage' is not initialized in the copy constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3704:9: warning: Member variable 'Optional < BenchmarkStats < std :: chrono :: duration < double , std :: nano > > >::storage' is not initialized in the move constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3683:9: warning: Member variable 'Optional < bazelShardingOptions >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3686:9: warning: Member variable 'Optional < bazelShardingOptions >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3688:9: warning: Member variable 'Optional < bazelShardingOptions >::storage' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3702:9: warning: Member variable 'Optional < bazelShardingOptions >::storage' is not initialized in the copy constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:3704:9: warning: Member variable 'Optional < bazelShardingOptions >::storage' is not initialized in the move constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:4602:17: warning: Member variable 'ResultValueBase < ParseResultType >::m_value' is not initialized in the constructor. [uninitMemberVar]
Framework/Foundation/3rdparty/catch2/catch_amalgamated.hpp:4252:26: warning: The struct 'MessageBuilder' defines member function with name 'operator<<' also defined in its parent struct 'MessageStream'. [duplInheritedMember]
```

#### `Framework/Foundation/src/BacktraceHelpers.cxx`

```text
Framework/Foundation/src/BacktraceHelpers.cxx:104:111: error: Uninitialized variable: exe [uninitvar]
```

#### `Framework/Foundation/src/o2Log.cxx`

```text
Framework/Foundation/src/o2Log.cxx:121:24: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
Framework/Foundation/src/o2Log.cxx:50:5: error: Memory leak: ptxt [memleak]
Framework/Foundation/src/o2Log.cxx:121:18: warning: Uninitialized variable: addr [uninitvar]
```

#### `Framework/Foundation/test/test_CompilerBuiltins.cxx`

```text
Framework/Foundation/test/test_CompilerBuiltins.cxx:33:20: error: Uninitialized variable: b[i] [legacyUninitvar]
```

#### `Framework/GUISupport/src/FrameworkGUIDebugger.cxx`

```text
Framework/GUISupport/src/FrameworkGUIDebugger.cxx:137:31: warning: Either the condition 'historySize' is redundant or there is division by zero at line 137. [zerodivcond]
Framework/GUISupport/src/FrameworkGUIDebugger.cxx:138:30: warning: Either the condition 'historySize' is redundant or there is division by zero at line 138. [zerodivcond]
```

#### `Framework/GUISupport/src/FrameworkGUIDeviceInspector.cxx`

```text
Framework/GUISupport/src/FrameworkGUIDeviceInspector.cxx:72:53: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Framework/GUISupport/src/FrameworkGUIDevicesGraph.cxx`

```text
Framework/GUISupport/src/FrameworkGUIDevicesGraph.cxx:199:3: warning: Member variable 'Node::oldestPossibleInput' is not initialized in the constructor. [uninitMemberVar]
Framework/GUISupport/src/FrameworkGUIDevicesGraph.cxx:199:3: warning: Member variable 'Node::oldestPossibleOutput' is not initialized in the constructor. [uninitMemberVar]
```

#### `Framework/GUISupport/src/SpyService.cxx`

```text
Framework/GUISupport/src/SpyService.cxx:24:13: warning: Member variable 'SpyService::parts' is not initialized in the constructor. [uninitMemberVar]
Framework/GUISupport/src/SpyService.cxx:28:3: warning: Class 'SpyService' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
Framework/GUISupport/src/SpyService.cxx:28:3: warning: Class 'SpyService' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `Framework/Utils/include/DPLUtils/RootTreeWriter.h`

```text
Framework/Utils/include/DPLUtils/RootTreeWriter.h:373:13: warning: Return value of function mTree.release() is not used. [ignoredReturnValue]
```

### GPU

#### `GPU/Common/GPUCommonTransform3D.h`

```text
GPU/Common/GPUCommonTransform3D.h:25:3: warning: Member variable 'Transform3D::m' is not initialized in the constructor. [uninitMemberVar]
```

#### `GPU/GPUTracking/Base/GPUReconstructionConvert.cxx`

```text
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:159:32: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1422:54: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:391:42: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:603:55: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:620:28: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:648:42: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:671:57: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:706:35: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:825:65: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:857:42: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:869:32: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:892:34: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:893:50: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:910:26: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1039:56: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1043:56: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1141:26: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1142:67: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1146:28: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1147:30: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1162:26: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1165:33: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1167:25: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1177:160: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1179:169: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1183:121: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1183:170: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Base/GPUReconstructionConvert.cxx:1189:44: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Base/GPUReconstructionProcessing.cxx`

```text
GPU/GPUTracking/Base/GPUReconstructionProcessing.cxx:92:5: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
```

#### `GPU/GPUTracking/Base/GPUReconstructionProcessing.h`

```text
GPU/GPUTracking/Base/GPUReconstructionProcessing.h:226:12: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Base/opencl/GPUReconstructionOCL.cxx`

```text
GPU/GPUTracking/Base/opencl/GPUReconstructionOCL.cxx:37:23: warning: Member variable 'GPUReconstructionOCL::mOclVersion' is not initialized in the constructor. [uninitMemberVar]
```

#### `GPU/GPUTracking/DataCompression/GPUTPCClusterStatistics.cxx`

```text
GPU/GPUTracking/DataCompression/GPUTPCClusterStatistics.cxx:53:12: warning: Class 'InternalNode' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
GPU/GPUTracking/DataCompression/GPUTPCClusterStatistics.cxx:53:12: warning: Class 'InternalNode' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
```

#### `GPU/GPUTracking/DataCompression/standalone-cluster-dump-entropy-analysed.cxx`

```text
GPU/GPUTracking/DataCompression/standalone-cluster-dump-entropy-analysed.cxx:148:12: warning: Class 'InternalNode' does not have a copy constructor which is recommended since it has dynamic memory/resource management. [noCopyConstructor]
GPU/GPUTracking/DataCompression/standalone-cluster-dump-entropy-analysed.cxx:148:12: warning: Class 'InternalNode' does not have a operator= which is recommended since it has dynamic memory/resource management. [noOperatorEq]
GPU/GPUTracking/DataCompression/standalone-cluster-dump-entropy-analysed.cxx:683:26: warning: Logical conjunction always evaluates to false: separate_sides && !(separate_sectors). [incorrectLogicOperator]
GPU/GPUTracking/DataCompression/standalone-cluster-dump-entropy-analysed.cxx:368:11: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
GPU/GPUTracking/DataCompression/standalone-cluster-dump-entropy-analysed.cxx:554:15: warning: %d in format string (no. 3) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
GPU/GPUTracking/DataCompression/standalone-cluster-dump-entropy-analysed.cxx:581:17: warning: %d in format string (no. 3) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
GPU/GPUTracking/DataCompression/standalone-cluster-dump-entropy-analysed.cxx:269:5: error: Resource leak: fp [resourceLeak]
```

#### `GPU/GPUTracking/DataTypes/GPUOutputControl.h`

```text
GPU/GPUTracking/DataTypes/GPUOutputControl.h:79:40: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/DataTypes/GPUOutputControl.h:80:60: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Definitions/GPUDefConstantsAndSettings.h`

```text
GPU/GPUTracking/Definitions/GPUDefConstantsAndSettings.h:26:4: error: #error You are using the CA GPU tracking without defining the build type (O2/Standalone). If you are running an O2 ROOT macro, please include GPUO2ExternalUser.h first! [preprocessorErrorDirective]
```

#### `GPU/GPUTracking/Global/GPUChain.h`

```text
GPU/GPUTracking/Global/GPUChain.h:80:43: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Global/GPUChainTracking.cxx`

```text
GPU/GPUTracking/Global/GPUChainTracking.cxx:379:84: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTracking.cxx:455:84: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTracking.cxx:756:40: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTracking.cxx:971:84: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:1164:15: warning: Identical inner 'if' condition is always true. [identicalInnerCondition]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:210:48: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:232:64: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:237:64: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:248:42: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:250:39: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:264:42: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:315:65: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:461:77: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:633:87: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:636:92: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:754:97: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:1238:60: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:1238:99: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:1315:29: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingClusterizer.cxx:1341:87: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:53:71: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:209:6: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:256:88: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:286:75: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:354:77: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:364:77: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:370:90: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:392:77: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:403:77: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:414:90: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingCompression.cxx:65:26: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:201:85: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:70:36: warning: If resource allocation fails, then there is a possible null pointer dereference: fp2 [nullPointerOutOfResources]
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:71:36: warning: If resource allocation fails, then there is a possible null pointer dereference: fp2 [nullPointerOutOfResources]
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:77:15: warning: If resource allocation fails, then there is a possible null pointer dereference: fp [nullPointerOutOfResources]
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:91:42: warning: If resource allocation fails, then there is a possible null pointer dereference: fp2 [nullPointerOutOfResources]
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:100:13: warning: If resource allocation fails, then there is a possible null pointer dereference: fp [nullPointerOutOfResources]
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:109:10: warning: If resource allocation fails, then there is a possible null pointer dereference: fp [nullPointerOutOfResources]
GPU/GPUTracking/Global/GPUChainTrackingDebugAndProfiling.cxx:110:10: warning: If resource allocation fails, then there is a possible null pointer dereference: fp2 [nullPointerOutOfResources]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingIO.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:241:37: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:102:20: warning: Uninitialized variable: ptrs [uninitvar]
GPU/GPUTracking/Global/GPUChainTrackingIO.cxx:102:26: warning: Uninitialized variable: sizes [uninitvar]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:114:81: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:355:80: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:295:83: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingMerger.cxx:309:83: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingRefit.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingRefit.cxx:36:80: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingSectorTracker.cxx:113:91: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:183:81: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/Global/GPUChainTrackingTRD.cxx:184:93: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx`

```text
GPU/GPUTracking/Global/GPUChainTrackingTransformation.cxx:48:83: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h`

```text
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mISH' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mFirstRow' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mLastRow' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mStartRow' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mEndRow' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mCurrIH' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mGo' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mStage' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mNHits' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mNHitsEndRow' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mNMissed' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mLastY' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
GPU/GPUTracking/SectorTracker/GPUTPCTrackletConstructor.h:44:25: warning: Member variable 'GPUTPCThreadMemory::mLastZ' is not assigned a value in 'GPUTPCThreadMemory::operator='. [operatorEqVarError]
```

#### `GPU/GPUTracking/Standalone/Benchmark/standalone.cxx`

```text
GPU/GPUTracking/Standalone/Benchmark/standalone.cxx:767:7: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `GPU/GPUTracking/Standalone/tools/GPUExtractPbPbCollision.h`

```text
GPU/GPUTracking/Standalone/tools/GPUExtractPbPbCollision.h:75:3: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
GPU/GPUTracking/Standalone/tools/GPUExtractPbPbCollision.h:112:7: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
GPU/GPUTracking/Standalone/tools/GPUExtractPbPbCollision.h:112:7: warning: %d in format string (no. 4) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
GPU/GPUTracking/Standalone/tools/GPUExtractPbPbCollision.h:112:7: warning: %d in format string (no. 5) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
GPU/GPUTracking/Standalone/tools/GPUExtractPbPbCollision.h:127:3: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
```

#### `GPU/GPUTracking/Standalone/tools/dumpTRDClusterMatrices.C`

```text
GPU/GPUTracking/Standalone/tools/dumpTRDClusterMatrices.C:88:18: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/display/backend/GPUDisplayBackend.cxx`

```text
GPU/GPUTracking/display/backend/GPUDisplayBackend.cxx:69:12: warning: Identical condition and return expression 'retVal', return value is always 0 [identicalConditionAfterEarlyExit]
GPU/GPUTracking/display/backend/GPUDisplayBackend.cxx:75:32: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/display/backend/GPUDisplayBackend.cxx:83:18: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx`

```text
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mVertexShader' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mFragmentShader' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mVertexShaderTexture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mVertexShaderPassthrough' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mFragmentShaderTexture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mFragmentShaderText' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mGeometryShader' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mShaderProgram' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mShaderProgramText' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mShaderProgramTexture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mShaderProgramField' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mVertexArray' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mIndirectId' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mModelViewProjId' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mColorId' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mModelViewProjIdTexture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mAlphaIdTexture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mModelViewProjIdText' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mColorIdText' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mSPIRVModelViewBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mSPIRVColorBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mFieldModelViewBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mFieldModelConstantsBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mSolenoidSegmentsBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mSolenoidParameterizationBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mDipoleSegmentsBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::mDipoleParameterizationBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::VAO_text' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::VBO_text' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::VAO_texture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::VBO_texture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::VAO_field' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:818:26: warning: Member variable 'GPUDisplayBackendOpenGL::VBO_field' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mVertexShader' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mFragmentShader' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mVertexShaderTexture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mVertexShaderPassthrough' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mFragmentShaderTexture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mFragmentShaderText' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mGeometryShader' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mShaderProgram' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mShaderProgramText' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mShaderProgramTexture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mShaderProgramField' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mVertexArray' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mIndirectId' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mModelViewProjId' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mColorId' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mModelViewProjIdTexture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mAlphaIdTexture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mModelViewProjIdText' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mColorIdText' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mSPIRVModelViewBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mSPIRVColorBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mFieldModelViewBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mFieldModelConstantsBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mSolenoidSegmentsBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mSolenoidParameterizationBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mDipoleSegmentsBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::mDipoleParameterizationBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::VAO_text' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::VBO_text' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::VAO_texture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::VBO_texture' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::VAO_field' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendOpenGL.cxx:58:26: warning: Member variable 'GPUDisplayBackendOpenGL::VBO_field' is not initialized in the constructor. [uninitMemberVar]
```

#### `GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx`

```text
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx:47:26: warning: Member variable 'GPUDisplayBackendVulkan::mGraphicsFamily' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx:47:26: warning: Member variable 'GPUDisplayBackendVulkan::mVBO' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx:47:26: warning: Member variable 'GPUDisplayBackendVulkan::mIndirectCommandBuffer' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/backend/GPUDisplayBackendVulkan.cxx:47:26: warning: Member variable 'GPUDisplayBackendVulkan::mMixingTextureVertexArray' is not initialized in the constructor. [uninitMemberVar]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontend.h`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontend.h:34:3: warning: Member variable 'GPUDisplayFrontend::mMouseDnX' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/frontend/GPUDisplayFrontend.h:34:3: warning: Member variable 'GPUDisplayFrontend::mMouseDnY' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/frontend/GPUDisplayFrontend.h:34:3: warning: Member variable 'GPUDisplayFrontend::mMouseMvX' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/frontend/GPUDisplayFrontend.h:34:3: warning: Member variable 'GPUDisplayFrontend::mMouseMvY' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/frontend/GPUDisplayFrontend.h:59:30: warning: The class 'GPUDisplayFrontend' defines member function with name 'getFrontend' also defined in its parent class 'GPUDisplayFrontendInterface'. [duplInheritedMember]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontendGlfw.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontendGlfw.cxx:50:25: warning: Member variable 'GPUDisplayFrontendGlfw::mWindow' is not initialized in the constructor. [uninitMemberVar]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx:56:28: warning: Member variable 'GPUDisplayFrontendWayland::mPool' is not initialized in the constructor. [uninitMemberVar]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendWayland.cxx:56:28: warning: Member variable 'GPUDisplayFrontendWayland::mBuffer' is not initialized in the constructor. [uninitMemberVar]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontendX11.cxx`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontendX11.cxx:180:48: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendX11.cxx:243:118: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/display/frontend/GPUDisplayFrontendX11.cxx:318:75: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/display/frontend/GPUDisplayFrontendX11.h`

```text
GPU/GPUTracking/display/frontend/GPUDisplayFrontendX11.h:52:12: warning: The class 'GPUDisplayFrontendX11' defines member variable with name 'mDisplay' also defined in its parent class 'GPUDisplayFrontend'. [duplInheritedMember]
```

#### `GPU/GPUTracking/qa/GPUQA.cxx`

```text
GPU/GPUTracking/qa/GPUQA.cxx:2758:27: warning: Comparison of a boolean expression with an integer. [compareBoolExpressionWithInt]
GPU/GPUTracking/qa/GPUQA.cxx:2014:13: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
```

#### `GPU/GPUTracking/utils/makefile_opencl_compiler.cxx`

```text
GPU/GPUTracking/utils/makefile_opencl_compiler.cxx:195:9: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
GPU/GPUTracking/utils/makefile_opencl_compiler.cxx:219:5: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
```

#### `GPU/GPUTracking/utils/opencl_obtain_program.h`

```text
GPU/GPUTracking/utils/opencl_obtain_program.h:50:7: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
GPU/GPUTracking/utils/opencl_obtain_program.h:75:7: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
GPU/GPUTracking/utils/opencl_obtain_program.h:30:44: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
GPU/GPUTracking/utils/opencl_obtain_program.h:48:44: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/utils/strtag.h`

```text
GPU/GPUTracking/utils/strtag.h:40:22: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/GPUTracking/utils/threadserver.h`

```text
GPU/GPUTracking/utils/threadserver.h:145:37: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `GPU/TPCFastTransformation/BandMatrixSolver.h`

```text
GPU/TPCFastTransformation/BandMatrixSolver.h:127:17: error: Uninitialized variable: m [legacyUninitvar]
GPU/TPCFastTransformation/BandMatrixSolver.h:147:17: error: Uninitialized variable: m [legacyUninitvar]
```

#### `GPU/Workflow/src/GPUWorkflowPipeline.cxx`

```text
GPU/Workflow/src/GPUWorkflowPipeline.cxx:199:43: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

### Generators

#### `Generators/include/Generators/GeneratorTParticle.h`

```text
Generators/include/Generators/GeneratorTParticle.h:62:3: warning: Member variable 'GeneratorTParticle::mTParticles' is not initialized in the constructor. [uninitMemberVar]
```

#### `Generators/src/GeneratorFromFile.cxx`

```text
Generators/src/GeneratorFromFile.cxx:278:21: warning: Either the condition 'tracks' is redundant or there is possible null pointer dereference: tracks. [nullPointerRedundantCheck]
```

### Steer

#### `Steer/include/Steer/HitProcessingManager.h`

```text
Steer/include/Steer/HitProcessingManager.h:78:3: warning: Member variable 'HitProcessingManager::mNumberOfCollisions' is not initialized in the constructor. [uninitMemberVarPrivate]
```

#### `Steer/include/Steer/MCKinematicsReader.h`

```text
Steer/include/Steer/MCKinematicsReader.h:170:26: warning: Either the condition 'mTracks[source][event]==nullptr' is redundant or there is possible null pointer dereference: mTracks[source][event]. [nullPointerRedundantCheck]
Steer/include/Steer/MCKinematicsReader.h:167:22: warning: Either the condition 'mTracks[source].size()==0' is redundant or expression 'mTracks[source][event]' causes access out of bounds. [containerOutOfBounds]
```

#### `Steer/include/Steer/O2MCApplicationEvalMat.h`

```text
Steer/include/Steer/O2MCApplicationEvalMat.h:39:3: warning: Member variable 'O2MCApplicationEvalMat::mMaterialBudgetMap' is not initialized in the constructor. [uninitMemberVar]
```

### Utilities

#### `Utilities/DataSampling/src/DataSamplingConditionNConsecutive.cxx`

```text
Utilities/DataSampling/src/DataSamplingConditionNConsecutive.cxx:38:3: warning: Member variable 'DataSamplingConditionNConsecutive::mSamplesNumber' is not initialized in the constructor. [uninitMemberVar]
Utilities/DataSampling/src/DataSamplingConditionNConsecutive.cxx:38:3: warning: Member variable 'DataSamplingConditionNConsecutive::mCycleSize' is not initialized in the constructor. [uninitMemberVar]
```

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

#### `Utilities/EPNMonitoring/src/EPNstderrMonitor.cxx`

```text
Utilities/EPNMonitoring/src/EPNstderrMonitor.cxx:182:32: warning: Potentially invalid type conversion in old-style C cast, clarify/fix with C++ cast [dangerousTypeCast]
```

#### `Utilities/Mergers/test/benchmark_Types.cxx`

```text
Utilities/Mergers/test/benchmark_Types.cxx:538:5: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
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

#### `Utilities/rANS/benchmarks/bench_ransTPC.cxx`

```text
Utilities/rANS/benchmarks/bench_ransTPC.cxx:371:43: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
Utilities/rANS/benchmarks/bench_ransTPC.cxx:368:46: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```

#### `Utilities/rANS/include/rANS/internal/containers/AlignedArray.h`

```text
Utilities/rANS/include/rANS/internal/containers/AlignedArray.h:48:20: warning: Member variable 'AlignedArrayIterator::mContainer' is not initialized in the constructor. [uninitMemberVar]
Utilities/rANS/include/rANS/internal/containers/AlignedArray.h:50:20: warning: Member variable 'AlignedArrayIterator::mContainer' is not initialized in the constructor. [uninitMemberVar]
```

#### `Utilities/rANS/include/rANS/internal/containers/Container.h`

```text
Utilities/rANS/include/rANS/internal/containers/Container.h:102:40: warning: The class 'VectorContainer' defines member function with name 'operator[]' also defined in its parent class 'Container'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/containers/Container.h:104:36: warning: The class 'VectorContainer' defines member function with name 'getOffset' also defined in its parent class 'Container'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/containers/Container.h:129:40: warning: The class 'SparseVectorContainer' defines member function with name 'operator[]' also defined in its parent class 'Container'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/containers/Container.h:133:36: warning: The class 'SparseVectorContainer' defines member function with name 'getOffset' also defined in its parent class 'Container'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/containers/Container.h:157:40: warning: The class 'HashContainer' defines member function with name 'operator[]' also defined in its parent class 'Container'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/containers/Container.h:159:36: warning: The class 'HashContainer' defines member function with name 'getOffset' also defined in its parent class 'Container'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/containers/Container.h:189:40: warning: The class 'SetContainer' defines member function with name 'operator[]' also defined in its parent class 'Container'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/containers/Container.h:191:36: warning: The class 'SetContainer' defines member function with name 'getOffset' also defined in its parent class 'Container'. [duplInheritedMember]
```

#### `Utilities/rANS/include/rANS/internal/encode/EncoderSymbolMapper.h`

```text
Utilities/rANS/include/rANS/internal/encode/EncoderSymbolMapper.h:154:34: warning: The class 'EncoderSymbolMapper' defines member function with name 'unpackSymbols' also defined in its parent class 'EncoderSymbolMapperInterface'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/encode/EncoderSymbolMapper.h:161:34: warning: The class 'EncoderSymbolMapper' defines member function with name 'unpackSymbols' also defined in its parent class 'EncoderSymbolMapperInterface'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/encode/EncoderSymbolMapper.h:307:34: warning: The class 'EncoderSymbolMapper' defines member function with name 'unpackSymbols' also defined in its parent class 'EncoderSymbolMapperInterface'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/encode/EncoderSymbolMapper.h:327:34: warning: The class 'EncoderSymbolMapper' defines member function with name 'unpackSymbols' also defined in its parent class 'EncoderSymbolMapperInterface'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/encode/EncoderSymbolMapper.h:195:34: warning: The class 'EncoderSymbolMapper' defines member function with name 'unpackSymbols' also defined in its parent class 'EncoderSymbolMapperInterface'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/encode/EncoderSymbolMapper.h:202:34: warning: The class 'EncoderSymbolMapper' defines member function with name 'unpackSymbols' also defined in its parent class 'EncoderSymbolMapperInterface'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/encode/EncoderSymbolMapper.h:237:34: warning: The class 'EncoderSymbolMapper' defines member function with name 'unpackSymbols' also defined in its parent class 'EncoderSymbolMapperInterface'. [duplInheritedMember]
Utilities/rANS/include/rANS/internal/encode/EncoderSymbolMapper.h:253:34: warning: The class 'EncoderSymbolMapper' defines member function with name 'unpackSymbols' also defined in its parent class 'EncoderSymbolMapperInterface'. [duplInheritedMember]
```

#### `Utilities/rANS/test/test_ransSerialize.cxx`

```text
Utilities/rANS/test/test_ransSerialize.cxx:157:7: error: Unhandled exception thrown in function declared not to throw exceptions. [throwInNoexceptFunction]
```

### macro

#### `macro/analyzeDigitLabels.C`

```text
macro/analyzeDigitLabels.C:284:14: warning: Possible null pointer dereference if the default parameter value is used: detname [nullPointerDefaultArg]
```

#### `macro/analyzeOriginHits.C`

```text
macro/analyzeOriginHits.C:197:19: warning: Identical condition 'hitmask==0', second condition is always false [identicalConditionAfterEarlyExit]
```

#### `macro/compareTOFDigits.C`

```text
macro/compareTOFDigits.C:60:10: warning: Either the condition 'row2lastSize==0' is redundant, otherwise there is negative array index -1. [negativeContainerIndex]
```

#### `macro/duplicateHits.C`

```text
macro/duplicateHits.C:178:52: warning: Conversion of string literal "RECREATE" to bool always evaluates to true. [incorrectStringBooleanError]
```

#### `macro/run_rawdecoding_its.C`

```text
macro/run_rawdecoding_its.C:81:7: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
```

#### `macro/run_rawdecoding_mft.C`

```text
macro/run_rawdecoding_mft.C:81:7: warning: %d in format string (no. 1) requires 'int' but the argument type is 'unsigned int'. [invalidPrintfArgType_sint]
```

### run

#### `run/O2HitMerger.h`

```text
run/O2HitMerger.h:126:3: warning: Member variable 'O2HitMerger::mOutFile' is not initialized in the constructor. [uninitMemberVar]
run/O2HitMerger.h:126:3: warning: Member variable 'O2HitMerger::mOutTree' is not initialized in the constructor. [uninitMemberVar]
run/O2HitMerger.h:126:3: warning: Member variable 'O2HitMerger::mMCHeaderOnlyOutFile' is not initialized in the constructor. [uninitMemberVar]
run/O2HitMerger.h:126:3: warning: Member variable 'O2HitMerger::mMCHeaderTree' is not initialized in the constructor. [uninitMemberVar]
```

#### `run/O2SimDeviceRunner.cxx`

```text
run/O2SimDeviceRunner.cxx:278:25: error: Unhandled exception thrown in function that is an entry point. [throwInEntryPoint]
```
