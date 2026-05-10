---
name: docx
description: Create, edit, and manipulate Word (.docx) documents with tracked changes, comments, formatting, and styles. Use when the user needs to work with Microsoft Word documents — creating new ones, editing existing, adding track changes (redlining), comments, tables, images, or formatting text.
---

# DOCX Skill

Create and edit Microsoft Word documents with professional formatting, tracked changes, and comments.

## Capabilities

### Document Creation
- Create new .docx files from scratch
- Set page layout: margins, size, orientation, columns
- Add headers and footers
- Insert page numbers, table of contents
- Apply themes and styles

### Content Editing
- Add/format text with fonts, sizes, colors
- Create headings (H1-H6) with outline levels
- Insert tables with formatting
- Add images with captions
- Create bullet and numbered lists
- Insert hyperlinks and bookmarks

### Track Changes (Redlining)
- Enable tracked changes mode
- Insert, delete, and move text with markup
- Accept/reject specific changes
- View changes by author
- Add comments on specific ranges

### Comments & Review
- Add comments to text ranges
- Reply to existing comments
- Resolve/delete comments
- Extract all comments with author info

### Advanced Features
- Style management (create/modify styles)
- Section breaks (continuous, next page)
- Footnotes and endnotes
- Citations and bibliography
- Content controls (form fields)
- Mail merge fields

## Dependencies

Uses Python `python-docx` library:
```bash
pip install python-docx
```

## Common Tasks

### Create a document
```python
from docx import Document
from docx.shared import Inches, Pt

doc = Document()
doc.add_heading('Report Title', level=1)
doc.add_paragraph('This is a paragraph with some text.')
doc.add_heading('Section 1', level=2)
doc.add_paragraph('Detailed content here.')
doc.save('report.docx')
```

### Add a table
```python
table = doc.add_table(rows=3, cols=3, style='Table Grid')
table.cell(0, 0).text = 'Header 1'
table.cell(0, 1).text = 'Header 2'
table.cell(0, 2).text = 'Header 3'
# Fill data rows...
```

### Add tracked change
```python
from docx.oxml import OxmlElement
# Insert text with track changes markup
# Use python-docx XML manipulation for revision tracking
```

## Best Practices

1. **Use styles consistently**: Heading styles, Normal, List Bullet
2. **Tables with borders**: Always apply a table style for readability
3. **Save incrementally**: Save after major additions
4. **Compatibility mode**: Check if .doc (legacy) format is needed
5. **Image sizing**: Set explicit width/height to maintain layout
