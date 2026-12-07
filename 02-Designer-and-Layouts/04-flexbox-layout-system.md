📦 Flexbox Layout System in Webflow

1. Introduction

Flexbox (Flexible Box Layout) is a CSS layout system designed to arrange elements efficiently within a container.

It makes it easier to align, distribute, and organize elements horizontally or vertically.

In Webflow, Flexbox can be configured visually through the Style Panel without manually writing CSS.

Why use Flexbox?

- Align elements horizontally and vertically.
- Distribute available space between elements.
- Create responsive layouts.
- Control element ordering and direction.
- Build navigation bars and card layouts.
- Reduce unnecessary positioning and spacing hacks.

2. Understanding Flexbox Fundamentals

Flexbox works through two main concepts:

1. Flex Container: The parent element with "display: flex".
2. Flex Items: The direct children of the Flex Container.

Example HTML

<div class="flex-container">
    <div class="flex-item">Item 1</div>
    <div class="flex-item">Item 2</div>
    <div class="flex-item">Item 3</div>
</div>

Example CSS

.flex-container {
    display: flex;
}

Once "display: flex" is applied to the parent, its direct children become flex items.

Visual representation

Flex Container
┌──────────────────────────────┐
│  Item 1   Item 2   Item 3    │
└──────────────────────────────┘

3. Understanding Main Axis and Cross Axis

Flexbox uses two axes to arrange elements.

- Main Axis: Determined by the "flex-direction" property.
- Cross Axis: Perpendicular to the main axis.

For the default "row" direction:

- Main axis = Horizontal.
- Cross axis = Vertical.

For the "column" direction:

- Main axis = Vertical.
- Cross axis = Horizontal.

Visual representation

Flex Direction: Row

Main Axis ────────────────────>

┌─────────────────────────────┐
│  Item 1   Item 2   Item 3   │
│                             │
└─────────────────────────────┘
             ^
             |
         Cross Axis

Flex Direction: Column

       Main Axis
           |
           v
    ┌──────────────┐
    │   Item 1     │
    │              │
    │   Item 2     │
    │              │
    │   Item 3     │
    └──────────────┘

    <---- Cross Axis ---->

Understanding these axes is essential because alignment properties operate relative to them.

4. Understanding Flex Direction

The "flex-direction" property controls how flex items are arranged.

Available values

Value| Behavior
"row"| Items arranged horizontally
"row-reverse"| Horizontal arrangement in reverse order
"column"| Items arranged vertically
"column-reverse"| Vertical arrangement in reverse order

Example CSS

.container {
    display: flex;
    flex-direction: row;
}

Practical exercise

1. Create a Div Block.
2. Add three child Div Blocks.
3. Set the parent to Flex.
4. Change its direction between Row and Column.
5. Experiment with the reverse directions.
6. Observe how the elements move.

5. Understanding Justify Content

"justify-content" controls how flex items are distributed along the main axis.

Common values

Value| Behavior
"flex-start"| Items grouped at the start
"center"| Items grouped at the center
"flex-end"| Items grouped at the end
"space-between"| Equal space between items
"space-around"| Equal surrounding space around items
"space-evenly"| Equal spacing between items and container edges

Example CSS

.container {
    display: flex;
    justify-content: space-between;
}

Visual example

flex-start:
[1][2][3]----------------

center:
--------[1][2][3]--------

flex-end:
----------------[1][2][3]

space-between:
[1]--------[2]--------[3]

Practical exercise

Create three boxes inside a Flex Container.

Experiment with every "justify-content" value and observe how the spacing changes.

6. Understanding Align Items

"align-items" controls the alignment of flex items along the cross axis.

Common values

Value| Behavior
"stretch"| Items stretch across the cross axis when possible
"flex-start"| Items align at the cross-axis start
"center"| Items align at the cross-axis center
"flex-end"| Items align at the cross-axis end
"baseline"| Items align according to their text baselines

Example CSS

.container {
    display: flex;
    align-items: center;
}

Practical exercise

1. Create a parent Div Block.
2. Add three child elements with different heights.
3. Apply Flexbox.
4. Experiment with "align-items".
5. Observe how the children align vertically in a row layout.

Important: "justify-content" and "align-items" do not always mean horizontal and vertical alignment. Their behavior depends on the current flex direction.

7. Understanding Flex Wrap

By default, Flexbox tries to keep items on a single line.

The "flex-wrap" property controls whether items can move onto additional lines.

Available values

Value| Behavior
"nowrap"| Keeps items on one line
"wrap"| Allows items to wrap onto additional lines
"wrap-reverse"| Allows wrapping in reverse cross-axis order

Example CSS

.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

Practical exercise

1. Create a container with five cards.
2. Give each card a fixed or minimum width.
3. Apply Flexbox.
4. Test "nowrap" and "wrap".
5. Reduce the viewport width.
6. Observe how the cards respond.

8. Understanding Gap

The "gap" property controls spacing between flex items.

Example CSS

.container {
    display: flex;
    gap: 24px;
}

You can also configure separate row and column gaps.

.container {
    display: flex;
    flex-wrap: wrap;
    row-gap: 20px;
    column-gap: 30px;
}

Why use Gap?

- Simplifies spacing management.
- Avoids unnecessary margins on individual children.
- Keeps layouts consistent.
- Makes responsive spacing easier to maintain.

In Webflow, you can configure gaps through the Flexbox layout controls in the Style Panel.

9. Understanding Flex Item Properties

Flexbox also provides properties that control individual flex items.

A. Flex Grow

"flex-grow" determines how an item can grow relative to other flex items when additional space is available.

.item {
    flex-grow: 1;
}

B. Flex Shrink

"flex-shrink" determines how an item can shrink when there is insufficient space.

.item {
    flex-shrink: 1;
}

C. Flex Basis

"flex-basis" defines an item's initial main-size before remaining space is distributed.

.item {
    flex-basis: 200px;
}

D. Align Self

"align-self" allows an individual item to override the container's "align-items" setting.

.item {
    align-self: flex-end;
}

Summary

Property| Purpose
"flex-grow"| Controls growth
"flex-shrink"| Controls shrinking
"flex-basis"| Sets initial main size
"align-self"| Overrides individual cross-axis alignment

Practical exercise

Create three flex items and experiment with:

- Different grow values.
- Different shrink values.
- Different basis values.
- Individual alignment using "align-self".

Observe how available space is distributed.

10. Understanding the Flex Shorthand

The "flex" shorthand combines three properties:

.item {
    flex: 1 1 200px;
}

This represents:

.item {
    flex-grow: 1;
    flex-shrink: 1;
    flex-basis: 200px;
}

The shorthand makes it easier to configure flex items.

11. Building a Navigation Bar with Flexbox

Navigation bars commonly use Flexbox to position logos and navigation links.

Structure

Navbar
└── Container
    └── Navbar Wrapper
        ├── Logo
        └── Navigation Links
            ├── Home
            ├── About
            ├── Projects
            └── Contact

Example CSS

.navbar-wrapper {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 24px;
}

.nav-links {
    display: flex;
    align-items: center;
    gap: 24px;
}

Expected result

- Logo aligned to the left.
- Navigation links aligned to the right.
- Vertically centered content.
- Consistent spacing between links.

Webflow implementation

1. Add a Navbar or Div Block.
2. Create a Navbar Wrapper.
3. Add a Logo element.
4. Add a Div Block for navigation links.
5. Set the parent wrapper to Flex.
6. Set direction to Row.
7. Set Justify to Space Between.
8. Set Align to Center.
9. Apply a gap to the navigation links.

12. Building a Two-Column Hero Section

Flexbox is useful for creating side-by-side content layouts.

Structure

Hero Section
└── Container
    └── Hero Wrapper
        ├── Hero Content
        │   ├── Heading
        │   ├── Paragraph
        │   └── Button
        │
        └── Hero Image

Example CSS

.hero-wrapper {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 40px;
}

.hero-content,
.hero-image {
    flex: 1;
}

Responsive adjustment

@media (max-width: 767px) {
    .hero-wrapper {
        flex-direction: column;
    }
}

The layout changes from two columns to a vertical arrangement on smaller screens.

13. Flexbox vs CSS Grid

Both Flexbox and Grid are powerful CSS layout systems, but they are designed for different layout needs.

Feature| Flexbox| CSS Grid
Layout approach| Primarily one-dimensional| Two-dimensional
Main focus| Row or column arrangement| Rows and columns together
Alignment| Along main and cross axes| Across grid rows and columns
Best use cases| Navigation, toolbars, card rows| Dashboards, galleries, complex page layouts
Wrapping| "flex-wrap"| Grid auto-placement

Best practice: Choose the layout system based on the structure you need. Flexbox and Grid can also be combined within the same website.

14. Common Flexbox Mistakes

Avoid these mistakes:

1. Confusing the main axis with the cross axis.
2. Assuming "justify-content" always means horizontal alignment.
3. Forgetting to enable "display: flex" on the parent.
4. Applying alignment properties to the wrong element.
5. Using margins when parent gap would be more suitable.
6. Ignoring "flex-wrap" when content needs to wrap.
7. Setting fixed widths that prevent flexible layouts.
8. Using Flexbox for every complex two-dimensional layout when Grid would be simpler.

15. Practical Project: Build a Responsive Portfolio Hero

Create a portfolio hero section using Flexbox.

Desktop layout

┌─────────────────────────────────────┐
│                                     │
│  INTRODUCTION          PROFILE      │
│                                     │
│  Hello, I'm Shyam       [ IMAGE ]   │
│  Electronics & Computer             │
│  Engineering                         │
│                                     │
│  [ View Projects ]                  │
│                                     │
└─────────────────────────────────────┘

Mobile layout

┌─────────────────────┐
│                     │
│      [ IMAGE ]      │
│                     │
│     Hello, I'm      │
│        Shyam        │
│                     │
│  Engineering        │
│  Student            │
│                     │
│  [ View Projects ]  │
│                     │
└─────────────────────┘

Requirements

- Create a Section and Container.
- Add a Flex Wrapper.
- Add separate Content and Image elements.
- Use Row direction on desktop.
- Center items using alignment properties.
- Add appropriate gap.
- Configure Column direction on mobile.
- Test different viewport widths.

Completion checklist

- [ ] Understand Flex Containers and Flex Items.
- [ ] Understand Main Axis and Cross Axis.
- [ ] Configure Flex Direction.
- [ ] Experiment with Justify Content.
- [ ] Experiment with Align Items.
- [ ] Configure Flex Wrap.
- [ ] Use Gap for spacing.
- [ ] Understand Grow, Shrink, and Basis.
- [ ] Build a Flexbox navigation bar.
- [ ] Build a responsive two-column hero.
- [ ] Complete the portfolio hero project.

16. Key Takeaways

- Flexbox is a one-dimensional CSS layout system.
- A Flex Container controls the arrangement of its direct children.
- Main and Cross Axes determine alignment behavior.
- Flex Direction controls item arrangement.
- Justify Content distributes items along the main axis.
- Align Items controls alignment along the cross axis.
- Flex Wrap allows items to move onto additional lines.
- Gap manages spacing between items.
- Flex Grow, Shrink, and Basis control individual item sizing.
- Flexbox is especially useful for navigation bars, hero sections, and responsive layouts.

17. Learning Progress

- [ ] Understand Flexbox fundamentals.
- [ ] Identify the Main and Cross Axes.
- [ ] Use Flex Direction.
- [ ] Apply Justify Content and Align Items.
- [ ] Configure Flex Wrap.
- [ ] Manage spacing using Gap.
- [ ] Understand Flex Item properties.
- [ ] Build navigation layouts.
- [ ] Build two-column layouts.
- [ ] Complete a responsive portfolio hero.

---

Next Topic: CSS Grid Layout System in Webflow
