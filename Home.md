This is a set of c++ functions that can be used to solve an intiial-boundary value problem.

The numerical scheme is based uses finite-difference operators on summation-by-parts form.

Requirements:
* gcc
* cmake
* Gtest (for unit testing)
* MKL (for GMRES used in implicit time integration)

To build:
1. mkdir Debug
2. cmake ..
3. make

Schematic overview of the solution process:
  i) Specify the geometry - Ex. blocks {Annulus()}

  ii) Form an advection object
     (boundary conditions are already determined) -
     advection {blocks, order}

  iii) Set initial condition - init {init_func()}

  iv) Integrate in time -
            sol{Integration([t0 t1], init, dt, rhs_fun)

See advection/main_.cpp for more details.