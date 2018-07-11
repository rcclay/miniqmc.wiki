Gotcha's with Kokkos:
1. Handling legacy C code will take some care.  C-style structs -> C++ structs really should have constructors/destructors called, and thus should use "new" and "delete" instead of malloc and free.  I think this causes problems with reference counting when Kokkos data types are dropped into legacy C code.  Should maybe look into "kokkos_malloc" and "kokkos_free".  
2. Kokkos seems to require copy constructors with same syntax as the default copy constructor.  Change = delete to = default.  
3. Looks like care should definitely be taken regarding static class members.  It's delicate in CUDA, and Kokkos reflects this.  Move MultiBSplineData into MultiBSpline for now to circumvent this problem.   
