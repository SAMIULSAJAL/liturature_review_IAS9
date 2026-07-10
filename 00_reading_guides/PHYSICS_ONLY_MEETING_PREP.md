# Physics-Only Meeting Prep

This note focuses only on the physics side of Stefan's email.

## Main Goal

Explain grain growth well enough that the computer-vision choices make physical sense.

In one sentence:

Grain growth is the evolution of a polycrystalline microstructure by motion of grain boundaries, usually driven by reduction of grain-boundary energy, but real materials can deviate strongly from ideal curvature-driven growth.

## Priority Reading

Read these first:

1. `../01_physics_grain_growth/grain_growth_different_time_scales_barmak_2021.pdf`
2. `../01_physics_grain_growth/why_grain_growth_not_curvature_flow_qiu_2024.pdf`
3. `../01_physics_grain_growth/unified_theory_grain_growth_hu_2019.pdf`
4. `../02_grain_boundary_migration/grain_boundary_migration_polycrystalline_alpha_fe_xu_2023.pdf`

## Stefan's Questions Mapped To Physics

### 1. What is a grain?

A grain is a crystalline region inside a polycrystalline material. Within one grain, the atoms share approximately the same crystal lattice orientation.

Why it matters for us:

In the TEM video, the object we want to follow is a physical grain, but the image only gives contrast. So the visible object is an indirect measurement of the physical grain.

### 2. What is a grain boundary?

A grain boundary is the interface between neighboring grains with different crystallographic orientations. It is a defect region and has excess energy compared with the grain interior.

Why it matters for us:

The grain boundary is both the physical moving interface and the image feature we try to segment.

### 3. Why does grain growth happen?

The classical explanation is energy minimization. Grain boundaries carry energy, so the material can reduce total energy by reducing total grain-boundary area.

Classical local idea:

```text
v = M gamma kappa
```

where:

- `v` is boundary velocity
- `M` is boundary mobility
- `gamma` is grain-boundary energy
- `kappa` is boundary curvature

Important nuance:

The paper `why_grain_growth_not_curvature_flow_qiu_2024.pdf` argues that real crystalline grain growth is not always simple curvature flow. Internal stress and boundary migration mechanisms can break the simple curvature-velocity relationship.

### 4. What is normal grain growth?

Normal grain growth means many grains coarsen in a statistically uniform way. The average grain size increases, the total number of grains decreases, and the grain-size distribution evolves without a few grains dominating everything.

Good measurements:

- mean grain size
- grain-size distribution
- number of grains
- total boundary length or area
- growth exponent

### 5. What is abnormal grain growth?

Abnormal grain growth means a small number of grains grow much faster than the surrounding grains. This can create a bimodal distribution: a few very large grains inside a matrix of smaller grains.

Why it matters for us:

Abnormal growth cannot be understood well from only average grain size. We need to identify which individual grains grow unusually fast.

### 6. What do people measure?

Population-level quantities:

- mean grain size
- grain-size distribution
- number of grains
- total boundary length
- abnormal growth ratio
- texture/orientation distribution if orientation data are available

Individual-grain quantities:

- area
- equivalent diameter
- perimeter
- circularity
- aspect ratio
- centroid
- boundary curvature
- area change rate
- birth, shrinkage, disappearance, coalescence

Boundary-level quantities:

- boundary velocity
- local curvature
- boundary energy if orientation data are available
- boundary character/misorientation if EBSD or diffraction data are available

### 7. Individual grains vs population statistics

Population statistics answer:

- Is the whole microstructure coarsening?
- Is the average grain size increasing?
- Is the grain-size distribution changing?

Individual grain tracking answers:

- Which grain grew?
- Which grain shrank?
- Which grain disappeared?
- Did one grain become abnormal?
- Did growth depend on neighborhood, size, shape, or orientation?

Short phrase for the meeting:

Population statistics tell us whether grain growth happens. Individual tracking tells us how it happens.

### 8. Why tracking is difficult physically

Tracking is difficult because grain growth is not just smooth object motion.

Physical complications:

- grains can shrink and vanish
- grains can grow into neighbors
- boundaries can change shape
- topology can change at triple junctions
- abnormal grains can grow very differently from the average
- apparent boundary motion may include drift or imaging contrast changes

TEM-specific complications:

- the same grain can change contrast over time
- some boundaries are weak or broken
- diffraction contrast does not always equal crystallographic boundary
- EBSD/orientation maps are not perfectly registered to TEM video frames

### 9. Connection to our TEM video project

The physics goal:

Understand grain-growth behavior in nanocrystalline metal TEM videos.

The computer-vision goal:

Convert noisy TEM frames into temporally consistent grain objects.

The measurement goal:

Extract physical quantities from the tracked grain objects: grain area, size distribution, boundary motion, growth/shrinkage, disappearance, and possibly abnormal growth.

## Suggested 5-10 Slides

1. Polycrystalline material: grains and grain boundaries.
2. Why boundaries move: energy, curvature, mobility.
3. Normal grain growth.
4. Abnormal grain growth.
5. What materials scientists measure.
6. Population statistics vs individual-grain tracking.
7. Why TEM tracking is physically difficult.
8. Why this motivates object-level/video tracking.
9. Our project: segmentation to tracking to physical measurements.

## Textbooks To Use Through Library Access

Do not rely only on papers. Stefan explicitly asked for textbooks.

Recommended:

1. Callister and Rethwisch, *Materials Science and Engineering: An Introduction*
   - Use for basic definitions of grains, grain boundaries, and microstructure.

2. Humphreys and Hatherly, *Recrystallization and Related Annealing Phenomena*
   - Use for recovery, recrystallization, normal grain growth, abnormal grain growth.

3. Gottstein and Shvindlerman, *Grain Boundary Migration in Metals*
   - Use for boundary migration, mobility, driving forces, and deeper physics.
