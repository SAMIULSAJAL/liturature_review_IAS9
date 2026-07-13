## Title: Novel concept-oriented synthetic data approach for training generative AI-Driven crystal grain analysis using diffusion model 

[[1-s2.0-S0927025625000667-main.pdf]]

### what they have done
- Generate synthetic TEM dataset
- trained the model on synthetic TEM images
- trained a model to do the semantic segmentation
### limitations
- not a video (each frames are individual)
- validate only on 3 Mo TEM images
- Accuracy : 97.2 %, but they didn't mentioned the false positive
- - assumptions of convex/Voronoi-like grains
### comments
- I tried this model, I fed out TEM dataset into their pre-trained model, but the result is not satisfactory, it's doing the over segmentation.


## Automated Grain Boundary Detection for Bright-Field Transmission Electron Microscopy Images via U-Net

[[ automated_grain_boundary_detection_tem_unet_patrick_2023.pdf]]

Remarks:
- most relevant work
- they have TEM images like us with labeled images

