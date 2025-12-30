# Changelog-Component

https://roadmap.sh/projects/changelog-component


A reusable timeline-style changelog component built with pure HTML and CSS.

## Features

- ✅ Timeline visual design
- ✅ Ordered list with sequential numbering
- ✅ Color-coded change types (Added, Fixed, Changed, Removed)
- ✅ Fully responsive
- ✅ Easy to customize with CSS variables
- ✅ No JavaScript required

## Installation

1. Copy `changelog.css` to your project
2. Link it in your HTML:
```html
<link rel="stylesheet" href="changelog.css">
```

## Usage
```html
<div class="changelog">
    <h2 class="changelog-title">Changelog</h2>
    <ol class="changelog-list">
        <li class="changelog-item">
            <div class="changelog-header">
                <span class="version">v1.0.0</span>
                <span class="date">December 27, 2024</span>
            </div>
            <div class="changelog-body">
                <div class="change-group">
                    <h4 class="change-type added">Added</h4>
                    <ul class="change-list">
                        <li>New feature description</li>
                    </ul>
                </div>
            </div>
        </li>
    </ol>
</div>
```

## Customization

Edit CSS variables in `changelog.css`:
```css
:root {
    --changelog-primary: #3498db;    /* Main color */
    --changelog-success: #27ae60;    /* Added items */
    --changelog-warning: #f39c12;    /* Changed items */
    --changelog-danger: #e74c3c;     /* Removed items */
}
```

## Change Types

- **Added** (green) - New features
- **Fixed** (blue) - Bug fixes
- **Changed** (orange) - Modifications
- **Removed** (red) - Deprecated features

## License

Free to use in any project!
```

---

## **Your Action Checklist**

Now implement it step-by-step:
```
Phase 1: HTML Structure
☐ Create 3 complete changelog entries in index.html
☐ Include all 4 change types (Added, Fixed, Changed, Removed)
☐ Test that HTML is valid

Phase 2: Basic CSS
☐ Style .changelog container
☐ Remove default list styling
☐ Add basic typography

Phase 3: Timeline Visual
☐ Create vertical line with ::before
☐ Add dots to each item with ::before
☐ Position elements correctly

Phase 4: Content Styling
☐ Style version header (flexbox)
☐ Create change type badges
☐ Style change lists

Phase 5: Responsive
☐ Add tablet breakpoint (768px)
☐ Add mobile breakpoint (480px)
☐ Test on all screen sizes

Phase 6: Polish
☐ Add hover effects
☐ Fine-tune spacing
☐ Test with different content lengths

Phase 7: Documentation
☐ Write README.md
☐ Add code comments
☐ Create usage examples
```

---

## **Hints & Tips**

**Tip 1: Start with Structure**
Get the HTML perfect before styling. View it unstyled first.

**Tip 2: Build Incrementally**
Don't write all CSS at once. Style one element, check browser, then next.

**Tip 3: Use Browser DevTools**
- Right-click → Inspect
- Toggle styles on/off
- Adjust values in real-time

**Tip 4: Test Edge Cases**
- What if a version has only "Added" changes?
- What if there's a really long description?
- What if there are 10 items instead of 3?

---

## **Common Issues & Solutions**

**Problem:** Timeline line doesn't show
```
✅ Check: Does .changelog-list have position: relative?
✅ Check: Does ::before have position: absolute?
✅ Check: Is the background-color set?
```

**Problem:** Dots not aligned with line
```
✅ Check: Are left values calculated correctly?
✅ Check: Line is at 30px, dot should be at ~22px (30px - half of dot width)
```

**Problem:** Numbers from <ol> showing
```
✅ Check: .changelog-list has list-style: none
```

**Problem:** Items overlapping on mobile
```
✅ Check: padding-bottom on .changelog-item
✅ Check: Media query is working