# Lighting
Light sources are specified by their color (RGB or Kelvin) and their intensity (cd/m² of the lid are for directional light and Lumen for other light sources).


# Materials
Properties: Roughness, Metalness, Albedo

Emitter: Emissivity (in cd/m²)

Transparency: partial coverage (uncolored transparency), refractive index, wavelength-varying transmission coefficient at normal incidence (T(λ)), collimation factor (c ∈ [0, 1])

Subsurface Scattering: Lookup texture for mapping of traveled distance to transmitted lighting + possibly an additional weighting/masking factor to mask out unaffected areas or encode thickness not present in the geometry


TODO: consolidate into a single coherent and extendable model (per sub-mesh parameters + textures) while minimising GBuffer size.