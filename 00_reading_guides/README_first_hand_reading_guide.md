# First-Hand Reading Guide For Stefan's Questions

This folder contains legally downloaded open-access papers that are directly useful for the next meeting.

## Best Reading Order

1. **Grain growth physics basics**
   - `grain_growth_different_time_scales_barmak_2021.pdf`
   - `unified_theory_grain_growth_hu_2019.pdf`
   - `why_grain_growth_not_curvature_flow_qiu_2024.pdf`

2. **Grain-boundary migration and what people measure**
   - `grain_boundary_migration_polycrystalline_alpha_fe_xu_2023.pdf`

3. **Your TEM segmentation problem**
   - `automated_grain_boundary_detection_tem_unet_patrick_2023.pdf`
   - `matsam_microstructure_extraction_li_2024.pdf`

4. **Why tracking should become object/video instance segmentation**
   - `sam2_segment_anything_images_videos_ravi_2024.pdf`
   - `video_instance_segmentation_survey_xu_2023.pdf`

## Which Source Answers Which Question?

### 1. What is a grain?
Start with a textbook source, then use the intro sections of:
- `grain_growth_different_time_scales_barmak_2021.pdf`
- `unified_theory_grain_growth_hu_2019.pdf`

Simple definition: a grain is a crystallite region with one lattice orientation inside a polycrystalline material.

### 2. What is a grain boundary?
Use:
- `grain_boundary_migration_polycrystalline_alpha_fe_xu_2023.pdf`
- `why_grain_growth_not_curvature_flow_qiu_2024.pdf`

Simple definition: a grain boundary is the interface between neighboring grains with different crystallographic orientations. It has excess energy and can migrate.

### 3. Why does grain growth happen?
Use:
- `grain_growth_different_time_scales_barmak_2021.pdf`
- `why_grain_growth_not_curvature_flow_qiu_2024.pdf`

Classical explanation: grain boundaries have energy, so the system reduces total grain-boundary area. Boundary motion is often modeled as curvature driven, but modern work shows this is incomplete in real crystalline materials.

### 4. Normal grain growth
Use:
- `unified_theory_grain_growth_hu_2019.pdf`
- `grain_growth_different_time_scales_barmak_2021.pdf`

Normal grain growth means statistically uniform coarsening: average grain size increases while the grain-size distribution remains relatively self-similar.

### 5. Abnormal grain growth
Use:
- `unified_theory_grain_growth_hu_2019.pdf`
- `why_grain_growth_not_curvature_flow_qiu_2024.pdf`

Abnormal grain growth means a small number of grains grow much faster than the surrounding matrix, producing a bimodal or exaggerated size distribution.

### 6. What do people measure?
Use:
- `grain_boundary_migration_polycrystalline_alpha_fe_xu_2023.pdf`
- `automated_grain_boundary_detection_tem_unet_patrick_2023.pdf`

Useful measurements:
- grain area
- equivalent diameter
- perimeter / boundary length
- centroid
- curvature
- boundary velocity
- grain-size distribution
- number of grains
- disappearing / shrinking / growing grains

### 7. Individual grains vs population statistics
Use:
- `grain_boundary_migration_polycrystalline_alpha_fe_xu_2023.pdf`
- `unified_theory_grain_growth_hu_2019.pdf`

Population statistics answer whether the whole microstructure coarsens. Individual tracking answers which grains grow, shrink, vanish, or become abnormal.

### 8. Why tracking is difficult
Use:
- `automated_grain_boundary_detection_tem_unet_patrick_2023.pdf`
- `video_instance_segmentation_survey_xu_2023.pdf`
- `sam2_segment_anything_images_videos_ravi_2024.pdf`

Main reasons:
- TEM contrast changes even for the same grain.
- Boundaries may be broken or low contrast.
- Semantic segmentation gives pixels, not object identities.
- Tracking needs consistent instances through time.
- Small segmentation errors cause identity switches.
- Drift and registration errors change apparent positions.

### 9. Connection to our TEM video project
Use:
- `automated_grain_boundary_detection_tem_unet_patrick_2023.pdf`
- `matsam_microstructure_extraction_li_2024.pdf`
- `sam2_segment_anything_images_videos_ravi_2024.pdf`
- `video_instance_segmentation_survey_xu_2023.pdf`

Key argument for the meeting:
The physics question is about grain-growth behavior. The computer vision question is how to convert noisy TEM videos into temporally consistent grain instances so that physical quantities can be measured.

## Classic Textbooks To Check Through University Access

I did not download unofficial copies of these books. They are copyrighted, but they are the right first-hand textbook anchors to use through the University of Cologne/FZJ library.

- William D. Callister and David G. Rethwisch, *Materials Science and Engineering: An Introduction*.
  - Look for chapters/sections on crystal defects, grain boundaries, recovery, recrystallization, and grain growth.

- F. J. Humphreys and M. Hatherly, *Recrystallization and Related Annealing Phenomena*.
  - Best textbook-style source for recovery, recrystallization, normal grain growth, abnormal grain growth, and annealing microstructures.

- Gunter Gottstein and Lasar S. Shvindlerman, *Grain Boundary Migration in Metals*.
  - Deeper source for grain-boundary mobility, driving forces, and boundary migration mechanisms.

- David A. Porter, Kenneth E. Easterling, and Mohamed Y. Sherif, *Phase Transformations in Metals and Alloys*.
  - Useful background for thermodynamic driving forces and microstructure evolution.

## Useful Web Pages For Quick Orientation

- Grain growth: https://en.wikipedia.org/wiki/Grain_growth
- Grain boundary: https://en.wikipedia.org/wiki/Grain_boundary
- Recrystallization: https://en.wikipedia.org/wiki/Recrystallization_(metallurgy)
- Abnormal grain growth: https://en.wikipedia.org/wiki/Abnormal_grain_growth

Use these for quick orientation only. For Stefan's request, cite the papers and textbooks above.
