# What's New: CIF Core 3.3.0

The following changes are relative to 3.2.0, which was the last released version (May 2023). Only the most significant changes are detailed below; the full list of changes is available [here.](https://github.com/COMCIFS/cif_core/compare/3.2.0...rc-3.3.0)

## Electron Diffraction

A collaboration with the [NanED group](https://naned.eu/) led to a number of new data names, and additions to existing definitions, that were incorporated into the core dictionary as they had general application outside ED. Among other things, the new definitions cover:
   - Sample tracking
   - Sample mosaicity
   - Choice of diffraction theory
   - Sample shape refinement

Further documentation and examples of use are available [in the cif_ed repository](https://github.com/COMCIFS/cif_ed).

## Radiation damage

New data names for [flux density](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L389), [total dose](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L571), and [total exposure time](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L613) were defined as a step towards characterisation of radiation damage.

## Form factors

In addition to the previously-existing Cromer-Mann and Fox parameterisations of atomic form factors, the `ATOM_TYPE_SCAT` category now includes data names for recording [exponential polynomial](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L25938), [Gaussian](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L26028), and [inverse Mott-Bethe](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L26202) descriptions of form factors over user-defined ranges of sinθ/λ.

A separate category, [`ATOM_SCAT_VERSUS_STOL`](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L21362), has been added where scattering factors as a function of sinθ/λ can be tabulated.

## Reflections

Reflection lists used to be indexed using `hkl`. However, there are important situations where `hkl` may not identify a unique reflection: for example, lists of unmerged reflections from imaging detectors and higher-dimensional modulated structures. Therefore, use of `hkl` as the unique
key to a reflection list has been superseded by use of opaque identifiers [`_diffrn_refln.id`](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L4414) and [`_refln.id`](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L7137) (typically an
integer numbering). Of course, software that assumes `hkl` does
not repeat will continue to process CIF files correctly for types of data where this assumption holds, such as merged reflection lists from untwinned, non-modulated structures.

## Permanent identifiers

A few data names have been added to capture permanent identifiers linked to external metadata systems. [`_exptl.method_id_PaNET`](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L9024) identifies the relevant technique from the [PaNET ontology](https://pan-ontologies.github.io/PaNET/). The [`DIFFRN_COMPONENT_PID`](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L2491) category lists identifiers for instrumentation components such as detectors or entire lab diffractometers. Currently, DataCite DOIs and ePICs handles pointing to metadata matching the [RDA PIDINST](https://www.pidinst.org/) schema are supported.

The work on adding support for persistent identifiers was achieved in collaboration with the European funded [OSCARS project](https://oscars-project.eu/), [work-package 2](https://oscars-project.eu/oscars-work-packages).

## Authors and auditing

Both [`AUDIT_AUTHOR`](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L15715) and [`PUBL_AUTHOR`](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L19383) categories now separate name and address. `AUDIT_AUTHOR` also includes email, fax (remember those?) and telephone contact details.

We now recommend that dictionaries include a list of dictionary authors. If your name is missing from the [newly-added author list](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L28959) and should be on it,
please raise an issue.

## Shifting definitions around

All definitions related to spreading data across multiple data blocks have been moved to the [multiblock dictionary](https://github.com/COMCIFS/cif_multiblock/multi_block_core.dic). At the same time, the auxiliary dictionaries containing tables of default enumerated values (see next item), the [attribute templates](https://github.com/COMCIFS/Attribute_Templates/blob/rc-2.0.0/templ_attr.cif), and [the DDLm dictionary itself](https://github.com/COMCIFS/DDLm/blob/rc-4.2.0/ddl.dic) have been moved to separate repositories.

## Default values from tables

The DDLm dictionary language introduced default values that depend upon the value of another data name, for example, the default value for the atomic number of an atom could be found from the atomic symbol. These lists of default values are contained within an [auxiliary dictionary
file](https://github.com/COMCIFS/Enumeration_Templates/blob/rc-1.4.9/templ_enum.cif). DDLm and the core dictionary have been updated to allow more than one data name to be used when looking up the default value, so that 
items like the
neutron scattering length (which depends on both atomic number and atomic weight) could have default values assigned. This change resulted
in the replacement of single-valued `_enumeration.def_index_id` in certain definitions being replaced by list-valued `_enumeration.def_index_ids`. Dictionary-aware software which utilises default enumerations should be updated accordingly.

## Missing data names from symCIF

Most data names from the old symCIF dictionary were merged into core CIF in previous releases. However, three data names from symCIF
were omitted and have been added in this release. They are used to state the reference setting of a space group (`_space_group.reference_setting`), and the (P,p) and (Q,q)
augmented matrices (`_space_group.transform_Pp_abc`, `_space_group.transform_Qq_xyz`) to transform between that reference setting and the setting used in the CIF file.
 
## Corrections

The [definition for _Z_](https://github.com/COMCIFS/cif_core/blob/5abd25b41cae2b080f013861a8fb3dadcc6b7219/cif_core.dic#L907) (number of formula units in the unit cell) has been adjusted to account for the [determination by the IUCr Commission for Crystallographic Nomenclature](https://doi.org/10.1107/S2053273325007053) that Z could, in rare cases, be non-integral. This is an expansion of the set of possible values for _Z_ and does not invalidate existing data files.

