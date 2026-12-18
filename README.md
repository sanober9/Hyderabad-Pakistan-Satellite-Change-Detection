# Satellite Image-Based Vegetation Change Detection in Hyderabad, Pakistan (2020–2025)

## Project Overview
This project analyzes vegetation changes in Hyderabad, Sindh, Pakistan, using Sentinel-2 satellite imagery from 2020 and 2025.

The study uses the Normalized Difference Vegetation Index (NDVI) and cloud masking to examine changes in vegetation greenness.

## Study Area
- Location: Hyderabad, Sindh, Pakistan
- Satellite: Sentinel-2
- Study Period: 2020–2025
- Spatial Resolution: 10 metres

## Methodology
1. Sentinel-2 satellite image acquisition.
2. Satellite band processing and reflectance correction.
3. NDVI calculation.
4. Scene Classification Layer (SCL) cloud masking.
5. Vegetation identification using NDVI threshold (NDVI > 0.3).
6. Vegetation area estimation.
7. Change analysis and visualization.

## Preliminary Results

| Year | Cloud-free vegetation area |
|---|---:|
| 2020 | 170.7 km² |
| 2025 | 300.5 km² |
| Difference | +129.8 km² |

## Visual Results

### Vegetation Comparison
![Vegetation Comparison](Hyderabad_Corrected_Vegetation_Comparison.png)

### NDVI Change Area
![NDVI Change Area](Hyderabad_NDVI_Change_Area.png)

### NDVI Change Map
![NDVI Change Map](Hyderabad_NDVI_Change_Map.png)

## Project Files
- `Satellite_Image_Change_Detection_Hyderabad.ipynb` – Analysis notebook.
- `Hyderabad_Corrected_Vegetation_Comparison.png` – Vegetation comparison.
- `Hyderabad_NDVI_Change_Area.png` – Area change visualization.
- `Hyderabad_NDVI_Change_Map.png` – NDVI change map.
- `Hyderabad_NDVI_Change_Results.csv` – Numerical results.

## Tools and Technologies
- Python
- Google Colab
- NumPy
- Rasterio
- Matplotlib
- Sentinel-2 Satellite Data
- NDVI and Remote Sensing

## Limitations
- Different cloud-free coverage between the two years.
- Single selected satellite scene per year.
- Results are preliminary and require further validation.

## Author
Sanobar Asghar

Computer Systems Engineering

Pakistan
