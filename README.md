# SAMWOOD

### Segmentation and Quantitative Analysis of Wood Anatomical Sections (Modern & Fossil) Using SAM2

SamWood is an open-source Python package designed to automate the segmentation and measurement of wood cells in transverse sections of both modern and fossil samples.
It uses [SAM2 (Segment Anything Model 2)](https://arxiv.org/abs/2408.00714), a state-of-the-art Vision Transformer for zero-shot segmentation, and a dedicated algorithms to reconstruct cell files and extract anatomical traits along growth gradients.

<img width="1240" height="1014" alt="image" src="https://github.com/user-attachments/assets/ce7634b0-ec3c-4395-9f9c-642afa0f6e50" />


## Installation

### Dependencies installation

We rely on some dependencies :
 - `sam2` for the deep learning segmentation, 
 - `opencv-python` and `tifffile` for image handling,
 - `scipy` and `pandas` for cell lines graph analysis,
 - `matplotlib` as an optional dependency for plots.

Please check [sam2 documentation](https://github.com/facebookresearch/sam2/?tab=readme-ov-file) for sam2 installation instructions.

### Samwood installation

To install, you can use the following command

```
pip install git+https//github.com/umr-amap/samwood.git
```

## Segment cells on an image


To work, samwood must find the sam2 model config and corresponding weights. By default, the script will search for a `./sam2` path within this project but you can provide another path.
You also need to provide an input path and output path. 
The script assumes your images are `.tif` files.

```
python src/segment_fossil.py -i path/to/your/tiff/images -o path/to/output/directory
```

## Create connection graph and identify cell lines

```
python src/cell_line_extractor.py -i path/to/previous/output/directory
```
