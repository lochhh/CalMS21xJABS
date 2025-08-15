# CalMS21xJABS 
This repository contains code for converting a sample [CalMS21 dataset](https://sites.google.com/view/computational-behavior/our-datasets/calms21-dataset) from its original JSON format into [JABS-like Multi-Mouse Pose Estimation v3 Format](https://github.com/KumarLabJax/deep-hrnet-mouse?tab=readme-ov-file#multi-mouse-pose-estimation-v3-format) to be used with the [JABS behavior classifier](https://github.com/KumarLabJax/JABS-behavior-classifier). 

## JABS sample data
The JABS data used as reference is available in the `sample-data` directory.

## CalMS21 sample data
The CalMS21 data is available on Dropbox:
- [mouse044_task1_annotator1.mp4](https://www.dropbox.com/scl/fi/m79uiynfffhyfm9jje87e/mouse044_task1_annotator1.mp4?rlkey=vz8ysel718akbgjb4qfzjzr31&st=d5yso7ey&dl=0): The sample video file.
- [calms21_task1_train.json](https://www.dropbox.com/scl/fi/du2f8sic8izzgo7tf38wa/calms21_task1_train.json?rlkey=aaq12t1um63cq52nzyk92mtg9&st=kk2sdfxg&dl=0): The fully annotated training data in JSON format.

## Environment setup
To set up the environment, follow these steps:

1. Create a new conda environment with the required packages:
    ```bash
    conda create -n calms21jabs python h5py numpy jupyter
    ```

2. Activate the environment:
    ```bash
    conda activate calms21jabs
    ```

3. To deactivate the environment, use:
    ```bash
    conda deactivate
    ```

## Train and predict with JABS
Once the JABS-compatible .h5 file is created, refer to the [JABS documentation](https://jabs-tutorial.readthedocs.io/en/latest/index.html) for instructions to install and use JABS.