SynPDF
======

Synopse PDF engine is a fully featured *Open Source* PDF document creation library for Delphi, embedded in one unit.

Original repository https://github.com/synopse/SynPDF

Extensions
==========

This version of SynPdf has some extensions compared to the original library.
Bug fixes are not listed here, only new features and how to use them.

TPdfDocument.PDFProducer
------------------------

Sets the Producer of the file.
It is written into the Info dictionary and into the XMP metadata, there as UTF-8 with the characters `& < >` escaped.
The default is `'Synopse PDF engine '` followed by the framework version; an empty Producer omits the entry.

```pascal
Pdf.PDFProducer := 'My Program 1.0';
```

TPdfDocument.PDFMetaDataExtention
---------------------------------

Allows you to specify additional XMP metadata, e.g. for PDF/A.
The value is inserted unchanged into `rdf:RDF` of the XMP metadata.
Pass only well-formed `rdf:Description` elements in UTF-8; SynPdf does not check the content.
PDF/A requires an extension schema (`pdfaExtension:schemas`) for each foreign namespace in the same metadata.

Example: to add Factur-X/ZUGFeRD metadata:

```pascal
const
  PDFMetaDataExtentionZugferd: PDFString =
    '<rdf:Description xmlns:fx="urn:factur-x:pdfa:CrossIndustryDocument:invoice:1p0#" rdf:about="">' + // Factur-X specification 1.07.2  page 69f
    '<fx:DocumentType>INVOICE</fx:DocumentType>' +
    '<fx:DocumentFileName>xrechnung.xml</fx:DocumentFileName>' +
    '<fx:Version>3.0</fx:Version>' +
    '<fx:ConformanceLevel>XRECHNUNG</fx:ConformanceLevel>' +
    '</rdf:Description>' +
    '<rdf:Description xmlns:pdfaExtension="http://www.aiim.org/pdfa/ns/extension/" xmlns:pdfaField="http://www.aiim.org/pdfa/ns/field#" xmlns:pdfaProperty="http://www.aiim.org/pdfa/ns/property#" xmlns:pdfaSchema="http://www.aiim.org/pdfa/ns/schema#" xmlns:pdfaType="http://www.aiim.org/pdfa/ns/type#" rdf:about="">' +
    '<pdfaExtension:schemas>' +
    '<rdf:Bag>' +
    '<rdf:li rdf:parseType="Resource">' +
    '<pdfaSchema:schema>Factur-X PDFA Extension Schema</pdfaSchema:schema>' +
    '<pdfaSchema:namespaceURI>urn:factur-x:pdfa:CrossIndustryDocument:invoice:1p0#</pdfaSchema:namespaceURI>' +   // Factur-X specification 1.07.2  page 69
    '<pdfaSchema:prefix>fx</pdfaSchema:prefix>' +
    '<pdfaSchema:property>' +
    '<rdf:Seq>' +
    '<rdf:li rdf:parseType="Resource">' +
    '<pdfaProperty:name>DocumentFileName</pdfaProperty:name>' +
    '<pdfaProperty:valueType>Text</pdfaProperty:valueType>' +
    '<pdfaProperty:category>external</pdfaProperty:category>' +
    '<pdfaProperty:description>name of the embedded XML invoice file</pdfaProperty:description>' +
    '</rdf:li>' +
    '<rdf:li rdf:parseType="Resource">' +
    '<pdfaProperty:name>DocumentType</pdfaProperty:name>' +
    '<pdfaProperty:valueType>Text</pdfaProperty:valueType>' +
    '<pdfaProperty:category>external</pdfaProperty:category>' +
    '<pdfaProperty:description>INVOICE</pdfaProperty:description>' +
    '</rdf:li>' +
    '<rdf:li rdf:parseType="Resource">' +
    '<pdfaProperty:name>Version</pdfaProperty:name>' +
    '<pdfaProperty:valueType>Text</pdfaProperty:valueType>' +
    '<pdfaProperty:category>external</pdfaProperty:category>' +
    '<pdfaProperty:description>The actual version of the ZUGFeRD data</pdfaProperty:description>' +
    '</rdf:li>' +
    '<rdf:li rdf:parseType="Resource">' +
    '<pdfaProperty:name>ConformanceLevel</pdfaProperty:name>' +
    '<pdfaProperty:valueType>Text</pdfaProperty:valueType>' +
    '<pdfaProperty:category>external</pdfaProperty:category>' +
    '<pdfaProperty:description>The conformance level of the ZUGFeRD data</pdfaProperty:description>' +
    '</rdf:li>' +
    '</rdf:Seq>' +
    '</pdfaSchema:property>' +
    '</rdf:li>' +
    '</rdf:Bag>' +
    '</pdfaExtension:schemas>' +
    '</rdf:Description>';

...

Pdf := TPdfDocument.Create(false, 0, pdfa3B); // USE_PDFALEVEL defined
Pdf.PDFMetaDataExtention := PDFMetaDataExtentionZugferd;
```

The PDF/UA identification in the section Tags is another example.

TPdfDocument.AddEmbeddedStream
------------------------------

Allows you to add a file stream to a PDF.

```pascal
function AddEmbeddedStream(Stream: TStream; const StreamName, Description, DataType: PDFString;
  CreationDate, ModDate: TDateTime; AFRelationship: TPdfAFRelationship): Boolean;
```

- `Stream` contains the file data, `StreamName` is the file name inside the PDF.
- `Description` describes the content of the file in plain text, `DataType` is the MIME type like `text/xml`.
- `CreationDate` and `ModDate` contain date and time of creation and modification.
- `AFRelationship` defines the relationship to the document: `afrUnspecified`, `afrSource`, `afrData`, `afrAlternative`, `afrSupplement`.
- Allowed without PDF/A and with PDF/A-3a and 3b; with other PDF/A levels the function returns `false`.
- Empty parameters or a file name that already exists also return `false`.
- The names are sorted in the `EmbeddedFiles` tree, the file becomes at least PDF 1.6.

Example: to embed an XRechnung in a Factur-X/ZUGFeRD PDF (PDF/A-3b):

```pascal
Pdf.AddEmbeddedStream(Xml, 'xrechnung.xml', 'XRechnung', 'text/xml', Now, Now, afrAlternative);
```

`AFRelationship = afrAlternative`, see Factur-X specification 1.07.2 page 68.

PDF/A levels
------------

With the conditional `USE_PDFALEVEL` defined, the constructor takes a level of type `TPdfALevel`: `pdfaNone`, `pdfa1A`, `pdfa1B`, `pdfa2A`, `pdfa2B`, `pdfa3A`, `pdfa3B`.

```pascal
Pdf := TPdfDocument.Create(false, 0, pdfa2A);
```

Only the levels A mark the file as tagged (`/MarkInfo <</Marked true>>`) and create a structure tree.
The caller creates the content of the tree and the tags in the page content, see the next section.
`RenderMetaFile` writes no tags; a level A file created this way is only formally valid.

Tags
----

### What SynPdf provides

| Item | Purpose |
|---|---|
| `TPdfDocument.StructTreeRoot` | Structure tree of the levels A as indirect object, `nil` otherwise. |
| `TPdfCanvas.BeginTaggedContent(Tag, MCID)` | Starts the content of a structure element: `/Tag <</MCID n>> BDC`. The tag is escaped like any PDF name, an empty tag or a negative MCID raises EPdfInvalidValue. |
| `TPdfCanvas.BeginArtifact(Properties)` | Starts content without meaning for the text: `/Artifact <<...>> BDC`, empty `/Artifact BMC`. |
| `TPdfCanvas.EndTaggedContent` | Ends both with `EMC`. |
| `TPdfCatalog.Lang` | Language of the document, e.g. `en-US`; empty removes the entry. |
| `vpDisplayDocTitle` | The viewer shows the title instead of the file name. |

`StructTreeRoot` is recreated in `NewDoc`, so also when setting `PDFA`.
Create structure elements only afterwards.

### Structure the caller creates

```
Catalog
  /StructTreeRoot
    /K                 element Document
    /ParentTree        << /Nums [ 0 [element of MCID 0, element of MCID 1, ...]  1 [ ... ] ... ] >>
    /ParentTreeNextKey number of pages
  /Lang (en-US)
Page
  /StructParents       number of the page in the ParentTree
  /Tabs /S             PDF/UA only: tab order by structure
Structure element
  /Type /StructElem  /S type  /P parent  /K [children or MCID numbers]  /Pg page
```

Structure elements are `TPdfDictionary` objects that become indirect with `AddObject`.
Without `AddObject` every reference via `/P`, `/K` or the ParentTree would embed the element again.

```pascal
function NewElement(Pdf: TPdfDocument; const sType: PDFString; Parent: TPdfDictionary): TPdfDictionary;
var
  obMgr: TPdfObjectMgr;
begin
  obMgr := Pdf.Root.Data.ObjectMgr;
  Result := TPdfDictionary.Create(obMgr);
  obMgr.AddObject(Result);
  Result.AddItem('Type', 'StructElem');
  Result.AddItem('S', sType);
  Result.AddItem('P', Parent);
  Result.AddItem('K', TPdfArray.Create(obMgr));
  Parent.PdfArrayByName('K').AddItem(Result);
end;
```

The element Document is not part of a `K` array but hangs directly at the tree: `StructTreeRoot.AddItem('K', Document)` with `/P` pointing to `StructTreeRoot`.

### Rules for the page content

- All content is either tagged or an artifact; unmarked content is reported by PDF/UA checks.
- Artifacts get their kind:
  - `/Type /Layout` for lines, areas and frames,
  - `/Type /Background` for backgrounds,
  - `/Type /Pagination /Subtype /Header` or `/Footer` for page header and footer.
- MCIDs count per page from 0 without gaps; the position in the ParentTree array of the page is the MCID.
- Each `Begin...` needs exactly one `EndTaggedContent`; tags are not nested in artifacts, content within an artifact stays an artifact.
- Marked content encloses whole text blocks: `BeginTaggedContent` before `BeginText`, `EndTaggedContent` after `EndText`.
- An element may have several MCIDs, e.g. a line in several fonts; each MCID goes as number into its `/K` and as entry into the ParentTree.
- An element with `/Pg` belongs to one page. Content on several pages gets an element per page or references `<</Type /MCR /Pg page /MCID n>>` in `/K`.
- The reading order is the order in `/K`, not the drawing order; to insert elsewhere use `TPdfArray.InsertItem`.

### Structure types

- Text: `P` for paragraphs, `H1` to `H6` for headings.
  PDF/UA requires the first heading to be `H1` and no level to be skipped.
- Images: `Figure` with alternate text `/Alt` (text string via `AddItemTextString`) and, for PDF/UA, the rectangle as layout attribute:

  ```pascal
  Attr := TPdfDictionary.Create(obMgr);
  Attr.AddItem('O', 'Layout');
  Attr.AddItem('BBox', TPdfArray.CreateReals(obMgr, [Left, Bottom, Right, Top]));
  Figure.AddItem('A', Attr);
  ```

  A decorative image or logo is an artifact and needs no alternate text.
- Tables: `Table` → `TR` → `TH` or `TD`.
  - A table across several pages stays one element `Table`; its rows come from all pages.
  - Header cells get `/A <</O /Table /Scope /Column>>`.
  - All rows have the same number of columns: missing cells become empty `TD`, a cell spanning several columns gets `/A <</O /Table /ColSpan n>>`.
  - A caption is an element `Caption` as first child of the `Table`, its text inside a `P`.

### Document-wide settings

- Language: `Pdf.Root.Lang := 'en-US';`
- Title: set `Pdf.Info.Title`; PDF/UA requires it.
- Title bar: `Pdf.Root.ViewerPreference := Pdf.Root.ViewerPreference + [vpDisplayDocTitle];`
- PDF/UA-1 identification via `PDFMetaDataExtention`, including the extension schema for PDF/A:

```pascal
const
  PDF_UA_XMP =
    '<rdf:Description rdf:about="" xmlns:pdfaExtension="http://www.aiim.org/pdfa/ns/extension/" ' +
    'xmlns:pdfaSchema="http://www.aiim.org/pdfa/ns/schema#" xmlns:pdfaProperty="http://www.aiim.org/pdfa/ns/property#">' +
    '<pdfaExtension:schemas><rdf:Bag><rdf:li rdf:parseType="Resource">' +
    '<pdfaSchema:schema>PDF/UA Universal Accessibility Schema</pdfaSchema:schema>' +
    '<pdfaSchema:namespaceURI>http://www.aiim.org/pdfua/ns/id/</pdfaSchema:namespaceURI>' +
    '<pdfaSchema:prefix>pdfuaid</pdfaSchema:prefix>' +
    '<pdfaSchema:property><rdf:Seq><rdf:li rdf:parseType="Resource">' +
    '<pdfaProperty:name>part</pdfaProperty:name>' +
    '<pdfaProperty:valueType>Integer</pdfaProperty:valueType>' +
    '<pdfaProperty:category>internal</pdfaProperty:category>' +
    '<pdfaProperty:description>Indicates, which part of ISO 14289 standard is followed</pdfaProperty:description>' +
    '</rdf:li></rdf:Seq></pdfaSchema:property>' +
    '</rdf:li></rdf:Bag></pdfaExtension:schemas></rdf:Description>' +
    '<rdf:Description rdf:about="" xmlns:pdfuaid="http://www.aiim.org/pdfua/ns/id/"><pdfuaid:part>1</pdfuaid:part></rdf:Description>';

Pdf.PDFMetaDataExtention := PDF_UA_XMP;
```

### Complete example

A page with a line as artifact and a tagged paragraph, valid as PDF/A-1a and 2a:

```pascal
var
  Pdf: TPdfDocument;
  obMgr: TPdfObjectMgr;
  Page: TPdfPage;
  Doc, Para, ParentTree: TPdfDictionary;
  Nums, PageElements: TPdfArray;
begin
  Pdf := TPdfDocument.Create(false, 0, pdfa2A);
  try
    Pdf.Info.Title := 'Example';
    Pdf.Root.Lang := 'en-US';
    Pdf.Root.ViewerPreference := [vpDisplayDocTitle];
    obMgr := Pdf.Root.Data.ObjectMgr;
    Page := Pdf.AddPage;

    // structure tree: Document with one paragraph
    Doc := TPdfDictionary.Create(obMgr);
    obMgr.AddObject(Doc);
    Doc.AddItem('Type', 'StructElem');
    Doc.AddItem('S', 'Document');
    Doc.AddItem('P', Pdf.StructTreeRoot);
    Doc.AddItem('K', TPdfArray.Create(obMgr));
    Pdf.StructTreeRoot.AddItem('K', Doc);
    Para := NewElement(Pdf, 'P', Doc);
    Para.AddItem('Pg', Page);
    Para.PdfArrayByName('K').AddItem(TPdfNumber.Create(0));

    // page content
    Pdf.Canvas.BeginArtifact('/Type /Layout');
    Pdf.Canvas.MoveTo(50, 690);
    Pdf.Canvas.LineTo(250, 690);
    Pdf.Canvas.Stroke;
    Pdf.Canvas.EndTaggedContent;
    Pdf.Canvas.BeginTaggedContent('P', 0);
    Pdf.Canvas.SetFont('Arial', 12, []);
    Pdf.Canvas.TextOut(50, 700, 'Tagged paragraph');
    Pdf.Canvas.EndTaggedContent;

    // ParentTree: page 0, MCID 0 belongs to Para
    PageElements := TPdfArray.Create(obMgr);
    PageElements.AddItem(Para);
    Nums := TPdfArray.Create(obMgr);
    Nums.AddItem(TPdfNumber.Create(0));
    Nums.AddItem(PageElements);
    ParentTree := TPdfDictionary.Create(obMgr);
    ParentTree.AddItem('Nums', Nums);
    Pdf.StructTreeRoot.AddItem('ParentTree', ParentTree);
    Pdf.StructTreeRoot.AddItem('ParentTreeNextKey', 1);
    Page.AddItem('StructParents', 0);

    Pdf.SaveToFile('Example.pdf');
  finally
    Pdf.Free;
  end;
end;
```

### Checking

- veraPDF checks PDF/A-1a, 2a and 3a, but only the framework: `MarkInfo`, structure tree, structure types.
  It does not see whether the content is really tagged.
- For PDF/UA use PAC (PDF Accessibility Checker); it reports untagged content, missing alternate texts and heading order.

Transparency from metafiles
---------------------------

`RenderMetaFile` takes over `AlphaBlend` from the metafile:

- Per-pixel alpha becomes a soft mask (`/SMask`) of the image, equal images appear only once in the file.
- Constant opacity becomes an `ExtGState` with `/ca` and `/CA`.
- The file becomes at least PDF 1.4.
- PDF/A-1 forbids transparency: there `EPdfInvalidOperation` is raised.
  The same applies if `SaveToStreamDirect` has already started with a lower PDF version.

Note on fonts
-------------

SynPdf enumerates the available fonts once when the document is created.

- Load your own fonts before `TPdfDocument.Create`, e.g. with `AddFontResourceEx`; fonts loaded later are not found by `SetFont`, which silently takes a fallback font.
- Windows does not enumerate fonts from `AddFontMemResourceEx`; they cannot be used with SynPdf.

Limits of the metafile import
-----------------------------

`RenderMetaFile` fills hatch and pattern brushes with one color, the pattern itself does not appear in the PDF.

- Hatch (`CreateHatchBrush`): area in the background color, no fill with `SetBkMode(TRANSPARENT)`.
- Monochrome pattern from a 1-bit bitmap: mixed color of text and background color by the share of set bits.
- Pattern from a multicolor bitmap (`CreateDIBPatternBrushPt`): average color of the bitmap.
