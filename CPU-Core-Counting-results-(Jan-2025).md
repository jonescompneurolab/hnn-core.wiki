Here are results that illustrate the logic behind our new CPU core detection (including hardware-threading) and selection, based on https://github.com/jonescompneurolab/hnn-core/pull/871 , specifically this comment: https://github.com/jonescompneurolab/hnn-core/pull/871#issuecomment-2542373540 .

## Test script

For all the below, I've shown the results of running the following script, which will run if you switch to the `brown-ccv/gui-mpi-available-cores` branch:

```{python}
#!/usr/bin/env python

from hnn_core.parallel_backends import _determine_cores_hwthreading
import psutil

### Get all counts of the machine #############################################

# "Logical" count: This should include hardware-threaded cores as separate cores, if they're available.
print(f"psutil.cpu_count(logical=True) = {psutil.cpu_count(logical=True)}")

# "Physical" count: This should NOT include hardware-threaded cores as separate cores, even if they're available.
print(f"psutil.cpu_count(logical=False) = {psutil.cpu_count(logical=False)}")

# "Affinity" count: This should return the Logical count, except on MacOS where it doesn't work, and except on Oscar/HPC where it returns your requested allocation number of cores.
try:
    print(f"len(psutil.Process().cpu_affinity()) = {len(psutil.Process().cpu_affinity())}")
except AttributeError as e:
    print(e)

### Compare all cases of our core detection function ##########################

# This is the default case, and should return the Logical or Affinity depending on platform.
print(f"_determine_cores_hwthreading(enable_hwthreading=True, sensible_default_cores=False) = {_determine_cores_hwthreading(enable_hwthreading=True, sensible_default_cores=False)}")

# This should return the Physical count
print(f"_determine_cores_hwthreading(enable_hwthreading=False, sensible_default_cores=False) = {_determine_cores_hwthreading(enable_hwthreading=False, sensible_default_cores=False)}")
print(f"_determine_cores_hwthreading(enable_hwthreading=True, sensible_default_cores=True) = {_determine_cores_hwthreading(enable_hwthreading=True, sensible_default_cores=True)}")
print(f"_determine_cores_hwthreading(enable_hwthreading=False, sensible_default_cores=True) = {_determine_cores_hwthreading(enable_hwthreading=False, sensible_default_cores=True)}")
```

## MacOS (Intel)
- Hardware details:
    - OS: MacOS 15.0.1
    - CPU: 2.3 GHz Quad-Core Intel Core i5 (MacBook Pro 2018, so probably i5-8259U. 4 physical cores, 8 logical cores ("threads") via Intel Hyperthreading)

- Test script output:
```
psutil.cpu_count(logical=True) = 8
psutil.cpu_count(logical=False) = 4
'Process' object has no attribute 'cpu_affinity'
_determine_cores_hwthreading(enable_hwthreading=True, sensible_default_cores=False) = [8, True]
_determine_cores_hwthreading(enable_hwthreading=False, sensible_default_cores=False) = [4, False]
_determine_cores_hwthreading(enable_hwthreading=True, sensible_default_cores=True) = [7, True]
_determine_cores_hwthreading(enable_hwthreading=False, sensible_default_cores=True) = [3, False]
```

## MacOS (Apple Silicon)

- Hardware details:
    - OS: MacOS 15.2
    - CPU: Apple M4 Pro (12 cores, no hardware-threading capability)

- Test script output:
```
psutil.cpu_count(logical=True) = 12
psutil.cpu_count(logical=False) = 12
'Process' object has no attribute 'cpu_affinity'
_determine_cores_hwthreading(enable_hwthreading=True, sensible_default_cores=False) = [12, False]
_determine_cores_hwthreading(enable_hwthreading=False, sensible_default_cores=False) = [12, False]
_determine_cores_hwthreading(enable_hwthreading=True, sensible_default_cores=True) = [11, False]
_determine_cores_hwthreading(enable_hwthreading=False, sensible_default_cores=True) = [11, False]
```

## Linux (Intel)

## Oscar HPC (Intel)

## Windows (TBD)