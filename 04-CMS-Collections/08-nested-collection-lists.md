Webflow CMS Nested Collection Lists

1. Introduction

In Webflow CMS, a Collection List displays items from a selected CMS Collection.

But what if you want to display related CMS content inside another Collection List?

For example:

- Display projects along with their technologies.
- Display blog posts along with their tags.
- Display authors along with their published articles.
- Display products along with their related categories.

This is where Nested Collection Lists become useful.

A nested Collection List is a Collection List placed inside another Collection List or within a CMS context where related content can be displayed.

It allows you to present connected CMS information in a structured way.

2. Understanding Nested Collection Lists

Let's understand this with a simple example.

Suppose you have two Collections:

Projects Collection

Project
Portfolio Website
AI Assistant
E-commerce Store

Technologies Collection

Technology
HTML
CSS
JavaScript
Python
MongoDB

Each project is connected to multiple technologies through a Multi-reference field.

Now imagine displaying the following:

Portfolio Website
├── HTML
├── CSS
└── JavaScript

AI Assistant
├── Python
└── MongoDB

E-commerce Store
├── HTML
├── CSS
└── JavaScript

Instead of manually entering technology names into every project, you can use a nested Collection List to display the related technology items dynamically.

3. How Nested Collection Lists Work

A nested Collection List operates within the context of its parent content.

The outer Collection List displays the main CMS items.

The inner Collection List displays related CMS items associated with each parent item.

Structure

Outer Collection List
│
├── Project 1
│   └── Inner Collection List
│       ├── HTML
│       ├── CSS
│       └── JavaScript
│
├── Project 2
│   └── Inner Collection List
│       ├── Python
│       └── MongoDB
│
└── Project 3
    └── Inner Collection List
        ├── HTML
        └── CSS

Important: The inner list must be configured to display the appropriate related Collection content. Simply placing one Collection List inside another does not automatically establish a relationship.

4. Understanding the Required CMS Structure

Before creating nested Collection Lists, plan your CMS relationships.

For this example, we need two Collections.

Projects Collection

Field| Type
Project Name| Plain Text
Description| Rich Text
Cover Image| Image
Technologies| Multi-reference

The Technologies field references the Technologies Collection.

Technologies Collection

Field| Type
Name| Plain Text
Icon| Image
Category| Option

Relationship diagram

Projects Collection
       │
       │ Multi-reference
       ▼
Technologies Collection

<!-- Each project can reference multiple technology items. -->

This relationship allows each project to display its own set of technologies.

5. Creating a Nested Collection List

Let's build a project directory with technology tags.

Step 1: Prepare your Collections

Create the following Collections:

1. Projects
2. Technologies

Add the required fields to both Collections.

Step 2: Create the relationship

Open the Projects Collection settings.

Add a Multi-reference field named "Technologies".

Select the Technologies Collection as the target.

Save the field.

Step 3: Connect the CMS items

Create a few technology items.

For example:

- HTML
- CSS
- JavaScript
- Python
- MongoDB

Now open your project items and select their respective technologies.

Example:

Project: Portfolio Website

Technologies:
- HTML
- CSS
- JavaScript

Step 4: Add the outer Collection List

1. Open your project directory page in Webflow Designer.
2. Open the Add panel.
3. Add a Collection List.
4. Connect it to the Projects Collection.
5. Design a project card inside the Collection Item.

Add elements such as:

- Project image.
- Project name.
- Project description.

Step 5: Add the inner Collection List

Inside the appropriate parent Collection Item, add another Collection List.

Configure the inner list to display the technologies associated with the current project using the available related-content source.

The exact configuration depends on the current Designer context and available nested Collection List options.

Step 6: Bind the technology fields

Inside the inner Collection Item:

1. Add a Text Block.
2. Connect it to the Technology Name field.
3. Optionally add an Image element.
4. Connect it to the Technology Icon field.

Step 7: Style the technology tags

Use a Flexbox layout with wrapping enabled.

Suggested design:

[HTML] [CSS] [JavaScript]

Apply:

- Padding.
- Background color.
- Border radius.
- Appropriate text size.
- Gap between tags.

6. Displaying Nested Content on Collection Template Pages

Nested Collection Lists are also useful on individual CMS Template pages.

For example, a Project Template page can display:

Project Details
│
├── Project Name
├── Project Description
├── Cover Image
│
└── Technologies Used
    ├── HTML
    ├── CSS
    └── JavaScript

Practical implementation

1. Open the Projects Collection Template page.
2. Add a section named Technologies Used.
3. Add a Collection List.
4. Configure it to show the current project's related technology items.
5. Bind the technology name and icon fields.
6. Style the resulting list.

This creates a dynamic project detail page.

Every project template page can display its own associated technologies.

7. Displaying Related Blog Content

Let's explore another practical example.

Suppose you have:

Blog Posts Collection

Field| Type
Title| Plain Text
Content| Rich Text
Author| Reference
Tags| Multi-reference

Authors Collection

Field| Type
Name| Plain Text
Profile Image| Image

Tags Collection

Field| Type
Tag Name| Plain Text

You can display a blog post with its related tags.

Example:

Blog Post: Introduction to Web Development

Author: Shyam

Tags:
[Web Development] [Programming] [Learning]

The author can be displayed using its Reference relationship, while multiple tags can be displayed through the Multi-reference relationship.

8. Nested Collection Lists vs Regular Collection Lists

Feature| Regular Collection List| Nested Collection List
Main purpose| Display CMS items| Display related CMS items within another CMS context
Content source| Selected Collection| Related content source
Relationship required| Not always| Usually
Example| All projects| Technologies inside each project
Content structure| One list| Parent and inner list

A regular Collection List can display a Collection independently.

A nested Collection List provides a way to display related content within the context of another CMS item.

9. Understanding Nested Collection List Limitations

Nested Collection Lists are powerful, but they have practical constraints.

1. Nesting restrictions

Webflow limits how deeply Collection Lists can be nested.

Do not design an architecture that depends on unlimited nesting.

2. Relationship requirements

The inner list must have an appropriate relationship to the parent CMS item.

Without a valid relationship or supported content source, it may display unrelated content or fail to provide the expected dynamic result.

3. Performance considerations

Large numbers of nested items can make pages more complex.

Avoid displaying unnecessary content.

4. CMS plan limits

Collection item limits and CMS functionality depend on the current Webflow plan.

Check the latest plan information before building a large content architecture.

5. Dynamic content context

The available dynamic fields depend on the Collection List and CMS context.

Always verify that the selected source points to the intended related items.

10. Common Mistakes

Mistake 1: Adding an unrelated Collection List

An inner Collection List may display every item from a Collection instead of only the related items.

Solution: Configure the appropriate relationship-based content source or filter.

Mistake 2: Forgetting the Multi-reference relationship

A nested list cannot automatically determine which technologies belong to a project without a suitable relationship.

Solution: Create and populate the Multi-reference field first.

Mistake 3: Placing elements outside the parent Collection Item

The inner Collection List must be positioned within the correct CMS context.

Solution: Check the element hierarchy in the Navigator.

Mistake 4: Overcomplicating the structure

Too many nested lists can make content difficult to manage.

Solution: Keep your CMS relationships simple and meaningful.

Mistake 5: Ignoring empty relationships

Some projects may not have any associated technologies.

Solution: Design a suitable empty or optional content state where appropriate.

11. Practical Exercise: Build a Dynamic Project Directory

Now create a project directory using nested CMS content.

Task 1: Create Collections

Create:

- Projects
- Technologies

Task 2: Add fields

Projects:

- Project Name
- Description
- Cover Image
- Technologies (Multi-reference)

Technologies:

- Name
- Icon
- Category

Task 3: Add sample data

Create at least five technologies and three projects.

Assign different technologies to each project.

Task 4: Build the outer Collection List

Display all projects as cards.

Each card should contain:

- Project image.
- Project name.
- Short description.

Task 5: Build the nested Collection List

Inside each project card, display the technologies associated with that project.

Use technology names and icons.

Task 6: Style the design

Create a clean project card layout.

Suggested structure:

┌─────────────────────────────┐
│        Project Image        │
│                             │
│  Portfolio Website          │
│  Personal portfolio project │
│                             │
│  [HTML] [CSS] [JavaScript]  │
└─────────────────────────────┘

Task 7: Test your implementation

Verify:

- Each project displays the correct technologies.
- Different projects show different related content.
- Technology names are dynamically connected.
- Projects without technologies do not create awkward layouts.
- The design remains responsive.

12. Knowledge Check

1. What is a Nested Collection List?
2. What is the purpose of an outer Collection List?
3. What does an inner Collection List display?
4. Why is a Multi-reference field useful in nested CMS layouts?
5. Can a nested Collection List display unrelated CMS content automatically?
6. Why should you avoid excessive nesting?
7. Where can you inspect the hierarchy of nested Collection Lists?

13. Best Practices

- Plan CMS relationships before creating nested lists.
- Use meaningful Collection and field names.
- Keep nesting within Webflow's supported limits.
- Display only the related content users need.
- Use reusable styling for nested content.
- Test empty and populated relationships.
- Keep the design responsive.
- Verify dynamic content on the published website.

14. Key Takeaways

Concept| Meaning
Nested Collection List| Collection List within another CMS context
Outer Collection List| Displays the primary CMS items
Inner Collection List| Displays related CMS items
Multi-reference| Connects one item to multiple items
CMS Relationship| Establishes the connection between Collections
Dynamic Content| Displays information from CMS fields

Final understanding:

Nested Collection Lists help transform separate CMS Collections into connected content experiences.

Instead of displaying isolated records, you can present meaningful relationships directly within your website layout.

---

Next Topic: CMS SEO and Content Management.
