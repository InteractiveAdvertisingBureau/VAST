# VAST GitHub cleanup

## Scope

Consolidate VAST references in this repository, retain VAST 2.x and 3.x for existing implementations, and keep the VAST CTV Addendum 2024 accessible alongside current VAST 4.x material. Preserve published specification text and document schema path migrations for implementers.

## Local baseline

- GitHub confirmed that `development` at `3cfad51` and the default branch `master` at `99d5d51` match the local audit baseline. Their histories have 38 development-only and four master-only commits. The four master commits add and then remove VAST 4.3 and 4.4 specification and image files. Review the merge result before publication.
- The root README had ten missing destinations. The VAST 2.0 and 3.0 Markdown files had 27 image references still pointing to `assets/`. The cleanup updates these references and adds direct links to the macro registry, CTV Addendum, and legacy archives.
- The README links to the local published PDFs for VAST 4.0, 4.1, and 4.2. VAST 4.3 has a Markdown version and a [published PDF](https://iabtechlab.com/wp-content/uploads/2022/09/VAST_4.3.pdf). Four table-of-contents links now resolve to their intended 4.3 sections after disambiguating reused anchor names. The published 4.4 Markdown has the same three reused anchor names. A complete comparison of 4.3 prose, tables, examples, and figures against the PDF remains open.
- The former `schemas/vast_4.3.xsd` was a one-byte placeholder. The README links to the 4.2 XSD for structural validation and the 4.3 specification for version-specific requirements.
- The [root README](README.md#xml-schema-path-migration) maps all six former schema paths to their current locations. Each legacy README also documents its version’s move. The [published VAST 4.4 XSD](VAST_4.4_schema.xsd) is a byte-for-byte copy from `master`. The [4.4.1 candidate](VAST_4.4.1_schema.xsd) has its own filename.

## VAST 4.4.1 release review

- VAST 4.4 specification and schema were published July 17, 2026. The 4.4.1 schema maintenance release is scheduled for December 17, 2026. The [release notes](VAST_4.x_release_notes.md#vast-441) describe the shared Linear and NonLinear `InteractiveCreativeFile` update.
- A type-level comparison confirmed that URI and data URI text validate against the published 4.4 XSD and the 4.4.1 candidate. The candidate also accepts one inline `HTMLResource` and rejects a second inline child, `IFrameResource`, and `StaticResource`. Both schemas accept empty content. The candidate accepts simultaneous URI text and `HTMLResource` through mixed content. Full VAST documents exercised both the Linear and NonLinear paths and reproduced the URI, data URI, inline HTML, mixed content, and duplicate child results. The [SIMID implementation note](VAST_4.4.1_SIMID_implementation_note.md) describes player isolation and the semantic validator rule for requiring exactly one non-empty payload before release.
- The raw GitHub URL for the published 4.4 XSD returned HTTP 200. The legacy GitHub Pages macro HTML and JSON URLs both returned HTTP 404. Historical specifications and the CTV Addendum still point to the old HTML URL. Verify Pages configuration with a repository maintainer and resolve the old endpoints before publishing.
- Review the existing removal of the standalone `LICENSE` and the different license notices across the repository with the maintainers before publication. The cleanup leaves the license text as recorded in each document.
- Recheck local links, rendered tables of contents, and figures. Obtain maintainer approval for the final change set and any GitHub push or release publication.
