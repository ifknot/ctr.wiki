## Speed up GNU make

To speed up builds  use make -j*N* where *N* is the number of parallel builds.

Real world testing seems to result in a rule-of-thumb of *N* = (virtual) cores + 1

e.g. hyperthreading quad core
```
make -j9
```
> Beyond this the overheads of thread management slow the make process

### Persistent settings

To get these settings persistent, just add in to .bashrc or .bash_profile:

```
NB_CORES=$(grep -c '^processor' /proc/cpuinfo)
export MAKEFLAGS="-j$((NB_CORES+1)) -l${NB_CORES}"
```
e.g. hyperthreading quad core will now *default* to ```-j9```
```
make
```