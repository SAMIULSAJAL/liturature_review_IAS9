# Prompt Engineering

This note was merged from the old `ms_thesis_obsedian` vault.

## Prompt Engineering in Segment Anything Model (2025)

**Authors:** Yidong Jiang

**Type:** Survey

**Main idea:** Reviews prompt engineering strategies for SAM, including automatic, learned, and multimodal prompts.

**Key takeaways:**
- Prompt engineering is an active research area.
- Widely used in medical imaging, remote sensing, and scientific imaging.
- Automatic prompt generation is becoming increasingly important.

**Relevance to IAS-9:**
Suggests that MatSAM follows a broader trend rather than being a unique approach.

## SAMAug (2023)

**Authors:** Haixing Dai et al.

**Main idea:** Use SAM's initial segmentation mask to generate additional prompts and rerun SAM.

**Key takeaways:**
- Segmentation outputs can be used to generate new prompts.
- Maximum Distance and Saliency prompts work best.
- Improves segmentation without retraining SAM.

**Relevance to IAS-9:**
Supports the idea of using previous segmentation results to guide future prompts.

**Limitations:**
Single-image only. No video or tracking.
