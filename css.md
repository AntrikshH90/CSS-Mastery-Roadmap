# CSS Complete Guide: Beginner to Advanced

## Table of Contents
1. [Introduction to CSS](#introduction-to-css)
2. [CSS Basics](#css-basics)
3. [Selectors](#selectors)
4. [Box Model](#box-model)
5. [Typography](#typography)
6. [Colors and Backgrounds](#colors-and-backgrounds)
7. [Layout Techniques](#layout-techniques)
8. [Flexbox](#flexbox)
9. [Grid](#grid)
10. [Positioning](#positioning)
11. [Responsive Design](#responsive-design)
12. [Transitions & Animations](#transitions-animations)
13. [Advanced Concepts](#advanced-concepts)
14. [Modern CSS & Future Features (2024+)](#modern-css-future-features-2024)
15. [Encyclopedia of Cool Things](#encyclopedia-of-cool-things)
16. [Artifacts Gallery](#artifacts-gallery)
17. [Practice Questions](#practice-questions)
18. [Spot the Errors](#spot-the-errors)
19. [Quick Reference Cheat Sheet](#quick-reference-cheat-sheet)

---

## Introduction to CSS

### What is CSS?
**CSS (Cascading Style Sheets)** is a styling language used to describe the presentation of HTML documents. It controls layout, colors, fonts, and overall visual appearance.

### Why CSS?
- **Separation of Concerns**: Keeps content (HTML) separate from presentation (CSS)
- **Reusability**: One stylesheet can style multiple pages
- **Maintainability**: Easy to update and maintain
- **Performance**: Reduces code redundancy

### Three Ways to Include CSS

#### 1. Inline CSS
```html
<p style="color: blue; font-size: 16px;">This is inline CSS</p>
```
**Use Case**: Quick fixes, email templates (limited use)

#### 2. Internal CSS
```html
<!DOCTYPE html>
<html>
<head>
    <style>
        p {
            color: blue;
            font-size: 16px;
        }
    </style>
</head>
<body>
    <p>This uses internal CSS</p>
</body>
</html>
```
**Use Case**: Single-page styling

#### 3. External CSS (Best Practice)
```html
<!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <p>This uses external CSS</p>
</body>
</html>
```

```css
/* styles.css */
p {
    color: blue;
    font-size: 16px;
}
```
**Use Case**: Multi-page websites

---

## CSS Basics

### CSS Syntax

```css
selector {
    property: value;
    property: value;
}
```

### Example:
```css
h1 {
    color: navy;
    font-size: 32px;
    text-align: center;
}
```

**Breakdown**:
- `h1` - Selector (targets HTML element)
- `color`, `font-size`, `text-align` - Properties
- `navy`, `32px`, `center` - Values

### Comments in CSS

```css
/* This is a single-line comment */

/*
This is a
multi-line
comment
*/

h1 {
    color: red; /* Inline comment */
}
```

### Case Sensitivity
- CSS is **case-insensitive** for properties and values
- Class and ID names **are case-sensitive**

```css
/* These are the same */
COLOR: red;
color: red;

/* These are different */
.MyClass { } 
.myclass { }
```

---

## Selectors

### 1. Universal Selector

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```
**Explanation**: Selects all elements on the page.

### 2. Element Selector

```css
p {
    line-height: 1.6;
}

h1, h2, h3 {
    font-family: Arial, sans-serif;
}
```
**Explanation**: Targets specific HTML elements.

### 3. Class Selector

```css
.container {
    width: 80%;
    margin: 0 auto;
}

.button {
    background-color: blue;
    color: white;
    padding: 10px 20px;
}
```

```html
<div class="container">
    <button class="button">Click Me</button>
</div>
```
**Explanation**: Reusable styles, can be applied to multiple elements.

### 4. ID Selector

```css
#header {
    background-color: #333;
    color: white;
}
```

```html
<header id="header">Welcome</header>
```
**Explanation**: Unique identifier, should only be used once per page.

### 5. Descendant Selector

```css
.container p {
    color: gray;
}
```

```html
<div class="container">
    <p>This will be gray</p>
    <div>
        <p>This will also be gray</p>
    </div>
</div>
```
**Explanation**: Selects elements nested inside other elements.

### 6. Child Selector

```css
.container > p {
    font-weight: bold;
}
```

```html
<div class="container">
    <p>This will be bold</p>
    <div>
        <p>This will NOT be bold</p>
    </div>
</div>
```
**Explanation**: Selects only direct children.

### 7. Adjacent Sibling Selector

```css
h1 + p {
    font-size: 18px;
}
```

```html
<h1>Title</h1>
<p>This will be 18px</p>
<p>This will be normal</p>
```
**Explanation**: Selects element immediately following another.

### 8. General Sibling Selector

```css
h1 ~ p {
    color: blue;
}
```

```html
<h1>Title</h1>
<p>Blue</p>
<div>Something</div>
<p>Also Blue</p>
```
**Explanation**: Selects all siblings following an element.

### 9. Attribute Selectors

```css
/* Has attribute */
input[type] {
    border: 1px solid black;
}

/* Exact match */
input[type="text"] {
    background-color: lightyellow;
}

/* Contains word */
a[href*="google"] {
    color: blue;
}

/* Starts with */
a[href^="https"] {
    font-weight: bold;
}

/* Ends with */
a[href$=".pdf"] {
    color: red;
}
```

### 10. Pseudo-classes

```css
/* Link states */
a:link { color: blue; }
a:visited { color: purple; }
a:hover { color: red; }
a:active { color: orange; }

/* First and last child */
li:first-child { font-weight: bold; }
li:last-child { font-style: italic; }

/* Advanced nth-child recipes */
li:nth-child(n+3) { color: blue; }    /* From 3rd item onwards */
li:nth-child(-n+3) { color: green; }  /* First 3 items only */
li:nth-child(3n+1) { font-weight: bold; } /* 1, 4, 7... */
li:nth-last-child(2) { color: orange; } /* 2nd from the end */
li:nth-child(even):nth-child(n+4) { background: #eee; } /* Even items from 4th onwards */

/* Not selector */
p:not(.special) { color: gray; }

/* Focus */
input:focus {
    border-color: blue;
    outline: none;
}
```

### 11. Pseudo-elements

```css
/* First letter */
p::first-letter {
    font-size: 2em;
    font-weight: bold;
    color: red;
}

/* First line */
p::first-line {
    font-variant: small-caps;
}

/* Before and After */
.quote::before {
    content: '"';
    font-size: 2em;
    color: gray;
}

.quote::after {
    content: '"';
    font-size: 2em;
    color: gray;
}

/* Selection */
::selection {
    background-color: yellow;
    color: black;
}
```

### Selector Specificity

Specificity is the algorithm used by browsers to determine which CSS rule to apply when multiple rules target the same element. It is calculated based on a 4-part weight system (0-0-0-0).

**Priority Calculation (Highest to Lowest)**:
1. **Inline Styles** (1-0-0-0): `style="color: red;"`
2. **IDs** (0-1-0-0): `#navbar`
3. **Classes, Attributes, Pseudo-classes** (0-0-1-0): `.btn`, `[type="text"]`, `:hover`
4. **Elements, Pseudo-elements** (0-0-0-1): `div`, `p`, `::before`

**Example Calculation**:
- `p` = 0,0,0,1
- `.text` = 0,0,1,0
- `p.text` = 0,0,1,1
- `#main .text` = 0,1,1,0
- `div #main p.text` = 0,1,1,2

**Rules**:
- **!important** overrides everything (0,0,0,0 + infinity). Use only for overrides or utility classes.
- If specificity is equal, the **last defined rule** wins (the "Cascade").

### The Cascade & Inheritance

#### 1. The Cascade
The "C" in CSS. It determines which styles win based on:
1. **Origin & Importance**: User agent (browser) < User < Author (you) < Author !important < User !important.
2. **Specificity**: Higher specificity wins.
3. **Order of Appearance**: Last rule wins if all else is equal.

#### 2. Inheritance
Some properties are inherited from parents (like `color`, `font-family`), while others are not (`border`, `margin`).
- **Inherited**: Typography properties, colors, `visibility`, `cursor`, `list-style`.
- **Not Inherited**: Box model properties, layout, background, `position`.

**Controlling Inheritance**:
```css
.element {
    all: unset;       /* Resets all properties */
    color: inherit;   /* Forced inheritance */
    margin: initial;  /* Revert to browser default */
    padding: revert;  /* Revert to last origin level */
}
```

---

## Box Model

### Understanding the Box Model

Every element is a rectangular box with:
1. **Content**: The actual content
2. **Padding**: Space between content and border
3. **Border**: Edge around padding
4. **Margin**: Space outside border

```css
.box {
    /* Content */
    width: 300px;
    height: 200px;
    
    /* Padding */
    padding: 20px;
    /* OR */
    padding-top: 10px;
    padding-right: 20px;
    padding-bottom: 10px;
    padding-left: 20px;
    /* Shorthand: top right bottom left (clockwise) */
    padding: 10px 20px 10px 20px;
    /* Shorthand: vertical horizontal */
    padding: 10px 20px;
    
    /* Border */
    border: 2px solid black;
    /* OR */
    border-width: 2px;
    border-style: solid;
    border-color: black;
    
    /* Margin */
    margin: 20px;
    /* Same shorthand rules as padding */
    margin: 10px 20px;
    margin: 10px 20px 30px 40px;
}
```

### Box Sizing

```css
/* Default (content-box) */
.box1 {
    box-sizing: content-box;
    width: 300px;
    padding: 20px;
    border: 5px solid black;
    /* Total width = 300 + 40 (padding) + 10 (border) = 350px */
}

/* Border-box (recommended) */
.box2 {
    box-sizing: border-box;
    width: 300px;
    padding: 20px;
    border: 5px solid black;
    /* Total width = 300px (includes padding and border) */
}

/* Apply to all elements */
* {
    box-sizing: border-box;
}
```

### Border Styles

```css
.borders {
    border-style: solid;    /* _____ */
    border-style: dashed;   /* - - - */
    border-style: dotted;   /* ..... */
    border-style: double;   /* ===== */
    border-style: groove;   /* 3D grooved */
    border-style: ridge;    /* 3D ridged */
    border-style: inset;    /* 3D inset */
    border-style: outset;   /* 3D outset */
    border-style: none;     /* No border */
    border-style: hidden;   /* Hidden border */
}

/* Individual borders */
.individual {
    border-top: 2px solid red;
    border-right: 3px dashed blue;
    border-bottom: 4px dotted green;
    border-left: 5px double orange;
}

/* Border radius */
.rounded {
    border-radius: 10px;
    /* OR */
    border-radius: 10px 20px 30px 40px; /* top-left, top-right, bottom-right, bottom-left */
    
    /* Circle */
    border-radius: 50%;
}
```

### Margin Collapse

```css
.box1 {
    margin-bottom: 20px;
}

.box2 {
    margin-top: 30px;
}
/* The margin between box1 and box2 will be 30px (the larger), not 50px */
```

### Centering with Margin

```css
.center {
    width: 80%;
    margin: 0 auto; /* Centers horizontally */
}
```

---

## Typography

### Font Properties

```css
.text {
    /* Font family */
    font-family: Arial, Helvetica, sans-serif;
    
    /* Font size */
    font-size: 16px;      /* pixels */
    font-size: 1em;       /* relative to parent */
    font-size: 1rem;      /* relative to root */
    font-size: 100%;      /* percentage */
    
    /* Font weight */
    font-weight: normal;  /* 400 */
    font-weight: bold;    /* 700 */
    font-weight: 100;     /* thin */
    font-weight: 900;     /* black */
    
    /* Font style */
    font-style: normal;
    font-style: italic;
    font-style: oblique;
    
    /* Font variant */
    font-variant: normal;
    font-variant: small-caps;
    
    /* Line height */
    line-height: 1.6;
    line-height: 24px;
    
    /* Letter spacing */
    letter-spacing: 2px;
    letter-spacing: 0.1em;
    
    /* Word spacing */
    word-spacing: 5px;
}
```

### Text Properties

```css
.text-styling {
    /* Text alignment */
    text-align: left;
    text-align: center;
    text-align: right;
    text-align: justify;
    
    /* Text decoration */
    text-decoration: none;
    text-decoration: underline;
    text-decoration: overline;
    text-decoration: line-through;
    text-decoration: underline wavy red;
    
    /* Text transform */
    text-transform: uppercase;
    text-transform: lowercase;
    text-transform: capitalize;
    text-transform: none;
    
    /* Text indent */
    text-indent: 50px;
    
    /* Text shadow */
    text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
    text-shadow: 0 0 10px red, 0 0 20px blue;
    
    /* White space */
    white-space: normal;
    white-space: nowrap;    /* Prevents wrapping */
    white-space: pre;       /* Preserves whitespace */
    white-space: pre-wrap;
    
    /* Word wrap */
    word-wrap: break-word;
    
    /* Overflow wrap */
    overflow-wrap: break-word;
}
```

### Web Fonts

```css
/* Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@300;400;700&display=swap');

body {
    font-family: 'Roboto', sans-serif;
}

/* Custom font */
@font-face {
    font-family: 'MyCustomFont';
    src: url('fonts/mycustomfont.woff2') format('woff2'),
         url('fonts/mycustomfont.woff') format('woff');
    font-weight: normal;
    font-style: normal;
}

.custom {
    font-family: 'MyCustomFont', Arial, sans-serif;
}
```

### Font Shorthand

```css
.shorthand {
    /* font: [font-style] [font-variant] [font-weight] font-size/line-height font-family */
    font: italic small-caps bold 16px/1.6 Arial, sans-serif;
}
```

---

## Colors and Backgrounds

### Color Values

```css
.colors {
    /* Named colors */
    color: red;
    color: blue;
    color: transparent;
    
    /* Hexadecimal */
    color: #ff0000;      /* Red */
    color: #00ff00;      /* Green */
    color: #0000ff;      /* Blue */
    color: #f00;         /* Shorthand red */
    
    /* RGB */
    color: rgb(255, 0, 0);
    
    /* RGBA (with alpha/opacity) */
    color: rgba(255, 0, 0, 0.5);
    
    /* HSL (Hue, Saturation, Lightness) */
    color: hsl(0, 100%, 50%);
    
    /* HSLA */
    color: hsla(0, 100%, 50%, 0.5);
}
```

### Background Properties

```css
.background {
    /* Background color */
    background-color: lightblue;
    
    /* Background image */
    background-image: url('image.jpg');
    
    /* Background repeat */
    background-repeat: repeat;      /* Default */
    background-repeat: no-repeat;
    background-repeat: repeat-x;    /* Horizontal only */
    background-repeat: repeat-y;    /* Vertical only */
    
    /* Background position */
    background-position: center;
    background-position: top right;
    background-position: 50% 50%;
    background-position: 10px 20px;
    
    /* Background size */
    background-size: auto;          /* Default */
    background-size: cover;         /* Cover entire element */
    background-size: contain;       /* Fit within element */
    background-size: 100% 100%;     /* Stretch */
    background-size: 300px 200px;   /* Specific size */
    
    /* Background attachment */
    background-attachment: scroll;   /* Default */
    background-attachment: fixed;    /* Fixed position */
    
    /* Background origin */
    background-origin: padding-box;  /* Default */
    background-origin: border-box;
    background-origin: content-box;
    
    /* Background clip */
    background-clip: border-box;     /* Default */
    background-clip: padding-box;
    background-clip: content-box;
    background-clip: text;           /* Clips to text */
}
```

### Background Shorthand

```css
.bg-short {
    background: url('image.jpg') no-repeat center/cover fixed;
    /* image repeat position/size attachment */
}
```

### Multiple Backgrounds

```css
.multi-bg {
    background: 
        url('overlay.png') no-repeat center/cover,
        url('background.jpg') no-repeat center/cover;
    /* First image is on top */
}
```

### Gradients

```css
/* Linear gradient */
.linear {
    background: linear-gradient(to right, red, blue);
    background: linear-gradient(45deg, red, yellow, green);
    background: linear-gradient(to bottom, red 0%, yellow 50%, green 100%);
}

/* Radial gradient */
.radial {
    background: radial-gradient(circle, red, blue);
    background: radial-gradient(ellipse at center, red, blue);
}

/* Repeating gradients */
.repeating {
    background: repeating-linear-gradient(
        45deg,
        red 0px,
        red 10px,
        blue 10px,
        blue 20px
    );
}

/* Conic gradient */
.conic {
    background: conic-gradient(red, yellow, green, blue, red);
}
```

---

## Layout Techniques

### Display Property

```css
/* Block elements */
.block {
    display: block;
    /* Takes full width available */
    /* Starts on new line */
    /* Can set width and height */
}

/* Inline elements */
.inline {
    display: inline;
    /* Only takes necessary width */
    /* Does not start on new line */
    /* Cannot set width and height */
}

/* Inline-block */
.inline-block {
    display: inline-block;
    /* Combines both: flows inline but can have width/height */
}

/* None */
.hidden {
    display: none;
    /* Element is completely removed from layout */
}
```

### Visibility

```css
.invisible {
    visibility: hidden;
    /* Element is invisible but still takes up space */
}

.visible {
    visibility: visible;
}
```

### Overflow

```css
.overflow-example {
    width: 200px;
    height: 100px;
    
    overflow: visible;   /* Default, content overflows */
    overflow: hidden;    /* Hides overflow */
    overflow: scroll;    /* Always shows scrollbars */
    overflow: auto;      /* Scrollbars when needed */
    
    /* Individual axes */
    overflow-x: hidden;
    overflow-y: scroll;
}
```

### Float (Legacy, but still used)

```css
.float-left {
    float: left;
    width: 50%;
}

.float-right {
    float: right;
    width: 50%;
}

.clearfix::after {
    content: "";
    display: table;
    clear: both;
}
```

---

## Flexbox

### Flex Container

```css
.flex-container {
    display: flex;
    
    /* Main axis direction */
    flex-direction: row;            /* Default, left to right */
    flex-direction: row-reverse;    /* Right to left */
    flex-direction: column;         /* Top to bottom */
    flex-direction: column-reverse; /* Bottom to top */
    
    /* Wrapping */
    flex-wrap: nowrap;   /* Default, single line */
    flex-wrap: wrap;     /* Multi-line */
    flex-wrap: wrap-reverse;
    
    /* Shorthand */
    flex-flow: row wrap;
    
    /* Main axis alignment */
    justify-content: flex-start;    /* Default */
    justify-content: flex-end;
    justify-content: center;
    justify-content: space-between; /* Equal space between */
    justify-content: space-around;  /* Equal space around */
    justify-content: space-evenly;  /* Truly equal space */
    
    /* Cross axis alignment */
    align-items: stretch;      /* Default */
    align-items: flex-start;
    align-items: flex-end;
    align-items: center;
    align-items: baseline;
    
    /* Multiple lines alignment */
    align-content: stretch;         /* Default */
    align-content: flex-start;
    align-content: flex-end;
    align-content: center;
    align-content: space-between;
    align-content: space-around;
    
    /* Gap */
    gap: 20px;           /* Both row and column */
    row-gap: 20px;
    column-gap: 10px;
}
```

### Flex Items

```css
.flex-item {
    /* Order */
    order: 0;  /* Default, can be negative */
    
    /* Growth */
    flex-grow: 0;   /* Default, don't grow */
    flex-grow: 1;   /* Grow to fill space */
    
    /* Shrink */
    flex-shrink: 1; /* Default, can shrink */
    flex-shrink: 0; /* Don't shrink */
    
    /* Base size */
    flex-basis: auto;  /* Default */
    flex-basis: 200px; /* Fixed base size */
    flex-basis: 50%;   /* Percentage */
    
    /* Shorthand */
    flex: 1;           /* flex: 1 1 0 */
    flex: 0 0 200px;   /* grow shrink basis */
    
    /* Individual alignment */
    align-self: auto;       /* Default, use container's align-items */
    align-self: flex-start;
    align-self: flex-end;
    align-self: center;
    align-self: stretch;
}
```

### Practical Flexbox Examples

```css
/* Centering (holy grail) */
.center-everything {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
}

/* Navigation bar */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem;
}

/* Card layout */
.card-container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 300px; /* Grow, shrink, minimum 300px */
}

/* Sidebar layout */
.layout {
    display: flex;
}

.sidebar {
    flex: 0 0 250px; /* Fixed 250px sidebar */
}

.main-content {
    flex: 1; /* Takes remaining space */
}
```

---

## Grid

### Grid Container

```css
.grid-container {
    display: grid;
    
    /* Defining columns */
    grid-template-columns: 200px 200px 200px;
    grid-template-columns: 1fr 1fr 1fr;  /* Fractional units */
    grid-template-columns: repeat(3, 1fr);
    grid-template-columns: 200px auto 1fr;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    
    /* Defining rows */
    grid-template-rows: 100px 200px;
    grid-template-rows: repeat(3, 100px);
    grid-template-rows: auto;
    
    /* Gaps */
    gap: 20px;              /* Both row and column */
    grid-gap: 20px;         /* Older syntax */
    row-gap: 20px;
    column-gap: 10px;
    
    /* Alignment */
    justify-items: start;   /* Horizontal alignment of items */
    justify-items: end;
    justify-items: center;
    justify-items: stretch; /* Default */
    
    align-items: start;     /* Vertical alignment of items */
    align-items: end;
    align-items: center;
    align-items: stretch;   /* Default */
    
    /* Container alignment */
    justify-content: start;
    justify-content: end;
    justify-content: center;
    justify-content: stretch;
    justify-content: space-between;
    justify-content: space-around;
    justify-content: space-evenly;
    
    align-content: start;
    align-content: end;
    align-content: center;
    align-content: stretch;
    align-content: space-between;
    align-content: space-around;
    align-content: space-evenly;
}
```

### Grid Items

```css
.grid-item {
    /* Column placement */
    grid-column-start: 1;
    grid-column-end: 3;
    grid-column: 1 / 3;       /* Shorthand */
    grid-column: 1 / span 2;  /* Span 2 columns */
    
    /* Row placement */
    grid-row-start: 1;
    grid-row-end: 3;
    grid-row: 1 / 3;
    grid-row: 1 / span 2;
    
    /* Area shorthand */
    grid-area: 1 / 1 / 3 / 3; /* row-start / col-start / row-end / col-end */
    
    /* Individual alignment */
    justify-self: start;
    justify-self: end;
    justify-self: center;
    justify-self: stretch;
    
    align-self: start;
    align-self: end;
    align-self: center;
    align-self: stretch;
}
```

### Grid Template Areas

```css
.grid-layout {
    display: grid;
    grid-template-columns: 200px 1fr 200px;
    grid-template-rows: auto 1fr auto;
    grid-template-areas:
        "header header header"
        "sidebar main aside"
        "footer footer footer";
    gap: 10px;
    height: 100vh;
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.aside { grid-area: aside; }
.footer { grid-area: footer; }
```

### Advanced Grid

```css
/* Named lines */
.grid-named {
    display: grid;
    grid-template-columns: [start] 1fr [middle] 1fr [end];
    grid-template-rows: [top] 100px [center] 1fr [bottom];
}

.item {
    grid-column: start / middle;
    grid-row: top / center;
}

/* Auto-fit and auto-fill */
.responsive-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    /* auto-fit: Collapses empty tracks */
    /* auto-fill: Keeps empty tracks */
    gap: 20px;
}

/* Implicit grid */
.auto-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-rows: 150px;        /* Size of auto-created rows */
    grid-auto-flow: dense;        /* Auto-placement algorithm */
}
```

---

### Flexbox vs Grid: Which should I use?

Both are modern and powerful, but serve different purposes:

| Feature | **Flexbox** (1D) | **Grid** (2D) |
| :--- | :--- | :--- |
| **Main Use** | Alignment & distribution along 1 axis | Layouts with both rows & columns |
| **Philosophy** | Content-first (distribute content) | Layout-first (define tracks) |
| **Gap Support** | Supported (`gap`) | Fully supported (`gap`) |
| **Overlap** | Hard (requires negative margin) | Easy (place items in same cells) |
| **Example** | Navigation bars, Button groups | Whole page layouts, Card grids |

**Rule of Thumb**: Use Flexbox for small components and Grid for larger layouts. Need to center one thing? Either works, but `display: grid; place-items: center;` is the shortest!

---

## Positioning

### Static (Default)

```css
.static {
    position: static;
    /* Default positioning, follows normal flow */
    /* top, right, bottom, left have no effect */
}
```

### Relative

```css
.relative {
    position: relative;
    top: 20px;     /* Moves down 20px from original position */
    left: 10px;    /* Moves right 10px from original position */
    /* Original space is preserved */
}
```

### Absolute

```css
.parent {
    position: relative; /* Becomes positioning context */
}

.absolute {
    position: absolute;
    top: 0;
    right: 0;
    /* Positioned relative to nearest positioned ancestor */
    /* Removed from normal flow */
}
```

### Fixed

```css
.fixed {
    position: fixed;
    bottom: 20px;
    right: 20px;
    /* Positioned relative to viewport */
    /* Stays in place when scrolling */
}

/* Fixed header */
.header {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    z-index: 100;
}
```

### Sticky

```css
.sticky {
    position: sticky;
    top: 0;
    /* Acts like relative until scroll threshold */
    /* Then acts like fixed */
}

/* Sticky navigation */
.nav {
    position: sticky;
    top: 0;
    background: white;
    z-index: 100;
}
```

### Z-Index

```css
.layer1 {
    position: relative;
    z-index: 1;  /* Closer to viewer */
}

.layer2 {
    position: relative;
    z-index: 2;  /* Even closer */
}

.layer3 {
    position: relative;
    z-index: -1; /* Behind default layer */
}

/* Z-index only works on positioned elements */
/* Higher values appear in front */
```

### Practical Positioning Examples

```css
/* Overlay */
.overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.7);
    z-index: 1000;
}

/* Centered modal */
.modal {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    z-index: 1001;
}

/* Badge on corner */
.badge {
    position: absolute;
    top: -10px;
    right: -10px;
}
```

---

### Stacking Contexts (Expert Theory)

Have you ever tried setting `z-index: 9999` and it still didn't work? That's because of **Stacking Contexts**.

A Stacking Context is created by:
- The root element (`html`)
- Elements with `position: absolute/relative` + `z-index` (other than `auto`)
- Elements with `position: fixed/sticky`
- Elements with `opacity` less than 1
- Elements with `transform`, `filter`, `perspective`, `clip-path`
- Elements with `flex`/`grid` children + `z-index`
- Elements with `isolation: isolate` (Explicit context creator)

**The Rule**: Children within a stacking context are compared against each other, but the entire context is compared against its siblings in the parent context. A `z-index: 1` in a higher parent context will be ABOVE a `z-index: 9999` in a lower parent context.

```css
.parent-a { position: relative; z-index: 1; }
.child-a  { position: absolute; z-index: 9999; } /* Stay below .parent-b */

.parent-b { position: relative; z-index: 2; }
/* .child-a will NEVER be above .parent-b because 2 > 1 */
```

---

## Responsive Design

### Viewport Meta Tag

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Media Queries

```css
/* Basic structure */
@media media-type and (condition) {
    /* CSS rules */
}

/* Common breakpoints */
/* Mobile first approach */
/* Small devices (phones, 640px and up) */
@media (min-width: 640px) {
    .container {
        width: 90%;
    }
}

/* Medium devices (tablets, 768px and up) */
@media (min-width: 768px) {
    .container {
        width: 80%;
    }
}

/* Large devices (desktops, 1024px and up) */
@media (min-width: 1024px) {
    .container {
        width: 70%;
    }
}

/* Extra large devices (large desktops, 1280px and up) */
@media (min-width: 1280px) {
    .container {
        width: 1200px;
    }
}

/* Desktop first approach */
@media (max-width: 1024px) {
    /* Tablets and below */
}

@media (max-width: 768px) {
    /* Mobile devices */
}
```

### Media Query Features

```css
/* Width and height */
@media (min-width: 600px) and (max-width: 1200px) {
    /* Between 600px and 1200px */
}

/* Orientation */
@media (orientation: landscape) {
    /* Landscape mode */
}

@media (orientation: portrait) {
    /* Portrait mode */
}

/* Resolution */
@media (min-resolution: 2dppx) {
    /* Retina/high-DPI screens */
}

/* Hover capability */
@media (hover: hover) {
    /* Device supports hover */
}

/* Prefers color scheme */
@media (prefers-color-scheme: dark) {
    /* User prefers dark mode */
    body {
        background: #222;
        color: white;
    }
}

/* Prefers reduced motion */
@media (prefers-reduced-motion: reduce) {
    * {
        animation: none !important;
        transition: none !important;
    }
}
```

### Responsive Units

```css
.responsive-text {
    /* Relative to parent font-size */
    font-size: 1.5em;
    
    /* Relative to root font-size */
    font-size: 1.5rem;
    
    /* Viewport width (1vw = 1% of viewport width) */
    font-size: 5vw;
    
    /* Viewport height */
    height: 100vh;
    
    /* Viewport minimum */
    font-size: 3vmin;
    
    /* Viewport maximum */
    font-size: 3vmax;
    
    /* Percentage */
    width: 50%;
}
```

### Fluid Typography

```css
/* Using clamp() */
.fluid-text {
    font-size: clamp(1rem, 2.5vw, 3rem);
    /* min, preferred, max */
}

/* Using calc() */
.responsive-heading {
    font-size: calc(1.5rem + 1.5vw);
}
```

### Responsive Images

```css
/* Basic responsive image */
img {
    max-width: 100%;
    height: auto;
}

/* Responsive background */
.hero {
    background-image: url('mobile.jpg');
    background-size: cover;
    background-position: center;
}

@media (min-width: 768px) {
    .hero {
        background-image: url('tablet.jpg');
    }
}

@media (min-width: 1024px) {
    .hero {
        background-image: url('desktop.jpg');
    }
}
```

### Container Queries (Modern)

```css
.card-container {
    container-type: inline-size;
    container-name: card;
}

@container card (min-width: 400px) {
    .card {
        display: flex;
    }
}
```

### Responsive Layout Example

```css
/* Mobile first responsive layout */
.container {
    width: 100%;
    padding: 0 15px;
}

.grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 20px;
}

/* Tablet */
@media (min-width: 768px) {
    .container {
        max-width: 720px;
        margin: 0 auto;
    }
    
    .grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .container {
        max-width: 960px;
    }
    
    .grid {
        grid-template-columns: repeat(3, 1fr);
    }
}

/* Large desktop */
@media (min-width: 1280px) {
    .container {
        max-width: 1200px;
    }
    
    .grid {
        grid-template-columns: repeat(4, 1fr);
    }
}
```

---

## Transitions & Animations

### CSS Transitions

```css
.transition-basic {
    /* Properties to transition */
    transition-property: all;
    transition-property: background-color, transform;
    
    /* Duration */
    transition-duration: 0.3s;
    
    /* Timing function */
    transition-timing-function: ease;      /* Default */
    transition-timing-function: linear;
    transition-timing-function: ease-in;
    transition-timing-function: ease-out;
    transition-timing-function: ease-in-out;
    transition-timing-function: cubic-bezier(0.1, 0.7, 1.0, 0.1);
    
    /* Delay */
    transition-delay: 0s;
    transition-delay: 0.2s;
    
    /* Shorthand */
    transition: property duration timing-function delay;
    transition: all 0.3s ease 0s;
    transition: background-color 0.3s ease, transform 0.5s ease-in-out;
}
```

### Practical Transition Examples

```css
/* Hover effects */
.button {
    background-color: blue;
    color: white;
    padding: 10px 20px;
    transition: all 0.3s ease;
}

.button:hover {
    background-color: darkblue;
    transform: scale(1.05);
}

/* Card hover */
.card {
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    transition: box-shadow 0.3s ease, transform 0.3s ease;
}

.card:hover {
    box-shadow: 0 5px 15px rgba(0,0,0,0.3);
    transform: translateY(-5px);
}

/* Link underline animation */
.link {
    position: relative;
    text-decoration: none;
    color: blue;
}

.link::after {
    content: '';
    position: absolute;
    bottom: 0;
    left: 0;
    width: 0;
    height: 2px;
    background-color: blue;
    transition: width 0.3s ease;
}

.link:hover::after {
    width: 100%;
}
```

### CSS Animations

```css
/* Define keyframes */
@keyframes fadeIn {
    from {
        opacity: 0;
    }
    to {
        opacity: 1;
    }
}

/* Alternative percentage syntax */
@keyframes bounce {
    0% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-20px);
    }
    100% {
        transform: translateY(0);
    }
}

/* Multiple properties */
@keyframes slideIn {
    0% {
        transform: translateX(-100%);
        opacity: 0;
    }
    100% {
        transform: translateX(0);
        opacity: 1;
    }
}

/* Apply animation */
.animated-element {
    /* Animation name */
    animation-name: fadeIn;
    
    /* Duration */
    animation-duration: 1s;
    
    /* Timing function */
    animation-timing-function: ease;
    
    /* Delay */
    animation-delay: 0.5s;
    
    /* Iteration count */
    animation-iteration-count: 1;      /* Once */
    animation-iteration-count: infinite; /* Forever */
    animation-iteration-count: 3;       /* 3 times */
    
    /* Direction */
    animation-direction: normal;        /* Default */
    animation-direction: reverse;       /* Backwards */
    animation-direction: alternate;     /* Forward then back */
    animation-direction: alternate-reverse;
    
    /* Fill mode */
    animation-fill-mode: none;         /* Default */
    animation-fill-mode: forwards;     /* Keeps final state */
    animation-fill-mode: backwards;    /* Applies first keyframe before start */
    animation-fill-mode: both;         /* Both forwards and backwards */
    
    /* Play state */
    animation-play-state: running;     /* Default */
    animation-play-state: paused;      /* Paused */
    
    /* Shorthand */
    animation: name duration timing-function delay iteration-count direction fill-mode;
    animation: fadeIn 1s ease 0s 1 normal forwards;
}
```

### Advanced Animation Examples

```css
/* Loading spinner */
@keyframes spin {
    from {
        transform: rotate(0deg);
    }
    to {
        transform: rotate(360deg);
    }
}

.spinner {
    width: 50px;
    height: 50px;
    border: 5px solid #f3f3f3;
    border-top: 5px solid #3498db;
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

/* Pulse animation */
@keyframes pulse {
    0%, 100% {
        transform: scale(1);
        opacity: 1;
    }
    50% {
        transform: scale(1.1);
        opacity: 0.8;
    }
}

.pulse {
    animation: pulse 2s ease-in-out infinite;
}

/* Shake animation */
@keyframes shake {
    0%, 100% { transform: translateX(0); }
    10%, 30%, 50%, 70%, 90% { transform: translateX(-10px); }
    20%, 40%, 60%, 80% { transform: translateX(10px); }
}

.shake {
    animation: shake 0.5s ease;
}

/* Slide in from left */
@keyframes slideInLeft {
    from {
        transform: translateX(-100%);
        opacity: 0;
    }
    to {
        transform: translateX(0);
        opacity: 1;
    }
}

.slide-in {
    animation: slideInLeft 0.5s ease forwards;
}

/* Typing effect */
@keyframes typing {
    from { width: 0; }
    to { width: 100%; }
}

@keyframes blink {
    50% { border-color: transparent; }
}

.typewriter {
    overflow: hidden;
    border-right: 2px solid;
    white-space: nowrap;
    animation: 
        typing 3.5s steps(40, end),
        blink 0.75s step-end infinite;
}
```

### Complex Multi-Step Animations

```css
@keyframes complexMove {
    0% {
        transform: translate(0, 0) scale(1) rotate(0deg);
        background-color: red;
        border-radius: 0%;
    }
    25% {
        transform: translate(100px, 0) scale(1.2) rotate(90deg);
        background-color: yellow;
        border-radius: 25%;
    }
    50% {
        transform: translate(100px, 100px) scale(0.8) rotate(180deg);
        background-color: green;
        border-radius: 50%;
    }
    75% {
        transform: translate(0, 100px) scale(1.1) rotate(270deg);
        background-color: blue;
        border-radius: 75%;
    }
    100% {
        transform: translate(0, 0) scale(1) rotate(360deg);
        background-color: red;
        border-radius: 0%;
    }
}

.complex-animation {
    width: 100px;
    height: 100px;
    animation: complexMove 4s ease-in-out infinite;
}
```

### Animation with Hover Pause

```css
.animated-box {
    animation: bounce 2s ease-in-out infinite;
}

.animated-box:hover {
    animation-play-state: paused;
}
```

---

## Advanced Concepts

### CSS Variables (Custom Properties)

```css
/* Defining variables */
:root {
    /* Colors */
    --primary-color: #3498db;
    --secondary-color: #2ecc71;
    --text-color: #333;
    --bg-color: #fff;
    
    /* Spacing */
    --spacing-small: 8px;
    --spacing-medium: 16px;
    --spacing-large: 24px;
    
    /* Typography */
    --font-primary: 'Arial', sans-serif;
    --font-size-base: 16px;
    --font-size-large: 24px;
    
    /* Shadows */
    --shadow-small: 0 2px 4px rgba(0,0,0,0.1);
    --shadow-large: 0 10px 30px rgba(0,0,0,0.2);
}

/* Using variables */
.button {
    background-color: var(--primary-color);
    color: var(--bg-color);
    padding: var(--spacing-medium);
    font-family: var(--font-primary);
    box-shadow: var(--shadow-small);
}

/* Fallback values */
.element {
    color: var(--undefined-color, #000); /* Falls back to black */
}

/* Overriding variables in specific contexts */
.dark-theme {
    --text-color: #fff;
    --bg-color: #222;
    --primary-color: #5dade2;
}

/* Using calc() with variables */
.container {
    padding: calc(var(--spacing-medium) * 2);
}

/* Dynamic variables with JavaScript */
/* 
document.documentElement.style.setProperty('--primary-color', '#ff0000');
*/
```

### Transform Property

```css
.transform-examples {
    /* Translate (move) */
    transform: translateX(50px);
    transform: translateY(-20px);
    transform: translate(50px, -20px);
    transform: translateZ(10px);  /* 3D */
    transform: translate3d(50px, -20px, 10px);
    
    /* Scale */
    transform: scaleX(1.5);
    transform: scaleY(0.5);
    transform: scale(1.5);        /* Both X and Y */
    transform: scale(1.5, 0.5);   /* X, Y */
    transform: scaleZ(2);         /* 3D */
    transform: scale3d(1.5, 0.5, 2);
    
    /* Rotate */
    transform: rotate(45deg);
    transform: rotateX(45deg);    /* 3D */
    transform: rotateY(45deg);    /* 3D */
    transform: rotateZ(45deg);    /* Same as rotate() */
    transform: rotate3d(1, 1, 1, 45deg);
    
    /* Skew */
    transform: skewX(20deg);
    transform: skewY(10deg);
    transform: skew(20deg, 10deg);
    
    /* Multiple transforms */
    transform: translate(50px, 100px) rotate(45deg) scale(1.5);
    
    /* Transform origin */
    transform-origin: center;     /* Default */
    transform-origin: top left;
    transform-origin: 50% 50%;
    transform-origin: 100px 100px;
}
```

### 3D Transforms

```css
.card-3d {
    perspective: 1000px;  /* Parent needs perspective */
}

.card-inner {
    transform-style: preserve-3d;
    transition: transform 0.6s;
}

.card-3d:hover .card-inner {
    transform: rotateY(180deg);
}

.card-front,
.card-back {
    backface-visibility: hidden;
    position: absolute;
}

.card-back {
    transform: rotateY(180deg);
}
```

### Filters

```css
.filter-examples {
    /* Blur */
    filter: blur(5px);
    
    /* Brightness */
    filter: brightness(150%);
    filter: brightness(0.5);
    
    /* Contrast */
    filter: contrast(200%);
    
    /* Grayscale */
    filter: grayscale(100%);
    filter: grayscale(0.5);
    
    /* Hue rotation */
    filter: hue-rotate(90deg);
    
    /* Invert */
    filter: invert(100%);
    
    /* Opacity */
    filter: opacity(50%);
    
    /* Saturate */
    filter: saturate(200%);
    
    /* Sepia */
    filter: sepia(100%);
    
    /* Drop shadow */
    filter: drop-shadow(5px 5px 10px rgba(0,0,0,0.5));
    
    /* Multiple filters */
    filter: brightness(110%) contrast(120%) saturate(130%);
}

/* Hover effect example */
.image-filter {
    filter: grayscale(100%);
    transition: filter 0.3s ease;
}

.image-filter:hover {
    filter: grayscale(0%);
}
```

### Backdrop Filter

```css
.glass-effect {
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(255, 255, 255, 0.2);
}

.frosted-glass {
    backdrop-filter: blur(10px) saturate(180%);
    background-color: rgba(255, 255, 255, 0.7);
}
```

### Clip Path

```css
.clip-path-examples {
    /* Circle */
    clip-path: circle(50% at center);
    clip-path: circle(100px at 50% 50%);
    
    /* Ellipse */
    clip-path: ellipse(50% 30% at center);
    
    /* Polygon */
    clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%); /* Diamond */
    clip-path: polygon(0 0, 100% 0, 100% 80%, 0 100%); /* Slanted */
    
    /* Inset */
    clip-path: inset(10px 20px 30px 40px);
    
    /* Path (SVG) */
    clip-path: path('M 0 0 L 100 0 L 100 100 Z');
}

/* Practical examples */
.hexagon {
    clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
}

.triangle {
    clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
}
```

### Blend Modes

```css
.blend-modes {
    /* Mix blend mode (blends with underlying content) */
    mix-blend-mode: normal;
    mix-blend-mode: multiply;
    mix-blend-mode: screen;
    mix-blend-mode: overlay;
    mix-blend-mode: darken;
    mix-blend-mode: lighten;
    mix-blend-mode: color-dodge;
    mix-blend-mode: color-burn;
    mix-blend-mode: difference;
    mix-blend-mode: exclusion;
    mix-blend-mode: hue;
    mix-blend-mode: saturation;
    mix-blend-mode: color;
    mix-blend-mode: luminosity;
    
    /* Background blend mode */
    background-blend-mode: multiply;
}

/* Practical example */
.duotone {
    background: linear-gradient(to right, #ff0080, #00ffff);
    mix-blend-mode: multiply;
}
```

### Object Fit and Object Position

```css
.image-container {
    width: 300px;
    height: 200px;
}

.image-container img {
    width: 100%;
    height: 100%;
    
    /* How image fits in container */
    object-fit: fill;      /* Default, stretches */
    object-fit: contain;   /* Fits inside, maintains aspect ratio */
    object-fit: cover;     /* Covers area, maintains aspect ratio */
    object-fit: none;      /* Original size */
    object-fit: scale-down; /* Smaller of none or contain */
    
    /* Position of image within container */
    object-position: center;
    object-position: top right;
    object-position: 50% 50%;
    object-position: 10px 20px;
}
```

### Aspect Ratio

```css
.aspect-ratio-box {
    /* Modern way */
    aspect-ratio: 16 / 9;
    aspect-ratio: 1 / 1;  /* Square */
    aspect-ratio: 4 / 3;
    
    width: 100%;
}

/* Old method (padding hack) */
.aspect-ratio-old {
    position: relative;
    width: 100%;
    padding-top: 56.25%; /* 16:9 aspect ratio (9/16 = 0.5625) */
}

.aspect-ratio-old > * {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
}
```

### Scroll Behavior

```css
html {
    scroll-behavior: smooth;
}

.scroll-snap-container {
    scroll-snap-type: y mandatory;
    overflow-y: scroll;
    height: 100vh;
}

.scroll-snap-item {
    scroll-snap-align: start;
    height: 100vh;
}
```

### CSS Counters

```css
body {
    counter-reset: section;
}

h2::before {
    counter-increment: section;
    content: "Section " counter(section) ": ";
}

/* Nested counters */
.chapter {
    counter-reset: section;
}

.chapter h2::before {
    counter-increment: section;
    content: counter(chapter) "." counter(section) " ";
}
```

### Calc() Function

```css
.calc-examples {
    /* Basic math */
    width: calc(100% - 50px);
    height: calc(100vh - 80px);
    
    /* With variables */
    padding: calc(var(--spacing) * 2);
    
    /* Complex calculations */
    font-size: calc(1rem + 0.5vw);
    width: calc((100% / 3) - 20px);
    
    /* Mixing units */
    margin: calc(50% - 100px);
}
```

### Min(), Max(), Clamp()

```css
.modern-functions {
    /* Min - uses smallest value */
    width: min(90%, 1200px);
    font-size: min(5vw, 3rem);
    
    /* Max - uses largest value */
    width: max(50%, 300px);
    font-size: max(1rem, 16px);
    
    /* Clamp - clamps between min and max */
    font-size: clamp(1rem, 2.5vw, 3rem);
    /* min, preferred, max */
    
    width: clamp(300px, 50%, 600px);
    padding: clamp(1rem, 5%, 3rem);
}
```

---

## Modern CSS & Future Features (2024+)

### 1. Native CSS Nesting
CSS now supports nesting natively, similar to SCSS!

```css
.card {
    background: white;
    padding: 20px;

    & .title {
        font-size: 20px;
        color: blue;
    }

    &:hover {
        background: #f0f0f0;
    }

    @media (max-width: 600px) {
        padding: 10px;
    }
}
```

### 2. The Power of :has() (The "Parent Selector")
The `:has()` pseudo-class allows you to style an element based on its children or what follows it.

```css
/* Style card only if it contains an image */
.card:has(img) {
    padding: 0;
}

/* Style label if the checkbox is checked */
label:has(+ input:checked) {
    color: green;
    font-weight: bold;
}

/* Style parent if child is focused */
.form-group:has(:focus) {
    border: 2px solid blue;
}
```

### 3. Modern Selectors: :is() and :where()
Used to reduce repetition and manage specificity.

```css
/* Styling multiple elements at once */
:is(h1, h2, h3):hover {
    color: red;
}

/* :where() has ZERO specificity, useful for resets */
:where(section, article, aside) p {
    margin-block-start: 1em;
}
```

### 4. Cascade Layers (@layer)
Control the priority of your CSS regardless of selector specificity.

```css
@layer base, components, utilities;

@layer base {
    h1 { color: black; }
}

@layer components {
    .title { color: blue; } /* This wins over @layer base */
}

@layer utilities {
    .text-red { color: red !important; }
}
```

### 5. Logical Properties
Better for internationalization (LTR/RTL support).

```css
.box {
    /* Instead of margin-left/right */
    margin-inline-start: 20px;
    margin-inline-end: 10px;

    /* Instead of padding-top/bottom */
    padding-block-start: 15px;
    padding-block-end: 5px;

    /* Instead of width/height */
    inline-size: 100%;
    block-size: auto;
}
```

### 6. Modern Color Functions (oklch, color-mix)
More intuitive and powerful ways to handle colors.

```css
:root {
    /* OKLCH: Perceivability, Lightness, Chroma, Hue */
    --primary: oklch(60% 0.15 250); 
    
    /* Mix two colors easily */
    --brand-light: color-mix(in oklab, var(--primary), white 20%);
}

.element {
    background: var(--brand-light);
}
```

### 7. Grid Subgrid
Inherit grid tracks from the parent container.

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}

.item {
    grid-column: span 3;
    display: grid;
    grid-template-columns: subgrid; /* Follows parent columns */
}
```

### 8. Scroll-driven Animations
Animate elements based on scroll position without JavaScript.

```css
@keyframes slide {
    from { transform: translateX(-100%); }
    to { transform: translateX(0); }
}

.progress-bar {
    animation: slide linear;
    animation-timeline: scroll();
}
```

### 9. CSS Architecture (BEM)
BEM (Block, Element, Modifier) is a popular naming convention for writing cleaner, more maintainable CSS.

```css
/* Block */
.button { }

/* Element (descendant of block) */
.button__icon { }
.button__text { }

/* Modifier (variation of block or element) */
.button--primary { }
.button--large { }
.button--disabled { }
```

### 10. CSS Accessibility (A11y)
CSS is not just about looks; it's also about usability for everyone.

```css
/* Visually hide content but keep it for screen readers */
.sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    white-space: nowrap;
    border: 0;
}

/* Accessible focus states (Never remove outline without a replace!) */
.button:focus-visible {
    outline: 3px solid blue;
    outline-offset: 2px;
}

/* User preference for reduced motion */
@media (prefers-reduced-motion: reduce) {
    *, ::before, ::after {
        animation-delay: -1ms !important;
        animation-duration: 1ms !important;
        animation-iteration-count: 1 !important;
        background-attachment: initial !important;
        scroll-behavior: auto !important;
        transition-duration: 0s !important;
        transition-delay: 0s !important;
    }
}
```


---

### 13. High-Performance Custom Scrollbars
Standard scrollbars are boring. Make them match your theme!

```css
/* Chrome, Safari, Edge, and Opera */
::-webkit-scrollbar {
    width: 12px;
}

::-webkit-scrollbar-track {
    background: #f1f1f1;
    border-radius: 10px;
}

::-webkit-scrollbar-thumb {
    background: linear-gradient(to bottom, #3498db, #2ecc71);
    border-radius: 10px;
    border: 3px solid #f1f1f1; /* Creates padding effect */
}

::-webkit-scrollbar-thumb:hover {
    background: #2980b9;
}

/* Firefox (limited support) */
* {
    scrollbar-width: thin;
    scrollbar-color: #3498db #f1f1f1;
}
```

---

## Encyclopedia of Cool Things

### 1. Glassmorphism

```css
.glass-card {
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(10px);
    border-radius: 20px;
    border: 1px solid rgba(255, 255, 255, 0.2);
    padding: 40px;
    box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
}
```

### 2. Neumorphism

```css
.neuro-card {
    background: #e0e0e0;
    border-radius: 20px;
    padding: 40px;
    box-shadow: 
        20px 20px 60px #bebebe,
        -20px -20px 60px #ffffff;
}

.neuro-button {
    background: #e0e0e0;
    border-radius: 50px;
    padding: 20px 40px;
    border: none;
    box-shadow: 
        5px 5px 10px #bebebe,
        -5px -5px 10px #ffffff;
}

.neuro-button:active {
    box-shadow: 
        inset 5px 5px 10px #bebebe,
        inset -5px -5px 10px #ffffff;
}
```

### 3. Gradient Text

```css
.gradient-text {
    background: linear-gradient(45deg, #f093fb 0%, #f5576c 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    font-size: 4rem;
    font-weight: bold;
}
```

### 4. Glowing Effects

```css
.glow-button {
    background: #00d9ff;
    color: white;
    padding: 15px 30px;
    border: none;
    border-radius: 5px;
    box-shadow: 
        0 0 10px #00d9ff,
        0 0 40px #00d9ff,
        0 0 80px #00d9ff;
    transition: all 0.3s ease;
}

.glow-button:hover {
    box-shadow: 
        0 0 20px #00d9ff,
        0 0 60px #00d9ff,
        0 0 100px #00d9ff;
}

.glow-text {
    color: #fff;
    text-shadow: 
        0 0 10px #fff,
        0 0 20px #fff,
        0 0 30px #fff,
        0 0 40px #ff00de,
        0 0 70px #ff00de,
        0 0 80px #ff00de;
}
```

### 5. Parallax Scrolling Effect

```css
.parallax {
    background-image: url('image.jpg');
    min-height: 500px;
    background-attachment: fixed;
    background-position: center;
    background-repeat: no-repeat;
    background-size: cover;
}
```

### 6. CSS-only Tooltip

```css
.tooltip {
    position: relative;
    display: inline-block;
}

.tooltip::before {
    content: attr(data-tooltip);
    position: absolute;
    bottom: 125%;
    left: 50%;
    transform: translateX(-50%);
    padding: 8px 12px;
    background: #333;
    color: white;
    border-radius: 4px;
    white-space: nowrap;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s;
}

.tooltip::after {
    content: '';
    position: absolute;
    bottom: 100%;
    left: 50%;
    transform: translateX(-50%);
    border: 6px solid transparent;
    border-top-color: #333;
    opacity: 0;
    transition: opacity 0.3s;
}

.tooltip:hover::before,
.tooltip:hover::after {
    opacity: 1;
}
```

### 7. CSS-only Modal

```css
.modal-trigger:checked ~ .modal {
    opacity: 1;
    pointer-events: auto;
}

.modal {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0, 0, 0, 0.8);
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s;
}

.modal-content {
    background: white;
    padding: 40px;
    border-radius: 10px;
    max-width: 500px;
}
```

### 8. Gradient Border

```css
.gradient-border {
    position: relative;
    padding: 20px;
    background: white;
    border-radius: 10px;
}

.gradient-border::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    border-radius: 10px;
    padding: 3px;
    background: linear-gradient(45deg, red, blue);
    -webkit-mask: 
        linear-gradient(#fff 0 0) content-box, 
        linear-gradient(#fff 0 0);
    mask: 
        linear-gradient(#fff 0 0) content-box, 
        linear-gradient(#fff 0 0);
    -webkit-mask-composite: xor;
    mask-composite: exclude;
}
```

### 9. CSS-only Accordion

```css
.accordion-item {
    border: 1px solid #ddd;
    margin-bottom: 10px;
}

.accordion-input {
    display: none;
}

.accordion-label {
    display: block;
    padding: 15px;
    background: #f5f5f5;
    cursor: pointer;
    font-weight: bold;
}

.accordion-content {
    max-height: 0;
    overflow: hidden;
    transition: max-height 0.3s ease;
}

.accordion-input:checked ~ .accordion-content {
    max-height: 500px;
}

.accordion-content-inner {
    padding: 15px;
}
```

### 10. Skeleton Loading

```css
.skeleton {
    background: linear-gradient(
        90deg,
        #f0f0f0 25%,
        #e0e0e0 50%,
        #f0f0f0 75%
    );
    background-size: 200% 100%;
    animation: loading 1.5s infinite;
}

@keyframes loading {
    0% {
        background-position: 200% 0;
    }
    100% {
        background-position: -200% 0;
    }
}

.skeleton-text {
    height: 16px;
    margin-bottom: 10px;
    border-radius: 4px;
}

.skeleton-image {
    width: 100%;
    height: 200px;
    border-radius: 8px;
}
```

---

## Artifacts Gallery

### 1. Animated Gradient Background

```css
.gradient-bg {
    background: linear-gradient(
        -45deg,
        #ee7752,
        #e73c7e,
        #23a6d5,
        #23d5ab
    );
    background-size: 400% 400%;
    animation: gradientShift 15s ease infinite;
}

@keyframes gradientShift {
    0% { background-position: 0% 50%; }
    50% { background-position: 100% 50%; }
    100% { background-position: 0% 50%; }
}
```

### 2. 3D Flip Card

```css
.flip-card {
    background-color: transparent;
    width: 300px;
    height: 400px;
    perspective: 1000px;
}

.flip-card-inner {
    position: relative;
    width: 100%;
    height: 100%;
    text-align: center;
    transition: transform 0.6s;
    transform-style: preserve-3d;
}

.flip-card:hover .flip-card-inner {
    transform: rotateY(180deg);
}

.flip-card-front,
.flip-card-back {
    position: absolute;
    width: 100%;
    height: 100%;
    backface-visibility: hidden;
    border-radius: 10px;
    display: flex;
    align-items: center;
    justify-content: center;
}

.flip-card-front {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: white;
}

.flip-card-back {
    background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    color: white;
    transform: rotateY(180deg);
}
```

### 3. Particle Background Effect

```css
.particles {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
}

.particle {
    position: absolute;
    width: 10px;
    height: 10px;
    background: white;
    border-radius: 50%;
    animation: float 15s infinite;
}

@keyframes float {
    0%, 100% {
        transform: translateY(0) translateX(0);
        opacity: 0;
    }
    10% {
        opacity: 1;
    }
    90% {
        opacity: 1;
    }
    100% {
        transform: translateY(-100vh) translateX(100px);
        opacity: 0;
    }
}

/* Generate multiple particles with different delays */
.particle:nth-child(1) { left: 10%; animation-delay: 0s; }
.particle:nth-child(2) { left: 20%; animation-delay: 2s; }
.particle:nth-child(3) { left: 30%; animation-delay: 4s; }
/* ... and so on */
```

### 4. Morphing Button

```css
.morph-button {
    position: relative;
    padding: 15px 40px;
    border: 2px solid #3498db;
    background: transparent;
    color: #3498db;
    font-size: 16px;
    cursor: pointer;
    overflow: hidden;
    transition: color 0.5s;
}

.morph-button::before {
    content: '';
    position: absolute;
    top: 50%;
    left: 50%;
    width: 0;
    height: 0;
    border-radius: 50%;
    background: #3498db;
    transform: translate(-50%, -50%);
    transition: width 0.5s, height 0.5s;
    z-index: -1;
}

.morph-button:hover {
    color: white;
}

.morph-button:hover::before {
    width: 300px;
    height: 300px;
}
```

### 5. Liquid Button

```css
.liquid-button {
    position: relative;
    padding: 20px 60px;
    border: none;
    background: #3498db;
    color: white;
    font-size: 18px;
    cursor: pointer;
    overflow: hidden;
}

.liquid-button::before,
.liquid-button::after {
    content: '';
    position: absolute;
    top: 0;
    width: 150%;
    height: 100%;
    background: rgba(255, 255, 255, 0.2);
}

.liquid-button::before {
    left: -150%;
    transform: skew(45deg);
    transition: left 0.5s;
}

.liquid-button::after {
    right: -150%;
    transform: skew(-45deg);
    transition: right 0.5s;
}

.liquid-button:hover::before {
    left: 0;
}

.liquid-button:hover::after {
    right: 0;
}
```

### 6. Neon Text Effect

```css
.neon-text {
    font-size: 5rem;
    font-weight: bold;
    color: #fff;
    text-shadow:
        0 0 10px #fff,
        0 0 20px #fff,
        0 0 30px #fff,
        0 0 40px #00ffff,
        0 0 70px #00ffff,
        0 0 80px #00ffff,
        0 0 100px #00ffff,
        0 0 150px #00ffff;
    animation: neonFlicker 1.5s infinite alternate;
}

@keyframes neonFlicker {
    0%, 18%, 22%, 25%, 53%, 57%, 100% {
        text-shadow:
            0 0 10px #fff,
            0 0 20px #fff,
            0 0 30px #fff,
            0 0 40px #00ffff,
            0 0 70px #00ffff,
            0 0 80px #00ffff,
            0 0 100px #00ffff,
            0 0 150px #00ffff;
    }
    20%, 24%, 55% {
        text-shadow: none;
    }
}
```

### 7. Wave Animation

```css
.wave {
    position: relative;
    width: 100%;
    height: 300px;
    background: #3498db;
    overflow: hidden;
}

.wave::before,
.wave::after {
    content: '';
    position: absolute;
    width: 200%;
    height: 200%;
    top: -75%;
    left: -50%;
    background: rgba(255, 255, 255, 0.4);
    border-radius: 45%;
    animation: wave 10s infinite linear;
}

.wave::after {
    border-radius: 40%;
    background: rgba(255, 255, 255, 0.2);
    animation: wave 15s infinite linear;
}

@keyframes wave {
    0% {
        transform: rotate(0deg);
    }
    100% {
        transform: rotate(360deg);
    }
}
```

### 8. Typing Indicator

```css
.typing-indicator {
    display: flex;
    align-items: center;
    gap: 5px;
    padding: 10px;
}

.typing-dot {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: #3498db;
    animation: typingBounce 1.4s infinite;
}

.typing-dot:nth-child(1) {
    animation-delay: 0s;
}

.typing-dot:nth-child(2) {
    animation-delay: 0.2s;
}

.typing-dot:nth-child(3) {
    animation-delay: 0.4s;
}

@keyframes typingBounce {
    0%, 60%, 100% {
        transform: translateY(0);
        opacity: 0.7;
    }
    30% {
        transform: translateY(-10px);
        opacity: 1;
    }
}
```

### 9. Progress Circle

```css
.progress-circle {
    width: 200px;
    height: 200px;
    border-radius: 50%;
    background: conic-gradient(
        #3498db 0%,
        #3498db var(--progress),
        #ecf0f1 var(--progress),
        #ecf0f1 100%
    );
    display: flex;
    align-items: center;
    justify-content: center;
    position: relative;
}

.progress-circle::before {
    content: '';
    position: absolute;
    width: 150px;
    height: 150px;
    border-radius: 50%;
    background: white;
}

.progress-value {
    position: relative;
    z-index: 1;
    font-size: 2rem;
    font-weight: bold;
}

/* Usage: <div class="progress-circle" style="--progress: 75%"> */
```

### 10. Infinite Scroll Marquee

```css
.marquee {
    overflow: hidden;
    white-space: nowrap;
    background: #3498db;
    padding: 20px 0;
}

.marquee-content {
    display: inline-block;
    animation: marquee 20s linear infinite;
}

.marquee-content:hover {
    animation-play-state: paused;
}

@keyframes marquee {
    0% {
        transform: translateX(0);
    }
    100% {
        transform: translateX(-50%);
    }
}

/* HTML structure needed:
<div class="marquee">
    <div class="marquee-content">
        <span>Text to scroll</span>
        <span>Text to scroll</span>
    </div>
</div>
*/
```

### 11. Image Hover Zoom Effect

```css
.image-zoom-container {
    overflow: hidden;
    border-radius: 10px;
}

.image-zoom {
    width: 100%;
    height: auto;
    transition: transform 0.5s ease;
}

.image-zoom-container:hover .image-zoom {
    transform: scale(1.2);
}
```

### 12. Text Reveal Animation

```css
.text-reveal {
    position: relative;
    display: inline-block;
}

.text-reveal::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: #3498db;
    animation: reveal 1s ease forwards;
}

@keyframes reveal {
    0% {
        left: 0;
    }
    50% {
        left: 0;
        width: 100%;
    }
    100% {
        left: 100%;
        width: 0;
    }
}
```

---

## Practice Questions

### Beginner Level

**Question 1:** Create a centered card with the following properties:
- Width: 300px
- Height: 400px
- Background: white
- Border radius: 10px
- Shadow: 0 4px 6px rgba(0,0,0,0.1)
- Centered both horizontally and vertically on the page

<details>
<summary>Solution</summary>

```css
body {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
    background: #f5f5f5;
}

.card {
    width: 300px;
    height: 400px;
    background: white;
    border-radius: 10px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}
```
</details>

**Question 2:** Style a navigation menu with:
- Horizontal layout
- Items spaced evenly
- Remove bullet points
- Add hover effect (background color change)

<details>
<summary>Solution</summary>

```css
nav ul {
    list-style: none;
    display: flex;
    justify-content: space-around;
    padding: 0;
    margin: 0;
}

nav li {
    padding: 15px 20px;
    transition: background-color 0.3s;
}

nav li:hover {
    background-color: #3498db;
}

nav a {
    text-decoration: none;
    color: #333;
}

nav li:hover a {
    color: white;
}
```
</details>

**Question 3:** Create a button with:
- Blue background (#3498db)
- White text
- Padding: 10px 20px
- Rounded corners (5px)
- No border
- Changes to darker blue (#2980b9) on hover
- Smooth transition

<details>
<summary>Solution</summary>

```css
.button {
    background-color: #3498db;
    color: white;
    padding: 10px 20px;
    border-radius: 5px;
    border: none;
    cursor: pointer;
    transition: background-color 0.3s ease;
}

.button:hover {
    background-color: #2980b9;
}
```
</details>

### Intermediate Level

**Question 4:** Create a responsive grid layout:
- 1 column on mobile (< 768px)
- 2 columns on tablet (768px - 1024px)
- 3 columns on desktop (> 1024px)
- 20px gap between items

<details>
<summary>Solution</summary>

```css
.grid-container {
    display: grid;
    grid-template-columns: 1fr;
    gap: 20px;
}

@media (min-width: 768px) {
    .grid-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 1024px) {
    .grid-container {
        grid-template-columns: repeat(3, 1fr);
    }
}
```
</details>

**Question 5:** Create a custom checkbox using CSS only:
- Hide the default checkbox
- Create a custom styled checkbox
- Show a checkmark when checked

<details>
<summary>Solution</summary>

```css
.custom-checkbox {
    position: relative;
    display: inline-block;
}

.custom-checkbox input {
    position: absolute;
    opacity: 0;
    cursor: pointer;
}

.checkmark {
    display: inline-block;
    width: 20px;
    height: 20px;
    background-color: #eee;
    border: 2px solid #ddd;
    border-radius: 3px;
    transition: all 0.3s;
}

.custom-checkbox input:checked ~ .checkmark {
    background-color: #3498db;
    border-color: #3498db;
}

.checkmark::after {
    content: '';
    position: absolute;
    display: none;
    left: 6px;
    top: 2px;
    width: 5px;
    height: 10px;
    border: solid white;
    border-width: 0 2px 2px 0;
    transform: rotate(45deg);
}

.custom-checkbox input:checked ~ .checkmark::after {
    display: block;
}
```
</details>

**Question 6:** Create a loading spinner using only CSS

<details>
<summary>Solution</summary>

```css
.spinner {
    width: 50px;
    height: 50px;
    border: 5px solid #f3f3f3;
    border-top: 5px solid #3498db;
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}
```
</details>

### Advanced Level

**Question 7:** Create a responsive navbar that:
- Shows horizontal menu on desktop
- Converts to hamburger menu on mobile
- Uses only CSS (no JavaScript)

<details>
<summary>Solution</summary>

```css
.navbar {
    background: #333;
    color: white;
}

.menu-toggle {
    display: none;
}

.menu-icon {
    display: none;
    flex-direction: column;
    cursor: pointer;
    padding: 20px;
}

.menu-icon span {
    width: 25px;
    height: 3px;
    background: white;
    margin: 3px 0;
    transition: 0.3s;
}

.nav-menu {
    display: flex;
    list-style: none;
    margin: 0;
    padding: 0;
}

.nav-menu li {
    padding: 20px;
}

.nav-menu a {
    color: white;
    text-decoration: none;
}

@media (max-width: 768px) {
    .menu-icon {
        display: flex;
    }
    
    .nav-menu {
        flex-direction: column;
        position: absolute;
        top: 60px;
        left: -100%;
        width: 100%;
        background: #333;
        transition: 0.3s;
    }
    
    .menu-toggle:checked ~ .nav-menu {
        left: 0;
    }
    
    .nav-menu li {
        text-align: center;
        border-bottom: 1px solid #444;
    }
}
```
</details>

**Question 8:** Use the `:has()` selector to style a card only if it contains a `loading` class anywhere inside it. The card should have a grayscale filter when loading.

<details>
<summary>Solution</summary>

```css
.card:has(.loading) {
    filter: grayscale(100%);
    opacity: 0.7;
    pointer-events: none;
}
```
</details>

**Question 9:** Create a masonry layout using CSS Grid

<details>
<summary>Solution</summary>

```css
.masonry {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    grid-auto-rows: 10px;
    gap: 10px;
}

.masonry-item {
    background: #3498db;
    padding: 20px;
    border-radius: 5px;
}

/* In HTML, add inline style for each item */
/* style="grid-row-end: span 20" (adjust span value based on content height) */
```
</details>

**Question 10:** Create a CSS-only image slider

<details>
<summary>Solution</summary>

```css
.slider {
    width: 100%;
    max-width: 800px;
    height: 400px;
    position: relative;
    overflow: hidden;
}

.slider input {
    display: none;
}

.slides {
    display: flex;
    width: 400%;
    height: 100%;
    transition: transform 0.5s ease;
}

.slide {
    width: 25%;
    height: 100%;
}

.slide img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

#slide1:checked ~ .slides {
    transform: translateX(0);
}

#slide2:checked ~ .slides {
    transform: translateX(-25%);
}

#slide3:checked ~ .slides {
    transform: translateX(-50%);
}

#slide4:checked ~ .slides {
    transform: translateX(-75%);
}

.navigation {
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 10px;
}

.nav-label {
    width: 15px;
    height: 15px;
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.5);
    cursor: pointer;
    transition: 0.3s;
}

#slide1:checked ~ .navigation label:nth-child(1),
#slide2:checked ~ .navigation label:nth-child(2),
#slide3:checked ~ .navigation label:nth-child(3),
#slide4:checked ~ .navigation label:nth-child(4) {
    background: white;
}
```
</details>

---

## Spot the Errors

### Error Set 1

```css
/* Find 5 errors in this code */
.container {
    width: 100%
    padding 20px;
    margin: 0 auto;
    background-color: #fff;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1)
}

.heading {
    font-size: 24px;
    color #333;
    text-align: centre;
}

.button {
    padding: 10px, 20px;
    background: blue;
    color: white;
}
```

<details>
<summary>Answers</summary>

**Errors:**
1. Missing semicolon after `width: 100%`
2. Missing colon after `padding` (should be `padding:`)
3. Missing semicolon after `box-shadow`
4. Missing colon after `color` (should be `color:`)
5. `centre` should be `center`
6. Comma instead of space in padding (should be `padding: 10px 20px;`)

**Corrected:**
```css
.container {
    width: 100%;
    padding: 20px;
    margin: 0 auto;
    background-color: #fff;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.heading {
    font-size: 24px;
    color: #333;
    text-align: center;
}

.button {
    padding: 10px 20px;
    background: blue;
    color: white;
}
```
</details>

### Error Set 2

```css
/* Find the errors */
.flex-container {
    display: flex;
    justify-items: center;
    align-content: center;
}

.grid-container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    justify-content: space-between;
    grid-gap: 20;
}

.animated-box {
    animation-name: slideIn;
    animation-duration: 1;
    animation-timing-function: ease-in-out;
}
```

<details>
<summary>Answers</summary>

**Errors:**
1. `justify-items` should be `justify-content` for flexbox
2. `align-content` should be `align-items` for single-line flex containers
3. `grid-gap: 20` missing unit (should be `20px` or similar)
4. `animation-duration: 1` missing unit (should be `1s`)

**Corrected:**
```css
.flex-container {
    display: flex;
    justify-content: center;
    align-items: center;
}

.grid-container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    justify-content: space-between;
    grid-gap: 20px;
}

.animated-box {
    animation-name: slideIn;
    animation-duration: 1s;
    animation-timing-function: ease-in-out;
}
```
</details>

### Error Set 3

```css
/* Specificity and selector errors */
#header .nav > ul li:first-child a {
    color: red;
}

##container {
    width: 100%;
}

.button::hover {
    background: blue;
}

div.class-name {
    padding: 20px;
}

*:hover {
    border: 1px solid red;
}
```

<details>
<summary>Answers</summary>

**Errors:**
1. `##container` - Double hash, should be single `#container`
2. `.button::hover` - Should use single colon `:hover` (pseudo-class, not pseudo-element)

**Note:** While the first selector is very specific, it's not technically an error. The last two are also valid but represent bad practices:
- `div.class-name` is redundant (just use `.class-name`)
- `*:hover` applies to all elements which is usually not desired

**Corrected:**
```css
#header .nav > ul li:first-child a {
    color: red;
}

#container {
    width: 100%;
}

.button:hover {
    background: blue;
}

.class-name {
    padding: 20px;
}

/* Remove or be more specific */
/* *:hover {
    border: 1px solid red;
} */
```
</details>

---

## Quick Reference Cheat Sheet

### Common Properties Quick List

```css
/* LAYOUT */
display: block | inline | inline-block | flex | grid | none;
position: static | relative | absolute | fixed | sticky;
float: left | right | none;
clear: both | left | right | none;

/* BOX MODEL */
width, height: auto | <length> | <percentage>;
padding: <length>;
margin: <length> | auto;
border: <width> <style> <color>;
box-sizing: content-box | border-box;

/* FLEXBOX */
flex-direction: row | column;
justify-content: flex-start | center | space-between | space-around;
align-items: flex-start | center | flex-end | stretch;
flex: <grow> <shrink> <basis>;

/* GRID */
grid-template-columns: <track-size>...;
grid-template-rows: <track-size>...;
gap: <length>;
grid-column: <start> / <end>;
grid-row: <start> / <end>;

/* TYPOGRAPHY */
font-family: <family-name>;
font-size: <length>;
font-weight: normal | bold | 100-900;
line-height: <number> | <length>;
text-align: left | center | right | justify;
text-decoration: none | underline | line-through;
text-transform: uppercase | lowercase | capitalize;

/* COLORS & BACKGROUNDS */
color: <color>;
background-color: <color>;
background-image: url(<path>);
background-size: cover | contain | <length>;
background-position: <position>;

/* EFFECTS */
opacity: <number 0-1>;
box-shadow: <x> <y> <blur> <spread> <color>;
text-shadow: <x> <y> <blur> <color>;
transform: translate() | scale() | rotate() | skew();
transition: <property> <duration> <timing> <delay>;
animation: <name> <duration> <timing> <delay> <iteration> <direction>;

/* MISC */
overflow: visible | hidden | scroll | auto;
z-index: <integer>;
cursor: pointer | default | not-allowed | grab;
```

### Units Reference

```css
/* ABSOLUTE */
px    /* Pixels */
pt    /* Points */
cm    /* Centimeters */
mm    /* Millimeters */
in    /* Inches */

/* RELATIVE */
em    /* Relative to parent font-size */
rem   /* Relative to root font-size */
%     /* Percentage of parent */
vw    /* 1% of viewport width */
vh    /* 1% of viewport height */
vmin  /* 1% of viewport smaller dimension */
vmax  /* 1% of viewport larger dimension */

/* SPECIAL */
auto  /* Automatic calculation */
inherit /* Inherits from parent */
initial /* Default value */
unset /* Removes all styling */
```

---

## Additional Resources

### Browser DevTools
- Chrome DevTools
- Firefox Developer Tools
- Safari Web Inspector

### Online Tools
- [CSS Gradient Generator](https://cssgradient.io/)
- [Cubic Bezier Generator](https://cubic-bezier.com/)
- [Flexbox Froggy](https://flexboxfroggy.com/) - Learn Flexbox
- [Grid Garden](https://cssgridgarden.com/) - Learn Grid
- [Can I Use](https://caniuse.com/) - Browser compatibility
- [CSS Tricks](https://css-tricks.com/)

### Practice Platforms
- CodePen
- JSFiddle
- CodeSandbox
- Frontend Mentor

---

## Final Tips

### Best Practices
1. **Use consistent naming conventions** (BEM, SMACSS, etc.)
2. **Organize your CSS** (use comments, group related properties)
3. **Mobile-first approach** for responsive design
4. **Minimize specificity** conflicts
5. **Use CSS variables** for maintainability
6. **Avoid !important** unless absolutely necessary
7. **Test across browsers**
8. **Optimize for performance** (minimize CSS, use efficient selectors)

### Common Mistakes to Avoid
- Not using box-sizing: border-box
- Overusing IDs for styling
- Not planning responsive breakpoints
- Forgetting vendor prefixes when needed
- Not considering accessibility
- Inline styles in production
- Too much nesting in selectors
- Not using CSS reset/normalize

### Performance Tips
- Minimize CSS file size
- Avoid expensive properties (box-shadow on many elements)
- Use CSS sprites for icons (or SVG)
- Defer non-critical CSS
- Use will-change for animations sparingly
- Optimize selectors (avoid universal selectors in large projects)

---

**Congratulations!** You've completed this comprehensive CSS guide. Keep practicing, experimenting, and building amazing things! 🎨✨