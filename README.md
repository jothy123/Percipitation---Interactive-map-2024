Here is a clean **README.md** you can use for GitHub for your precipitation mapping project, based on your script. 

````markdown
# Global Monthly Precipitation Analysis (2024)

This project creates a publication-quality animated global precipitation map from monthly GeoTIFF files using Python.

The workflow reads monthly precipitation rasters, applies a custom rainfall color ramp, overlays country boundaries and coastlines, highlights the highest precipitation location for each month, and exports the final result as an animated GIF.

## Features

- Reads monthly precipitation GeoTIFF files
- Creates an animated global precipitation GIF
- Uses Cartopy and Natural Earth for country boundaries and coastlines
- Applies a custom precipitation colormap
- Highlights peak monthly precipitation location
- Adds north arrow and cartographic styling
- Produces publication-style map outputs

## Technologies Used

- Python
- Rasterio
- Cartopy
- Matplotlib
- NumPy
- Pillow (PIL)

## Input Data

The script expects a folder containing monthly GeoTIFF precipitation files, for example:

```text
wc2.1_cruts4.09_2.5m_prec_2024-01.tif
wc2.1_cruts4.09_2.5m_prec_2024-02.tif
...
wc2.1_cruts4.09_2.5m_prec_2024-12.tif
````

## Output

The script generates:

* An animated GIF showing global monthly precipitation patterns for 2024

Example output file:

```text
global_monthly_precipitation_2024_publication_enhanced.gif
```

## Installation

It is recommended to use Anaconda.

### Create environment

```bash
conda create -n precipmap python=3.11
conda activate precipmap
```

### Install dependencies

```bash
conda install -c conda-forge rasterio cartopy matplotlib pillow numpy
```

## Project Structure

```text
project-folder/
│
├── data/
│   ├── wc2.1_cruts4.09_2.5m_prec_2024-01.tif
│   ├── wc2.1_cruts4.09_2.5m_prec_2024-02.tif
│   └── ...
│
├── north_arrow.png
├── precipitation_animation.py
├── README.md
└── output/
    └── global_monthly_precipitation_2024_publication_enhanced.gif
```

## How to Run

1. Update the input and output paths in the script:

```python
INPUT_FOLDER = r"your_input_folder_path"
OUTPUT_GIF = r"your_output_gif_path"
NORTH_ARROW_PATH = r"your_north_arrow_png_path"
```

2. Run the script:

```bash
python precipitation_animation.py
```

## Customization

You can modify:

* `FRAME_DURATION` to control animation speed
* `rain_colors` to change the rainfall color ramp
* title and subtitle text
* map styling, labels, and annotation settings

## Example Applications

* Climate data visualization
* Hydrological analysis
* GIS and cartography portfolio projects
* Environmental monitoring
* Research communication and publication graphics

## Notes

* Cartopy is required for map boundaries and coastlines
* A transparent PNG north arrow is recommended for better map design
* The script uses monthly global precipitation rasters and assumes geographic coordinates compatible with Plate Carrée display

## Author

Navajyothy Navendran


