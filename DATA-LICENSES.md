# Patient data: sources and licences

The planning cases inside the app are de-identified and come from public research datasets. If you reuse them, keep these credits and follow each licence. Users of data from The Cancer Imaging Archive (TCIA) also agree to its Data Usage Policy, including **not trying to identify participants**.

| Case | Licence | Commercial use |
|---|---|---|
| Prostate | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Allowed |
| Lung | [CC BY-NC 3.0](https://creativecommons.org/licenses/by-nc/3.0/) | **Not allowed** |
| Pancreas | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | Allowed |
| Breast | [CC BY-NC 3.0](https://creativecommons.org/licenses/by-nc/3.0/) | **Not allowed** |

## Prostate
Patient Prostate-AEC-003 from Prostate-Anatomical-Edge-Cases.

> Thompson RF, et al. Data from Stress-Testing Pelvic Autosegmentation Algorithms Using Anatomical Edge Cases (Prostate-Anatomical-Edge-Cases), version 1. The Cancer Imaging Archive, 2023. https://doi.org/10.7937/QSTF-ST65

Changes: cropped around the pelvis, down-sampled to half resolution in-plane, contours turned into voxel masks. Two bladder dose goals are relaxed for this patient because the bladder overlaps the PTV.

## Lung
Patient LUNG1-011 from NSCLC-Radiomics.

> Aerts HJWL, et al. Data From NSCLC-Radiomics (version 4). The Cancer Imaging Archive, 2019. https://doi.org/10.7937/K9/TCIA.2015.PF0M9REI

Changes: cropped around the thorax, down-sampled to half resolution in-plane, contours turned into voxel masks, both lungs combined minus the GTV.

## Pancreas
Patient Pancreas-CT-CB_001 (planning CT) from Pancreatic-CT-CBCT-SEG.

> Hong J, et al. Breath-hold CT and cone-beam CT images with expert manual organ-at-risk segmentations from radiation treatments of locally advanced pancreatic cancer (Pancreatic-CT-CBCT-SEG). The Cancer Imaging Archive, 2021. https://doi.org/10.7937/TCIA.ESHQ-4D90

Changes: planning CT only, cropped, down-sampled, contours turned into voxel masks. The target is a **teaching contour**, made by shrinking the clinical planning region (PTV + 1 cm) by 13 mm. It was not drawn by a clinician, and the app says so.

## Breast
Patient P1 from a dataset of the Mahdieh Oncology and Radiotherapy Center.

> Rezaei M, Khoshgard K, Mohammadbeigi A, Haghparast A. CT images and radiotherapy treatment planning of patients with breast cancer: A dataset. Mendeley Data, V3, 2025. https://doi.org/10.17632/vj83jj6fvt.3

Changes: one patient, cropped, down-sampled in-plane, lungs combined.
