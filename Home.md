Welcome to the QuantaViewer wiki!
# About
QuantaViewer is a collection of my own Python functions and classes dedicated to gamma spectrometry analysis.
You can load your own data, calibrate it in terms of energy and efficiency, compare, add measurements together and finally visualize it.

Please check example code in main function of [spectrometer.py](https://github.com/barklis/QuantaViewer/blob/main/src/spectrometer.py)

The project is in the initial stage, please wait for the next updates which will include identification capabilities, activity estimation, and more...
 
# Usage
First, create an object of class: `spectrum = Spectrometry(channels_number)` which will create a virtual gamma spectrometer for a particular measurement. You can add and subtract measurements between the same device's data which will result in new objects.
## Loading data
You can load your data from .TXT file or .TKA files using `spectrum.load_data_from_file('example_gamma_spec.TXT')` and `spectrum.load_data_from_tka_file('example_gamma_spec.TKA')`.
## Calibration
You can calibrate raw data using method `spectrum.calibrate_energy(energy_calibration_function)`.
Similarly, efficiency calibration can be applied by `spectrum.calibrate_efficiency(eff_function)` and normalized spectrum is calculated after `spectrum.calculate_normalized_spectra()`.
## Printing data
The Spectrometry class includes 3 functions for printing data to stdout in form of columns. These methods allow you to print raw data, energy-calibrated spectra, and spectrum data normalized by the efficiency of the detector.

    spectrum.print_raw_data()
    spectrum.print_spectrum_data()
    spectrum.print_normalized_spectrum()

## Ploting
To plot gamma spectrum data use one of 3 methods:


    spectrum.plot_raw_data()
    spectrum.plot_spectrum()
    spectrum.plot_normalized_spectrum()

and to plot calibration data:


    spectrum.plot_energy_calibration()
    spectrum.plot_efficiency_calibration()

## Example plots

Raw data:

![raw_data](https://user-images.githubusercontent.com/36824240/188156773-66f31f8f-8624-4925-9bc5-49b65347c387.png)

Energy calibrated data:

![energy_calibrated_data](https://user-images.githubusercontent.com/36824240/188157017-c276b699-30e0-4f80-a27a-d75f5cf2887f.png)

Data normalized by efficiency of detector:

![efficiency_normalized_data](https://user-images.githubusercontent.com/36824240/188157108-067202d1-a07b-4ab0-946e-07ea06b23465.png)

Energy calibration:

![energy_calibration](https://user-images.githubusercontent.com/36824240/188157219-463ccc22-f9ba-46f0-a5bf-2c963c40ed31.png)

Efficiency calibration:

![efficiency_calibration](https://user-images.githubusercontent.com/36824240/188157244-abd24439-f68e-42b9-94a3-2bfb504c3161.png)

