# Diffusion MRI lab

A free interactive course on diffusion MRI: 11 lessons with virtual experiments, 37 equations you can move, and one real brain scan.

**Website:** https://mohammadhadiaarabi.github.io/dmri-lab/

Everything runs in your browser. You change a slider or drag a number, and the simulation, the graph and the equation change at the same time. There are no accounts and nothing is sent anywhere.

## Lessons

1. **Water**: free and restricted diffusion, and why water shows the direction of fibres.
2. **Signal**: how two gradient pulses turn movement into signal loss, and the b-value.
3. **Tensor**: the diffusion tensor, FA and MD, and how noise changes them.
4. **Clean data**: noise, head motion, eddy currents and distortion, and how to repair them.
5. **Tissue**: why one change in FA can have many causes.
6. **Kurtosis**: when the water is not all the same.
7. **Crossing fibres**: where one ellipsoid is not enough, and spherical deconvolution.
8. **Tractography**: following fibres step by step, and the false connections it can make.
9. **Microstructure**: models such as NODDI, and why different tissues can give the same FA.
10. **Real brain**: a real scan, where you click a voxel and your browser fits the models.
11. **Pipeline**: one real scan in 15 steps, from the raw images to the connectome.

Every lesson ends with a box "Do it in dmriplat": a few steps in our free software [dmriplat](https://github.com/mohammadhadiaarabi/dmriplat), with the numbers you should see in the same real scan.

## Use it without internet

Download `index.html` and open it in your browser. The scan data are inside the file. Without internet, only the font changes.

## For teaching only

This course is for teaching. It is not for clinical use. The simulations are simplified, and the numbers come from simple models.

## Data

The real scan is the healthy volunteer CON01 from OpenNeuro ds001226 (Aerts and Marinazzo), CC0:
https://doi.org/10.18112/openneuro.ds001226.v5.0.0

It was processed with [dmriplat](https://github.com/mohammadhadiaarabi/dmriplat).

## Licence

The course (text, pictures and code) is under the [PolyForm Noncommercial License 1.0.0](LICENSE.md), the same as dmriplat and [dMRI Live](https://github.com/mohammadhadiaarabi/dmri-live). The scan data stay CC0.
