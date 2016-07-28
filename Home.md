# versalignLib

**versalignLib** creates shared objects for Alignment Kernel implementations using various parallelization technologies.

### Reference implemenation
Built on top of **versalignLib** is a reference implementation that shows you

* how you can check for support of the technologies utilized by a given Kernel during runtime (e.g. AVX2 instruction support by your CPU). 
* how to setup parameters, setup loggers and instantiate Kernels
* how to read in fasta-files and align them using a Kernel
* how to print Kernel output to a file
* how to time various Kernels using various thread timing courses

# Runtimes

### Stable runtime

### Thread series

The following measurements were calculated on a 2x Intel(R) Xeon(R) CPU E5-2640 0 @ 2.50GHz machine with 128GB RAM memory. The AVX2 Kernel currently does not support multi-threading and thus was excluded from the measurement.

![versalignLib thread timing series](https://ibin.co/2pceOAXFZpYw.png)