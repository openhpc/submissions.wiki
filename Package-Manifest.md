OpenHPC v1.1.1 contains the following packages:

## Administrative Tools

| RPM Package Name                                                                                                                                                                         | Version | Info/URL                                                                                              |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|-------------------------------------------------------------------------------------------------------|
| conman-ohpc                                                                                                                                                                              | 0.2.7   | ConMan: The Console Manager. http://dun.github.io/conman                                              |
| docs-ohpc                                                                                                                                                                                | 1.1.1   | OpenHPC documentation. https://github.com/openhpc/ohpc                                                |
| examples-ohpc                                                                                                                                                                            | 1.3     | Example source code and templates for use within OpenHPC environment. https://github.com/openhpc/ohpc |
| ganglia-ohpc                                                                                                                                                                             | 3.7.2   | Distributed Monitoring System. http://ganglia.sourceforge.net                                         |
| genders-ohpc                                                                                                                                                                             | 1.22    | Static cluster configuration database. https://github.com/chaos/genders                               |
| lmod-defaults-gnu-impi-ohpc lmod-defaults-gnu-mvapich2-ohpc lmod-defaults-gnu-openmpi-ohpc lmod-defaults-intel-impi-ohpc lmod-defaults-intel-mvapich2-ohpc lmod-defaults-intel-ompi-ohpc | 1.2     | OpenHPC default login environments. https://github.com/openhpc/ohpc                                   |
| lmod-ohpc                                                                                                                                                                                | 6.0.24  | Lua based Modules (lmod). https://github.com/TACC/Lmod                                                |
| losf-ohpc                                                                                                                                                                                | 0.53.0  | A Linux operating system framework for managing HPC clusters.  https://github.com/hpcsi/losf          |
| mrsh-ohpc                                                                                                                                                                                | 2.7     | Remote shell program that uses munge authentication. https://github.com/chaos/mrsh                    |
| nagios-ohpc                                                                                                                                                                              | 4.1.1   | Nagios monitors hosts and services and yells if something breaks. http://www.nagios.org               |
| nagios-plugins-ohpc                                                                                                                                                                      | 2.1.1   | Host/service/network monitoring program plugins for Nagios. https://www.nagios-plugins.org            |
| ohpc-release                                                                                                                                                                             | 1.1     | OpenHPC release files. https://github.com/openhpc/ohpc                                                |
| pdsh-ohpc                                                                                                                                                                                | 2.31    | Parallel remote shell program. http://sourceforge.net/projects/pdsh                                   |
| prun-ohpc                                                                                                                                                                                | 1.0     | Convenience utility for parallel job launch. https://github.com/openhpc/ohpc                          |


## Provisioning Tools

| RPM Package Name               | Version | Info/URL                                                          |
|--------------------------------|---------|-------------------------------------------------------------------|
| warewulf-cluster-node-ohpc     | 3.6     | Tools used for clustering with Warewulf.  http://warewulf.lbl.gov |
| warewulf-cluster-ohpc          | 3.6     | Tools used for clustering with Warewulf.  http://warewulf.lbl.gov |
| warewulf-common-ohpc           | 3.6     | A suite of tools for clustering.  http://warewulf.lbl.gov         |
| warewulf-ipmi-ohpc             | 3.6     | IPMI Module for Warewulf.  http://warewulf.lbl.gov                |
| warewulf-nhc-ohpc              | 1.4.1   | Warewulf Node Health Check System.  http://warewulf.lbl.gov       |
| warewulf-provision-ohpc        | 3.6     | Warewulf - Provisioning Module.  http://warewulf.lbl.gov          |
| warewulf-provision-server-ohpc | 3.6     | Warewulf - Provisioning Module - Server.  http://warewulf.lbl.gov |
| warewulf-vnfs-ohpc             | 3.6     | Warewulf VNFS Module.  http://warewulf.lbl.gov                    |


## Resource Management Tools

| RPM Package Name          | Version | Info/URL                                                                               |
|---------------------------|---------|----------------------------------------------------------------------------------------|
| munge-ohpc                | 0.5.11  | MUNGE authentication service. http://dun.github.io/munge                               |
| slurm-devel-ohpc          | 15.08.7 | Development package for Slurm. http://slurm.schedmd.com                                |
| slurm-munge-ohpc          | 15.08.7 | Slurm authentication and crypto implementation using Munge. http://slurm.schedmd.com   |
| slurm-ohpc                | 15.08.7 | Slurm Workload Manager. http://slurm.schedmd.com                                       |
| slurm-pam_slurm-ohpc      | 15.08.7 | PAM module for restricting access to compute nodes via Slurm. http://slurm.schedmd.com |
| slurm-perlapi-ohpc        | 15.08.7 | Perl API to Slurm. http://slurm.schedmd.com                                            |
| slurm-plugins-ohpc        | 15.08.7 | Slurm plugins (loadable shared objects). http://slurm.schedmd.com                      |
| slurm-sjobexit-ohpc       | 15.08.7 | Slurm job exit code management tools. http://slurm.schedmd.com                         |
| slurm-sjstat-ohpc         | 15.08.7 | Perl tool to print Slurm job state information. http://slurm.schedmd.com               |
| slurm-slurmdb-direct-ohpc | 15.08.7 | Wrappers to write directly to the slurmdb. http://slurm.schedmd.com                    |
| slurm-slurmdbd-ohpc       | 15.08.7 | Slurm database daemon. http://slurm.schedmd.com                                        |
| slurm-sql-ohpc            | 15.08.7 | Slurm SQL support. http://slurm.schedmd.com                                            |
| slurm-torque-ohpc         | 15.08.7 | Torque/PBS wrappers for transition from Torque/PBS to Slurm. http://slurm.schedmd.com  |

## Compiler Toolchains

| RPM Package Name           | Version | Info/URL                                                                                        |
|----------------------------|---------|-------------------------------------------------------------------------------------------------|
| gnu-compilers-ohpc         | 5.3.0   | The GNU C Compiler and Support Files. http://gcc.gnu.org                                        |
| intel-compilers-devel-ohpc | 2016    | OpenHPC compatability package for Intel(R) Parallel Studio XE.  https://github.com/openhpc/ohpc |

## MPI Families

| RPM Package Name                       | Version | Info/URL                                                                                 |
|----------------------------------------|---------|------------------------------------------------------------------------------------------|
| intel-mpi-devel-ohpc                   | 2016    | OpenHPC compatability package for Intel(R) MPI Library.  https://github.com/openhpc/ohpc |
| mvapich2-gnu-ohpc  mvapich2-intel-ohpc | 2.1     | OSU MVAPICH2 MPI implementation.  http://mvapich.cse.ohio-state.edu/overview/mvapich2    |
| openmpi-gnu-ohpc  openmpi-intel-ohpc   | 1.10.2  | A powerful implementation of MPI. http://www.open-mpi.org                                |

## Development Tools

| RPM Package Name                                             | Version | Info/URL                                                                                                        |
|--------------------------------------------------------------|---------|-----------------------------------------------------------------------------------------------------------------|
| R_base-ohpc                                                  | 3.2.3   | R is a language and environment for statistical computing and graphics (S-Plus like).  http://www.r-project.org |
| autoconf-ohpc                                                | 2.69    | A GNU tool for automatically configuring source code. http://www.gnu.org/software/autoconf                      |
| automake-ohpc                                                | 1.15    | A GNU tool for automatically creating Makefiles. http://www.gnu.org/software/automake                           |
| libtool-ohpc                                                 | 2.4.6   | The GNU Portable Library Tool. http://www.gnu.org/software/libtool                                              |
| python-numpy-gnu-ohpc python-numpy-intel-ohpc                | 1.10.2  | NumPy array processing for numbers strings records and objects.  http://sourceforge.net/projects/numpy          |
| python-scipy-gnu-mvapich2-ohpc python-scipy-gnu-openmpi-ohpc | 0.16.1  | Scientific Tools for Python. http://www.scipy.org                                                               |
| valgrind-ohpc                                                | 3.10.1  | Valgrind Memory Debugger. http://www.valgrind.org                                                               |

## Performance Analysis Tools

| RPM Package Name                                                                                                                           | Version | Info/URL                                                                                          |
|--------------------------------------------------------------------------------------------------------------------------------------------|---------|---------------------------------------------------------------------------------------------------|
| imb-gnu-impi-ohpc  imb-gnu-mvapich2-ohpc  imb-gnu-openmpi-ohpc  imb-intel-impi-ohpc  imb-intel-mvapich2-ohpc  imb-intel-openmpi-ohpc       | 4.1     | Intel MPI Benchmarks (IMB).  https://software.intel.com/en-us/articles/intel-mpi-benchmarks       |
| mpiP-gnu-impi-ohpc  mpiP-gnu-mvapich2-ohpc  mpiP-gnu-openmpi-ohpc  mpiP-intel-impi-ohpc  mpiP-intel-mvapich2-ohpc  mpiP-intel-openmpi-ohpc | 3.4.1   | mpiP: a lightweight profiling library for MPI applications.  http://mpip.sourceforge.net          |
| papi-ohpc                                                                                                                                  | 5.4.1   | Performance Application Programming Interface.  http://icl.cs.utk.edu/papi                        |
| pdtoolkit-gnu-ohpc  pdtoolkit-intel-ohpc                                                                                                   | 3.21    | PDT is a framework for analyzing source code.  http://www.cs.uoregon.edu/Research/pdt             |
| tau-gnu-impi-ohpc  tau-gnu-mvapich2-ohpc  tau-gnu-openmpi-ohpc  tau-intel-impi-ohpc  tau-intel-mvapich2-ohpc  tau-intel-openmpi-ohpc       | 2.25    | Tuning and Analysis Utilities Profiling Package.  http://www.cs.uoregon.edu/research/tau/home.php |

## Distro Support Packages/Dpendencies

| RPM Package Name    | Version | Info/URL                                                                                    |
|---------------------|---------|---------------------------------------------------------------------------------------------|
| lua-bit-ohpc        | 1.0.2   | Module for Lua which adds bitwise operations on numbers.  http://bitop.luajit.org           |
| lua-filesystem-ohpc | 1.6.3   | Lua library to Access Directories and Files.  http://keplerproject.github.com/luafilesystem |
| lua-posix-ohpc      | 33.2.1  | POSIX library for Lua. https://github.com/luaposix/luaposix                                 |

## Lustre

| RPM Package Name   | Version | Info/URL                                        |
|--------------------|---------|-------------------------------------------------|
| lustre-client-ohpc | 2.8.0   | Lustre File System. https://wiki.hpdd.intel.com |

## I/O Libraries

| RPM Package Name                                                                                                                                                                                       | Version | Info/URL                                                                                                 |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|----------------------------------------------------------------------------------------------------------|
| adios-gnu-impi-ohpc  adios-gnu-mvapich2-ohpc  adios-gnu-openmpi-ohpc  adios-intel-impi-ohpc  adios-intel-mvapich2-ohpc  adios-intel-openmpi-ohpc                                                       | 1.9.0   | The Adaptable IO System (ADIOS).  http://www.olcf.ornl.gov/center-projects/adios                         |
| hdf5-gnu-ohpc  hdf5-intel-ohpc                                                                                                                                                                         | 1.8.16  | A general purpose library and file format for storing scientific data.  http://www.hdfgroup.org/HDF5     |
| netcdf-cxx-gnu-impi-ohpc  netcdf-cxx-gnu-mvapich2-ohpc  netcdf-cxx-gnu-openmpi-ohpc  netcdf-cxx-intel-impi-ohpc  netcdf-cxx-intel-mvapich2-ohpc  netcdf-cxx-intel-openmpi-ohpc                         | 4.2.1   | C++ Libraries for the Unidata network Common Data Form.  http://www.unidata.ucar.edu/software/netcdf     |
| netcdf-fortran-gnu-impi-ohpc  netcdf-fortran-gnu-mvapich2-ohpc  netcdf-fortran-gnu-openmpi-ohpc  netcdf-fortran-intel-impi-ohpc  netcdf-fortran-intel-mvapich2-ohpc  netcdf-fortran-intel-openmpi-ohpc | 4.4.3   | Fortran Libraries for the Unidata network Common Data Form.  http://www.unidata.ucar.edu/software/netcdf |
| netcdf-gnu-impi-ohpc  netcdf-gnu-mvapich2-ohpc  netcdf-gnu-openmpi-ohpc  netcdf-intel-impi-ohpc  netcdf-intel-mvapich2-ohpc  netcdf-intel-openmpi-ohpc                                                 | 4.4.0   | C Libraries for the Unidata network Common Data Form.  http://www.unidata.ucar.edu/software/netcdf       |
| phdf5-gnu-impi-ohpc  phdf5-gnu-mvapich2-ohpc  phdf5-gnu-openmpi-ohpc  phdf5-intel-impi-ohpc  phdf5-intel-mvapich2-ohpc  phdf5-intel-openmpi-ohpc                                                       | 1.8.16  | A general purpose library and file format for storing scientific data.  http://www.hdfgroup.org/HDF5     |

## Runtimes

| RPM Package Name            | Version | Info/URL                                                                              |
|-----------------------------|---------|---------------------------------------------------------------------------------------|
| ocr-gnu-ohpc ocr-intel-ohpc | 1.0.1   | Open Community Runtime (OCR) for shared memory. https://xstack.exascale-tech.com/wiki |

## Serial Libraries

| RPM Package Name                     | Version | Info/URL                                                                                                            |
|--------------------------------------|---------|---------------------------------------------------------------------------------------------------------------------|
| gsl-gnu-ohpc                         | 2.1     | GNU Scientific Library (GSL).  http://www.gnu.org/software/gsl                                                      |
| metis-gnu-ohpc  metis-intel-ohpc     | 5.1.0   | Serial Graph Partitioning and Fill-reducing Matrix Ordering.  http://glaros.dtc.umn.edu/gkhome/metis/metis/overview |
| openblas-gnu-ohpc                    | 0.2.15  | An optimized BLAS library based on GotoBLAS2.  http://www.openblas.net                                              |
| superlu-gnu-ohpc  superlu-intel-ohpc | 5.1     | A general purpose library for the direct solution of linear equations.  http://crd.lbl.gov/~xiaoye/SuperLU          |

## Parallel Libraries

| RPM Package Name                                                                                                                                                                      | Version | Info/URL                                                                                                          |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------|-------------------------------------------------------------------------------------------------------------------|
| boost-gnu-impi-ohpc boost-gnu-mvapich2-ohpc boost-gnu-openmpi-ohpc boost-intel-impi-ohpc boost-intel-mvapich2-ohpc boost-intel-openmpi-ohpc                                           | 1.60.0  | Boost free peer-reviewed portable C++ source libraries.  http://www.boost.org                                     |
| fftw-gnu-mvapich2-ohpc fftw-gnu-openmpi-ohpc                                                                                                                                          | 3.3.4   | A Fast Fourier Transform library.  http://www.fftw.org                                                            |
| hypre-gnu-impi-ohpc  hypre-gnu-mvapich2-ohpc hypre-gnu-openmpi-ohpc hypre-intel-impi-ohpc hypre-intel-mvapich2-ohpc hypre-intel-openmpi-ohpc                                          | 2.10.1  | Scalable algorithms for solving linear systems of equations.  http://www.llnl.gov/casc/hypre                      |
| mumps-gnu-impi-ohpc mumps-gnu-mvapich2-ohpc mumps-gnu-openmpi-ohpc mumps-intel-impi-ohpc mumps-intel-mvapich2-ohpc mumps-intel-openmpi-ohpc                                           | 5.0.1   | A MUltifrontal Massively Parallel Sparse direct Solver.  http://mumps.enseeiht.fr                                 |
| petsc-gnu-impi-ohpc petsc-gnu-mvapich2-ohpc petsc-gnu-openmpi-ohpc petsc-intel-impi-ohpc petsc-intel-mvapich2-ohpc petsc-intel-openmpi-ohpc                                           | 3.7.0   | Portable Extensible Toolkit for Scientific Computation.  http://www.mcs.anl.gov/petsc                             |
| superlu_dist-gnu-impi-ohpc superlu_dist-gnu-mvapich2-ohpc superlu_dist-gnu-openmpi-ohpc superlu_dist-intel-impi-ohpc superlu_dist-intel-mvapich2-ohpc superlu_dist-intel-openmpi-ohpc | 4.2     | A general purpose library for the direct solution of linear equations.  http://crd-legacy.lbl.gov/~xiaoye/SuperLU |
| trilinos-gnu-impi-ohpc trilinos-gnu-mvapich2-ohpc trilinos-gnu-openmpi-ohpc trilinos-intel-impi-ohpc trilinos-intel-mvapich2-ohpc trilinos-intel-openmpi-ohpc                         | 12.4.2  | A collection of libraries of numerical algorithms.  http://trilinos.sandia.gov/index.html                         |