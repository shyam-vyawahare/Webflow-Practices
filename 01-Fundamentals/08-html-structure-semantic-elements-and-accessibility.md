♿ HTML Structure, Semantic Elements & Accessibility in Webflow

1. Introduction

Every website is built on a structure. HTML (HyperText Markup Language) defines that structure by organizing content into elements such as headings, paragraphs, images, links, buttons, and sections.

Webflow allows us to create this structure visually through the Designer without manually writing HTML.

Understanding HTML semantics and accessibility helps us build websites that are:

- Easier to navigate and understand.
- More accessible to people with disabilities.
- Better organized for developers.
- Easier for search engines to interpret.
- More consistent across devices and browsers.

2. Understanding HTML Elements

An HTML element generally consists of an opening tag, content, and a closing tag.

<p>This is a paragraph.</p>

Here:

- "<p>" is the opening tag.
- "This is a paragraph." is the content.
- "</p>" is the closing tag.

Some elements are void elements and do not have closing tags.

<img src="image.jpg" alt="A mountain landscape">

Common HTML elements

HTML Element| Purpose
"<div>"| Generic container
"<section>"| Thematic section of content
"<header>"| Introductory content or page header
"<nav>"| Navigation links
"<main>"| Primary content of the page
"<footer>"| Footer content
"<article>"| Self-contained content
"<aside>"| Complementary content
"<h1>" to "<h6>"| Headings
"<p>"| Paragraph
"<a>"| Hyperlink
"<button>"| Interactive button
"<ul>" / "<ol>"| Unordered / ordered list
"<li>"| List item
"<img>"| Image

3. Semantic vs Non-Semantic Elements

Semantic HTML elements communicate the meaning and purpose of their content.

Semantic example

<header>
    <h1>My Portfolio</h1>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
</nav>

<main>
    <section id="about">
        <h2>About Me</h2>
        <p>Welcome to my portfolio.</p>
    </section>
</main>

<footer>
    <p>© 2026 My Portfolio</p>
</footer>

Non-semantic example

<div>
    <div>
        <div>My Portfolio</div>
    </div>
</div>

Both approaches can display content, but semantic elements provide meaningful structure to browsers, assistive technologies, and developers.

When should you use a Div Block?

Use a Div Block when:

- No specific semantic element describes the content.
- You need a general-purpose layout container.
- You need to group elements for styling or positioning.

Best practice: Prefer meaningful semantic elements when appropriate instead of using Div Blocks for everything.

4. Semantic HTML in Webflow Designer

Webflow provides visual elements that can be assigned or configured with appropriate HTML tags.

For example:

Webflow Element| Suitable HTML Tag
Navbar| "<nav>"
Main page wrapper| "<main>"
Hero section| "<section>"
Site header| "<header>"
Site footer| "<footer>"
Blog post content| "<article>"
Sidebar| "<aside>"
General layout wrapper| "<div>"

The visual appearance of an element does not determine its semantic meaning. A Div Block styled like a heading is still a Div Block unless its HTML tag is changed.

5. Heading Hierarchy

Headings organize content into a logical hierarchy.

- H1: Main page heading.
- H2: Major sections.
- H3: Subsections within H2 sections.
- H4–H6: Further levels of nested content.

Example

<h1>Web Development</h1>

<h2>Frontend Development</h2>
<h3>HTML Fundamentals</h3>
<h3>CSS Fundamentals</h3>

<h2>Backend Development</h2>
<h3>Server-Side Programming</h3>

Best practices

1. Use a clear main heading for the page.
2. Maintain a logical heading hierarchy.
3. Do not select heading levels merely to achieve a particular font size.
4. Use CSS classes to control visual appearance.
5. Avoid unnecessary heading levels.

6. Links vs Buttons

Links and buttons may look similar, but they serve different purposes.

Links

Use links when navigating to another page, section, or resource.

<a href="https://example.com">Visit Website</a>

Buttons

Use buttons when performing an action on the current page.

<button type="button">Open Menu</button>

Webflow practical distinction

Requirement| Recommended Element
Navigate to another page| Link Block or Text Link
Navigate to a page section| Anchor link
Submit a form| Submit Button
Open a menu| Button
Trigger an interaction| Appropriate interactive element

Do not use a link with an empty destination as a substitute for a functional button.

7. Image Accessibility and Alt Text

Alternative text ("alt") describes the purpose or content of an image for people who cannot see it.

<img src="developer.jpg" alt="Developer working on a laptop">

Good alt text practices

- Describe the meaningful content of an image.
- Keep descriptions concise and relevant.
- Avoid unnecessary phrases such as "image of" or "picture of".
- Do not stuff keywords into alt text.
- Use empty alt text ("alt=""") for purely decorative images when appropriate.

In Webflow

When adding an image:

1. Select the image element.
2. Open its element settings.
3. Locate the image's alternative text setting.
4. Add a meaningful description.
5. Use empty alt text for decorative images when appropriate.

8. Accessibility Fundamentals

Web accessibility means designing websites that people with different abilities can use.

Important accessibility principles

Principle| What It Means
Perceivable| Content should be available through different senses
Operable| Users should be able to navigate and interact
Understandable| Content and interactions should be clear
Robust| Content should work with different browsers and assistive technologies

These principles are commonly known as POUR.

Essential accessibility practices

1. Keyboard Navigation

Users should be able to navigate interactive elements using a keyboard.

- Use Tab to move forward.
- Use Shift + Tab to move backward.
- Use Enter or Space to activate appropriate controls.
- Ensure focus is visible.

2. Color Contrast

Text should have sufficient contrast against its background.

For WCAG AA, the general minimum contrast ratios are:

- Normal text: 4.5:1.
- Large text: 3:1.
- User-interface components and meaningful graphical objects: generally 3:1 against adjacent colors.

3. Form Labels

Every form field should have a clear, programmatically associated label.

<label for="email">Email Address</label>
<input type="email" id="email" name="email">

Placeholder text alone is not a replacement for a proper label.

4. Accessible Navigation

- Use meaningful link text.
- Keep navigation consistent.
- Avoid vague labels such as "Click here".
- Make menus keyboard accessible.

5. Focus States

Interactive elements should have a visible focus indicator so keyboard users can identify their current position.

6. Accessible Buttons

Use actual buttons for actions and provide clear names describing what they do.

9. Webflow Accessibility Checklist

Before publishing a Webflow website, review the following:

- [ ] Use appropriate semantic HTML elements.
- [ ] Maintain a logical heading hierarchy.
- [ ] Add meaningful alt text to informative images.
- [ ] Use empty alt text for decorative images where appropriate.
- [ ] Use links for navigation and buttons for actions.
- [ ] Provide labels for form fields.
- [ ] Ensure interactive elements are keyboard accessible.
- [ ] Maintain visible keyboard focus states.
- [ ] Check text and interface color contrast.
- [ ] Avoid relying only on color to communicate information.
- [ ] Use descriptive link and button text.
- [ ] Test the website at different screen sizes.

10. Practical Exercises

Exercise 1: Build a Semantic Page

Create a simple portfolio page in Webflow using:

- Header
- Navigation
- Main
- Hero Section
- About Section
- Projects Section
- Footer

Ensure that each element uses an appropriate HTML tag.

Exercise 2: Fix Heading Hierarchy

Create a page with:

- One primary H1.
- Multiple H2 section headings.
- H3 headings for relevant subsections.

Check that the hierarchy makes logical sense.

Exercise 3: Improve Image Accessibility

Add three images to your page:

- One informative image with meaningful alt text.
- One decorative image with empty alt text.
- One image that links to another page, with an accessible link purpose.

Exercise 4: Accessibility Testing

Test your website:

1. Navigate using only your keyboard.
2. Check whether focus indicators are visible.
3. Review text contrast.
4. Inspect form labels.
5. Test the page at mobile and desktop sizes.

11. Key Takeaways

- HTML provides the structural foundation of a website.
- Semantic elements communicate the purpose of content.
- Webflow allows visual creation of semantic HTML structures.
- Heading hierarchy improves content organization.
- Links and buttons have different responsibilities.
- Alt text makes meaningful images accessible.
- Accessibility should be considered from the beginning of development, not added at the end.

12. Learning Progress

- [ ] Understand HTML elements and attributes.
- [ ] Identify semantic and non-semantic elements.
- [ ] Build a semantic page in Webflow.
- [ ] Apply a logical heading hierarchy.
- [ ] Configure image alt text.
- [ ] Understand keyboard navigation and focus states.
- [ ] Perform a basic accessibility review.

---

Next Topic: Webflow Publishing, Hosting, and Project Settings
