# Spatially resolved cluster dynamics of zircaloy

The current [zircaloy SRCD model](Zircaloy-Spatial-Cluster-Dynamics.md) couples a spatial fast step for mobile defects to a slow step for loop populations. An absorbing face pins the mobile concentration. Evaluating loop climb exclusively at that pinned value suppressed removal of finite-radius loops touching the face. The amended boundary closure samples traffic over the layer spanned by a loop. At the face its concentration estimate is

```math
c_{\rm layer}=\tfrac12(c+R_k\lvert\nabla c\rvert).
```

Here $R_k$ is the loop radius. The bulk uses nodal traffic once the loop lies at least one radius from the face. The reported finest mesh pair gave a 0.61% difference with the gradient closure. A separately tested element-patch average exceeded the 1% criterion. PR #180

The band calibration reduced a 24-parameter search to ten free parameters. Its reported objective was 0.718 and all 13 target bands were met. This constrains the fit under the selected parameter bounds; it does not identify each microscopic coefficient independently. Device-resident execution adds a Kokkos fast step and batched slow integration, with Serial/OpenMP comparisons and an A100 notebook. PR #183, PR #250

The [retired spatial zirconium formulation](Theory-Zirconium-Spatial-Cluster-Dynamics.md) is maintained separately as a historical reference.
