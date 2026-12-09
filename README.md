# NIH BICAN - Chung UM1

Whole-brain light-sheet microscopy of 6-month-old App NL-G-F knock-in mice (homozygous, HOM)
and wild-type littermates (WT).

- Tissue processing (LifeCanvas Technologies pipeline): SHIELD preservation, sodium cholate-based
  delipidation, refractive-index matching in SmartIndex.
- Imaging: SmartSPIM light-sheet microscope, 9x objective, 0.718 x 0.718 x 1.0 um voxels.
- Channels: 561 nm excitation = amyloid beta (stain-ABeta); 642 nm excitation = DBH (stain-DBH).
- Data: stitched (destriped, tile-corrected) volumes stored as multiscale OME-Zarr, one file per stain,
  organised per the BIDS microscopy extension (sub-<mouse id>/micr/).
