# Amazon Forest Loss Analysis

This repository contains a project developed for the Image Processing and Learning for Earth Observation course at Technische Universität Berlin. The project focuses on analyzing forest loss in the Amazon region of Brazil using Sentinel-2 satellite imagery and deep learning models.

---

## Overview

The goal of this project was to study deforestation patterns in the Brazilian Amazon by combining satellite image processing, convolutional neural networks, and classical vegetation indices. The work is organized into three independent tasks, each implemented and documented in a dedicated Jupyter Notebook.

---

## Project Structure

- `Task_1.ipynb`: Downloads and prepares Sentinel-2 satellite images for a selected area of the Brazilian Amazon in two different years, building the dataset used in subsequent tasks.
- `Task_2.ipynb`: Fine-tunes a convolutional neural network for image segmentation to produce binary forest/non-forest masks from the Sentinel-2 imagery.
- `Task_3.ipynb`: Compares the CNN-predicted masks with masks derived from standard vegetation indices used to detect vegetation loss, analyzing differences between the two approaches.

---

## How to Run the Project

1. Create and activate a Python environment with Jupyter Notebook or JupyterLab installed.
2. Install the required dependencies (as specified in the course instructions or at the top of each notebook).
3. Open the desired notebook (`Task_1.ipynb`, `Task_2.ipynb`, or `Task_3.ipynb`) in Jupyter.
4. Follow the instructions inside the notebook to download/access the datasets and models, then execute the cells from top to bottom.

At the moment, the dataset and trained models are not included in this repository and will be uploaded at a later time.

---

## Documentation

The methodology, intermediate results, and final analysis are documented directly within the three Jupyter Notebooks.

---

## Technologies

- Python
- Jupyter Notebook
- Sentinel-2 satellite imagery
- Convolutional Neural Networks for image segmentation
- Vegetation indices for forest loss analysis

---

## License

This project is released under the MIT License.

---

## Notes

This project was developed as part of a university course on image processing and learning for earth observation. The code and notebooks are provided for educational purposes.
