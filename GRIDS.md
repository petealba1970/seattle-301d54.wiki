   CSS Grid Layout is the most powerful layout system available in CSS. It is a 2-dimensional system, meaning it can handle both columns and rows, unlike flexbox which is largely a 1-dimensional system. You work with Grid Layout by applying CSS rules both to a parent element (which becomes the Grid Container) and to that element's children (which become Grid Items).
   To get started you have to define a container element as a grid with display: grid, set the column and row sizes with grid-template-columns and grid-template-rows, and then place its child elements into the grid with grid-column and grid-row. Similarly to flexbox, the source order of the grid items doesn't matter. Your CSS can place them in any order, which makes it super easy to rearrange your grid with media queries. Grid is one of the most powerful CSS modules ever introduced.
    The grid container is the parent for all elements. It's the direct parent of all the grid items. Grid items are the children. Grid lines make up the structure of the grid. They can be either vertical ("column grid lines") or horizontal ("row grid lines") and reside on either side of a row or column.
**PROPERTIES OF GRID**
grid - generates a block-level grid
inline-grid - generates an inline-level grid
        Grid-column-start grid-column-end grid-row-start  grid-row-end-  determine a grid item's location within the grid by referring to specific grid lines.  
  Grid-template-columns and grid-template-rows define the columns and rows of the grid with a space-separated list of values. The values represent the track size, and the space between them represents the grid line.
Values:
<track-size> - can be a length, a percentage, or a fraction of the free space in the grid (using the fr unit)
<line-name> - an arbitrary name of your choosing.
   rid-template
A shorthand for setting grid-template-rows, grid-template-columns, and grid-template-areas in a single declaration.

Values:

    Grid-template is a shorthand for setting grid-template-rows, grid-template-columns, and grid-template-areas in a single declaration.
