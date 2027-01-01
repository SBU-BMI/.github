# Biomedical Informatics, Stony Brook University

Open-source tools for computational pathology: whole slide image (WSI) analysis, deep learning for histopathology, and the QuIP platform for storing, viewing, and sharing results.

Website: [bmi.stonybrookmedicine.edu](http://bmi.stonybrookmedicine.edu)

## Start here

| Repo | What it is |
|---|---|
| [wsinfer](https://github.com/SBU-BMI/wsinfer) | Patch-based classification pipeline for whole slide images. Pretrained models in [wsinfer-zoo](https://github.com/SBU-BMI/wsinfer-zoo). |
| [champkit](https://github.com/SBU-BMI/champkit) | Benchmarking toolkit for patch-based histopathology image classification. |
| [SpinPath](https://github.com/SBU-BMI/SpinPath) | CLI for specimen-level inference on whole slide images. |
| [quip_distro](https://github.com/SBU-BMI/quip_distro) | Docker Compose distribution of the QuIP platform: caMicroscope viewer, PathDB, and analysis services. |
| [PathDB](https://github.com/SBU-BMI/PathDB) | Image and annotation database behind QuIP. |

## Analysis models

| Repo | What it is |
|---|---|
| [quip_cnn_segmentation](https://github.com/SBU-BMI/quip_cnn_segmentation) | CNN nucleus segmentation. |
| [quip_cancer_segmentation](https://github.com/SBU-BMI/quip_cancer_segmentation) | Tumor region segmentation. |
| [quip_classification](https://github.com/SBU-BMI/quip_classification) | Patch classification models. |
| [u24_lymphocyte](https://github.com/SBU-BMI/u24_lymphocyte) | Tumor-infiltrating lymphocyte (TIL) detection. |
| [quip_paad_cancer_detection](https://github.com/SBU-BMI/quip_paad_cancer_detection), [quip_prad_cancer_detection](https://github.com/SBU-BMI/quip_prad_cancer_detection), [quip_lung_cancer_detection](https://github.com/SBU-BMI/quip_lung_cancer_detection) | Cancer-type-specific detection models. |
| [histopathology_analysis](https://github.com/SBU-BMI/histopathology_analysis) | Deep learning methods for histopathology image analysis. |
| [deep_survival_analysis](https://github.com/SBU-BMI/deep_survival_analysis), [tumor-til-survival-analysis](https://github.com/SBU-BMI/tumor-til-survival-analysis) | Survival analysis from image features. |
| [til_align](https://github.com/SBU-BMI/til_align) | Tumor-TIL alignment and downstream analysis of cancer and lymphocyte prediction outputs. |
| [pyradiomics_features](https://github.com/SBU-BMI/pyradiomics_features) | Docker pipeline for patch-level pyradiomics features from segmented slides. |

## QuIP utilities

| Repo | What it is |
|---|---|
| [cancer-data-bridge](https://github.com/SBU-BMI/cancer-data-bridge) | REST API bridging caMicroscope, 3D Slicer, and MongoDB. |
| [findapi](https://github.com/SBU-BMI/findapi) | Minimal REST interface to MongoDB collections. |
| [SegmentationLoader](https://github.com/SBU-BMI/SegmentationLoader) | Load WSI segmentations into MongoDB. |
| [featuremap_util](https://github.com/SBU-BMI/featuremap_util) | Convert prediction outputs into PathDB featuremaps. |
| [manifest_util](https://github.com/SBU-BMI/manifest_util) | Generate upload manifests for PathDB. |
| [quip_reports](https://github.com/SBU-BMI/quip_reports) | Export image and annotation inventory reports. |
| [quip_converter](https://github.com/SBU-BMI/quip_converter) | Convert vendor slide formats to tiled multiresolution TIFF. |
| [ImageLoader](https://github.com/SBU-BMI/ImageLoader) | Register images and map files in PathDB from a CSV manifest. |
| [uploadHeatmaps](https://github.com/SBU-BMI/uploadHeatmaps) | Load heatmap JSON files into a PathDB collection. |
| [pyradiomicsLoader](https://github.com/SBU-BMI/pyradiomicsLoader) | Load pyradiomics feature CSVs into a QuIP instance. |
| [QuIPImageFetch](https://github.com/SBU-BMI/QuIPImageFetch) | Download image tiles and metadata from a QuIP server. |
| [quip_wsi_quality](https://github.com/SBU-BMI/quip_wsi_quality) | Docker image for WSI quality control with HistoQC. |
| [FeatureMap](https://github.com/SBU-BMI/FeatureMap) | Browser viewer for PathDB TIL and feature maps. |

## Other

| Repo | What it is |
|---|---|
| [SlicerPathology](https://github.com/SBU-BMI/SlicerPathology) | 3D Slicer extension for pathology segmentation. |
| [nscale](https://github.com/SBU-BMI/nscale) | High-performance image analysis libraries (C++, MPI). |
| [region-templates](https://github.com/SBU-BMI/region-templates) | Region Templates runtime for large-scale image analysis. |
| [MappingOHDSI2HDF5](https://github.com/SBU-BMI/MappingOHDSI2HDF5) | JSON mappings from OHDSI tables to HDF5. |
| [Nanoborb](https://github.com/SBU-BMI/Nanoborb) | Offline-first desktop toolkit for viewing and annotating whole slide images. |
| [imagebox](https://github.com/SBU-BMI/imagebox) | Client library for slicing large images stored in Box. |
| [featurescape](https://github.com/SBU-BMI/featurescape) | Interactive web exploration of image feature landscapes. |
| [spark-gis](https://github.com/SBU-BMI/spark-gis) | SparkGIS spatial query engine on Apache Spark. |
| [org-checkup](https://github.com/SBU-BMI/org-checkup) | Health report for a GitHub organization: stale PRs, missing CI or licenses, and end-of-life Docker base images. |

## Funding

This work is supported by NCI U24 and related awards. See individual repositories for grant acknowledgements.

## License

Most repositories are released under the BSD 3-Clause License. Check each repository's `LICENSE` file.

<br>
