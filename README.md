# SIR – Road Detection and Mapping from Satellite Images

A Streamlit web app that detects roads in satellite images using a deep learning segmentation model, and shows the result on an interactive map. Built as part of the SIR (Smart Infrastructure and Roads) project in the SDAIA T5 x Tuwaiq Academy Data Science & AI program (2024), to help visualize up-to-date road networks for smart city planning.

![SIR app: satellite image and detected roads on a split map](sir-app-demo.png)

## What it does

1. The user uploads a satellite image (GeoTIFF).
2. The image is resized to 256x256 and normalized.
3. A U-Net model (TensorFlow/Keras) predicts a road mask for the image.
4. The prediction is saved as a new GeoTIFF that keeps the original coordinates (CRS and transform).
5. The original image and the detected roads are shown side by side on a split-panel map, so the user can compare them.

If no image is uploaded, the app loads a sample image and its prediction.

## Results

Predicted road masks from a simple and a larger model, compared with the original mask and the satellite image:

![Model results compared with the original mask](sir-model-results.png)

## Tech stack

- Python, TensorFlow/Keras (U-Net segmentation model)
- OpenCV and NumPy for preprocessing
- Rasterio and GDAL for reading and writing GeoTIFF files
- Streamlit and leafmap for the web app and the interactive map

## Team and my role

SIR was a team project of four members. We worked on all stages together, and each member experimented with a different modeling approach before we compared the results. I took part across the whole pipeline: preparing the satellite image data, training and comparing segmentation models, the prediction and GeoTIFF export step, and the Streamlit app.

## Run locally

```bash
pip install -r requirements.txt
streamlit run Home.py
```

The app is based on the open-source [streamlit-map-template](https://github.com/opengeos/streamlit-map-template).
