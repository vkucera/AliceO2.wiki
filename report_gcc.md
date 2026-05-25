# Report from GCC

To access the full raw file, add `.md` in the URL.

## Summary

### Per category

| category | issues |
|---|---|
| `-Wreorder`         | 5 |
| `-Wsign-compare`    | 1 |
| `-Wunused-variable` | 1 |
| total               | 7 |

### Per directory, per line

| directory | issues | issues per 1000 lines |
|---|---|---|
| [`Framework`](#framework) | 7 | 0.066 |
| total                     | 7 | 0.00765 |

## Issues

### Framework

#### `Framework/Core/include/Framework/DataProcessingStates.h`

```text
Framework/Core/include/Framework/DataProcessingStates.h:185:56: warning: 'o2::framework::DataProcessingStates::getTimestamp' will be initialized after [-Wreorder]
Framework/Core/include/Framework/DataProcessingStates.h:152:23: warning:   'std::atomic<long unsigned int> o2::framework::DataProcessingStates::statesSize' [-Wreorder]
Framework/Core/include/Framework/DataProcessingStates.h:53:3: warning:   when initialized here [-Wreorder]
Framework/Core/include/Framework/DataProcessingStates.h:209:24: warning: 'o2::framework::DataProcessingStates::updatedMetricsLapse' will be initialized after [-Wreorder]
Framework/Core/include/Framework/DataProcessingStates.h:156:40: warning:   'std::array<char, 262144> o2::framework::DataProcessingStates::store' [-Wreorder]
```

#### `Framework/Core/src/DevicesManager.cxx`

```text
Framework/Core/src/DevicesManager.cxx:29:23: warning: comparison of integer expressions of different signedness: 'int' and 'std::vector<o2::framework::DeviceSpec>::size_type' {aka 'long unsigned int'} [-Wsign-compare]
Framework/Core/src/DevicesManager.cxx:65:8: warning: unused variable 'r' [-Wunused-variable]
```
