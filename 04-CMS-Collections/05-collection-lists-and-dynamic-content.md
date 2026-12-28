Collection Lists and Dynamic Content

1. Introduction

Webflow CMS allows you to display multiple CMS items on a webpage using a feature called Collection List.

Instead of manually creating individual cards for every project, article, or service, you can connect a Collection List to a CMS Collection and automatically display its items.

For example, imagine a portfolio website containing 20 projects.

Without a Collection List, you might need to create and maintain 20 individual project cards.

With a Collection List, you can design one reusable card layout and connect it to your Projects Collection.

Webflow then displays the available project items using that layout.

What you will learn

- Understanding Collection Lists.
- Collection List structure.
- Connecting CMS Collections.
- Binding dynamic content.
- Designing reusable CMS cards.
- Configuring filters and sorting.
- Managing item limits.
- Creating responsive Collection Lists.
- Building practical CMS-driven sections.

2. What is a Collection List?

A Collection List is a Webflow element that displays multiple items from a selected CMS Collection.

For example:

Collection: Projects

Items:

- RagOra.
- MiniOra.
- Aarogya AI.
- Bioscrap.
- MorphShield.

A Collection List can display these items as cards, rows, grids, or other layouts.

Basic structure

Collection List Wrapper
│
└── Collection List
    │
    ├── Collection Item
    │   └── Project Card
    │       ├── Project Image
    │       ├── Project Title
    │       ├── Description
    │       └── View Project Link
    │
    ├── Collection Item
    │   └── Project Card
    │
    └── Collection Item
        └── Project Card

The Collection List Wrapper contains the list and its related controls, while each Collection Item represents one record from the connected Collection.

3. Understanding Collection List Components

A Collection List has several important structural elements.

Element| Purpose
Collection List Wrapper| Holds the Collection List and related elements
Collection List| Connects to and displays a CMS Collection
Collection Item| Represents an individual CMS record
Empty State| Displays content when no items match
Pagination| Allows navigation through larger result sets

Understanding this hierarchy helps when designing and styling dynamic content.

4. Creating a Collection List in Webflow

Let's create a project gallery using your Projects Collection.

Step 1: Open the page

1. Open your Webflow project.
2. Enter the Designer.
3. Open the page where you want to display projects.
4. Select the section where the project gallery should appear.

Step 2: Add a Collection List

1. Open the Add panel.
2. Search for Collection List.
3. Drag it into your desired section or container.
4. Select the Collection List element.
5. Open its settings.

Step 3: Connect a Collection

1. Locate the Collection selection setting.
2. Select "Projects".
3. Webflow will connect the list to the selected Collection.

The available CMS items can now be displayed through the Collection List.

Step 4: Design the Collection Item

Inside the Collection Item, create a project card.

Suggested structure:

Project Card
│
├── Project Image
├── Project Information
│   ├── Project Title
│   ├── Short Description
│   └── Category
│
└── View Project Link

You only need to design one Collection Item layout. Webflow repeats it for the matching CMS records.

5. Connecting Dynamic Content

A Collection List becomes useful when its elements are connected to CMS fields.

This process is called dynamic content binding.

Example: Dynamic Project Card

Card element| CMS field
Heading| Name
Image| Project Image
Description| Short Description
Category label| Category
Link destination| Current Project page

Connecting a heading

1. Add a Heading inside the Collection Item.
2. Select the Heading.
3. Open its settings.
4. Select the dynamic content connection.
5. Choose the "Name" field.

Connecting an image

1. Add an Image element.
2. Open its settings.
3. Select the dynamic image source.
4. Choose "Project Image".

Connecting a description

1. Add a Paragraph.
2. Select its dynamic content option.
3. Choose "Short Description".

Connecting a dynamic link

1. Add a Link Block or link element.
2. Open its link settings.
3. Select the current Collection Item's page as the destination.

Now every project card can open its own corresponding dynamic page.

6. Designing a Responsive Collection List

Collection Lists can use Flexbox or CSS Grid for their layout.

Grid layout

A three-column project gallery is a common desktop pattern.

.project-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 24px;
}

For a more flexible layout:

.project-grid {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(min(100%, 280px), 1fr));
    gap: 24px;
}

Flexbox layout

.project-list {
    display: flex;
    flex-wrap: wrap;
    gap: 24px;
}

.project-card {
    flex: 1 1 280px;
    min-width: 0;
}

These examples illustrate CSS layout behaviour. You can configure equivalent layouts visually through Webflow's Style panel.

Suggested responsive layout

Viewport| Layout
Desktop| Three columns
Tablet| Two columns
Mobile| One column

Always test the layout using actual content and different viewport widths.

7. Filtering Collection Lists

Filters allow you to display only the CMS items that match specific conditions.

For example, suppose your Projects Collection contains:

Project| Category| Featured
RagOra| AI/ML| Yes
MiniOra| AI/ML| Yes
Aarogya AI| Healthcare| No
Bioscrap| Web Development| Yes
MorphShield| AI/ML| No

You can configure a Collection List to display only featured projects.

Example: Featured Projects

Filter condition:

Featured Project
is equal to
True

The list will display items matching that condition.

Other filtering examples

- Display projects from a particular category.
- Display only published or otherwise eligible items.
- Display articles by a selected author.
- Display services with a specific type.
- Display items matching a switch field.

Multiple filters

You can combine conditions.

For example:

Category = AI/ML
AND
Featured = True

This displays featured projects belonging to the AI/ML category.

The available filter operators depend on the selected field type.

8. Sorting Collection Lists

Sorting determines the order in which CMS items appear.

Common examples include:

- Newest first.
- Oldest first.
- Alphabetical order.
- Reverse alphabetical order.
- Highest numerical value first.
- Lowest numerical value first.

Example: Latest Projects

Suppose your projects have completion dates:

Project| Completion Date
RagOra| December 2026
MiniOra| November 2026
Aarogya AI| October 2026

Sort by:

Completion Date
Descending

The newest project appears first.

Sorting is particularly useful for blogs, news websites, portfolios, and product listings.

9. Limiting Collection List Items

Sometimes you do not want to display every CMS item on a page.

For example, your homepage may show only the three latest projects.

You can configure a Collection List limit.

Example:

Collection:
Projects

Sort:
Completion Date - Descending

Limit:
3 items

This keeps the homepage focused while allowing visitors to explore additional projects through another page.

A limit controls how many items the list displays. It does not delete or remove the other CMS records.

10. Understanding Empty States

An Empty State appears when a Collection List has no items to display.

This may happen when:

- The Collection contains no eligible items.
- Filters exclude all items.
- Items are not published.
- The selected Collection has no matching records.

Example

Instead of leaving an empty section, display:

No projects available at the moment.

Please check back later.

An informative empty state creates a better user experience.

11. Understanding Pagination

Pagination divides a large Collection List into smaller groups of items.

For example, a blog contains 60 articles.

Displaying all 60 articles on one page may create a long and difficult browsing experience.

Instead:

Page 1: Articles 1-10
Page 2: Articles 11-20
Page 3: Articles 21-30
Page 4: Articles 31-40
Page 5: Articles 41-50
Page 6: Articles 51-60

Visitors can navigate between pages.

Benefits of pagination

- Better content organization.
- Easier navigation.
- More manageable page layouts.
- Improved browsing experience.

Webflow provides pagination functionality for supported Collection List configurations. Check the current CMS and pagination limitations when planning larger projects.

12. Dynamic Links Inside Collection Lists

Dynamic links allow each Collection Item to navigate to its corresponding destination.

For example, every project card can open its own Collection Template Page.

Projects Collection List
│
├── RagOra Card
│   └── /projects/ragora
│
├── MiniOra Card
│   └── /projects/miniora
│
└── Aarogya AI Card
    └── /projects/aarogya-ai

This avoids manually entering separate URLs for every card.

You can also connect links to URL fields such as GitHub URL or Live Demo URL.

13. Understanding Nested Collection Lists

A Nested Collection List displays related CMS items inside another Collection List.

For example, imagine a Projects Collection connected to a Technologies Collection through a Multi-reference field.

Projects Collection
│
└── RagOra
    │
    └── Technologies
        ├── Python
        ├── React
        ├── MongoDB
        └── RAG

A nested list can display the technologies associated with each project.

This is useful for:

- Product features.
- Project technologies.
- Article tags.
- Related categories.
- Course modules.

Nested Collection Lists have CMS-specific limitations, including restrictions on nesting depth and available reference relationships. Review Webflow's current limitations before designing complex nested structures.

14. Common Collection List Mistakes

Mistake| Better approach
Designing every card individually| Design one reusable Collection Item
Forgetting dynamic bindings| Connect each element to its CMS field
Incorrect filtering| Verify field values and filter conditions
Wrong sorting order| Select the correct field and direction
Displaying too many items| Use suitable limits or pagination
Ignoring empty states| Provide a useful fallback message
Using fixed-width cards| Use flexible Grid or Flexbox layouts
Incorrect dynamic links| Link to the current item or correct URL field
Ignoring responsive behaviour| Test every breakpoint

15. Practical Exercise: Build a Dynamic Portfolio Project Gallery

Objective

Create a responsive portfolio section using a Projects Collection List.

Step 1: Prepare the Collection

Use your existing "Projects" Collection.

Recommended fields:

Field| Type
Name| Plain Text
Short Description| Plain Text
Project Image| Image
Category| Option
Featured| Switch
GitHub URL| Link
Live Demo URL| Link

Step 2: Add CMS Items

Add at least five projects:

1. RagOra.
2. MiniOra.
3. Aarogya AI.
4. Bioscrap.
5. MorphShield.

Use genuine project descriptions and suitable images.

Step 3: Create a Project Gallery

On your homepage:

1. Add a Projects Section.
2. Add a Container.
3. Insert a Collection List.
4. Connect it to Projects.
5. Create a project card.
6. Connect its image, title, description, and links dynamically.

Step 4: Configure the Layout

Set:

- Desktop: Three columns.
- Tablet: Two columns.
- Mobile: One column.

Maintain consistent card spacing and image proportions.

Step 5: Configure Filtering

Create a second Collection List that displays only featured projects.

Step 6: Configure Sorting

Sort projects by Completion Date in descending order.

Step 7: Set an Item Limit

Display only three projects on the homepage.

Step 8: Add Dynamic Links

Connect the project card link to the current Collection Item page.

Step 9: Test the Gallery

Verify:

- Correct project information.
- Correct images.
- Correct filtering.
- Correct sorting.
- Correct item limit.
- Functional links.
- Responsive behaviour.

Step 10: Publish

Publish the website and inspect the live project gallery.

16. Knowledge Check

1. What is a Collection List?
2. What is the purpose of a Collection Item?
3. How do you connect a Collection List to a Collection?
4. What is dynamic content binding?
5. Why are filters useful?
6. What is the difference between filtering and sorting?
7. What does an item limit control?
8. What is an Empty State?
9. Why is pagination useful?
10. What is a Nested Collection List?

17. Key Takeaways

- Collection Lists display multiple CMS items dynamically.
- Collection Items provide reusable layouts for individual records.
- Dynamic binding connects page elements to CMS fields.
- Filters control which items appear.
- Sorting controls the order of displayed items.
- Item limits control the number of visible records.
- Empty States improve the experience when no content matches.
- Pagination helps organize larger collections.
- Nested Collection Lists can display related content.
- Responsive layouts make CMS-driven sections usable across devices.

Final objective: Build dynamic, reusable, and responsive content sections using Webflow Collection Lists instead of manually creating individual content cards.
