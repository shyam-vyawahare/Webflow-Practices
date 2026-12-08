🧩 CSS Grid Layout System in Webflow

1. Introduction

CSS Grid is a two-dimensional CSS layout system used to organize elements into rows and columns.

It provides precise control over the placement, sizing, and alignment of elements within a layout.

In Webflow, you can create Grid layouts visually through the Style Panel without manually writing CSS.

Why use CSS Grid?

- Create complex page layouts.
- Arrange content in rows and columns.
- Build responsive card galleries.
- Design dashboards and portfolios.
- Control element placement.
- Create consistent spacing between elements.
- Reduce unnecessary positioning techniques.

2. Understanding Grid Fundamentals

CSS Grid works through two primary concepts:

1. Grid Container: The parent element with "display: grid".
2. Grid Items: The direct children of the Grid Container.

Example HTML

<div class="grid-container">
    <div class="grid-item">Item 1</div>
    <div class="grid-item">Item 2</div>
    <div class="grid-item">Item 3</div>
    <div class="grid-item">Item 4</div>
</div>

Example CSS

.grid-container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
}

Visual representation

Grid Container
┌──────────────┬──────────────┐
│   Item 1     │   Item 2     │
├──────────────┼──────────────┤
│   Item 3     │   Item 4     │
└──────────────┴──────────────┘

The parent defines the grid structure, while its direct children occupy grid cells.

3. Understanding Rows and Columns

Grid layouts are organized using rows and columns.

- Rows: Horizontal tracks in a grid.
- Columns: Vertical tracks in a grid.
- Grid Cells: Individual spaces formed by intersecting rows and columns.
- Grid Lines: The boundaries used to position grid items.
- Grid Tracks: The rows and columns between grid lines.

Example

         Column 1       Column 2

       Line 1          Line 2          Line 3
          |               |               |
Row 1  ┌───────────────┬───────────────┐
       │               │               │
       │    Cell 1     │    Cell 2     │
       │               │               │
Row 2  ├───────────────┼───────────────┤
       │               │               │
       │    Cell 3     │    Cell 4     │
       │               │               │
       └───────────────┴───────────────┘

Understanding rows, columns, and grid lines helps you position elements accurately.

4. Understanding Grid Columns

The "grid-template-columns" property defines the number and size of columns.

Example CSS

.grid-container {
    display: grid;
    grid-template-columns: 200px 200px;
}

This creates two columns, each 200 pixels wide.

Using the Fractional Unit ("fr")

The "fr" unit distributes available space within the grid container.

.grid-container {
    display: grid;
    grid-template-columns: 1fr 1fr;
}

Both columns receive equal portions of the available space.

Another example:

.grid-container {
    display: grid;
    grid-template-columns: 2fr 1fr;
}

The first column receives twice the fractional share of the second column.

Using repeat()

The "repeat()" function avoids writing repetitive track definitions.

.grid-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}

This creates three equal-width columns.

Practical exercise

Create a Grid Container and experiment with:

- Two equal columns.
- Three equal columns.
- Four equal columns.
- A "2fr 1fr" layout.
- A "200px 1fr" layout.

Observe how each configuration changes the available space.

5. Understanding Grid Rows

The "grid-template-rows" property defines row sizes.

Example CSS

.grid-container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    grid-template-rows: 150px 200px;
}

This creates two columns and two explicitly sized rows.

You can also use flexible units:

.grid-container {
    display: grid;
    grid-template-rows: 1fr 2fr;
}

The available space is distributed proportionally between the rows, subject to the grid container's sizing constraints.

Practical exercise

1. Create a Grid Container.
2. Add six child elements.
3. Define two columns.
4. Set different row heights.
5. Observe how the elements are arranged.

6. Understanding Grid Gap

The "gap" property controls spacing between grid rows and columns.

Example CSS

.grid-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}

You can configure row and column gaps separately.

.grid-container {
    display: grid;
    row-gap: 20px;
    column-gap: 30px;
}

Why use Gap?

- Maintains consistent spacing.
- Simplifies layout management.
- Avoids unnecessary margins on individual cards.
- Makes grid layouts easier to maintain.

Practical exercise

Create a three-column card layout and experiment with different row and column gap values.

7. Understanding Grid Item Placement

Grid items can be positioned using grid lines.

The "grid-column" and "grid-row" properties control how much space an item occupies.

Example CSS

.grid-item:first-child {
    grid-column: 1 / 3;
}

The first item extends across the first two column tracks.

Another example:

.grid-item:nth-child(2) {
    grid-row: 1 / 3;
}

The second item spans two row tracks.

Using span

You can also use "span" to specify how many tracks an item should occupy.

.featured-card {
    grid-column: span 2;
}

Practical exercise

1. Create a three-column Grid.
2. Add six cards.
3. Make the first card span two columns.
4. Make another card span two rows.
5. Observe how the remaining items are automatically placed.

8. Understanding Grid Alignment

CSS Grid provides several alignment properties.

A. Justify Items

Controls how individual grid items align horizontally within their grid areas.

.grid-container {
    justify-items: center;
}

Common values:

- "start"
- "end"
- "center"
- "stretch"

B. Align Items

Controls how individual grid items align vertically within their grid areas.

.grid-container {
    align-items: center;
}

Common values:

- "start"
- "end"
- "center"
- "stretch"

C. Justify Content

Controls how the grid tracks are distributed along the inline axis when there is extra space.

D. Align Content

Controls how the grid tracks are distributed along the block axis when there is extra space.

E. Place Items

A shorthand that combines "align-items" and "justify-items".

.grid-container {
    place-items: center;
}

Practical exercise

Create a grid with different-sized cards.

Experiment with:

- Justify Items.
- Align Items.
- Justify Content.
- Align Content.
- Place Items.

Observe the difference between aligning items inside cells and distributing the entire grid.

9. Understanding Auto Placement

CSS Grid automatically places items into available grid cells when explicit placement is not provided.

Example

.grid-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}

If you add six children, Grid automatically arranges them across three columns and two rows.

Understanding auto-flow

The "grid-auto-flow" property controls how automatically placed items are inserted.

Common values:

Value| Behavior
"row"| Places items row by row
"column"| Places items column by column
"dense"| Attempts to fill available gaps with later items

Example:

.grid-container {
    display: grid;
    grid-auto-flow: row;
}

Practical exercise

Create a Grid with seven items.

Experiment with row and column auto-flow and observe the placement order.

10. Understanding Auto-Fit and Auto-Fill

CSS Grid provides "auto-fit" and "auto-fill" to create flexible layouts.

They are especially useful for responsive card galleries.

Example CSS

.grid-container {
    display: grid;
    grid-template-columns: repeat(
        auto-fit,
        minmax(220px, 1fr)
    );
    gap: 24px;
}

Understanding minmax()

"minmax()" defines a minimum and maximum track size.

grid-template-columns: repeat(
    auto-fit,
    minmax(220px, 1fr)
);

This means:

- Each column should not become narrower than 220px under normal track sizing.
- Columns can expand to share available space.
- The number of columns adjusts according to the available width.

Auto-Fit vs Auto-Fill

Auto-Fit| Auto-Fill
Collapses unused repeated tracks| Keeps unused repeated tracks
Existing items can expand into available space| Empty tracks can continue occupying space
Useful for flexible card layouts| Useful when maintaining a track pattern matters

Practical exercise

1. Create a Grid Container.
2. Add four cards.
3. Apply "repeat(auto-fit, minmax(220px, 1fr))".
4. Resize the viewport.
5. Observe how the number of columns changes.
6. Compare "auto-fit" with "auto-fill".

11. Understanding Grid Template Areas

Grid Template Areas allow you to assign names to different regions of a layout.

This makes complex layouts easier to understand and manage.

Example CSS

.layout {
    display: grid;
    grid-template-columns: 1fr 3fr;
    grid-template-rows: auto 1fr auto;

    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}

Visual representation

┌─────────────────────────────┐
│           HEADER            │
├────────────┬────────────────┤
│            │                │
│  SIDEBAR   │     MAIN       │
│            │                │
├────────────┴────────────────┤
│           FOOTER            │
└─────────────────────────────┘

Practical exercise

Create a basic dashboard with:

- Header.
- Sidebar.
- Main content.
- Footer.

Use named Grid Areas to organize the layout.

12. Building a Portfolio Project Grid

CSS Grid is especially useful for displaying projects in a portfolio.

Structure

Projects Section
└── Container
    └── Projects Grid
        ├── Project Card 1
        │   ├── Image
        │   ├── Title
        │   └── Description
        │
        ├── Project Card 2
        │   ├── Image
        │   ├── Title
        │   └── Description
        │
        └── Project Card 3
            ├── Image
            ├── Title
            └── Description

Example CSS

.projects-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}

.project-card {
    padding: 20px;
    border-radius: 12px;
}

Responsive CSS

@media (max-width: 991px) {
    .projects-grid {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 767px) {
    .projects-grid {
        grid-template-columns: 1fr;
    }
}

In Webflow, configure these layouts through the Grid controls and adjust the column count at the relevant breakpoints.

13. Flexbox vs CSS Grid

Both layout systems are important in modern web development.

Feature| Flexbox| CSS Grid
Layout dimension| One-dimensional| Two-dimensional
Primary arrangement| Row or column| Rows and columns
Item placement| Flow-based| Explicit or automatic
Complex page layouts| Possible, but less direct| Particularly suitable
Navigation bars| Excellent| Possible
Card galleries| Good| Excellent
Dashboards| Possible| Excellent

Best practice: Use Flexbox when arranging elements along one primary axis. Use Grid when you need control over rows and columns together.

You can combine both systems in a single website.

14. Common CSS Grid Mistakes

Avoid these mistakes:

1. Forgetting to set "display: grid" on the parent.
2. Confusing Grid Containers with Grid Items.
3. Using fixed dimensions unnecessarily.
4. Forgetting to configure responsive columns.
5. Confusing item alignment with track distribution.
6. Using excessive explicit positioning.
7. Ignoring content overflow.
8. Creating unnecessarily complicated grid structures.

15. Practical Project: Build a Responsive Portfolio Gallery

Create a project gallery using CSS Grid.

Desktop layout

┌────────────┬────────────┬────────────┐
│ Project 1  │ Project 2  │ Project 3  │
├────────────┼────────────┼────────────┤
│ Project 4  │ Project 5  │ Project 6  │
└────────────┴────────────┴────────────┘

Tablet layout

┌────────────────┬────────────────┐
│   Project 1    │   Project 2    │
├────────────────┼────────────────┤
│   Project 3    │   Project 4    │
├────────────────┼────────────────┤
│   Project 5    │   Project 6    │
└────────────────┴────────────────┘

Mobile layout

┌──────────────────────┐
│      Project 1       │
├──────────────────────┤
│      Project 2       │
├──────────────────────┤
│      Project 3       │
├──────────────────────┤
│      Project 4       │
├──────────────────────┤
│      Project 5       │
├──────────────────────┤
│      Project 6       │
└──────────────────────┘

Requirements

- Create a Projects Section.
- Add a Container.
- Create a Grid wrapper.
- Add six Project Cards.
- Add an image, heading, and description to each card.
- Configure three columns on desktop.
- Configure two columns on tablet.
- Configure one column on mobile.
- Apply consistent gaps and card spacing.
- Test the layout at different viewport widths.

Completion checklist

- [ ] Understand Grid Containers and Items.
- [ ] Understand Rows, Columns, and Grid Cells.
- [ ] Configure Grid Columns.
- [ ] Configure Grid Rows.
- [ ] Use the "fr" unit.
- [ ] Apply "repeat()" and "minmax()".
- [ ] Configure Grid Gap.
- [ ] Position items using Grid Lines.
- [ ] Understand Grid Alignment.
- [ ] Experiment with Auto Placement.
- [ ] Understand Auto-Fit and Auto-Fill.
- [ ] Build layouts using Grid Template Areas.
- [ ] Complete the responsive portfolio gallery.

16. Key Takeaways

- CSS Grid is a two-dimensional layout system.
- A Grid Container controls its direct Grid Items.
- Rows and Columns define the grid structure.
- The "fr" unit distributes available space.
- "repeat()" simplifies repeated track definitions.
- "minmax()" creates flexible track sizing.
- Grid Lines control item placement.
- Gap manages spacing between tracks.
- Auto-Fit and Auto-Fill support flexible layouts.
- Grid Template Areas simplify complex layouts.
- Grid and Flexbox can work together.

17. Learning Progress

- [ ] Understand CSS Grid fundamentals.
- [ ] Create rows and columns.
- [ ] Use fractional units.
- [ ] Configure Grid gaps.
- [ ] Position Grid Items.
- [ ] Apply alignment properties.
- [ ] Understand automatic placement.
- [ ] Use Auto-Fit and Auto-Fill.
- [ ] Understand Grid Template Areas.
- [ ] Build a responsive portfolio gallery.

---

Next Topic: Alignment, Distribution, and Spacing in Webflow
