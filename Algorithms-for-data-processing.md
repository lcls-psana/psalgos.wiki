
***

### Objective

Python is slow for big data processing. Libraries like numpy, scipy, etc. with backend in C++ allow to speedup large array data processing. There are some algorithms in LCLS applications which are not implemented or implemented differently in regular libraries. Package psalgos is aimed to fill a gap in missing algorithms for LCLS Photon Science data processing. It provides access to algorithms in user interface on python, fast code processing on C++, and exploits cython as a wrapper of C++ for python.

***
### Documentation
See package documentation on https://lcls-psana.github.io/psalgos/