The Shiro theme and Wikimedia Foundation website have been built to utilize the WordPress Block Editor (also known as Gutenberg).

# User guides
There are numerous resources available to support usage of the WordPress Block Editor, including:
* [Official WordPress.com guide](https://wordpress.com/support/wordpress-editor/)
* [WordPress.com Developer's Block Editor Handbook](https://developer.wordpress.org/block-editor/)
* [CodeinWP's guide](https://www.codeinwp.com/blog/wordpress-gutenberg-guide/)
* [Gutenberg Hub usersite](https://gutenberghub.com)
* [WPBeginner's guide](https://www.wpbeginner.com/beginners-guide/how-to-use-the-new-wordpress-block-editor/)

# Hide blocks on some devices
To show a block only on desktop, or only on phones and tablets, hide it on the other devices. This works on any block, including a Group and everything inside it. It needs WordPress 7.1.

1. Select the block.
2. In the block toolbar, open **Options** (⋮) and choose **Hide**.
3. In the **Hide block** window, tick **Hide on Desktop**, **Hide on Tablet** or **Hide on Mobile**, then select **Apply**. Leave **Omit from published content** unticked, because it hides the block on every device.

For example, to show a QR code only on desktop, hide its Group on mobile and tablet. To show a block only on phones and tablets, hide it on desktop.

The site switches at the theme's breakpoints:

| Device | Screen width |
| --- | --- |
| Mobile | up to 480px |
| Tablet | 481px to 1199px, including tablets in landscape |
| Desktop | 1200px and wider |

In the editor, a hidden block has an eye-off icon in the block toolbar and in List View. Use List View to find a hidden block, and choose **Show** in the same menu to make it visible again.

A hidden block is still in the page source. Don't use this to hide private content.

# Available blocks

Below are the blocks already available within the Shiro theme. To request an additional block, please [contact the team](Contacting-the-team).

## Blocks

Individual blocks available for use as solo or combined design elements.

### Wikimedia
Individual blocks created specifically for use by the Wikimedia Foundation organization websites initiative. Locatable under the "Wikimedia" section of the "Blocks" tab.

#### Accordion
Use the "Accordion" effect to hide/display blocks of text using Headers.

<img width="300" src="https://user-images.githubusercontent.com/674625/216192091-6a31a6e3-2b12-4763-ac54-518ced57e723.png">

#### Banner

Horizontal banner design with header, text, right-justified image (with option to select an image filter color), and button.

Available in these design styles:
* Light
* Gray
* Dark
* Blue - Faded
* Blue - Vibrant
* Red - Faded
* Red - Vibrant
* Yellow - Faded
* Yellow - Vibrant
* Donate

<img width="300" src="https://user-images.githubusercontent.com/674625/216192683-ed58d967-62cd-4641-8aa1-e58162e232f3.png">

#### Blog list

Standard display of list of entries to News/Blog section of website without any column or related formatting that appears in the "Blog list" pattern.

<img width="300" src="https://user-images.githubusercontent.com/674625/216192825-4b0d421d-6170-4071-beec-f532ab0153b0.png">

#### Card

Vertical banner displaying image and text with hover card design and more information link.

<img width="300" src="https://user-images.githubusercontent.com/674625/216192993-b71d6738-0319-4a3e-aa3f-40e504e42cdb.png">

#### Collapsible text

Hide/display blocks of text using "Read more" / "Read less" customizable links.

<img width="300" src="https://user-images.githubusercontent.com/674625/216192423-18148c43-0102-4c75-9eb7-d38291708111.png">

#### Contact

Block with setup for displaying basic contact information.

<img width="300" src="https://user-images.githubusercontent.com/674625/216193208-0c61b626-7552-4762-a93f-255801ec978a.png">

#### Double heading
Header with rotating secondary heading that can rotate matching translations (which must be entered for each usage).

<img src="https://user-images.githubusercontent.com/674625/216193243-802864d3-c627-4c23-86da-898e6f5f164d.png">

#### External link
External header link with description text.

<img src="https://user-images.githubusercontent.com/674625/216193356-ba0e1a4b-57bb-4af9-9fb1-d7ce185eb8a4.png">

#### Home hero
Large horizontally scrolling and clickable header image used on homepage. Use of clickable link and scrolling animation are optional and can be disabled.

Images should be 14112x1512 pixels in dimension and total file size should be under 1MB. Site supports SVG for easier use of vector images.

Heading color can be set to other colors in the Wikimedia Foundation Design Guide color palette.

<img width="300" src="https://user-images.githubusercontent.com/674625/216193769-c918b452-c8c7-47cc-9551-2ef2cb2eb76f.png">

#### Inline Languages
Inline/in-page horizontal display of links to that page in other available languages.

<img width="300" src="https://user-images.githubusercontent.com/674625/216193976-0c704144-3fa4-4d75-814b-ee331be19dcb.png">

#### Landing page hero
Header with page title, teaser description, introduction text, and image for use on landing pages.

Available in these design styles:
* Light
* Gray
* Dark
* Blue - Faded
* Blue - Vibrant
* Red - Faded
* Red - Vibrant
* Yellow - Faded
* Yellow - Vibrant
* Donate

<img width="300" src="https://user-images.githubusercontent.com/674625/216194032-a640d226-e784-4e0a-a169-e913c26e15b4.png">

#### Linked Table of Contents Columns
Left column based table of contents with customizable links.

<img width="300" src="https://user-images.githubusercontent.com/674625/216194256-e990809b-6e66-458b-ac31-21a8b4dcb8ad.png">

#### Mailchimp subscription form
Subscription form compatible with Wikimedia Foundation's Mailchimp account.

<img width="300" src="https://user-images.githubusercontent.com/674625/216460858-9d3a154b-3a47-496a-be83-566b703a3df2.png">

#### Profile List
Display of 3 profiles selected randomly from list of profiles selected for use by that block instance.

<img width="300" src="https://user-images.githubusercontent.com/674625/216461027-971034d8-7f2c-423c-bff9-f3057848746b.png">

#### Profile
Display of 1 profile selected for use by that block instance.

<img src="https://user-images.githubusercontent.com/674625/216195112-ef9c6942-f513-4f8c-9129-b3bdb1f8d7e4.png">

#### Report landing hero
Header with page title, kicker, and image for use on report landing pages. Is formatted to use left column table of contents block.

Available in these design styles:
* Light
* Gray
* Dark
* Blue - Faded
* Blue - Vibrant
* Red - Faded
* Red - Vibrant
* Yellow - Faded
* Yellow - Vibrant
* Donate

<img width="300" src="https://user-images.githubusercontent.com/674625/216461095-c9d2c68f-910e-4327-ad2e-c82965cc34b0.png">

#### Share article
Twitter and Facebook share icons. Can disable either service. Link setup based on page block is placed within.

![Screenshot 2023-02-02 at 2 13 35 PM](https://user-images.githubusercontent.com/674625/216461236-a9a834f9-2c57-4041-94bf-3d1f44dd554b.png">

#### Spotlight
Horizontal banner design with header, text, left-justified image (with option to select an image filter color), and button.

Available in these design styles:
* Light
* Gray
* Dark
* Blue - Faded
* Blue - Vibrant
* Red - Faded
* Red - Vibrant
* Yellow - Faded
* Yellow - Vibrant
* Donate

<img width="300" src="https://user-images.githubusercontent.com/674625/216195603-9198c829-fb3c-4b37-945a-903278c193d0.png">

#### Stairs
Columns (2) and rows with overlayed banners with image, text, and link.

<img width="300" src="https://user-images.githubusercontent.com/674625/216195774-387fcc04-f784-4933-b286-fdda5eb121c8.png">

#### Table of Contents Columns
Left column based table of contents with links automatically generated from page's headers.
<img width="300" src="https://user-images.githubusercontent.com/674625/216461332-dd651618-e863-4c02-8a32-caa19d3e2078.png">

#### Tweet this
Link with Twitter icon that can be setup to Tweet text setup within block's configuration tab.

<img src="https://user-images.githubusercontent.com/674625/216196069-55b67644-01fd-4695-9855-6f0ca7ce36e4.png">

#### Unseen Artist
Block designed to display art, artist bio, links to artist social media profiles and interview with artist.

<img width="300" src="https://user-images.githubusercontent.com/674625/216196277-7fcb3fd0-2737-4a42-b281-3ff4f2315eb1.png">

#### Unseen Facts Section
Alternative method of displaying facts and page header. Designed for use in artist-based campaigns.

<img width="300" src="https://user-images.githubusercontent.com/674625/216196403-07d12029-9aaf-4fde-9235-9c7bb156e95a.png">

#### Unseen Footer CTA
Horizontal banner with header and text against a Blue - Faded design.

<img width="300" src="https://user-images.githubusercontent.com/674625/216196446-f576d101-a9a1-4d95-b08e-aa479972a828.png">

#### Unseen Text Intro
Horizontal banner with center-justified header and text against no background.

<img width="300" src="https://user-images.githubusercontent.com/674625/216196565-899abe1e-eecb-49a2-bca9-b1deb9ba9bc0.png">

#### Responsive Visualization Container
Found under the "Widgets" section and used to support responsive display of Vega Lite graphs. See the [Vega Lite documentation site](https://vega.github.io/vega-lite/) for more specifics on coding this block.

<img src="https://user-images.githubusercontent.com/674625/216191894-a8189b66-8f98-456a-85bb-99dec98289d9.png">

#### Data Visualization
Found under the "Widgets" section and used to support standard display of Vega Lite graphs. See the [Vega Lite documentation site](https://vega.github.io/vega-lite/) for more specifics on coding this block.

<img src="https://user-images.githubusercontent.com/674625/216191932-0774b557-3a1a-4588-8f7a-86f34d12577d.png">

### Standard blocks

While standard blocks can be disabled (and will be if not compatible or configured yet to work with Shiro's design), most have been left enabled including:

#### Text blocks
Locatable under the "Text" section of the "Blocks" tab.

* [Paragraph](https://wordpress.com/support/wordpress-editor/blocks/paragraph-block/)
* [Heading](https://wordpress.com/support/wordpress-editor/blocks/heading-block/)
* [List](https://wordpress.com/support/wordpress-editor/blocks/list-block/)
* [Quote](https://wordpress.com/support/wordpress-editor/blocks/quote-block/)
* [Classic](https://wordpress.com/support/wordpress-editor/blocks/classic-block/)
* [Table](https://wordpress.com/support/wordpress-editor/blocks/table-block/)

#### Media blocks
Should be utilized for media files rather than embed blocks. Locatable under the "Media" section of the "Blocks" tab.

* [Image](https://wordpress.com/support/wordpress-editor/blocks/image-block/)
* [Audio](https://wordpress.com/support/wordpress-editor/blocks/audio-block/)
* [File](https://wordpress.com/support/wordpress-editor/blocks/file-block/)
* [Video](https://wordpress.com/support/wordpress-editor/blocks/video-block/)

#### Design blocks
Locatable under the "Design" section of the "Blocks" tab.

* [Buttons](https://wordpress.com/support/wordpress-editor/blocks/buttons-block/)
* [Columns](https://wordpress.com/support/wordpress-editor/blocks/columns-block/)
* [Groups](https://wordpress.com/support/wordpress-editor/blocks/group-block/)
* [Row](https://wordpress.com/support/wordpress-editor/blocks/row-block/)
* [Stack](https://wordpress.com/support/wordpress-editor/blocks/row-block/)
* [Separator](https://wordpress.com/support/wordpress-editor/blocks/separator-block/)
* [Spacer](https://wordpress.com/support/wordpress-editor/blocks/spacer-block/)

## Reusable blocks

Blocks generally made using multiple individual blocks and available for use across the site. Note that when you change a Reusable block and save as that Reusable block, it will update everywhere that block is in use.

#### Home page - stats
Duplicate of "Tweet this columns" pattern which could be used to display same set of "Tweet this" blocks with same content in multiple places.

<img width="300" src="https://user-images.githubusercontent.com/674625/216191174-431dcda6-1e5b-4502-b3d4-ec52a711cd0f.png">

#### Homepage notice
Information box designed to display urgent/important information on top of homepage.

<img width="300" src="https://user-images.githubusercontent.com/674625/216191239-382f8e4c-c43b-474c-866b-9eb2c1c9f5bd.png">

#### Communication Module
Blocks used for Communications/Connect area of each page - setup to update across all pages where this reusable block is displayed.

<img width="300" src="https://user-images.githubusercontent.com/674625/216191389-0c617b62-553b-42f7-8184-ad060742ff45.png">

#### Support Module
Blocks used for Support/Donate area of each page - setup to update across all pages where this reusable block is displayed.

<img width="300" src="https://user-images.githubusercontent.com/674625/216191572-ddab133e-1a1e-45be-8643-ac383608c233.png">

## Patterns

Groups of individual blocks and reusable blocks intended to help ease usage of commonly used designs or design elements.

### Wikimedia

Locatable when selecting "Wikimedia" from dropdown menu under "Patterns" tab.

#### Numbered fact columns
Columns with multiple (4) number based headers to displays multiple facts in a responsive row with text setup.

<img width="300" src="https://user-images.githubusercontent.com/674625/216188198-13b0be2a-2006-4ea2-925c-b235f7a465ae.png">

#### Tweet this columns
Columns with multiple (3) "Tweet this" blocks setup.

<img width="300" src="https://user-images.githubusercontent.com/674625/216188560-de7eff6e-15a6-4962-86ce-bbeab07b9aa1.png">

#### External link columns
Columns setup with "External link" blocks for use in footer of pages.

<img width="300" src="https://user-images.githubusercontent.com/674625/216188681-689f05a9-5a9d-4035-a3e1-a41f8543e763.png">

#### Cards
Columns setup with multiple (3) "Card" blocks displaying image and text with hover card design and more information link.

<img width="300" src="https://user-images.githubusercontent.com/674625/216188969-e9a3247f-3381-42a7-ae9c-e60125bed1f5.png">

#### Blog list section
"Blog list" block formatted with a table design to match existing page designs.

<img width="300" src="https://user-images.githubusercontent.com/674625/216189273-5f767a0c-cf89-4342-9a22-d8d4e42a9fc5.png">

#### Communication module
Duplicate of "Communication Module" reusable block which is not connected to the standard reusable block setup - meaning changes to it do not impact other uses of this design element.

<img width="300" src="https://user-images.githubusercontent.com/674625/216189700-18586547-52b2-4939-b5c0-01403fa1c1b8.png">

### Wikimedia templates

Locatable when selecting "Wikimedia templates " from dropdown menu under "Patterns" tab.

#### Default Template

Template for foot section of a standard page.

<img width="300" src="https://user-images.githubusercontent.com/674625/216174646-b0191578-8820-4140-8f8a-064dd1dfbefc.png">

#### Landing page template

Template for default landing page design.

<img width="300" src="https://user-images.githubusercontent.com/674625/216187355-cba4b1a2-4417-4322-a6e4-6a13972cffb4.png">

#### List page template

Template for setting up a page with automated left column navigation and standard footer section.

<img width="300" src="https://user-images.githubusercontent.com/674625/216187116-83aa56d0-3abc-497d-ab82-c4383de61ada.png">

#### Report landing page template

Template for report specific landing page with left column navigation and hero image header.

<img width="300" src="https://user-images.githubusercontent.com/674625/216186908-db2a6c7f-6ee1-49c4-98f4-6287ac3ad53e.png">

#### Report section page template

Template for setting up a page with automated left column navigation - generally for use on report pages.

<img width="300" src="https://user-images.githubusercontent.com/674625/216186720-52fe281b-0496-4251-b0b4-3bb3fac0c3ae.png">