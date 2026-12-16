# OpenPBR Conversion Reference for glTF Materials

## Status

Draft reference material targeting glTF 2.0 and
[OpenPBR Surface 1.1.2](https://academysoftwarefoundation.github.io/OpenPBR/).
This is not an extension specification and does not define normative glTF
behavior. The following in-progress extensions are assumed to be available:

| Feature | Assumed extension draft |
|---------|-------------------------|
| Coat | [`KHR_materials_coat`, PR #2534](https://github.com/KhronosGroup/glTF/pull/2534) |
| Scattering | [`KHR_materials_scatter`, PR #2579](https://github.com/KhronosGroup/glTF/pull/2579) |
| Fuzz | [`KHR_materials_fuzz`, PR #2538](https://github.com/KhronosGroup/glTF/pull/2538) |
| Diffuse roughness | [`KHR_materials_diffuse_roughness`, PR #2481](https://github.com/KhronosGroup/glTF/pull/2481) |

Draft behavior was checked on 2026-12-16. Pin draft commits in implementations:
these PRs can change. In particular, the fuzz and diffuse-roughness draft prose
and schemas disagree on roughness defaults. Write those factors explicitly on
export; resolve omitted values against the draft revision being imported.

## Scope and conventions

This document covers base, specular, transmission, subsurface, coat, fuzz,
thin-film, emission, and geometry inputs.

Each mapping distinguishes materials with and without `KHR_materials_openpbr`.
"With marker" means the source material has the marker on import, or the exporter
writes it on export. "Both modes" means the same conversion applies in either
case. A conversion should preserve the rendered result, not merely copy names.

All equations operate on evaluated, linear-light values. Convert glTF's linear
sRGB colors into the destination OpenPBR working space, and conversely on export.
Do not apply color transforms to scalar data, normals, or direction maps. Colored
textures generally require sRGB decoding; their alpha channels remain linear.
Texture transfer functions and RGB primaries are separate concerns.

glTF world-space distances are meters. OpenPBR transmission depth and subsurface
radius default to centimeters if no unit metadata is supplied: multiply meters
by 100 on import and centimeters by 0.01 on export. Equations involving lengths
assume a common unit unless explicitly stated otherwise. Thin-film thickness uses
micrometers in OpenPBR and nanometers in glTF.

Initialize missing source properties using source defaults, not destination
defaults. For example, an empty glTF material has white base color, metalness 1,
and roughness 1; OpenPBR defaults are base color 0.8, metalness 0, and roughness
0.3. An absent optional lobe has zero weight. Import a fresh material rather than
leaving unrelated values from a previously used OpenPBR material.

## KHR_materials_openpbr
For this guide, assume this marker exists and can change the interpretation of
existing properties. A marked material is intended to be shaded as OpenPBR, not
as an ordinary glTF material with a cosmetic tag.

The assumed reinterpretations are:

* Specular weight and color have OpenPBR semantics, including their effect on
  metals, dielectric Fresnel, and effective IOR.
* Base and coat roughness/anisotropy values use the OpenPBR parameterization.
* Base color does not tint specular transmission. The base, coat, and fuzz use
  OpenPBR layering and energy-balance behavior.

Unless stated otherwise, field names, texture channels, factors, source defaults,
and the scattering draft's multi-scatter encoding are unchanged. In particular,
the marker does not by itself provide extra texture slots, independently
texturable constants, or storage for every OpenPBR input. Gaps are called out
below rather than assigned undocumented encodings.

Do not run the ordinary glTF anisotropy conversion on marked data, or reinterpret
an unmarked material as OpenPBR without conversion. When exporting, list used
extensions in `extensionsUsed` and follow the marker specification's
`extensionsRequired`/fallback policy. Removing the marker is a material
conversion, not a metadata-only operation.


## Factors and Textures
glTF usually multiplies a factor by a sampled texture channel. OpenPBR describes
evaluated inputs, not a particular texture graph. The aliases below are evaluated
values, not additional glTF JSON properties. Missing multiplicative textures
evaluate to 1; missing factors use the source specification's defaults.

| Alias | glTF evaluation |
|-------|-----------------|
| `B`, `A` | RGB and alpha of `baseColorFactor * decoded(baseColorTexture) * COLOR_0` |
| `M` | `metallicFactor * metallicRoughnessTexture.b` |
| `R` | `roughnessFactor * metallicRoughnessTexture.g` |
| `P` | `KHR_materials_specular.specularFactor * specularTexture.a` |
| `Q` | `KHR_materials_specular.specularColorFactor * decoded(specularColorTexture).rgb` |
| `T` | `KHR_materials_transmission.transmissionFactor * transmissionTexture.r` |
| `S` | `KHR_materials_scatter.scatterStrengthFactor * scatterStrengthTexture.a` |
| `C` | `KHR_materials_scatter.multiscatterColorFactor * decoded(multiscatterColorTexture).rgb` |
| `g` | `KHR_materials_scatter.scatterAnisotropy` |

`COLOR_0` defaults to white; RGB vertex colors have alpha 1. In both marker modes,
write evaluated outputs back to the named factors/textures, respecting their
ranges and channel packing. A textured result cannot simply be assigned to a
JSON factor. If vertex color has been baked into a destination texture, remove
or refactor the destination vertex-color multiplier to avoid applying it twice.
Preserving vertex colors unchanged instead requires factoring them out of the
stored base-color result; shared materials may need mesh-specific baking.

Different UV sets, transforms, samplers, or procedural inputs may require a
destination shading graph or baking. Even identical transforms do not guarantee
lossless baking: nonlinear conversions do not commute with filtering, and
resolution and quantization matter. Report approximations and unrepresentable
values; do not silently clamp or discard them.

## Base slab

Both models use a metallic-roughness workflow. OpenPBR additionally separates
`base_weight` from `base_color`, and diffuse roughness from specular roughness.
Base color controls diffuse albedo for dielectrics and normal-incidence
reflectance for metals.

### Base Weight and Color (i.e. Diffuse Albedo)

#### glTF -> OpenPBR

```text
// Both modes.
base_weight <- 1
base_color <- B
// Transmission color is assigned only by the transmission section.
```

Without marker, `B` also tints unscattered transmission. With marker, it does not.

#### OpenPBR -> glTF

```text
// Both modes: initial base-color value; see the tint policy below.
B <- base_color * base_weight
// Alpha is handled separately by the opacity section.
```

##### Limitations:

With marker, retain this base color and encode independent transmission color only
where a defined slot exists (see below). Without marker, diffuse/metal color and
unscattered transmission share `B`. If the required colors differ, they cannot
both be preserved by one texture:

* For a fully transmitting dielectric with no diffuse or metallic contribution,
  `B` can carry the surface transmission tint.
* For a mixed material, choose and report an appearance approximation or preserve
  the original inputs separately for round trips. Interpolating the two colors
  is a heuristic, not an exact conversion.

The marker does not eliminate base-color/opacity packing or the need to combine
`base_weight` and `base_color` textures.

### Base Metalness

#### glTF -> OpenPBR
```text
// Both modes.
base_metalness <- M
```

#### OpenPBR -> glTF
```text
// Both modes.
M <- base_metalness
```

##### Limitations:
In both modes, metalness and specular roughness share one glTF texture slot.
Independent OpenPBR texture coordinates may require baking.

### Base Diffuse Roughness
Use `KHR_materials_diffuse_roughness` from PR #2481.

#### glTF -> OpenPBR
```text
// Both modes; zero when the extension is absent.
base_diffuse_roughness <- diffuseRoughnessFactor * diffuseRoughnessTexture.r
```

#### OpenPBR -> glTF
```text
// Both modes.
diffuseRoughnessFactor * diffuseRoughnessTexture.r <- base_diffuse_roughness
```

Without marker, equal roughness parameters do not guarantee identical diffuse
BRDF implementations. With marker, use OpenPBR's energy-preserving rough diffuse
model. This roughness also affects thin-wall subsurface reflection/transmission;
the scattering draft's Lambertian reference is exact only at zero roughness.

## Specular slab

For unmarked glTF, specular color scales dielectric F0 but not F90, and specular
weight scales dielectric reflection without changing refraction IOR. Both are
ignored by the metal lobe. OpenPBR instead tints dielectric Fresnel at all angles,
modulates effective dielectric IOR via weight, and uses color for metal F82 edge
tint with weight scaling the entire metallic lobe. With marker, use these
OpenPBR meanings directly.

### Specular Weight and Color
This property requires the glTF extension, `KHR_materials_specular`.

#### glTF -> OpenPBR
```text
if (with_marker) {
  specular_weight <- P
  specular_color <- Q
} else {
  // Approximation for unit-range Q; preserves metal Fresnel parameters at M == 1.
  specular_weight <- mix(P, 1, M)
  specular_color <- mix(Q, white, M)
}
```

##### Limitations:
The unmarked mapping preserves a pure metal even if glTF's dielectric specular
factor is zero. Intermediate metalness is a heuristic: one OpenPBR weight/color
pair cannot independently control the mixed dielectric and metallic lobes.
Even for pure dielectrics, matching F0 does not preserve the full Fresnel curve,
transmission, or refraction when weight differs from 1. glTF specular color can
exceed 1; such values need fitting/reparameterization rather than copying into
OpenPBR's unit-range color. Report these losses and any texture baking.

#### OpenPBR -> glTF
```text
P <- specular_weight
Q <- specular_color
```

With marker, this preserves OpenPBR semantics within the storage ranges. Without
marker, this is a dielectric approximation only: metal weight and edge tint are
not represented, and mixed metals require fitting. Do not claim that adjusting
base color restores the entire metallic Fresnel curve. OpenPBR weight above 1
cannot be written to glTF's unit-range `specularFactor` without a separately
defined encoding, even when marked.

### Specular Roughness

#### glTF -> OpenPBR
```text
// Both modes: initial value. Anisotropy below may replace it.
specular_roughness <- R
```

#### OpenPBR -> glTF
```text
// Both modes: anisotropy below determines the final stored value.
R <- specular_roughness
```

### Specular IOR
This property requires the glTF extension, `KHR_materials_ior` if IOR != 1.5.

#### glTF -> OpenPBR
```text
// Both modes: test for absence, not truthiness.
specular_ior <- KHR_materials_ior.ior if present else 1.5
```

#### OpenPBR -> glTF
```text
// Both modes, for representable positive IOR values.
KHR_materials_ior.ior <- specular_ior
```

##### Limitations:
In both modes, glTF IOR is not texturable. Unmarked `ior = 0` is a special
infinite-IOR compatibility mode, not physical zero and not the default 1.5;
report or explicitly approximate it. The marker must define any use of this
sentinel before it can be imported as OpenPBR. Without marker, also account for
the effective-IOR difference caused by specular weight above.

## Specular Anisotropy
Use `KHR_materials_anisotropy`. The same roughness helpers are used for coat.

```text
function gltfToOpenPbrRoughness(r, a):
  alphaB = r * r
  alphaT = mix(alphaB, 1, a * a)
  if (alphaT == 0):
    return (0, 0)  // Isotropic perfect mirror; anisotropy is unobservable.
  openAnisotropy = 1 - alphaB / alphaT
  openRoughness = pow((alphaT * alphaT + alphaB * alphaB) / 2, 0.25)
  return (openRoughness, openAnisotropy)

function openPbrToGltfRoughness(r, a):
  alphaT = r * r * sqrt(2 / (1 + (1 - a) * (1 - a)))
  alphaB = (1 - a) * alphaT
  if (alphaT > 1 + 1e-6):
    report_unrepresentable("glTF directional alpha roughness exceeds 1")
    // Fit only if an approximation has been explicitly selected.
    stop_exact_conversion()
  boundedT = min(alphaT, 1)
  boundedB = min(alphaB, boundedT)
  gltfRoughness = sqrt(boundedB)
  if (boundedB == 1):
    return (1, 0)  // Any strength gives the same isotropic distribution.
  gltfAnisotropy = sqrt(clamp((boundedT - boundedB) / (1 - boundedB), 0, 1))
  return (gltfRoughness, gltfAnisotropy)
```

The `1e-6` directional-alpha tolerance accommodates float32 roundoff near 1;
use a precision-appropriate tolerance in an implementation. The bounds/clamp
only correct numerical error within that tolerance, not materially
unrepresentable input. Validate input ranges first.

#### glTF -> OpenPBR
```text
a = anisotropyStrength * anisotropyTexture.b
if (with_marker) {
  specular_roughness <- R
  specular_roughness_anisotropy <- a
} else {
  (specular_roughness, specular_roughness_anisotropy) <- gltfToOpenPbrRoughness(R, a)
}
// Both modes. T0/B0 are the reference tangent/bitangent in the target frame.
d = normalize(2 * anisotropyTexture.rg - 1)
d = rotateCounterClockwise(d, anisotropyRotation)
geometry_tangent <- d.x * T0 + d.y * B0
```

##### Limitations:
Without an anisotropy texture, use texel `(1, 0.5, 1)`, giving direction `(1, 0)`
and texture strength 1 before rotation. A zero decoded direction has no defined
orientation: report it when anisotropy is active rather than normalizing zero.
Both modes require tangent-frame conversion; only unmarked data requires the
coupled roughness remapping. Texture baking may be lossy in either mode.

#### OpenPBR -> glTF
```text
if (with_marker) {
  R <- specular_roughness
  a <- specular_roughness_anisotropy
} else {
  (R, a) <- openPbrToGltfRoughness(specular_roughness, specular_roughness_anisotropy)
}
anisotropyStrength * anisotropyTexture.b <- a
// Both modes: project geometry_tangent into the glTF reference T0/B0 frame.
// Normalize after projection; encode a spatially varying direction as:
anisotropyRotation <- 0
anisotropyTexture.rg <- 0.5 * (d + 1)
```

A constant direction can instead use `anisotropyRotation = atan2(d.y, d.x)`
without a direction texture. Preserve the reference mesh tangent frame rather
than replacing mesh `TANGENT` with a possibly textured anisotropy direction.

## Transmission slab

Use `KHR_materials_transmission`, `KHR_materials_volume`, and the scattering
draft in PR #2579. Alpha coverage is not transmission.

The same scattering encoding is used with and without the marker: thin-wall
scatter mixes lobes; volume scatter splits extinction into scattering and
absorption. Do not copy multi-scatter albedo directly into OpenPBR's
`transmission_scatter`.

### Thin-walled transmission and scattering

#### glTF -> OpenPBR
In both modes, determine thin-walled state from the absence of volume or
`thicknessFactor == 0`, not from a sampled thickness texture:

```text
geometry_thin_walled <- true
transmission_depth <- 0
transmission_scatter <- black
Wt = T * (1 - S)
transmission_weight <- Wt
subsurface_weight <- (T * S) / (1 - Wt) if Wt < 1 else 0
subsurface_color <- C
subsurface_scatter_anisotropy <- g

if (with_marker) {
  transmission_color <- white  // Unless independent marker-defined tint is supplied.
} else {
  transmission_color <- B
}
```

The weight identity is
`(1 - transmission_weight) * subsurface_weight == T * S`.
Both the scattering draft and OpenPBR thin-wall subsurface split the scattered
energy into reflection `(1 - g) / 2` and transmission `(1 + g) / 2`.
Neither scattered lobe is additionally multiplied by `B`. Without marker,
differences in thin-sheet Fresnel and diffuse-roughness models remain.

The marker suppresses the ordinary base-color transmission tint. The referenced
drafts do not define a separate thin-wall slot for `transmission_color`; a
nonwhite independent tint needs an explicit marker encoding. Do not silently
put it into `multiscatterColor`, which controls a different lobe.

#### OpenPBR -> glTF
```text
// Both modes: invert the weight remapping.
Wt = transmission_weight
Ws = (1 - Wt) * subsurface_weight
T <- Wt + Ws
S <- Ws / T if T > 0 else 0
C <- subsurface_color
g <- subsurface_scatter_anisotropy
// Omit volume, or write thicknessFactor = 0.
```

##### Limitations:
Without marker, `B` must serve both the diffuse/metal base and the unscattered
transmission tint. Apply the base-color limitations above. With marker, keep
`B = base_weight * base_color`; export nonwhite transmission tint only if the
marker defines its storage, otherwise report it as unsupported.

In both modes, the draft permits only `-1 < g < 1` and a constant anisotropy.
OpenPBR endpoint values or textured anisotropy need an explicitly reported
approximation or additional encoding.

### Volumetric transmission, extinction, and scattering

#### glTF -> OpenPBR
```text
// Both modes: thicknessFactor > 0, even when attenuation is white or absent.
geometry_thin_walled <- false
transmission_weight <- T
subsurface_weight <- 0
transmission_scatter <- black
transmission_scatter_anisotropy <- g
```

Let `V` be `attenuationColor`, and `d` be `attenuationDistance`, converted to
the OpenPBR length unit. If `d` is infinite (the omitted-property default), or
`V` is white, extinction and scattering are zero. In that case set
`transmission_depth = 0` and `transmission_color = white` with marker, or `B`
without marker. Keep `geometry_thin_walled = false` so refraction is preserved.

Otherwise use the scattering draft's per-channel mapping in both modes:

```text
function multiToSingleScatter(r, g):
  if (r == 0):
    return 0
  q = clamp(4.09712 + 4.20863 * r
            - sqrt(9.59217 + 41.6808 * r + 17.7126 * r * r), 0, 1)
  return (1 - q * q) / (1 - g * q * q)

rho = mapEachChannel(S * C, r => multiToSingleScatter(r, g))
E = -ln(V)  // Extinction times reference depth, component-wise.
K = rho * E
k = 1 / max(1, maxComponent(K))
transmission_depth <- k * d
transmission_color <- exp(-k * E)
transmission_scatter <- k * K
```

The optional depth rescaling keeps `transmission_scatter` within OpenPBR's
`[0,1]` range while preserving both extinction and scattering coefficients.
For `k == 1`, transmission color and depth copy directly from volume.
Zero attenuation-color components imply infinite extinction; finite-precision
implementations must choose and report a regularization rather than evaluating
`ln(0)` or silently replacing it with an arbitrary epsilon.

With marker, no further base-color tint is applied. Without marker, glTF also
multiplies unscattered transmission by `B`; OpenPBR cannot independently express
that surface tint and volume attenuation in this slab. Report this when `B` is
nonwhite. Moving tint into coat is not an exact general solution: it also changes
reflection, emission, angular dependence, and any existing coat.

#### OpenPBR -> glTF
```text
// Both modes, for positive transmission_depth, using a common length unit.
D = transmission_depth
sigmaS = transmission_scatter / D
sigmaA = -ln(transmission_color) / D - sigmaS
if (minComponent(sigmaA) < 0):
  sigmaA = sigmaA - minComponent(sigmaA)  // OpenPBR's gray absorption shift.
sigmaT = sigmaA + sigmaS
rho = sigmaS / sigmaT  // Per channel; choose 0 where sigmaT == 0.

attenuationDistance <- D converted to meters
attenuationColor <- exp(-sigmaT * D)
S <- 1 if any component of sigmaS > 0 else 0
C <- mapEachChannel(rho, a => singleToMultiScatter(a, transmission_scatter_anisotropy))
g <- transmission_scatter_anisotropy
```

In both modes, set `T = transmission_weight` and export a positive
`thicknessFactor` plus an appropriate thickness texture for a closed mesh.
Thickness is an estimate of geometric path length, not `transmission_depth`.

`singleToMultiScatter(a, g)` numerically inverts `multiToSingleScatter(r, g)`
on `[0,1]`, with exact zero and one endpoints. A bounded monotone bisection is
sufficient; verify the forward residual against the exporter's chosen tolerance.
The draft's rounded fit coefficients and exact-zero override leave a gap between
zero and the smallest positive single-scatter albedo, especially near `g = 1`.
If no inverse meets the tolerance, report the fit error and require an
approximation policy rather than claiming exact coefficient preservation.
Do not use the single-scatter color as the multi-scatter color. Preserve original
`S`/`C` factorization in metadata if parameter-identical round trips matter.

If depth is zero, scattering is ignored by OpenPBR. Export zero scatter,
white attenuation, and omit `attenuationDistance` (infinite distance).
**Never write zero or JSON Infinity as `attenuationDistance`.**

##### Limitations:
With marker, retain base color without whitening it. A depth-zero, nonwhite
surface tint still needs marker-defined storage. Without marker, a depth-zero
tint must share `B` with the base, and positive-depth volume transmission must
not acquire an unintended `B` tint. Fully transmitting dielectrics can use white
`B` in the latter case; mixed diffuse/metallic/transmitting materials generally
require an approximation. The marker does not remove homogeneous-volume or
nontexturable `attenuationColor`/`attenuationDistance` storage restrictions.

In both modes, exact phase-function endpoints, textured `g`, ideal infinite
coefficients, and mixtures with a separate solid subsurface medium need explicit
handling rather than unconditional copies.

### Geometry, thickness, and units

**Both directions, with and without marker:** preserve thin-wall state separately
from sidedness. Solid volumes require closed/manifold geometry. glTF thickness
is in mesh coordinates and scales with the node; attenuation distance is in
world-space meters. Ray tracers use actual path lengths instead of the thickness
texture, but still inspect `thicknessFactor` to select the volume-boundary mode.
Do not replace an unattenuating solid with a thin sheet.

## Subsurface slab

### glTF -> OpenPBR

**Both marker modes:** use the thin-wall subsurface mapping above for thin
scattering. For glTF solid volumes, prefer OpenPBR's transmission medium, which
can preserve extinction/scattering and supports dispersion. Do not also enable
subsurface, which would add a second, differently weighted medium.

### OpenPBR -> glTF

**Both marker modes:** thin-wall subsurface is covered by the inverse above.
Solid subsurface is not a direct copy into `scatterStrengthFactor`:
`subsurface_radius * subsurface_radius_scale` specifies per-channel mean free
paths, while `subsurface_color` describes observed multi-scatter albedo.

A pure solid subsurface medium can be converted through its evaluated extinction,
single-scatter albedo, and phase function, then exported with transmission weight
1, volume, and scatter. Account for OpenPBR's dielectric-boundary albedo model;
using the index-matched Kulla-Conty fit alone is an approximation. A mixture of
diffuse, solid subsurface, and a distinct transmission medium generally cannot
be represented by one glTF volume. Report the fit/loss in either marker mode:
changing the shading interpretation alone does not provide missing storage.

## Coat slab

Use `KHR_materials_coat` from PR #2534. If it is present, it takes precedence over
`KHR_materials_clearcoat`; never add the two coats together.

### Coat Weight, Roughness, Color, IOR, and Darkening

#### glTF -> OpenPBR
```text
// Both modes, evaluated from KHR_materials_coat.
coat_weight <- coatFactor * coatTexture.r
coat_color <- coatColorFactor * decoded(coatColorTexture).rgb
coat_ior <- coatIor  // glTF default 1.5, not OpenPBR's 1.6.
coat_darkening <- coatDarkeningFactor
r = coatRoughnessFactor * coatRoughnessTexture.g
a = coatAnisotropyStrength * coatAnisotropyTexture.b
if (with_marker) {
  coat_roughness <- r
  coat_roughness_anisotropy <- a
} else {
  (coat_roughness, coat_roughness_anisotropy) <- gltfToOpenPbrRoughness(r, a)
}
```

Both color parameters describe the square of normal-incidence transmittance;
do not square or square-root coat color on import. Decode coat anisotropy
direction and rotation using the specular-anisotropy procedure, assigning
`geometry_coat_tangent`, not `geometry_tangent`. Missing direction textures use
the same `(1, 0.5, 1)` texel convention.

#### OpenPBR -> glTF
```text
// Both modes, written to KHR_materials_coat.
coatFactor * coatTexture.r <- coat_weight
coatColorFactor * decoded(coatColorTexture).rgb <- coat_color
coatIor <- coat_ior
coatDarkeningFactor <- coat_darkening
if (with_marker) {
  r <- coat_roughness
  a <- coat_roughness_anisotropy
} else {
  (r, a) <- openPbrToGltfRoughness(coat_roughness, coat_roughness_anisotropy)
}
coatRoughnessFactor * coatRoughnessTexture.g <- r
coatAnisotropyStrength * coatAnisotropyTexture.b <- a
```

Encode `geometry_coat_tangent` into `coatAnisotropyRotation`/texture RG using the
same tangent-frame rules in both modes. Normal mapping is described below.

##### Limitations:
Without marker, matching optical parameters does not guarantee identical
layering: the draft includes simplified Fresnel, darkening, and absorption
implementations. With marker, use OpenPBR layering, including its effect on base
IOR, apparent base roughness, and emission. Do not bake those effects into the
base and then apply them a second time.

In both modes, if only legacy clearcoat is present, import its evaluated weight,
roughness, and normal, use white color, IOR 1.5, and zero anisotropy. Without
marker, `coat_darkening = 0` is an approximation to the legacy layering; with
marker, omitted native coat darkening uses the OpenPBR default 1 under this
guide's layering assumption. If neither coat extension is present, set weight
to zero. Export legacy clearcoat only as an explicitly approximate fallback;
it has no `clearcoatTint` field. Textured OpenPBR IOR or darkening cannot be
stored in the draft's constant fields in either mode.

## Fuzz slab

Use `KHR_materials_fuzz` from PR #2538. Fuzz is above coat in both models.

### Fuzz Weight, Color, and Roughness

#### glTF -> OpenPBR
```text
// Both modes.
fuzz_weight <- fuzzFactor * fuzzTexture.r
fuzz_color <- fuzzColorFactor * decoded(fuzzColorTexture).rgb
fuzz_roughness <- fuzzRoughnessFactor * fuzzRoughnessTexture.a
```

#### OpenPBR -> glTF
```text
// Both modes, written to KHR_materials_fuzz.
fuzzFactor * fuzzTexture.r <- fuzz_weight
fuzzColorFactor * decoded(fuzzColorTexture).rgb <- fuzz_color
fuzzRoughnessFactor * fuzzRoughnessTexture.a <- fuzz_roughness
```

##### Limitations:
Both modes preserve black fuzz by keeping weight separate from color. Without
marker, the draft's recommended LTC model is compatible with OpenPBR's
recommended model, but renderer approximations may differ. With marker, use
OpenPBR fuzz layering and substrate-normal behavior. In both modes, write the
roughness factor explicitly because the draft prose says default 0.5 while its
schema says 0.0. If fuzz is absent, set `fuzz_weight = 0`.

## Emission slab

glTF emissive color times strength and OpenPBR emission color times luminance
both represent emission in nits (cd/m^2) under their physical-unit conventions.
No arbitrary photometric scale factor is required. Use the ratified
`KHR_materials_emissive_strength` extension for emission above the core range.

### Emission Color and Luminance

#### glTF -> OpenPBR
```text
// Both modes, before coat/fuzz attenuation.
emission_color <- emissiveFactor * decoded(emissiveTexture).rgb
emission_luminance <- KHR_materials_emissive_strength.emissiveStrength if present else 1
```

#### OpenPBR -> glTF
```text
// Both modes. E is the evaluated, pre-layer emission in linear sRGB.
E = emission_color * emission_luminance
strength = max(1, maximumComponentOverSurface(E))
KHR_materials_emissive_strength.emissiveStrength <- strength
if (E is constant) {
  emissiveFactor <- E / strength
  // No emissiveTexture.
} else {
  emissiveFactor <- white
  decoded(emissiveTexture).rgb <- E / strength
}
```

##### Limitations:
Encode texture RGB with the sRGB transfer function after normalization. The
global strength is constant, not a per-texel maximum. For an unbounded procedural
input, choose and report a finite bake domain/range rather than silently clipping.
Keep black emission black even though the extension defaults to strength 1.

With marker, evaluate coat/fuzz attenuation as OpenPBR. Without marker, coating
and fuzz implementations may attenuate emission differently; direct input
conversion is not a guarantee of matching final outgoing radiance. Do not bake
layer attenuation into emission and apply it again. In either mode, matching
emission does not force the renderer to use emissive surfaces as light sources,
nor does it define camera exposure or tone mapping.

## Geometry and normal slabs

OpenPBR takes perturbed shading normals and anisotropy tangents, not glTF texture
objects or raw mesh attributes. Geometry and texture decoding are part of the
adapter around those inputs in both marker modes.

### Opacity and Sidedness

#### glTF -> OpenPBR

```text
// Both modes; A includes base-color factor, texture alpha, and vertex alpha.
if (alphaMode == OPAQUE):
  geometry_opacity <- 1
else if (alphaMode == MASK):
  geometry_opacity <- 1 if A >= alphaCutoff else 0
else:  // BLEND
  geometry_opacity <- A
```

Default `alphaMode` is `OPAQUE`; default `alphaCutoff` is 0.5. Retain the original
mask/threshold separately if editable round trips matter. Preserve backface
culling as geometry/render state: `doubleSided` does not determine
`geometry_thin_walled`. Reverse backface shading normals where glTF requires it.

#### OpenPBR -> glTF

**Both modes:** write `geometry_opacity` into base-color alpha, using `OPAQUE`
only when opacity is identically 1 and otherwise `BLEND`. Preserve an existing
`MASK` workflow only when its thresholding semantics are known; do not infer
cutout intent from arbitrary fractional opacity. Set `doubleSided` to represent
the intended two-sided surface and retain independent culling metadata as needed.
Volume-boundary behavior follows `KHR_materials_volume`, not `doubleSided`.

### Normals and Tangents

#### glTF -> OpenPBR
```text
// Both modes. TBN includes the mesh tangent's handedness.
n = 2 * normalTexture.rgb - 1
n = normalize((normalTexture.scale * n.x, normalTexture.scale * n.y, n.z))
geometry_normal <- normalize(TBN * n)
```

Without a normal texture use the unperturbed shading normal. Build the reference
frame from mesh normals/tangents, generating missing data according to glTF
rules. Transform into the target input space and orthonormalize the final normal
and tangent frame as required by OpenPBR.

#### OpenPBR -> glTF
```text
// Both modes: express the shading normal in the glTF reference frame.
n = normalize(inverse(TBN) * geometry_normal)
normalTexture.rgb <- 0.5 * (n + 1)
normalTexture.scale <- 1
```

This may require baking. Export mesh `NORMAL`/`TANGENT` as the reference frame;
encode OpenPBR's possibly textured anisotropy direction via the anisotropy
extension rather than assigning it directly to the vertex `TANGENT` attribute.

##### Limitations:
In both modes, preserve UV sets/transforms, tangent handedness (`TANGENT.w`),
normal-map scale, and the coordinate-space convention. Mirrored UVs, nonuniform
scale, and differing normal-map conventions can invert or distort results.
Normal maps do not change silhouettes or actual volume path lengths. The marker
does not make a tangent-space texture interchangeable with a shading normal.

### Coat Normal
Use `KHR_materials_coat.coatNormalTexture` from PR #2534.

#### glTF -> OpenPBR
```text
// Both modes: apply the same normal decoding/frame conversion as above.
geometry_coat_normal <- decoded and transformed coatNormalTexture
```

If the texture is absent, use the unperturbed shading normal, not the perturbed
base normal. When importing legacy clearcoat only, use its normal texture.

#### OpenPBR -> glTF
```text
// Both modes: bake/encode in the glTF reference tangent frame.
KHR_materials_coat.coatNormalTexture <- encoded geometry_coat_normal
```

##### Limitations:
Base and coat normal slots are independent in both modes. Keep their respective
normal-map scales and anisotropy frames consistent; fuzz inherits its substrate
orientation rather than introducing a third normal slot.

## Thin-film iridescence

Use the ratified `KHR_materials_iridescence` extension.

#### glTF -> OpenPBR
```text
// Both modes.
thin_film_weight <- iridescenceFactor * iridescenceTexture.r
thin_film_ior <- iridescenceIor
thin_film_thickness <- 0.001 * mix(iridescenceThicknessMinimum,
                                  iridescenceThicknessMaximum,
                                  iridescenceThicknessTexture.g)
```

When the thickness texture is absent, sample 1, selecting the maximum. glTF
defaults are weight 0, IOR 1.3, minimum 100 nm, maximum 400 nm; do not substitute
OpenPBR's defaults. Minimum may be greater than maximum on import.

#### OpenPBR -> glTF
```text
// Both modes.
iridescenceFactor * iridescenceTexture.r <- thin_film_weight
iridescenceIor <- thin_film_ior
L = 1000 * thin_film_thickness  // Micrometers to nanometers.
iridescenceThicknessMinimum <- minOverSurface(L)
iridescenceThicknessMaximum <- maxOverSurface(L)
if (iridescenceThicknessMaximum > iridescenceThicknessMinimum):
  iridescenceThicknessTexture.g <- (L - iridescenceThicknessMinimum)
                                  / (iridescenceThicknessMaximum - iridescenceThicknessMinimum)
else:
  // Constant thickness: omit the thickness texture.
```

##### Limitations:
Without marker, parameter agreement does not guarantee identical Fresnel and
layer interactions, particularly with coat and tinted specular. With marker,
evaluate the OpenPBR thin-film model in its native layer position. In either
mode, glTF's nontexturable film IOR and texture baking may limit conversion.

## Dispersion

Use the ratified `KHR_materials_dispersion` extension. Its value is 20 divided by
the effective Abbe number.

### glTF -> OpenPBR

```text
// Both modes; d defaults to 0.
d = KHR_materials_dispersion.dispersion
transmission_dispersion_scale <- min(d, 1)
transmission_dispersion_abbe_number <- 20 if d <= 1 else 20 / d
```

### OpenPBR -> glTF

```text
// Both modes.
dispersion <- 0 if transmission_dispersion_scale == 0
              else 20 * transmission_dispersion_scale / transmission_dispersion_abbe_number
```

For active dispersion require a positive Abbe number. The inverse factorization
is not unique; preserve the original pair separately for parameter-identical
round trips. With marker, use OpenPBR's effective IOR and dispersion behavior.
Without marker, the specular-weight/effective-IOR mismatch still affects
refraction. In both modes, textured OpenPBR dispersion cannot be stored in a
constant glTF dispersion field without an explicit approximation.

## Conversion boundaries and validation

The following apply in both marker modes and both conversion directions:

* Preserve glTF ambient occlusion separately; it has no direct OpenPBR material
  input. Multiplying it into base color incorrectly darkens direct illumination.
* Handle `KHR_materials_unlit` and archived specular-glossiness as separate
  workflows, not ordinary metallic-roughness conversion. Emission-only is not
  automatically equivalent to an unlit display.
* If importing legacy `KHR_materials_diffuse_transmission`, convert through the
  scattering draft's replacement guidelines and report the near-forward
  anisotropy approximation. Do not combine it with `KHR_materials_scatter`.
* Preserve animated/procedural source inputs or report that the conversion
  applies only to a baked time/domain. A static material match is not a
  parameter-animation round trip.
* Record source/destination property, exact/approximate/unsupported status, and
  the reason for every loss. Metadata can preserve authored values but is not
  a rendering substitute.

At minimum, validate these cases with and without the marker:

| Case | Expected check |
|------|----------------|
| Empty glTF material | White base, metalness 1, roughness 1; inactive optional lobes |
| Pure metal, glTF specular factor 0 | Unmarked metal reflection must not disappear |
| Base and coat anisotropy | Preserve directional alpha roughnesses; test 0/1 endpoints and reject unrepresentable `alphaT > 1` |
| Thin scatter | Preserve all three weights: `1-T`, `T*(1-S)`, and `T*S`; test `T=0`, `T=1`, `S=0`, `S=1` |
| Solid volume | Preserve extinction/scattering coefficients after unit/depth conversion; white/infinite attenuation must remain solid |
| Coat plus black fuzz | No duplicate legacy layers; black fuzz must still attenuate its substrate |
| HDR emission | Preserve linear emission product above 1 without clipping |
| Alpha modes | Ignore alpha in `OPAQUE`; apply cutoff in `MASK`; retain fractional coverage in `BLEND` |
| Thin film | Preserve physical thickness through the nm/micrometer conversion |
| Independent texture coordinates | Report baking/approximation rather than claiming lossless copies |

Use controlled lighting, common working color space and exposure, matching
geometry, and documented renderer approximations for render comparisons.
Algebraic parameter checks do not prove perceptual equivalence.

## Remaining specification decisions

* Define the marker's storage for independent surface transmission tint and any
  other native values outside existing slots/ranges, plus its fallback policy.
* Pin draft commits and reconcile fuzz/diffuse-roughness default discrepancies.
* Define reference assets, acceptable fitting choices, and perceptual tolerances.
