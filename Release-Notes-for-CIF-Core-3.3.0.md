# What's New: CIF Core 3.3.0

The following changes are relative to 3.2.0, which was the last released version (May 2023). Only the most significant changes are detailed below; the full list of changes is available [here.](https://github.com/COMCIFS/cif_core/compare/v3.2.0...rc-3.3.0)

## Electron Diffraction

## Form factors

## Reflections

Reflection lists used to be indexed using `hkl`. This has been superceded by use of opaque identifiers (typically an
integer numbering) to handle multiple observations of the same hkl, modulated structures, and other situations where `hkl` may
repeat in a reflection list. The new data names are `_diffrn_refln.id` and `_refln.id`. If your software is not written
for situations where `hkl` might repeat, it will continue to function correctly.

## Authors and auditing

## Multiblock

All definitions related to spreading data across multiple data blocks have been moved to the [multiblock dictionary](https://github.com/COMCIFS/cif_multiblock/multi_block_core.dic).

## Deprecated