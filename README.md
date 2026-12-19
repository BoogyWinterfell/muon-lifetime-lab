# Measuring the Muon's Lifetime
## Abstract
This repository contains the raw experimental data and analysis code for the laboratory report Measuring the Muon's Lifetime by Amir Sufa and Ben Gordon. In this experiment we had to calibrate a muon detector to a detect a muon flux close to theory using measurements of muon rates for different pairings and an effective area calculation using a Monte Carlo simulation, and measured muon decay event timespans to determine the average muon's lifetime. We then used that to calculate the lifetimes of the muon and antimuon and the ratio between them in the flux. The Jupyter notebook in this repository parses raw DATA files from the software connected to the detector, performs an iterative Monte Carlo simulation of the muon flux that reaches our detector, creates a quadratic plane fit of the different TH0HV pairings against the muon rate, and creates and analyses a histogram of measured lifetime and the number of events using data driven background estimation. Running the notebook produces all figures, tables and values found in the report.

## File Descriptions

### Analysis & Environment Files
* **`AmirAndBenMuonLifetime.ipynb`**
  * **Description:** Main analysis notebook.
  * **Inputs:** All `.data` measurement files located in `muon-lifetime-lab/MuonCalibrationData/` and the file `26-12-09-09-40 TH 0.147 HV 11.820 Real Measurement.data`.
  * **Outputs:** Generates all Graphs used in the lab report and some more visual aids.
* **`requirements.txt`**
  * **Description:** Lists the Python package dependencies required to run the analysis notebook locally.
  * **Inputs:** None.
  * **Outputs:** Installs the required Python environment when passed to `pip install -r requirements.txt`.

### Raw Data
All files in the experiment follow the format `yy-mm-dd-hh-mm-ss TH <threshold> HV <high-voltage> [optional-text].data`
All are inputs for the analysis notebook.
#### `muon-lifetime-lab/MuonCalibrationData/`
Contains all the measurements used for the muon flux calibration section of the analysis
#### `muon-lifetime-lab/26-12-09-09-40 TH 0.147 HV 11.820 Real Measurement.data`
The 4 day sampling used to measure the muon lifetime.

---

## Running the Notebook

### In Google Colab
1. Upload `AmirAndBenMuonLifetime.ipynb` to any open Google Colab window (the Colab environment already includes the required dependencies).
2. Open the **Files** sidebar on the left and upload/copy the files under `muon-lifetime-lab/MuonCalibrationData` and the file`26-12-09-09-40 TH 0.147 HV 11.820 Real Measurement.data` directory into `/content/` (so it sits alongside the default `sample_data` directory).
3. Run all cells (`Runtime > Run all`). The paths in the notebook are pre-configured for the calibration folders and the real measurement file.

### Locally (VS Code)
1. In your selected virtual environment, install the dependencies:
   ```bash
   pip install -r requirements.txt
2. Update the data directory path at the top of `AmirAndBenMuonLifetime.ipynb` to point to your local neutrino-mass-data folder, then run all cells.
