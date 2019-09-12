# Grid Garden
**grid-column-start:**
specify the start position of a grid column. Takes an integer or span(integer) as its value. To specify start position from the back, use negative integer.

**grid-column-end:**
specify the end position of a grid column. This takes the same value types as grid-column-start.

**p.s. span(integer)**: this defines how wide the column spans from its start position.

**grid-column:**
this is a shorthand for grid-column-start and grid-column-end.

Ex. grid-column: (grid-column-start) / (grid-column-end)

**grid-row-start:**
specify the start position of a grid row. Syntax is similar to grid-column-start.

**grid-row-end:**
specify the end position of a grid row.

**grid-row:**
this is a shorthand for grid-row-start and grid-row-end.

**grid-area:**
specify start and end position of grid columns and rows.

Ex. grid-area: (grid-row-start) / (grid-column-start) / (grid-row-end) / (grid-column-end)

**order:**
specify the order of the grid item. Takes an integer as its value. When the integer gets bigger, it moves toward right or down side of the screen. When the integer gets smaller, it moves toward left or up side of the container.

**grid-template-columns:**
specify the sizing and number of columns of grid items.

Ex. To have 3 columns and each column is 50px wide. grid-template-columns: 50px 50px 50px;
Another way to write this is to use 'repeat', which takes the number of columns and width for each inside a ( ). grid-template-columns: repeat(3, 50px).
Different units can be combined and use altogether, such as 50px, 2em, 35%.

**grid-template-rows:**
same rule as grid-template-columns.

**p.s. fr:** this means to specify grid columns or rows to be in fractional.

Ex. grid-template-row: 1fr 3fr. This divides the container into 4 portions and the two columns take 1 and 3 portions of the space respectively. Fr and px can be used together.

**grid-template:**
this is a shorthand for grid-template-rows and grid-template-columns.

Ex. grid-template: 50% 30% / 250px. This creates two rows with 50% and 30% of the container space and the columns are 250px high.