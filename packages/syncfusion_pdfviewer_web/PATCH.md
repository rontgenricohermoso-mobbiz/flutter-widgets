# Patch: enable pdf.js annotation rendering

Based on `syncfusion_pdfviewer_web` **32.2.9** (pub.dev).

Stock Syncfusion Web renders pages via pdf.js with `annotationMode = 0`
(DISABLE). Signature stamps that live only on `page.Annots` (`/FT /Sig` + `/AP`,
often missing from `/AcroForm.Fields`) are therefore invisible in `SfPdfViewer`,
while Chrome/Adobe/Preview show them on download.

This fork sets `annotationMode` to `1` (ENABLE) in both render paths in
`lib/pdfviewer_web.dart`.

When upgrading: merge/rebase the matching Syncfusion dump or pub sources, then
re-apply this one-line change (or drop the override if upstream ships a fix).
