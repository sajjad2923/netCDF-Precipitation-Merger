# netCDF Data Merger

This script helps you merge multiple netCDF files into one. It reads all `.nc` files from a specified folder, combines them based on the time dimension, and saves the merged data as a new netCDF file.
It works for CMIP6 or CMIP5 precipitation .nc files

## Requirements

- Python 3.x
- `xarray` library (install with `pip install xarray`)
- `glob` library (comes pre-installed with Python)

## How to Use

1. Download or clone this repository.
2. Make sure you have all your`.nc` files in one folder.
3. Update the `file_path` in the script to point to your folder with the `.nc` files.
