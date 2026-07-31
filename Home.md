# Welcome to the EAGLE Wiki
**The nested-EAGLE Application v1.1.0 release took place on July 31, 2026. It corresponds to the [nested-EAGLE v1.1.0](https://github.com/NOAA-EPIC/EAGLE/tree/release/public-v1.1.0) branch. For a comprehensive nested-EAGLE v1.1.0 documentation including setup, execution, and testing instructions, view the [Nested-EAGLE v1.1.0 User's Guide](https://epic-eagle.readthedocs.io/en/v1.1.0/). Visit the [NOAA EPIC Community Portal](https://epic.noaa.gov/nested-eagle-application-v1-1-0-release/) for more information about this release, including contributors.**

The NOAA-EPIC/EAGLE GitHub repository contains the code and external links needed to run the nested-Experimental AI Global and Limited-area Ensemble (nested-EAGLE) Application. EAGLE is a joint effort between NOAA Research Laboratories, the Earth Prediction Innovation Center (EPIC), and the National Weather Service, with the goal of providing the community with tools to develop, test, and deploy AI models for weather prediction. This release is an update to the v1.0.0 release from April 22, 2026, which was designed for training and evaluating a global-nested configuration of the European Centre for Medium-Range Weather Forecasts (ECMWF) and partner agencies’ Anemoi machine learning (ML) forecast system. It expands the retrospective forecast system into a global-nested near real-time (NRT) forecast system capable of being fully trained or run from a pretrained checkpoint file. It also incorporates several other updates currently available in the EAGLE repository. The new release includes the following updates:

- Integrated a global configuration into the nested-EAGLE framework 
- Integrated NRT forecast capability, for both global and global-nested configurations, into the nested-EAGLE framework
- Introduced a retrospective scorecard to compare various AI- and physics-based forecast systems
- Added a NRT forecast verification page for global-nested configurations

The nested‑EAGLE application is designed for ML model training on both a global domain (a choice of ~25 km or 100 km resolution) and a nested CONUS domain (a choice of ~6 km or 15 km resolution), producing atmosphere‑only near-real time (NRT) forecasts. The v1.1.0 release is supported on the NOAA Research and Development High Performance Computing System (RDHPCS) Ursa and for non-NOAA developers or community members, the native cloud environment provided by Microsoft Azure. Both platforms provide the Graphics Processing Unit (GPU) resources required for the timely execution of the current iteration of the EAGLE machine learning (ML) model training workflow. Users satisfying the following two prerequisites will find the nested-EAGLE pipeline preconfigured and ready to run.

- Access to NOAA’s RDHPCS machine Ursa, a similar High Performance Computing (HPC) system, or the native Azure cloud
- Access to a project with GPU node availability 

The nested‑EAGLE workflow includes environment setup, data preprocessing, ML training, inference, postprocessing, verification, and visualization. Preprocessing uses NOAA PSL’s [ufs2arco](https://github.com/NOAA-PSL/ufs2arco) utility to convert NOAA and non-NOAA datasets into anemoi‑ready training formats (e.g.,  Unified Forecast System (UFS) to Analysis Ready, Cloud Optimized (ARCO) format). ECMWF and partner agencies’ [anemoi-core](https://github.com/ecmwf/anemoi-core) performs model training and produces checkpoint files for [anemoi‑inference](https://github.com/ecmwf/anemoi-inference), which generates forecast outputs. Postprocessing converts these outputs into verification-ready formats.
Verification is performed using NOAA GSL’s [wxvx](https://github.com/maddenp-cu/wxvx) package, which leverages [Model Evaluation Tools (MET)](https://dtcenter.org/software-tools/model-evaluation-tools-met) to compute a wide range of statistics and generate diagnostic plots (e.g., RMSE, ME) for standard 2‑D and 3‑D variables across forecast lead times. The [eagle‑tools](https://github.com/NOAA-PSL/eagle-tools) Python package provides lightweight utilities for postprocessing and visualization of model performance metrics. Repository testing includes optimized end‑to‑end workflow tests and static code analysis.

This repository contains configuration and driver code for running an end-to-end machine learning pipeline for weather prediction. The pipeline is orchestrated using `make` targets and `uwtools`-based drivers, and provisions a self-contained set of conda environments to support each stage of the workflow. It includes configurations and workflows that guide users through a complete scientific machine learning process, from data preparation to model evaluation and visualization.

- A typical EAGLE workflow includes:

  - **Environment setup:** Creates the runtime environments used by each stage of the pipeline  
  - **Data preparation:** Provisions required static assets (e.g., grids and meshes) and produces Zarr-formatted datasets via `ufs2arco`  
  - **Model training:** Trains an Anemoi model using the prepared datasets, producing checkpoints for inference  
  - **Forecast generation:** Runs inference using `anemoi-inference` to generate forecast output  
  - **Postprocessing:** Converts forecast outputs into formats and structures expected by `wxvx`  
  - **Verification:** Runs `wxvx` against analysis and/or observations to produce MET statistics and visualizations  

---

## Contact Us

- **Code Managers:** Mariah Pope (mariah.pope@noaa.gov) and David (Alex) Burrows (david.burrows@noaa.gov)
- **User Support:** Post questions under [Discussions](https://github.com/NOAA-EPIC/EAGLE/discussions/categories/q-a) or email support.epic@noaa.gov

---

## Documentation and User Support

The EAGLE documentation provides comprehensive information on the workflow, including links to more detailed technical documentation for its components. Users may need different versions of the documentation depending on their needs:

| Version           | Description |
|------------------|------------|
| [Develop Branch](https://epic-eagle.readthedocs.io/en/latest/) | Documentation for the latest development version. May include gaps or in-progress updates. |
| [Release v1.1.0](https://epic-eagle.readthedocs.io/en/v1.1.0/) | Documentation for the v1.1.0 release of EAGLE. |
| [Release v1.0.0](https://epic-eagle.readthedocs.io/en/v1.0.0/) | Documentation for the v1.0.0 release of EAGLE. |

--- 