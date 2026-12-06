📐 Sections, Containers, and Wrappers in Webflow

1. Introduction

Sections, Containers, and Wrappers are fundamental building blocks used to organize website layouts in Webflow.

Although they may look similar in the Designer, each serves a different purpose.

- Section: Divides a webpage into meaningful content areas.
- Container: Controls and aligns the width of content.
- Wrapper: Groups elements together for layout and styling.

Understanding these three concepts will help you create structured, responsive, and maintainable websites.

2. Understanding Sections

A Section is used to divide a webpage into distinct content areas.

For example, a portfolio website might contain:

- Hero Section
- About Section
- Skills Section
- Projects Section
- Contact Section

Each section represents a logical part of the webpage.

Example structure
```
Body
│
├── Navbar
│
├── Main
│   ├── Hero Section
│   ├── About Section
│   ├── Skills Section
│   ├── Projects Section
│   └── Contact Section
│
└── Footer
```
Common Section properties

Property| Purpose
Width| Controls horizontal size
Height| Controls vertical size
Padding| Creates internal spacing
Margin| Creates external spacing
Background| Adds color or background imagery
Position| Controls positioning behavior
Overflow| Controls content extending beyond boundaries

Practical exercise

1. Open your Webflow project.
2. Add a Section.
3. Set its background color.
4. Add a Heading and Paragraph.
5. Increase the top and bottom padding.
6. Create another Section below it.
7. Give the second Section a different background.

Observe how Sections divide the webpage into separate visual areas.

3. Understanding Containers

A Container is used to constrain and align content within a page.

Without a content-width constraint, elements may stretch across the entire available viewport.

Containers help maintain consistent content alignment and readable line lengths.

Example

Section
│
└── Container
    ├── Heading
    ├── Paragraph
    └── Button

Why use Containers?

- Maintain consistent content width.
- Align content across multiple sections.
- Prevent text from becoming excessively wide.
- Create balanced page layouts.
- Simplify responsive design.

Container vs Section

Section| Container
Defines a page area| Constrains inner content
Often spans the viewport| Usually has a maximum width
Holds backgrounds and section spacing| Holds aligned content
Separates content areas| Organizes content within an area

Practical exercise

1. Add a Section.
2. Insert a Container inside it.
3. Add a Heading and Paragraph.
4. Observe the content width.
5. Add another Container to a different Section.
6. Align both Containers consistently.

Note: Webflow's built-in Container has default styling behavior. A Div Block can also be configured as a custom container when you need more control.

4. Understanding Wrapper Elements

A Wrapper is a general layout term for an element that groups other elements.

In Webflow, Div Blocks are commonly used as wrappers.

Unlike a Section or a built-in Container, a wrapper does not inherently communicate a particular semantic purpose.

Example

Section
│
└── Container
    │
    └── Hero Wrapper
        ├── Hero Content
        │   ├── Heading
        │   ├── Paragraph
        │   └── Button
        │
        └── Hero Image

Common uses of wrappers

- Group related content.
- Create Flexbox layouts.
- Create Grid layouts.
- Control element spacing.
- Apply backgrounds and borders.
- Manage positioning.
- Organize reusable structures.

Practical exercise

1. Add a Section.
2. Place a Container inside it.
3. Add a Div Block.
4. Rename it "Hero Wrapper".
5. Add two child Div Blocks.
6. Rename them "Hero Content" and "Hero Image".
7. Place text elements inside Hero Content.
8. Add an image inside Hero Image.

You now have a structured hero layout.

5. Understanding Nested Layouts

A professional website often requires multiple levels of nested elements.

For example, a project card might contain:

Projects Section
│
└── Container
    │
    └── Projects Wrapper
        │
        ├── Project Card
        │   ├── Project Image
        │   └── Project Content
        │       ├── Project Title
        │       ├── Description
        │       └── Project Link
        │
        └── Project Card
            ├── Project Image
            └── Project Content
                ├── Project Title
                ├── Description
                └── Project Link

Each element has a specific responsibility.

This makes it easier to style the entire card, its content, and individual elements independently.

6. Understanding Width and Height

Width and height determine the dimensions of an element.

Common CSS sizing properties

Property| Purpose
"width"| Sets element width
"height"| Sets element height
"min-width"| Sets minimum width
"max-width"| Sets maximum width
"min-height"| Sets minimum height
"max-height"| Sets maximum height

Example CSS

.container {
    width: 100%;
    max-width: 1200px;
    margin-left: auto;
    margin-right: auto;
}

.hero-section {
    min-height: 600px;
}

The Container can occupy the available width while remaining limited to 1200px.

The Hero Section has a minimum height of 600px but can grow when its content requires more space.

Practical exercise

Create a custom container using a Div Block.

Apply:

- Width: 100%.
- Maximum width: 1200px.
- Left and right margins: Auto.

Add content inside it and inspect the result at different viewport widths.

7. Understanding Margin and Padding

Margin and Padding control spacing around elements.

Margin

Margin creates space outside an element's border.

Padding

Padding creates space between an element's content and its border.

Example

.hero-section {
    padding: 80px 24px;
    margin-bottom: 40px;
}

This creates internal spacing inside the hero section and external spacing below it.

Common use cases

Requirement| Recommended Property
Space inside a Section| Padding
Space between two Sections| Margin or layout gap
Space inside a Card| Padding
Space between Cards| Parent gap
Space around a Button| Margin or parent layout gap

Best practice: Prefer the parent's "gap" property for spacing between items in Flexbox and Grid layouts when appropriate.

8. Understanding Backgrounds

Sections and wrappers can have different background styles.

Common background options include:

- Solid colors.
- Background images.
- Gradients.
- Multiple background layers where supported.

Example CSS

.hero-section {
    background-color: #101020;
    color: white;
}

.project-card {
    background: #202038;
    padding: 24px;
    border-radius: 12px;
}

Practical exercise

Create three Sections:

1. Hero Section with a dark background.
2. About Section with a light background.
3. Projects Section with a contrasting background.

Apply consistent typography and spacing.

9. Understanding Overflow

Overflow controls what happens when content extends beyond an element's boundaries.

Common overflow values

Value| Behavior
"visible"| Content can extend outside the element
"hidden"| Excess content is clipped
"scroll"| Scrollbars are provided
"auto"| Scrollbars appear when needed

Example CSS

.card-wrapper {
    width: 300px;
    height: 200px;
    overflow: hidden;
}

This clips content that extends beyond the wrapper's dimensions.

Practical exercise

1. Create a Card.
2. Give it a fixed height.
3. Add content larger than its available space.
4. Test different overflow values.
5. Observe how the content behaves.

Important: Be careful when using "overflow: hidden". It can clip dropdown menus, shadows, and other elements that extend beyond the parent.

10. Building a Responsive Section Structure

A well-designed section should adapt to different screen sizes.

Consider a two-column hero section:

Desktop
┌──────────────────────────────┐
│ Section                      │
│ ┌──────────────────────────┐ │
│ │ Container                │ │
│ │ ┌──────────┬───────────┐ │ │
│ │ │ Content  │   Image   │ │ │
│ │ └──────────┴───────────┘ │ │
│ └──────────────────────────┘ │
└──────────────────────────────┘

Mobile
┌────────────────┐
│ Section        │
│ ┌────────────┐ │
│ │ Content    │ │
│ ├────────────┤ │
│ │ Image      │ │
│ └────────────┘ │
└────────────────┘

Recommended approach

- Use a Container to control content width.
- Use Flexbox or Grid for internal layouts.
- Allow content to wrap or stack on smaller screens.
- Reduce padding where necessary.
- Avoid unnecessary fixed heights.
- Test every important breakpoint.

11. Common Layout Mistakes

Avoid these mistakes when building Webflow layouts:

1. Using Sections for every small grouping instead of appropriate Div Blocks.
2. Adding unnecessary nested wrappers.
3. Forgetting to constrain content width.
4. Applying spacing to multiple elements when parent gap would be simpler.
5. Using fixed heights when content needs to grow naturally.
6. Ignoring mobile layouts.
7. Applying overflow hidden without checking its effects.
8. Using inconsistent container widths across sections.

12. Practical Project: Build a Portfolio Homepage Structure

Create a portfolio homepage using Sections, Containers, and Wrappers.

Required structure

Body
│
├── Navbar
│
├── Main
│   │
│   ├── Hero Section
│   │   └── Container
│   │       └── Hero Wrapper
│   │           ├── Hero Content
│   │           └── Hero Image
│   │
│   ├── About Section
│   │   └── Container
│   │       └── About Wrapper
│   │           ├── About Image
│   │           └── About Content
│   │
│   └── Projects Section
│       └── Container
│           └── Projects Wrapper
│               ├── Project Card 1
│               ├── Project Card 2
│               └── Project Card 3
│
└── Footer
    └── Container
        └── Footer Wrapper

Completion checklist

- [ ] Create all required Sections.
- [ ] Add Containers inside the Sections.
- [ ] Build appropriate Div Block wrappers.
- [ ] Apply maximum content widths.
- [ ] Configure padding and margins.
- [ ] Use gap for appropriate layout spacing.
- [ ] Experiment with background styles.
- [ ] Test overflow behavior.
- [ ] Make the structure responsive.
- [ ] Inspect the hierarchy using Navigator.

13. Key Takeaways

- Sections divide a webpage into meaningful areas.
- Containers constrain and align content.
- Wrappers group related elements.
- Div Blocks are commonly used to create custom wrappers.
- Width and height control element dimensions.
- Margin and padding manage spacing.
- Backgrounds establish visual separation.
- Overflow controls content extending beyond boundaries.
- Responsive layouts require flexible sizing and appropriate nesting.

14. Learning Progress

- [ ] Understand Sections.
- [ ] Understand Containers.
- [ ] Understand Wrapper elements.
- [ ] Build nested layouts.
- [ ] Configure width and height.
- [ ] Apply margin and padding.
- [ ] Configure backgrounds.
- [ ] Understand overflow behavior.
- [ ] Build a responsive section structure.
- [ ] Complete the portfolio homepage exercise.

---

Next Topic: Flexbox Layout System in Webflow
