# Example scripts for calculating and refining magnetic PDFs

The python scripts and notebooks in this directory will give you an overview of how
to use diffpy.mpdf to calculate and refine magnetic PDFs. We have numbered them in
the recommended order that you work through the notebooks. Many of the example
scripts should be straightforward to adapt to your own neutron PDF data to perform
mPDF refinements.

## Requirements

The notebooks are written for diffpy.mpdf 1.1.0 or later. Install diffpy.srreal
and its dependencies from conda-forge.

Note for users of older versions: since diffpy.mpdf 1.1.0, `MagStructure.Uiso` follows the
atomic PDF convention (the mPDF peak width is sqrt(2 Uiso)), so Uiso values used
with older versions must be halved to give the same peak width. See the
[diffpy.mpdf changelog](https://github.com/FrandsenGroup/diffpy.mpdf/blob/master/CHANGELOG.md)
for other changes.
