---
name: pptx
description: Create and edit PowerPoint (.pptx) presentations with slides, layouts, charts, tables, images, and animations. Use when the user needs to build presentation decks — creating slides from scratch, adding content to existing templates, generating charts, or formatting slides professionally.
---

# PPTX Skill

Create professional PowerPoint presentations programmatically.

## Capabilities

### Presentation Creation
- Create new presentations
- Choose from built-in layouts (title, content, blank, etc.)
- Set slide size: standard (4:3), widescreen (16:9)
- Apply themes and templates
- Set default text styles

### Slide Content
- Add title and subtitle slides
- Add content slides with bullet lists
- Insert tables with data
- Add images and media
- Create shapes and diagrams
- Add speaker notes

### Charts & Data
- Bar charts, line charts, pie charts
- Area charts, scatter plots
- Chart styling and colors
- Data-driven chart generation
- Multi-series charts

### Formatting
- Text formatting: font, size, color, bold, italic
- Paragraph alignment and spacing
- Shape formatting: fill, border, shadow
- Slide transitions
- Animation effects

### Working with Templates
- Use existing .pptx as template
- Extract slide layouts from template
- Preserve branding and styles
- Add slides following template patterns

## Dependencies

Uses Python `python-pptx` library:
```bash
pip install python-pptx
```

## Common Tasks

### Create a presentation
```python
from pptx import Presentation
from pptx.util import Inches, Pt

prs = Presentation()
prs.slide_width = Inches(16)
prs.slide_height = Inches(9)

# Title slide
slide = prs.slides.add_slide(prs.slide_layouts[0])
slide.shapes.title.text = "My Presentation"
slide.placeholders[1].text = "Subtitle text"

# Content slide
slide = prs.slides.add_slide(prs.slide_layouts[1])
slide.shapes.title.text = "Main Point"
slide.placeholders[1].text = "Bullet 1\nBullet 2\nBullet 3"

prs.save('presentation.pptx')
```

### Add a chart
```python
chart_data = ChartData()
chart_data.categories = ['Q1', 'Q2', 'Q3', 'Q4']
chart_data.add_series('Revenue', (19.2, 21.4, 23.7, 25.0))

slide = prs.slides.add_slide(prs.slide_layouts[5])
chart = slide.shapes.add_chart(
    XL_CHART_TYPE.COLUMN_CLUSTERED, 
    Inches(1), Inches(1), Inches(14), Inches(6),
    chart_data
).chart
```

## Best Practices

1. **Consistent alignment**: Use grid and guides
2. **Readable fonts**: Minimum 18pt for body text
3. **Color contrast**: Ensure text is readable on backgrounds
4. **Chart simplicity**: Don't overload charts with data
5. **Image quality**: Use high-resolution images
