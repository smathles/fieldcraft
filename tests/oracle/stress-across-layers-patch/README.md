# Stress across the layers in the MacNeal–Harder solid patch

The model of [mh-solid-patch](../mh-solid-patch/): a unit cube of seven distorted hexahedra under a uniform stress,
σ_x = σ_y = σ_z = 2000 and τ_xy = τ_yz = τ_xz = 400. The stress across layers stacked along a unit vector n is
n · σ · n = 2000 + 800 (n_x n_y + n_y n_z + n_x n_z): 2000 along Z, 2800 along (1, 1, 1) and 1600 along (1, −1, 0).

## Running it

```sh
cargo xtask oracle --case stress-across-layers-patch
cargo xtask oracle --bless stress-across-layers-patch   # only after the case passes
```
