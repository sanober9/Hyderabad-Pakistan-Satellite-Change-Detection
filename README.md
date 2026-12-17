# Hyderabad Pakistan Satellite Image Change Detection (2020–2025)

## Project Overview
This project investigates vegetation changes in Hyderabad, Sindh, Pakistan, using Sentinel-2 satellite imagery from 2020 and 2025.

## Objectives
- Analyze satellite imagery from two different years.
- Calculate Normalized Difference Vegetation Index (NDVI).
- Compare vegetation distribution between 2020 and 2025.
- Generate a preliminary vegetation change detection map.

## Technologies Used
- Python
- Google Colab
- Sentinel-2 Satellite Imagery
- Rasterio
- NumPy
- Matplotlib
- Microsoft Planetary Computer

## Preliminary Results

| Parameter | Result |
|---|---:|
| Vegetation area (2020) | 247.75 km² |
| Vegetation area (2025) | 182.65 km² |
| Estimated area change | -65.09 km² |
| Percentage change | -26.27% |

*Note: These are preliminary NDVI-threshold estimates and require cloud masking and validation before being interpreted as confirmed vegetation loss.*

## Project Output
See `Hyderabad_Vegetation_Change_Map.png` for the preliminary change map.

## Current Status
NDVI-based preliminary change analysis completed. Random Forest classification and accuracy assessment are not yet implemented.

## Research Area
Hyderabad, Sindh, Pakistan.

## Author
Sanobar Asghar
