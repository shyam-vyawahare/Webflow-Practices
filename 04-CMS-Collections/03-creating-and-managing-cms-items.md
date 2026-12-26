Creating and Managing CMS Items

1. Introduction

After creating a CMS Collection and defining its fields, the next step is adding content to it.

In Webflow, individual content records inside a Collection are called CMS Items.

For example, a Projects Collection might contain:

- RagOra - RAG Knowledge Studio.
- MiniOra - Lightweight RAG Assistant.
- Aarogya AI - Healthcare Chatbot.
- Bioscrap - Waste Management Platform.

Each project is stored as an individual CMS Item.

You can create, edit, duplicate, organize, publish, archive, and delete these items through Webflow's CMS interface.

2. Understanding the CMS Item Structure

Every CMS Item follows the field structure defined by its parent Collection.

Consider this example:

Collection: Projects

CMS Item: RagOra

Field| Value
Name| RagOra
Slug| ragora
Short Description| RAG Knowledge Studio
Project Image| RagOra thumbnail
GitHub URL| Repository link
Live Demo URL| Project website
Featured Project| Enabled
Completion Date| 2026

The Collection defines what information can be stored, while the item contains the actual values.

Projects Collection
│
├── RagOra
│   ├── Name: RagOra
│   ├── Description: RAG Knowledge Studio
│   └── Featured: Yes
│
├── MiniOra
│   ├── Name: MiniOra
│   ├── Description: Lightweight RAG Assistant
│   └── Featured: Yes
│
└── Aarogya AI
    ├── Name: Aarogya AI
    ├── Description: Healthcare Chatbot
    └── Featured: No

3. Creating a CMS Item

Follow these steps to create your first CMS Item.

1. Open your Webflow project.
2. Enter the Designer.
3. Open the CMS panel.
4. Select the Collection you want to manage.
5. Choose the option to add a new item.
6. Enter the content into the available fields.
7. Review the item information.
8. Save the item as a draft or publish it, depending on your requirements.

The exact interface labels may change with Webflow updates.

Example: Creating a Project Item

Collection: "Projects"

Create an item with the following information:

Name: RagOra

Slug: ragora

Short Description:
An AI-powered knowledge assistant built
using Retrieval-Augmented Generation.

Project Image:
Upload a suitable project thumbnail.

GitHub URL:
https://github.com/your-username/your-repository

Live Demo URL:
https://your-project-domain.com

Featured Project:
Enabled

Completion Date:
2026

Use your actual repository and deployment URLs when creating the item.

4. Understanding Draft and Published Items

Webflow allows you to manage content before making it publicly available.

Draft

A draft is content that is saved but not published as a live CMS item.

Useful when:

- Content is incomplete.
- Images need replacement.
- Descriptions require editing.
- The item needs approval.
- You are preparing content for future publication.

Published

A published item is made available through the published website, subject to the page's configuration and visibility.

Useful when:

- Content is complete.
- The item is ready for visitors.
- The associated template and dynamic content have been tested.

Draft vs Published

Feature| Draft| Published
Saved in CMS| Yes| Yes
Publicly available| No| Yes, subject to publishing and visibility
Editable| Yes| Yes
Can be reviewed before publication| Yes| Yes
Suitable for unfinished content| Yes| No

Important: Saving an item and publishing a website are separate actions. Changes to CMS content may also require publishing the site for the live website to reflect them.

5. Editing CMS Items

CMS content can be updated whenever information changes.

For example, suppose your RagOra project originally had a basic description, but you later added document summarization and quiz generation.

You can update its description without rebuilding the entire project page.

Editing workflow

1. Open the CMS panel.
2. Select the relevant Collection.
3. Find the item you want to edit.
4. Open the item.
5. Modify the required fields.
6. Review the changes.
7. Save or publish the item.
8. Publish the website when required.

Example

Original description:

An AI-powered knowledge assistant.

Updated description:

An AI-powered knowledge assistant that
uses Retrieval-Augmented Generation to
answer questions from uploaded documents,
generate summaries, and create quizzes.

Only the content needs to change. The reusable template can remain the same.

6. Managing CMS Images

Images are important because they improve the presentation of CMS-driven content.

Examples include:

- Blog cover images.
- Project thumbnails.
- Profile photographs.
- Product images.
- Service illustrations.

Image management practices

1. Use suitable image dimensions.
2. Choose an appropriate file format.
3. Compress large images.
4. Maintain consistent aspect ratios.
5. Use descriptive alternative text.
6. Replace outdated images when necessary.

Example: Project Thumbnail

Project: RagOra

Image:
ragora-project-thumbnail.webp

Suggested aspect ratio:
16:9

Purpose:
Display the project preview
inside a portfolio card.

The actual image dimensions should depend on the design and display requirements.

Remember that the CMS image field stores the image asset, while its presentation is controlled by the Designer.

7. Understanding CMS Item Slugs

Every CMS item can have a slug that identifies its dynamic page URL.

Example:

Project Name:
RagOra - RAG Knowledge Studio

Slug:
ragora-rag-knowledge-studio

Dynamic URL:
/projects/ragora-rag-knowledge-studio

Good slug practices

- Use lowercase letters.
- Separate words with hyphens.
- Avoid unnecessary symbols.
- Keep the slug readable.
- Use a meaningful identifier.
- Avoid changing published URLs unnecessarily.

If you change an existing published slug, consider the impact on old links and configure appropriate redirects where supported.

8. Duplicating CMS Items

Duplicating an item is useful when you need to create similar content.

For example, if you have several projects with identical field structures, you can duplicate an existing item and replace its information.

Example

Existing item:

Project: RagOra
Category: Artificial Intelligence
Featured: Yes

Duplicated item:

Project: MiniOra
Category: Artificial Intelligence
Featured: Yes

Duplication workflow

1. Open the relevant Collection.
2. Find the item.
3. Open its available item actions.
4. Select Duplicate, if available.
5. Update the copied fields.
6. Check the slug.
7. Save or publish the new item.

Always review the duplicated content carefully. Otherwise, the new item may retain the previous item's descriptions, images, or links.

9. Organizing and Finding CMS Items

As a Collection grows, finding specific items becomes important.

Webflow provides CMS management features that can help organize and locate content.

Depending on the available interface, you may be able to:

- Search items by name.
- Sort items.
- Filter records.
- Manage publication status.
- Edit items individually.
- Perform supported bulk actions.

Example: Project organization

Project| Category| Featured
RagOra| AI/ML| Yes
MiniOra| AI/ML| Yes
Aarogya AI| Healthcare| No
Bioscrap| Web Development| Yes

A structured naming and categorization approach makes larger Collections easier to manage.

10. Archiving and Deleting CMS Items

Sometimes content should no longer appear on a website.

There is an important difference between archiving and deleting.

Archiving

Archiving is useful when content should be removed from active use without permanently deleting the record.

For example:

- An outdated project.
- An old blog article.
- A discontinued service.

Availability and behaviour depend on Webflow's current CMS workflow.

Deleting

Deleting removes an item from its Collection.

Before deleting an item:

- Check whether other content references it.
- Check whether its dynamic URL is linked elsewhere.
- Consider whether redirects are needed.
- Keep a backup of important content when appropriate.

Never delete CMS content simply to hide it temporarily if archiving or another visibility control is more suitable.

11. CMS Item Management Best Practices

Maintain content consistency

Use a consistent writing style, naming convention, and image presentation.

Review content before publishing

Check:

- Spelling and grammar.
- Images and alternative text.
- External links.
- Dates.
- Slugs.
- Required fields.

Avoid duplicate content

Before creating a new item, search the Collection to check whether a similar record already exists.

Use meaningful field values

Avoid incomplete or unclear content such as:

Description: Project

Category: Other

Title: New Item

Keep content updated

Review outdated links, descriptions, images, and publication information periodically.

12. Practical Exercise: Manage a Portfolio Projects Collection

Objective

Create and manage multiple project items inside a Webflow Projects Collection.

Step 1: Create the Collection

Collection name:

"Projects"

Required fields:

Field| Type
Name| Plain Text
Slug| Slug
Description| Plain Text
Project Image| Image
GitHub URL| Link
Live Demo URL| Link
Featured| Switch
Completion Date| Date/Time

Step 2: Add Project Items

Create these sample items:

Item 1: RagOra

- Category: AI/ML.
- Description: RAG Knowledge Studio.
- Featured: Yes.

Item 2: MiniOra

- Category: AI/ML.
- Description: Lightweight RAG Assistant.
- Featured: Yes.

Item 3: Aarogya AI

- Category: Healthcare.
- Description: AI-powered healthcare chatbot.
- Featured: No.

Item 4: Bioscrap

- Category: Web Development.
- Description: Waste Management Platform.
- Featured: Yes.

Use suitable images and actual project links wherever available.

Step 3: Edit an Item

1. Open RagOra.
2. Update its description.
3. Replace its project image.
4. Save the changes.
5. Review the updated item.

Step 4: Duplicate an Item

1. Duplicate the MiniOra item if the option is available.
2. Change its name to a new sample project.
3. Update its slug.
4. Replace its description and image.
5. Verify all external links.

Step 5: Manage Publication

- Keep one incomplete item as a draft.
- Publish the completed items.
- Review the published content.

Step 6: Review Your Collection

Confirm that:

- Every item has a meaningful name.
- Slugs are unique.
- Images are appropriate.
- Descriptions are complete.
- Links are correct.
- Publication status is intentional.

13. Knowledge Check

1. What is a CMS Item?
2. How is a CMS Item related to a Collection?
3. What is the difference between Draft and Published?
4. Why should you review an item after duplicating it?
5. What is the purpose of a Slug?
6. Why is image optimization important?
7. What should you check before deleting an item?
8. Why should content be reviewed before publishing?

14. Key Takeaways

- CMS Items store individual content records.
- Every item follows its Collection's field structure.
- Drafts help prepare content before publication.
- Published items can appear on dynamic website pages.
- Items can be edited and organized as content evolves.
- Duplication can speed up repetitive content entry.
- Archiving and deleting serve different purposes.
- Consistent content management improves website quality.

Final objective: Become comfortable creating, editing, organizing, and managing CMS Items before learning how to display them dynamically through Collection Lists.
