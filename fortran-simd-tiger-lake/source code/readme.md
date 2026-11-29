## Source provenance

`benchmark_nativesgemm.f90` is self-contained.

`benchmark_ip.f90` calls the `inner_product` implementation from `src/native/cpu/vector_search/vector_search_core.f90` in `fortran-nlp-kernels`.
That module has additional project dependencies and is therefore not duplicated in this artifact.

Original source revision:

- Repository: https://github.com/suwesh/fortran-nlp-kernels
- Commit: `07f7594f473651e93f45c0126c5d9249a6c546fd`
- Module: `src/native/cpu/vector_search/vector_search_core.f90`
- Evaluation branch & directory:
  https://github.com/suwesh/fortran-nlp-kernels/tree/cpu-simd-study/cpu-simd-study

Clone the original repository at the recorded commit before building the inner-product configurations.
