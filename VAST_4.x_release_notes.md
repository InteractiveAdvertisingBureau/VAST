# VAST 4.x Release Notes

This document summarizes specification and XML schema changes across the VAST 4.x family.

## VAST 4.4.1

**Publication Date:** December 17, 2026

The [VAST 4.4.1 candidate XSD](VAST_4.4.1_schema.xsd) is a maintenance update to the [published VAST 4.4 XSD](VAST_4.4_schema.xsd). Both schemas validate responses declaring VAST version `4.4`. The VAST 4.4 specification itself is unchanged.

### Repository consolidation

This release brings the VAST 4.4 specification and original XSD into the same `InteractiveAdvertisingBureau/VAST` repository alongside the separate 4.4.1 XSD. The consolidation also puts the historical VAST versions, macro registry, and CTV Addendum in one maintained location. See the [README](README.md#repository-consolidation) for the original publication locations and the [schema path migration table](README.md#xml-schema-path-migration) for current filenames.

### XML Schema Updates

- Added one optional `HTMLResource` child to the shared Linear and NonLinear `InteractiveCreativeFile` type for inline SIMID HTML. Existing URL and inline `data:` URI forms remain supported.
- A SIMID `InteractiveCreativeFile` must have exactly one non-empty payload form. The XSD checks structure and child count. Semantic validators must reject missing, empty, and conflicting payloads.

See the [SIMID implementation note](VAST_4.4.1_SIMID_implementation_note.md) for sandboxed player loading, compatibility guidance, and the semantic validation rule.

### Known limitations

The 4.4.1 XSD can accept empty `InLine` and `Wrapper` elements, missing required children, and repeated children that the specification allows only once. See [issue #58](https://github.com/InteractiveAdvertisingBureau/VAST/issues/58).

After XSD validation, validators should check child counts separately against the [VAST 4.4 specification](VAST_4.4_spec.md). For example, each `InLine` and `Wrapper` requires exactly one `AdSystem` and at least one `Impression`, and each `Wrapper` requires exactly one `VASTAdTagURI`.

## VAST 4.4

**Publication Date:** July 17, 2026

The specification and schema shipped through separate GitHub repositories. The [original specification](https://github.com/InteractiveAdvertisingBureau/VAST4.x/blob/65b39904c35fd074f9027e3c8cdd6c2b5fcc8aee/4.4.md) was published in `InteractiveAdvertisingBureau/VAST4.x` on `main`. The [original schema](https://github.com/InteractiveAdvertisingBureau/VAST/blob/6278a15edee880634653c6a07438d6b2351cb16c/vast_4.4.xsd) was published in `InteractiveAdvertisingBureau/VAST` on `master`. In the consolidated repository, use the [VAST 4.4 specification](VAST_4.4_spec.md) and [VAST 4.4 XSD](VAST_4.4_schema.xsd). The local XSD preserves the original published file byte for byte.

VAST 4.4 expands VAST support for the IAB Tech Lab CTV Ad Portfolio and modernizes the `NonLinearAds` content model for Connected TV ad experiences.

### Specification Updates

- Expanded `NonLinearAds` to support CTV ad formats including Pause, Screensaver, Overlay, Squeezeback, and In-Scene ads.
- Added support for time-based NonLinear creatives using `Duration`.
- Added `MediaFiles` support to NonLinear creatives, enabling media-file delivery patterns comparable to those available for Linear creatives.
- Added `InteractiveCreativeFile` support for NonLinear creatives so SIMID interactive creatives can use the same delivery model as Linear creatives.
- Added support for `Icons` in the NonLinear creative model.
- Added standardized QR code creative metadata through `CreativeExtension`.
- Added guidance for carrying applicable AdCOM signaling context with VAST responses.
- Updated tracking guidance for time-based NonLinear creatives, including quartile tracking when `Duration` is present.

### XML Schema Updates

- Added `Duration` to the NonLinear content model.
- Added `MediaFiles` and `MediaFile` support to NonLinear creatives.
- Added `InteractiveCreativeFile` support to the shared media-file model used by NonLinear creatives.
- Added `Icons` support to `NonLinearAds`.
- Added schema support for standardized CTV QR code creative metadata.
- Added schema support for CTV Ad Portfolio-related VAST extension metadata.

## VAST 4.3

**Published:** December 2022

VAST 4.3 was a comparatively small update and did not introduce XML structural changes requiring a materially different XSD from VAST 4.2.

### Specification updates

- Moved VAST macro management to GitHub so macros can be maintained independently of the VAST specification release cycle.
- Added the `[PLAYBACKMETHODS]` value `7` for continuous play, where content episodes are played back-to-back without user interaction.
- Clarified that `InteractiveCreativeFile` may contain either a direct URL or an inline `data:` URI, enabling interactive creative content such as HTML to be embedded without requiring a separate network request.

### XML schema note

- VAST 4.3 did not add or remove XML elements or attributes requiring a schema-level structural change from VAST 4.2.
- Use the [VAST 4.2 XSD](VAST_4.2_schema.xsd) for structural validation along with the [VAST 4.3 specification](VAST_4.3_spec.md).
- Normative VAST 4.3 behavior that is not expressible in XSD, including inline `data:` URI guidance for `InteractiveCreativeFile`, is defined by the specification text.

## VAST 4.2

**Updated for compliance with the VAST 4.2 specification:** August 1, 2019

See the [VAST 4.2 specification (PDF)](VAST_4.2_spec.pdf). For schema-level comparison, diff the [VAST 4.1 XSD](VAST_4.1_schema.xsd) and [VAST 4.2 XSD](VAST_4.2_schema.xsd).

- Added support for multiple `UniversalAdId` elements.
- Changed `Creative_Base_type` from `xs:all` to `xs:sequence` to allow multiple `UniversalAdId` values.
- Added `IconClickFallbackImages` and related child elements.
- Changed `Icons` from `xs:all` to `xs:sequence` to allow multiple `Icon` values.
- Added notes and schema references related to SIMID support.

## VAST 4.1

**Updated to align with the VAST 4.1 specification:** 2018

See the [VAST 4.1 specification (PDF)](VAST_4.1_spec.pdf). For schema-level comparison, diff the [VAST 4.1 XSD](VAST_4.1_schema.xsd) and [VAST 4.0 XSD](VAST_4.0_schema.xsd).

- Deprecated VPAID-related features.
- Removed Flash references and support.
- Simplified Tracking and ClickThrough elements.
- Simplified Verification elements so common verification structures can be used across InLine and Wrapper responses.
- Generalized selected elements to support audio media in VAST.
- Added the `adType` attribute to `Ad`.
- Added `BlockedAdCategories`.
- Added `AdServingId` to InLine responses.
- Added `Expires` to InLine responses.
- Added `variableDuration` to `InteractiveCreativeFile`.
- Added closed-caption support and additional VAST 4.1 media-file refinements.

## VAST 4.0 Schema Maintenance Releases

The following point releases reflect schema maintenance and corrections made after the initial VAST 4.0 XSD publication. See the [VAST 4.0 specification (PDF)](VAST_4.0_spec.pdf).

### VAST 4.0.7

- Renamed selected schema types to align with VAST 4.1 type naming.
- Removed development-only `id` attributes from schema types where they were no longer needed.

### VAST 4.0.6

- Cleaned up and simplified XML namespace handling.
- Standardized XSD version representation.

### VAST 4.0.5

- Updated tracking events to align with the specification (Issue #5).
- Made `UniversalAdId` attributes required.
- Applied multiple schema corrections from Issue #6, including:
  1. Corrected ClickThrough cardinality.
  2. Added the `type` attribute to `CreativeExtension` for MIME type.
  3. Removed the incorrect `xmlEncoded` attribute from `HTMLResource` and aligned its documentation with the specification.
  4. Required exactly one `AdSystem` where applicable.
  5. Allowed multiple `Category` elements.
  6. Required `UniversalAdId` attributes.
  7. Simplified `Mezzanine`.
  8. Removed adaptive-streaming treatment from `MediaFile`.
  9. Confirmed `Icons` inheritance in both Wrapper/Linear and InLine/Linear structures.
  10. Made `Icon` attributes optional as specified.
  11. Corrected `IconClickThrough` / `IconClickTracking` attribute handling.
  12. Simplified `IconViewTracking` to URI content.
  13. Made `CompanionClickTracking@id` required in the 4.0.5 XSD.
  14. Simplified `VASTAdTagURI`.
  15. Made `Creatives` optional under Wrapper.
  16. Renamed `Verification_type` to `VerificationWrapper_type`.

### VAST 4.0.4

- Reorganized XSD element order alphabetically within types.
- Updated the schema to validate the available sample VAST XML documents.
- Corrected `Extensions` processing.

### VAST 4.0.3

- Updated minimum occurrence of `MediaFile` to align with the VAST 4.0 specification.
- Added the missing `Extension` element under `Extensions` (Issue #2).
- Corrected attribute casing issues.
- Added the missing `Verification` element for InLine responses (Issue #3).
- Made `Creatives` optional under Wrapper (Issue #1).

### VAST 4.0.2

- Corrected element cardinality issues, including cases that changed from `0..1` to `0..unbounded`.
- Required an `Impression` element where specified.

### VAST 4.0.1

- Updated the schema for compatibility with code-generation tools including JAXB (Java) and `xsd.exe` (.NET).
- Changed `id` attributes from `xs:ID` to `xs:string`.

### VAST 4.0.0

- Initial release of the VAST 4 XML Schema Definition.
