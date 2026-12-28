# Layered Representations from a Single Image
A computer vision project that decomposes a single RGB image into multiple semantic RGBA layers using instance segmentation and monocular depth estimation.

## Overview

This project explores how a single 2D image can be represented as a collection of separate layers.

It combines:

- **YOLO11n-Seg** for object detection and instance segmentation.
- **Depth Anything V2 Small** for relative depth estimation.
- **OpenCV, NumPy and Pillow** for image processing and layer generation.

The extracted object layers and background are arranged using estimated relative depth information. The layers are then composited to reconstruct the original image.

## Pipeline

1. Load an input RGB image.
2. Detect and segment individual objects using YOLO11n-Seg.
3. Estimate relative depth using Depth Anything V2 Small.
4. Generate RGBA layers for detected objects.
5. Assign overlapping pixels to one object to create non-overlapping layers.
6. Extract the background as the complement of detected object masks.
7. Estimate a near-to-far layer ordering using median depth values.
8. Composite the layers and compare the reconstruction with the original image.

## Technologies

- Python
- PyTorch
- YOLO11n-Seg
- Depth Anything V2 Small
- Hugging Face Transformers
- OpenCV
- NumPy
- Pillow
- Matplotlib
- Google Colab with NVIDIA Tesla T4 GPU

## Repository Structure

```text
single-image-layer-decomposition/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── DLCV_Project_Layer_Decomposition.ipynb
├── sample_images/
│   └── sample_2.jpg
├── outputs/
├── report/
│   └── project_report.pdf
```

## Sample Results

The sample image contains five detected object instances, including four benches/chairs one dining table.

The output directory contains:

- Original image
- Estimated depth map
- five individual object RGBA layers
- Background RGBA layer
- Reconstructed image
- Original-versus-reconstructed comparison
- JSON metadata describing the extracted layers

## Evaluation

The first sample produced the following results:

| Metric | Result |
|---|---:|
| Object instances detected | 5 |
| Object pixel coverage | 14.79% |
| Reconstruction MAE | 0.0000 |
| Reconstruction MSE | 0.0000 |
| Reconstruction PSNR | Infinite |

The zero reconstruction error occurs because the original RGB pixels are preserved across the object and background layers. It demonstrates exact pixel reconstruction, but does not independently establish segmentation or depth-estimation accuracy.

## Limitations

- Depth estimation is relative, not metric.
- Layer ordering based on median depth is approximate.
- Object segmentation may omit objects or include imperfect boundaries.
- The background is extracted from the original image rather than generated through inpainting.
- Overlapping pixels are assigned using detection confidence, which does not guarantee physically correct occlusion ordering.
- The project does not perform intrinsic image decomposition into albedo and shading.

## Future Scope

- Improve object boundaries using more advanced segmentation models.
- Use depth-aware occlusion reasoning.
- Apply image inpainting to generate clean backgrounds.
- Extend the pipeline to video.
- Explore intrinsic decomposition into reflectance and shading.

## How to Run

1. Open the notebook in Google Colab.
2. Enable a GPU runtime.
3. Install the dependencies listed in `requirements.txt`.
4. Upload an input image when prompted.
5. Run the notebook cells sequentially.
6. Inspect the generated layers and reconstruction in the output directory.

## Project Report

The detailed project report will be available in the `report/` directory.

## Acknowledgements

- Ultralytics YOLO
- Depth Anything V2
- Hugging Face Transformers
