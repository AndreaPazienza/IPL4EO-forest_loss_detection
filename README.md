# Amazon Forest Loss Analysis

Project for the Image Processing and Learning for Earth Observation course at TU Berlin. The project addresses forest loss in the Brazilian Amazon with Sentinel-2 imagery, a segmentation CNN and NDVI change detection, developed in PyTorch Lightning as Jupyter Notebooks. The repository contains the notebooks of the three project tasks.

---

## Overview

The goal of this project was to measure deforestation in São Félix do Xingu (Pará, Brazil) between 2018 and 2024 from Sentinel-2 satellite imagery. The work is organized into three tasks: downloading and visualizing the imagery, fine-tuning a segmentation CNN for forest masks, and evaluating forest loss through bi-temporal change detection.

Fine-tuning a ResNet-18 FCN pretrained on BigEarthNet raised the validation mIoU from 62.8% to 70.4% (74% on the test set), and NDVI differencing measured a forest loss of 5.96% between 2018 and 2024, which was then compared with the CNN masks.

---

## Project Structure

- `Tasks/`: Contains the Jupyter Notebooks.
  - `Task_1.ipynb`: Downloads and visualizes two Sentinel-2 tiles of the study area from the Copernicus archive.
  - `Task_2.ipynb`: Fine-tunes a pretrained CNN for pixel-wise forest segmentation with PyTorch Lightning.
  - `Task_3.ipynb`: Quantifies forest loss with NDVI differencing and CNN segmentation differencing, and compares the two methods.

---

## How to Run

1. Create and activate a Python environment with Jupyter Notebook or JupyterLab installed.
2. Install the dependencies listed in the first cells of each notebook.
3. Open the notebooks in `Tasks/` in order, since each task uses the outputs of the previous one.
4. Set your [Copernicus Data Space](https://dataspace.copernicus.eu) credentials in `Task_1.ipynb` to download the imagery, then execute the cells from top to bottom.

---

## Documentation

The methodology, results and analysis are documented directly within the three notebooks.

---

## Technologies

- Python
- PyTorch Lightning
- Rasterio
- Jupyter Notebook
- Sentinel-2

---

## License

This project is released under the [MIT License](LICENSE).

---

## Notes

This project was developed as part of the Image Processing and Learning for Earth Observation course at TU Berlin. The code and notebooks are provided for educational purposes.  
The fine-tuning dataset and the pretrained model checkpoint provided by the course are not included in this repository.

---

## Acknowledgements

The task descriptions and notebook templates were provided by the course instructors; this repository adds the solutions.
