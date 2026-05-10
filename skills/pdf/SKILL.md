---
name: pdf
description: Extract text and tables from PDF files, fill PDF forms, merge/split PDFs, and create new PDFs. Use this skill when users need to work with PDF documents — reading, extracting data, filling forms, combining, splitting, or generating PDF files from scratch.
---

# PDF Skill

Work with PDF documents: extract content, fill forms, merge, split, and create PDFs.

## Capabilities

### Reading & Extraction
- Extract text content from PDFs
- Extract tables and structured data
- Extract form fields and their values
- Handle multi-page documents
- Support for scanned PDFs (OCR when needed)

### Form Filling
- Read PDF form fields
- Fill in form values programmatically
- Flatten filled forms (optional)
- Support for AcroForm and XFA forms

### Manipulation
- Merge multiple PDFs into one
- Split PDF into individual pages
- Extract specific pages
- Rotate pages
- Add/remove pages

### Creation
- Generate PDFs from HTML/CSS
- Create PDFs with text, images, and tables
- Set page size, orientation, margins
- Add headers, footers, page numbers
- Embed fonts

## Dependencies

Uses Python libraries:
- `pypdf` / `pikepdf` for PDF manipulation
- `pdfplumber` for text/table extraction
- `reportlab` / `weasyprint` for PDF generation

## Common Tasks

### Extract text from PDF
```python
import pdfplumber

with pdfplumber.open("document.pdf") as pdf:
    for page in pdf.pages:
        text = page.extract_text()
        print(text)
```

### Fill a PDF form
```python
from pypdf import PdfReader, PdfWriter

reader = PdfReader("form.pdf")
writer = PdfWriter()
writer.append(reader)
writer.update_page_form_field_values(
    writer.pages[0],
    {"name": "John Doe", "email": "john@example.com"}
)
with open("filled_form.pdf", "wb") as f:
    writer.write(f)
```

### Merge PDFs
```python
from pypdf import PdfMerger

merger = PdfMerger()
for pdf in ["doc1.pdf", "doc2.pdf", "doc3.pdf"]:
    merger.append(pdf)
merger.write("merged.pdf")
merger.close()
```

## Best Practices

1. **Check PDF type first**: Determine if it's text-based or scanned
2. **Handle encoding**: Watch for non-ASCII characters
3. **Validate forms**: Verify field names before filling
4. **Preserve metadata**: Keep author, title, creation date when editing
5. **Test output**: Open generated PDFs to verify appearance
