# Texture attribution

The bundled `.ktx2` maps here are GPU-compressed (Basis) encodes of the
sources below, produced offline by `bin/textures` (ADR 0012, ADR 0019).

| Bundled map           | Source                                             | License       |
| --------------------- | -------------------------------------------------- | ------------- |
| `earth_day.ktx2`      | NASA GIBS `BlueMarble_NextGeneration` (8192×4096)  | public domain |
| `earth_night.ktx2`    | Solar System Scope `8k_earth_nightmap` (8192×4096) | CC BY 4.0     |
| `earth_normal.ktx2`   | Solar System Scope `8k_earth_normal_map` (→4096)   | CC BY 4.0     |
| `earth_clouds.ktx2`   | Solar System Scope `8k_earth_clouds` (→2048, RGBA) | CC BY 4.0     |
| `earth_specular.ktx2` | three.js `earth_specular_2048.jpg` (ocean mask)    | public domain |
| `moon.ktx2`           | Solar System Scope `8k_moon` (→4096)               | CC BY 4.0     |
| `moon_bump.ktx2`      | derived (luminance) from `8k_moon` (→2048)         | CC BY 4.0     |

- **Solar System Scope / INOVE** — <https://www.solarsystemscope.com/textures/>,
  **CC BY 4.0** (<https://creativecommons.org/licenses/by/4.0/>), based on NASA
  elevation and imagery data.
- **three.js example planet set** — `mrdoob/three.js@r128/examples/textures/planets/`,
  NASA-derived, public domain.

## NASA GIBS (public domain, streamed at runtime)

The dynamic-resolution detail patch (ADR 0014) streams imagery on demand from
NASA's Global Imagery Browse Services (GIBS) via WMS GetMap (EPSG:4326). Not
bundled; fetched at runtime and cached. NASA imagery is public domain:
<https://www.earthdata.nasa.gov/engage/open-data-services-software/earthdata-developer-portal/gibs>.

## Small versions

`*.small.webp` are the same maps, scaled down by `e2e/map-previews.cjs`: shown until
the large ones are unpacked.

## Runtime transcoder

`public/basis/basis_transcoder.{js,wasm}` is copied verbatim from three.js
(`examples/jsm/libs/basis/`) by `bin/textures` — it decodes the KTX2 maps on the
GPU at load. MIT (three.js) / Apache-2.0 (Basis Universal).
