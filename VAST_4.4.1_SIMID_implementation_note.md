# VAST 4.4.1 SIMID implementation note

VAST 4.4.1 adds an inline HTML delivery form for SIMID creatives. It applies to `MediaFiles/InteractiveCreativeFile` in both Linear and NonLinear creatives. VAST responses still declare `version="4.4"`. The [4.4.1 XSD](VAST_4.4.1_schema.xsd) defines the XML structure. This note describes the additional player and validation behavior for that schema release. [SIMID 1.2, §5](https://interactiveadvertisingbureau.github.io/SIMID/#api-vast)

## Payload forms

An `InteractiveCreativeFile` with `apiFramework="SIMID"` and `type="text/html"` must use exactly one form:

- **URI text.** Put a non-empty URL or a supported inline `data:` URI in the direct text content of `InteractiveCreativeFile`.
- **Inline HTML.** Put non-empty HTML in one direct VAST `HTMLResource` child. The parent may contain XML whitespace for formatting. Use CDATA or XML-escaped text to carry the HTML as character data.

These fragments illustrate payload structure. A playable creative also implements the SIMID protocol.

```xml
<InteractiveCreativeFile type="text/html" apiFramework="SIMID">
  <![CDATA[https://ads.example/creative.html]]>
</InteractiveCreativeFile>
```

```xml
<InteractiveCreativeFile type="text/html" apiFramework="SIMID">
  <HTMLResource><![CDATA[
    <!doctype html>
    <html lang="en"><head><title>Interactive ad</title></head><body></body></html>
  ]]></HTMLResource>
</InteractiveCreativeFile>
```

## Player loading

1. Identify the payload form before creating or navigating the creative frame. Load a URL or `data:` URI through the existing SIMID URI path. For `HTMLResource`, read its XML-decoded character data and pass that HTML document to an isolated creative context. The HTML itself requires no fetch. Assets referenced by the HTML may still make network requests.
2. On the web, load the HTML as the `srcdoc` of a dedicated sandboxed iframe. Enable scripting for SIMID and omit `allow-same-origin` so the iframe has an opaque origin. Keep creative markup out of the publisher document and preserve the player's sandbox, navigation, and content security policies. Inline creatives should use absolute HTTPS URLs for external assets because a `srcdoc` document can inherit the embedding page's base URL. Native players need equivalent isolation before offering inline HTML support. [HTML Standard, iframe embedding and sandboxing](https://html.spec.whatwg.org/multipage/iframe-embed-object.html#the-iframe-element)
3. Use the existing SIMID initialization, messaging, and timeout flows. Bind incoming messages to the expected creative frame and to the active SIMID session as it is established. Check the message source window, format, and session state, and apply the expected origin check when the frame has a tuple origin. For an opaque frame, the serialized origin `"null"` carries no identity on its own. Keep credentials and other confidential data out of messages to an opaque-origin target. [SIMID 1.2, messaging protocol](https://interactiveadvertisingbureau.github.io/SIMID/#msg-proto) · [HTML Standard, cross-document messaging security](https://html.spec.whatwg.org/multipage/web-messaging.html#security-postmsg)
4. If the payload is invalid, the player cannot isolate inline HTML, or initialization fails, use the applicable SIMID/VAST failure handling. Give neither form precedence when both are present. Where the existing ad workflow permits it, a separate playable media asset can proceed without the interactive component. Ad servers should use a URI form when serving to players whose inline HTML support is unknown. [SIMID 1.2, error handling and timeouts](https://interactiveadvertisingbureau.github.io/SIMID/#errors)

## Validator rule

Run XSD validation first. Apply the following semantic check to each SIMID `InteractiveCreativeFile`, including elements in Linear and NonLinear creatives.

1. Check the SIMID attributes `apiFramework="SIMID"` and `type="text/html"`. Count only direct `HTMLResource` child elements in the VAST namespace. Collect only the parent's direct character data, including CDATA. Exclude all descendant text, comments, and processing instructions.
2. With zero `HTMLResource` children, require non-empty direct text after trimming XML whitespace and check that it is a supported URI under the existing SIMID URI rules. With exactly one child, require the parent's direct text to contain only XML whitespace and the child's character data to contain at least one non-whitespace character. Reject more than one child. Use space, tab, carriage return, and line feed as XML whitespace. Test for emptiness without altering the HTML passed to the player.
3. Report a missing, empty, or conflicting payload as a validation error on the affected `InteractiveCreativeFile`. A URI plus an empty `HTMLResource` is also a conflict because the child is present. XSD 1.0 checks the child count and structure. Its mixed-content model permits direct text alongside a child, so the exclusivity and non-empty checks belong in semantic validation. [W3C XML Schema 1.0, structures](https://www.w3.org/TR/xmlschema-1/#Complex_Type_Definition)

| Content | Expected payload validation |
| --- | --- |
| Supported URL or `data:` URI as direct text | Pass |
| One non-empty `HTMLResource` with only XML whitespace around it | Pass |
| No direct payload and no `HTMLResource` | Fail |
| Empty or whitespace-only `HTMLResource` | Fail |
| URI text plus `HTMLResource`, even an empty one | Fail |
| Two `HTMLResource` children | Fail |
