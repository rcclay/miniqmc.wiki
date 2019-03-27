Goal here is to port miniqmc_sync_move to a Kokkos friendly version, i.e. using Kokkos data structures and multilevel parallelism.  

Gotchas:
1. View allocation needs to happen outside of Kokkos::parallel regions.  It's sort of obvious in hindsight, since allowing this would be disastrous for performance.