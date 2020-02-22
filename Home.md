
# Welcome to the ADOL-C home page




## Introduction

The package ADOL-C (*A*utomatic *D*ifferentiation by *O*ver*L*oading in *C*++) facilitates the evaluation of first and higher derivatives of vector functions that are defined by computer programs written in C or C++. The resulting derivative evaluation routines may be called from C/C++, Fortran, or any other language that can be linked with C.

The numerical values of derivative vectors are obtained free of truncation errors at a small multiple of the run time and randomly accessed memory of the given function evaluation program. 




## Functionality

ADOL-C uses the operator overloading concept to compute in forward and reverse mode of automatic differentiation:

    * derivatives of any order
    * one-sided derivatives in non-smooth cases (e.g. evaluation of fabs)

for a function that is given as a C/C++ code. The user has to make a few modifications to the evaluation code:

    * redeclare type of all variables that are involved in the evaluation code (active variables) to the new type adouble,
    * mark the evaluation section,
    * specify independent and dependent variables and pass their values,
    * recompile the code and link the ADOL-C library.


ADOL-C provides:

    * convenient drivers for common differentiation tasks,
    * application oriented drivers, e.g.
         * for the computation of sparsity patterns
         * for ordinary differential equations
         * for the calculation of full higher-derivative tensors
    * advanced automatic differentiation, i.e.
          * optimal checkpointing for time integrations
          * adapted automatic differentiation of fixpoint iterations
    * parallel automatic differentiation of MPI and OpenMP parallel programs

The operator overloading is used to produce the tape, an internal representation of the evaluation section marked for differentiation. For each operation on the tape

    * truncated Taylor series are propagated in the forward mode
    * the corresponding adjoint operations are performed on the adjoint variables in the reverse mode.




## Download

ADOL-C is written in C++ and is released as open source code under the [Eclipse Public License (EPL)](http://www.opensource.org/licenses/EPL-1.0) or the [GNU  General Public License (GPL)](http://www.opensource.org/licenses/gpl-2.0.php). It is available from the COIN-OR initiative.

Latest stable: ![](http://www.coin-or.org/LatestRelease/ADOL-C-latest-stable.png)

Latest release: ![](http://www.coin-or.org/LatestRelease/ADOL-C-latest-release.png)

[Download ADOL-C](http://www.coin-or.org/download/source/ADOL-C/)  (source tarballs). You can also obtain the ADOL-C code via Subversion. Please refer to the [Installation Instructions](https://projects.coin-or.org/BuildTools/) for COIN projects.

Individual files can also be obtained from the svn web interface (see the "Browse Source" button above). 

A zip file containing the latest version for Microsoft Visual C++ can be found [here](http://www2.math.uni-paderborn.de/index.php?id=12067&L=1?format=raw), where also precompiled libraries and examples are provided.



## Please Cite Us

We provide this program in the hope that it may be useful to others, and we would very much like to hear about your experience with it.  If you found it helpful and are using it within our software, we encourage you to add your feedback to these wiki-based webpages, [Success Stories](./SuccessStories).

Since a lot of time and effort has gone into the development of ADOL-C, *please cite the following publication if you are using ADOL-C for your own research*:

A. Walther und A. Griewank: Getting started with ADOL-C. In U. Naumann und O. Schenk, Combinatorial Scientific Computing, Chapman-Hall CRC Computational Science, pp. 181-202 (2012).


## Documentation


## Documentation

The PDF version of the ADOL-C documentation can be downloaded [here](https://projects.coin-or.org/ADOL-C/browser/trunk/ADOL-C/doc/adolc-manual.pdf?format=raw)



## Further Information
```
<a href="http://list.coin-or.org/mailman/listinfo/adol-c">Mailing List</a>
```

[Success Stories](./SuccessStories)

[Papers related to ADOL-C](./ADOL-CPapers)

```
<a href="https://plus.google.com/104951971193034754671" rel="publisher">Google+</a>
```