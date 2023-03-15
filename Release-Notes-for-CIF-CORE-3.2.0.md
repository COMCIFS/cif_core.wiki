# What's New: CIF Core 3.2.0

The following changes are relative to 3.0.13, which was the last released version. Note that the canonical form of all
data names contains a period `.` separating the category name from the rest of the data name. The earlier style of
data name (all underscore separators) is still accepted. Authors of CIF reading software should accept both styles.

## New capabilities

### Author lists

Authors can now be identified by an opaque identifier, instead of relying on a unique first name, last name combination.
See the `AUDIT_AUTHOR` and `PUBL_AUTHOR` categories. Authors of software that writes CIF files may add `_audit_author.id` and `_publ_author.id` to their output without risking breakage of legacy software.

### Elemental composition

_To be written_

### Multi-block data sets

As specified in [this document](http://comcifs.github.io/accepted/multi-block-principles),
complex data may now be distributed over multiple data blocks.
The `Default` way of distributing data, which is backwards-compatible, specifies that items
in `Set` categories may only take one value per data block. If more than one data block will
contain values from such `Set` categories, key data names must have been assigned in the dictionaries 
to those `Set` categories.

The `DIFFRN` category and related categories have now been equipped with a key
data name (`_diffrn.id`) allowing experiments undertaken in varying environmental conditions to be
expressed as a single, multi-block data set.

Future releases will expand this multi-block capability to further categories.

Software that is unaware of such multi-block data sets should still function correctly when passed
the contents of any single data block.

### Cells measured under different conditions to the diffraction data

In the original CIF core, `_cell_measurement.temperature` and `-_pressure` were provided to allow
for the unit cell measurement conditions to differ from those used for the data collection. These
data names have now been deprecated. In the usual case that the cell was determined at the same time
as the diffraction peaks, cell measurement conditions are indicated using
`_diffrn.ambient_temperature` and `_diffrn.ambient_pressure`. In the rare case that the unit
cell was measured under different conditions, `_cell_measurement.condition_id` should be set to
the `_diffrn.id` of a data block containing the cell measurement conditions provided using `_diffrn.ambient_temperature`
and `_diffrn.ambient_pressure`. See _insert link to example_ for an example.

## New data names

* `_audit_author.id` and `_publ_author.id` (see above).
* `_diffrn_refln.intensity_{bg_1, bg_2, net, peak, total}` have been added to allow quantities that are not directly measured
counts to be recorded. The `_diffrn_refln.counts_*` data names should only be used when the quantity recorded has a standard
uncertainty determined by counting statistics.
* `_exptl_absorpt.special_details` for describing absorption corrections where other data names are not sufficient.
* data names for more detailed description of elemental compositions: see above.
* `_citation.URL` and `_journal_paper.URL`
* `_journal.paper_number` and `_journal.paper_pages`
* `_model_site.adp_eigenvectors` and `_model_site.adp_eigenvalues`.

## Deprecated data names

The following data names should no longer be used. If your software outputs them, you should update to their replacements. If
your software reads them, it should be updated to also read the replacements.

* `_diffrn_radiation.type` and `_diffrn_radiation.xray_symbol` have been replaced by `_diffrn_radiation_wavelength.type` and `_diffrn_radiation_wavelength.xray_symbol`

* `_cell_measurement.temperature`, `pressure` etc... These should almost always be replaced by
`_diffrn.ambient_{temperature/pressure/etc.}` See above for more details.

## Removed data names

Normally, data names are never removed. The followed data names were introduced with the original DDLm dictionaries, but never used
in data files, so it was decided that it would be safe to remove them.

* `_model_site.adp_eigen_system`
* `_citation_author.key`
* `_citation_editor.id`

## Minor improvements

* Updated author-related definitions to explain how single-name authors are handled.
* Fixed various references and URLs
* Clarified that `_atom_site.disorder_assembly` and `-_group` also apply to compositional disorder.

## Fixes

* Corrected `DIFFRN_STANDARD` to `DIFFRN_STANDARDS` for consistency with DDL1 core dictionary