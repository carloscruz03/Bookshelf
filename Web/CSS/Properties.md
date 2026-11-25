### 1. Box Model & Sizing

#### width

Description: Defines the horizontal width dimension of an element's content area.

```
width: 350px;
```

#### height

Description: Defines the vertical height dimension of an element's content area.

```
height: 200px;
```

#### padding

Description: Sets the inner clearance space between an element's raw text/graphic content and its boundary border.

```
padding: 20px;
```

#### margin

Description: Sets the outer clearance space completely outside an element's border to separate it from adjacent layout elements.

CSS

```
margin: 15px;
```

#### border

Description: Shorthand property declaring the width, line style structure, and color of an element's framing boundary line.

CSS

```
border: 3px solid black;
```

#### box-sizing

Description: Alters the math engine used to calculate total element dimensions; dictates whether padding and borders are added to or included inside the width and height values.

CSS

```
box-sizing: border-box;
```

#### max-width

Description: Establishes the absolute upper limit constraint for an element's horizontal scale.

CSS

```
max-width: 100%;
```

#### min-width

Description: Establishes the absolute lower limit constraint for an element's horizontal scale.

CSS

```
min-width: 250px;
```

#### max-height

Description: Establishes the absolute upper limit constraint for an element's vertical scale.

CSS

```
max-height: 500px;
```

#### min-height

Description: Establishes the absolute lower limit constraint for an element's vertical scale.

CSS

```
min-height: 80px;
```

### 2. Positioning & General Layout

#### display

Description: Defines the architectural rendering box type of an element, altering its layout behavior (such as block, inline, flex, grid, or none).

CSS

```
display: block;
```

#### position

Description: Specifies the coordinate mapping system used to locate an element across the layout space (static, relative, absolute, fixed, or sticky).

CSS

```
position: absolute;
```

#### top

Description: Defines the vertical offset distance from the top edge of a positioned element relative to its reference parent boundary.

CSS

```
top: 20px;
```

#### bottom

Description: Defines the vertical offset distance from the bottom edge of a positioned element relative to its reference parent boundary.

CSS

```
bottom: 0;
```

#### left

Description: Defines the horizontal offset distance from the left edge of a positioned element relative to its reference parent boundary.

CSS

```
left: 50px;
```

#### right

Description: Defines the horizontal offset distance from the right edge of a positioned element relative to its reference parent boundary.

CSS

```
right: 10px;
```

#### z-index

Description: Specifies the stacking order layer position of a positioned element along the virtual Z-axis to manage overlapping assets.

CSS

```
z-index: 10;
```

#### overflow

Description: Dictates how content that exceeds the physical dimensions of its parent bounding box is clipped, scrolled, or displayed.

CSS

```
overflow: scroll;
```

#### float

Description: Aligns an element to the extreme left or right of its immediate container context, allowing text assets to wrap around its perimeter.

CSS

```
float: left;
```

#### clear

Description: Disallows floating elements from sitting adjacent to the left, right, or both sides of an element, forcing it down past the float.

CSS

```
clear: both;
```

#### visibility

Description: Hides or shows an element without altering its physical layout geometry or removing the space it occupies in the document.

CSS

```
visibility: hidden;
```

#### vertical-align

Description: Adjusts the vertical alignment of inline, inline-block, or table-cell items relative to their baseline string.

CSS

```
vertical-align: middle;
```

#### clip-path

Description: Creates a mathematical clipping mask layer to restrict which geometric regions of an element remain visible.

CSS

```
clip-path: circle(50%);
```

### 3. Flexbox Layout Engine

#### flex-direction

Description: Sets the structural orientation layout of the main axis used to align flex items inside a flex container (row, column).

CSS

```
flex-direction: column;
```

#### justify-content

Description: Aligns flex items horizontally along the primary main axis of the parent flex container.

CSS

```
justify-content: space-between;
```

#### align-items

Description: Aligns flex items vertically along the cross axis inside the parent flex container.

CSS

```
align-items: center;
```

#### align-self

Description: Overrides the parent container's uniform cross-axis alignment rule for a single standalone flex item.

CSS

```
align-self: flex-start;
```

#### flex-wrap

Description: Controls whether flex items are locked into a single horizontal row or permitted to wrap downward onto multiple lines.

CSS

```
flex-wrap: wrap;
```

#### flex-grow

Description: Defines the proportional ability factor of a flex item to expand and occupy remaining unallocated space inside the container.

CSS

```
flex-grow: 1;
```

#### flex-shrink

Description: Defines the proportional ability factor of a flex item to compress its dimensions when container space is insufficient.

CSS

```
flex-shrink: 0;
```

#### flex-basis

Description: Defines the initial default baseline size of a flex item before remaining container space distributions are computed.

CSS

```
flex-basis: 200px;
```

### 4. Grid Layout Engine

#### grid-template-columns

Description: Explicitly defines the total count, specific sizing profiles, and structural column widths of a grid layout.

CSS

```
grid-template-columns: repeat(3, 1fr);
```

#### grid-template-rows

Description: Explicitly defines the total count, specific sizing profiles, and structural row heights of a grid layout.

CSS

```
grid-template-rows: 150px auto;
```

#### gap

Description: Shorthand property defining the spacing dimensions separating grid cells across both rows and columns.

CSS

```
gap: 20px;
```

#### grid-column

Description: Shorthand specifying an individual grid item's starting grid-line position and column span scale.

CSS

```
grid-column: 1 / 3;
```

#### grid-row

Description: Shorthand specifying an individual grid item's starting grid-line position and row span scale.

CSS

```
grid-row: span 2;
```

#### grid-area

Description: Assigns a custom name tag to an element or configures its row and column line boundaries in a single declaration string.

CSS

```
grid-area: header;
```

#### justify-items

Description: Aligns grid items horizontally along their inline cell axis within their dedicated grid cell borders.

CSS

```
justify-items: center;
```

#### align-items

Description: Aligns grid items vertically along their block cell axis within their dedicated grid cell borders.

CSS

```
align-items: stretch;
```

### 5. Typography & Text Formatting

#### font-family

Description: Declares a prioritized list of specific typefaces and generic font families used to render text characters.

CSS

```
font-family: Arial, sans-serif;
```

#### font-size

Description: Controls the physical structural size scales of the text characters.

CSS

```
font-size: 16px;
```

#### font-weight

Description: Adjusts the structural thickness, density, or boldness scale of text characters.

CSS

```
font-weight: bold;
```

#### font-style

Description: Configures text characters to render in normal, italic, or oblique typographic variants.

CSS

```
font-style: italic;
```

#### line-height

Description: Defines the total vertical height allocation of an individual line box layer, regulating line spacing.

CSS

```
line-height: 1.6;
```

#### text-align

Description: Sets the horizontal distribution alignment of text within its parent block element space (left, right, center, justify).

CSS

```
text-align: center;
```

#### text-decoration

Description: Applies visual accentuation lines to text streams, such as underlines, overlines, or line-through marks.

CSS

```
text-decoration: underline;
```

#### text-transform

Description: Forces text character conversion to uppercase, lowercase, or capitalized formatting states.

CSS

```
text-transform: uppercase;
```

#### letter-spacing

Description: Controls the exact horizontal spacing dimensions running between individual text characters.

CSS

```
letter-spacing: 2px;
```

#### word-spacing

Description: Controls the exact horizontal spacing dimensions separating independent words.

CSS

```
word-spacing: 5px;
```

#### white-space

Description: Dictates how white space characters, tabs, and raw source code line breaks are processed and wrapped by the layout engine.

CSS

```
white-space: nowrap;
```

#### text-overflow

Description: Defines how un-wrapped, overflowing text content is represented to the viewer when clipped by a container boundary (e.g., appending ellipses).

CSS

```
text-overflow: ellipsis;
```

### 6. Backgrounds, Borders, & Color Profiles

#### color

Description: Sets the foreground color applied to text characters and text decorations.

CSS

```
color: blue;
```

#### background-color

Description: Defines the solid background color filled within an element's total box layout space.

CSS

```
background-color: rgb(240, 240, 240);
```

#### background-image

Description: Sets one or multiple graphic images or gradient layers to render as the background background of an element.

CSS

```
background-image: url('pattern.png');
```

#### background-size

Description: Dictates the scaling constraints of a background image (such as auto, cover, contain, or explicit dimensions).

CSS

```
background-size: cover;
```

#### background-position

Description: Sets the initial starting coordinate position of a background image relative to its container frame.

CSS

```
background-position: center;
```

#### background-repeat

Description: Controls whether a background image is repeated horizontally, vertically, both, or not at all.

CSS

```
background-repeat: no-repeat;
```

#### border-radius

Description: Defines rounded corner profiles on an element's outer border edge boundaries.

CSS

```
border-radius: 8px;
```

### 7. Visual Effects, Animations, & Transitions

#### opacity

Description: Controls the uniform transparency scale of an entire element, affecting its content and child nodes identically.

CSS

```
opacity: 0.6;
```

#### box-shadow

Description: Attaches drop-shadow or inner-shadow structural lighting effects to an element's layout frame.

CSS

```
box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
```

#### text-shadow

Description: Attaches shadow graphic effects directly behind text characters.

CSS

```
text-shadow: 2px 2px gray;
```

#### transform

Description: Applies 2D or 3D spatial modifications to an element, enabling rotation, scaling, skewing, or translation coordinate shifts.

CSS

```
transform: rotate(45deg);
```

#### transform-origin

Description: Establishes the baseline coordinate origin point around which a spatial transform action is executed.

CSS

```
transform-origin: top center;
```

#### transition

Description: Shorthand property defining transition properties, durations, timing functions, and delays to animate changes smoothly.

CSS

```
transition: background-color 0.3s ease;
```

#### animation

Description: Shorthand property assigning keyframe sequence parameters to animate elements across distinct styles over time.

CSS

```
animation: slideIn 2s infinite;
```

#### filter

Description: Applies graphical processing effects like blurring, contrast shifting, saturation levels, or color inversion to an element before rendering.

CSS

```
filter: blur(4px);
```

### 8. Interactivity & List Controls

#### cursor

Description: Specifies the visual mouse pointer icon type displayed when a user hovers over an element's workspace area.

CSS

```
cursor: pointer;
```

#### pointer-events

Description: Controls whether an element can respond to mouse clicks, hovers, or touch pointer interactions.

CSS

```
pointer-events: none;
```

#### user-select

Description: Controls whether a user is permitted to highlight, select, or copy text content from the screen.

CSS

```
user-select: none;
```

#### list-style-type

Description: Specifies the marker type design (such as bullet points, numbers, or squares) applied to items within list blocks.

CSS

```
list-style-type: square;
```

#### scroll-behavior

Description: Sets the scroll movement animation style within a scrollable layout when triggered by an internal navigation link.

CSS

```
scroll-behavior: smooth;
```