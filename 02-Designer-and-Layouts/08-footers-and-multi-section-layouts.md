Footers and Multi-Section Layouts in Webflow

1. Introduction

A professional website is made up of multiple sections that work together to communicate information and guide visitors.

While the header helps users navigate the website, the footer provides additional navigation, contact information, legal links, and important resources.

In this practical, we will learn how to structure complete webpages using multiple sections and create reusable footer layouts in Webflow.

2. Understanding Multi-Section Layouts

A multi-section layout divides a webpage into separate content areas.

Each section serves a particular purpose and contributes to the overall user experience.

A typical portfolio homepage might contain:

Homepage
│
├── Header
│
├── Hero Section
│
├── About Section
│
├── Skills Section
│
├── Projects Section
│
├── Experience Section
│
├── Contact Section
│
└── Footer

Common Website Sections

Section| Purpose
Hero| Introduces the website or its primary message
About| Provides information about a person or organization
Services| Explains available services
Skills| Displays technical or professional capabilities
Projects| Showcases completed work
Testimonials| Displays customer feedback
Contact| Helps visitors reach the organization
Footer| Provides secondary navigation and additional information

Not every website requires all these sections. Choose sections according to the website's purpose.

3. Understanding the Section Element

The Section element is used to group related content into meaningful areas of a webpage.

Example:

<section>
    <h2>About Me</h2>
    <p>Welcome to my portfolio.</p>
</section>

In Webflow:

1. Open the Add Elements panel.
2. Add a Section element.
3. Place the required content inside it.
4. Assign a reusable class.
5. Configure its width, spacing, background, and layout.

Section Design Considerations

- Give each section a clear purpose.
- Use consistent horizontal padding.
- Maintain appropriate vertical spacing.
- Avoid unnecessary nested wrappers.
- Use semantic headings.
- Make sections responsive.

4. Organizing Multiple Sections

A webpage should follow a logical content hierarchy.

For example, a business landing page might use:

Body
│
├── Header
│
├── Main
│   │
│   ├── Hero Section
│   │   └── Container
│   │
│   ├── Services Section
│   │   └── Container
│   │
│   ├── About Section
│   │   └── Container
│   │
│   ├── Testimonials Section
│   │   └── Container
│   │
│   └── Contact Section
│       └── Container
│
└── Footer

Recommended Structure

Body: The main document container.

Header: Contains the brand identity and primary navigation.

Main: Contains the primary content of the page.

Section: Groups related content.

Container: Controls content width and horizontal alignment.

Footer: Contains supplementary information and navigation.

Using semantic elements helps maintain a meaningful document structure.

5. Understanding Containers Inside Sections

A Section generally spans the available width of its parent, while a Container helps keep the content within a readable maximum width.

Example:

<section class="about-section">
    <div class="container">
        <h2>About Us</h2>
        <p>Our company introduction.</p>
    </div>
</section>

Why Use Containers?

- Maintain consistent content alignment.
- Prevent text from stretching across very wide screens.
- Simplify responsive design.
- Reuse the same width settings across sections.

Example CSS

.container {
    width: 100%;
    max-width: 1200px;
    margin-inline: auto;
    padding-inline: 24px;
}

This creates a centered content area with horizontal padding.

In Webflow, create a reusable Container class or use the built-in Container element where appropriate.

6. Understanding Website Footers

A footer is generally located at the bottom of a webpage.

It provides supplementary information and helps visitors find important destinations without returning to the header.

Typical Footer Structure

+------------------------------------------------------+
| LOGO                         QUICK LINKS             |
| Company description          Home                    |
|                               About                   |
|                               Projects                |
|                                                      |
| CONTACT                      SOCIAL MEDIA             |
| Email                        LinkedIn                |
| Phone                        GitHub                  |
|                                                      |
+------------------------------------------------------+
| Copyright © 2026 Your Brand. All rights reserved.   |
+------------------------------------------------------+

Common Footer Elements

Element| Purpose
Logo| Reinforces brand identity
Description| Briefly explains the organization
Quick links| Provides secondary navigation
Contact details| Displays communication information
Social links| Connects visitors to social platforms
Legal links| Provides privacy and terms information
Copyright| Displays ownership information

7. Creating a Footer in Webflow

Follow these steps:

1. Scroll to the bottom of your page in Webflow Designer.
2. Add a Section element.
3. Assign it a class such as "footer-section".
4. Add a Container inside the section.
5. Create the footer layout using Grid or Flexbox.
6. Add the logo and brand description.
7. Add navigation links.
8. Add contact information and social links.
9. Create a copyright area.
10. Customize the footer for different breakpoints.

Example Structure

Footer Section
│
├── Container
│   │
│   ├── Footer Main
│   │   │
│   │   ├── Brand Column
│   │   ├── Navigation Column
│   │   ├── Resources Column
│   │   └── Contact Column
│   │
│   └── Footer Bottom
│       ├── Copyright Text
│       └── Legal Links

8. Using Grid for Footer Layouts

CSS Grid is useful when a footer contains multiple columns.

Example:

.footer-main {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 32px;
}

This creates four columns, with the first column receiving twice the fractional space of each remaining column.

Responsive Footer Grid

@media (max-width: 768px) {
    .footer-main {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 480px) {
    .footer-main {
        grid-template-columns: 1fr;
    }
}

In Webflow, you can configure the same layout through the Grid controls and adjust the columns at responsive breakpoints.

9. Designing a Footer with Flexbox

Flexbox is useful for simpler footer arrangements.

Example:

.footer-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
    flex-wrap: wrap;
}

This can be used to position copyright information on one side and legal links on the other.

For a smaller screen, the layout can stack vertically.

10. Creating Reusable Sections and Footers

A reusable layout reduces duplicated work and makes website maintenance easier.

For example, a consistent section structure might be:

Section
│
└── Container
    │
    ├── Section Header
    │   ├── Eyebrow Text
    │   ├── Heading
    │   └── Description
    │
    └── Section Content

You can reuse classes such as:

- "section-padding"
- "container"
- "section-header"
- "section-title"
- "section-description"
- "footer-section"

Benefits of Reusable Classes

- Consistent styling.
- Faster development.
- Easier global updates.
- Less duplicated styling.
- Better design-system organization.

Webflow also provides Components for reusable content structures. A shared header or footer can be maintained as a component and reused across pages.

11. Using Webflow Components for Shared Headers and Footers

Components help maintain consistency across multiple pages.

For example, instead of creating the same footer separately on five pages, create one reusable footer component and use it wherever required.

Basic Workflow

1. Build the footer structure.
2. Select the elements that should be reusable.
3. Create a Component.
4. Give it a meaningful name, such as "Main Footer".
5. Add the Component to other pages.
6. Update the main component when shared changes are required.

Component vs Class

Feature| Class| Component
Main purpose| Reuse styling| Reuse content and structure
Reuses layout| Not by itself| Yes
Shared style updates| Yes, for elements using the class| Through shared classes and component structure
Content reuse| No| Yes
Best use| Consistent design rules| Headers, footers, cards, and repeated content

A class controls styling. A Component provides a reusable structure that can contain elements with their own classes.

12. Building a Consistent Section Spacing System

A multi-section website should have consistent spacing.

Example spacing guidelines:

Element| Illustrative Spacing
Section top padding| 64px
Section bottom padding| 64px
Heading to description| 16px
Description to content| 32px
Card spacing| 24px
Footer top padding| 64px
Footer bottom padding| 24px

These are starting values. Adjust them according to the design, content density, and screen size.

Responsive Spacing

Large desktop spacing may look excessive on mobile.

For example:

.section {
    padding-block: 80px;
}

@media (max-width: 768px) {
    .section {
        padding-block: 48px;
    }
}

@media (max-width: 480px) {
    .section {
        padding-block: 32px;
    }
}

Use Webflow's breakpoint controls to configure responsive spacing visually.

13. Footer Accessibility

A footer should be accessible and easy to understand.

Important practices:

1. Use a semantic "<footer>" element.
2. Use descriptive link labels.
3. Group related links logically.
4. Maintain sufficient text contrast.
5. Ensure keyboard navigation works.
6. Provide accessible names for social media links.
7. Avoid using images of text for important information.
8. Keep heading hierarchy meaningful.

Example:

<footer>
    <nav aria-label="Footer navigation">
        <a href="/about">About Us</a>
        <a href="/services">Services</a>
        <a href="/contact">Contact</a>
    </nav>

    <p>Copyright © 2026 Example Brand.</p>
</footer>

A page can have more than one footer landmark in some contexts, but a single primary site footer is common.

14. Common Footer and Layout Problems

Problem 1: Footer Columns Are Misaligned

Possible reason: Inconsistent column widths or incorrect Grid settings.

Solution: Use a consistent Grid structure and review the column sizing.

Problem 2: Footer Looks Crowded on Mobile

Possible reason: Too many columns are being forced into a narrow viewport.

Solution: Reduce the number of columns and stack content vertically where appropriate.

Problem 3: Sections Have Inconsistent Widths

Possible reason: Different containers use different width settings.

Solution: Use a shared container class.

Problem 4: Footer Appears in the Middle of the Page

Possible reason: The page contains too little content or the layout does not establish a minimum viewport height.

Solution: Use a suitable page layout, such as a vertical Flexbox structure with a growing main area, rather than forcing the footer into position with arbitrary margins.

Problem 5: Footer Content Overflows

Possible reason: Fixed widths, long text, or insufficient responsive adjustments.

Solution: Review widths, wrapping, Grid columns, and responsive behavior.

Problem 6: Changes Do Not Appear Across Pages

Possible reason: The footer was duplicated rather than created as a shared Component.

Solution: Use a reusable Component for shared footer structure.

15. Practical Exercises

Exercise 1: Create a Multi-Section Landing Page

Build a landing page containing:

- Header.
- Hero.
- About.
- Services.
- Projects.
- Testimonials.
- Contact.
- Footer.

Requirements:

- Use semantic sections.
- Use a consistent container.
- Maintain a clear content hierarchy.
- Apply reusable classes.
- Test responsive layouts.

Exercise 2: Build a Four-Column Footer

Create a footer containing:

1. Brand information.
2. Quick links.
3. Resources.
4. Contact information.

Requirements:

- Use CSS Grid.
- Maintain consistent spacing.
- Add social media links.
- Create a separate copyright row.
- Make the footer responsive.

Exercise 3: Create a Responsive Footer

Requirements:

- Four columns on desktop.
- Two columns on tablet-sized screens.
- One column on smaller mobile screens.
- Maintain readable typography.
- Prevent horizontal overflow.

Exercise 4: Create a Reusable Footer Component

Requirements:

- Build a complete footer.
- Convert it into a Webflow Component.
- Add it to multiple pages.
- Update the shared component.
- Verify that the changes are reflected wherever it is used.

Exercise 5: Build a Developer Portfolio Homepage

Create a complete portfolio homepage using the following structure:

Portfolio Homepage
│
├── Header
│
├── Hero
│   ├── Introduction
│   ├── Description
│   └── CTA Buttons
│
├── About
│
├── Skills
│
├── Projects
│
├── Experience
│
├── Contact
│
└── Footer

Requirements:

- Use Flexbox and Grid appropriately.
- Maintain a consistent spacing system.
- Use reusable classes.
- Build responsive layouts.
- Use a shared header and footer Component.
- Test all navigation links.

16. Practice Checklist

- [ ] Understand multi-section webpage structure.
- [ ] Use Section and Container elements correctly.
- [ ] Organize content using semantic HTML structure.
- [ ] Build a complete website footer.
- [ ] Use Grid for multi-column footer layouts.
- [ ] Use Flexbox for footer alignment.
- [ ] Create reusable layout classes.
- [ ] Build shared header and footer Components.
- [ ] Configure responsive section spacing.
- [ ] Apply footer accessibility practices.
- [ ] Test the complete page on different screen sizes.

17. Key Takeaways

1. Multi-section layouts organize website content into meaningful areas.
2. Sections group related content and improve page structure.
3. Containers maintain consistent content width and alignment.
4. Footers provide secondary navigation and important information.
5. Grid works well for multi-column footer layouts.
6. Flexbox helps distribute and align footer content.
7. Reusable classes maintain consistent styling.
8. Components allow shared structures to be reused across pages.
9. Responsive adjustments are essential for complete website layouts.

18. What's Next?

The next topic is Reusable Layout Patterns in Webflow.

You will learn how to identify repeated design patterns, create reusable structures, organize layout classes, and build maintainable website layouts.
