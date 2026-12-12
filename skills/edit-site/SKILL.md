---
name: edit-site
description: Update a site’s content, design, or settings. Use to understand how a site is structured and how to make edits.
---

For edits to an existing site, keep changes within the user’s requested scope. Follow the site’s layout and language conventions.

Use `get_unpublished_changes` with `siteId`, or `list_unpublished_changes` across the sites that the user may view.

For precise edits inside a long string, especially HTML, CSS, and Markdown, use `patch_string_field` instead of `patch_object`.

## Object schemas

Read the relevant entry in [object-schemas.yaml](references/object-schemas.yaml) before creating or patching an object. Each top-level key names a standalone schema.

These JSON Schemas describe the objects that the get tools return and that `patch_object` and `patch_string_field` edit.

## Site and site settings

Use `get_site` for site metadata and current/pending domain details.

Use `get_site_settings` for site-wide configuration, including the header and footer.

Header and footer have language-specific versions. Style the header/footer with `headerStyle`/`footerStyle` if needed. Header container colors also apply to the mobile menu and opening button. The CTA uses its own style target in both desktop and mobile navigation.

Settings `headStartCode`, `bodyStartCode`, and `bodyEndCode` accept HTML that is rendered in previews and published pages. Use their `publishedOnly` counterparts for analytics snippets and any code that must not run in preview. Published-only code follows shared code at each placement.

A site’s base locale is its default language, saved as `baseLocale` in settings. Each settings `locales` entry has a `locale` and a `slug`, and the `slug` is that language’s URL prefix.

## Pages and posts

Every page has a `kind`, either `Page` or `Post`. Posts require `collection` and `publishedAt` and can have `summary` and `image`. Pages have none of these. To convert one to the other, change `kind` and, in the same patch, add or remove those fields.

Posts automatically display their title and featured image above the body. Do not add an H1 to a post’s body; use H2 or lower. Do not add the featured image to the body.

Pages and posts have a `locale` and full URL `path`. Language versions share a `translationGroup`; omit it when creating a page or post to start a new group.

When a page or post is in the base locale, leave the base locale’s `slug` out of the path. When a path begins with another configured locale’s prefix, the page or post must use that locale.

A post’s `collection` is a name from settings `postCollections`. The post’s path belongs under that collection, for example `/blog/article1` in the base locale and `/es/blog/article1` when the locale’s `slug` is `es`.

Write each post’s `summary` as a 20–30 word teaser for what the article covers and why it is useful. Avoid “This post is useful because…”.

For posts, use one section with one column containing a single Markdown component, with no custom styling, unless the article needs something that Markdown can’t provide.

## Body components

- **Markdown:** Displays formatted text.
- **HTML:** Renders HTML verbatim, with optional Markdown content for the Markdown version of the page. Use only for exceptional cases where existing components cannot meet a requirement. Do not use it as a shortcut, to recreate supported components, or to bypass Wirechunk’s intentional constraints. Without `markdown`, the component is omitted from the Markdown version.
- **Image:** Displays an image with an optional caption.
- **Icon:** Displays a decorative icon. Icons are hidden from screen readers, so keep any information they suggest in nearby text. Find icon names with `search_icons`.
- **Buttons:** Displays one or two calls to action with Primary, Soft, Ghost, or Custom variants. Use it for prominent actions instead of plain Markdown links.
- **Form:** Embeds a form by ID.
- **PostList:** Shows posts in the page’s language and paginates automatically. A page supports one PostList component.
- **ReviewForm:** Invites visitors to leave a Google review when their selected star rating meets the configured minimum.

## Composition

Use the business’s audience, main offerings, visitor action, and existing brand materials to choose a visual direction. Preserve explicit design requests and recognizable branding when rebuilding an existing site; improve composition rather than replacing its identity with generic defaults.

Give the home page a clear visual hierarchy: a concise, specific headline, short supporting copy, a prominent next action, and relevant photography. Balance text with images and use distinct section treatments, such as a brand-colored hero, a light service overview, image-and-text sections, and a contrasting final CTA. Choose treatments that fit the business rather than repeating the same layout on every page. Avoid long uninterrupted stretches of text or identical white sections.

Use native sections, columns, Image, Icon, Buttons, and Form components. Use actual Buttons components for important calls to action, rather than plain Markdown links. Keep the header’s main CTA consistent with the visitor goal and give service pages their own relevant next action. A prominent phone link can complement a quote button. Use icons to support short benefits or service summaries, not to replace photography.

Choose images and copy together. A two-column hero can pair copy and photography, with the form in the next section; alternatively, place copy and an image in one column and the form in the other. Use consistent image dimensions across related service cards. Avoid oversized images that overwhelm the content, tiny logos, awkward crops, and unnecessary empty space.

## Structured data

Each page’s `pageObject` is a native Schema.org JSON-LD object describing the page itself. When omitted, Wirechunk generates a WebPage for pages or BlogPosting for posts, with basic metadata. When provided, Wirechunk fills missing metadata fields from the page and preserves explicit values. Set `@type` to choose a page type.

Each page’s `additionalObjects` is an array of native JSON-LD objects emitted alongside the page object. Write both in the page’s language.

Wirechunk supplies `@context`. Use `@id` for references: `#repairs` identifies an object within the page; `/#identity` identifies the site organization. Use image URLs in JSON-LD and asset references in bodies and settings. A post’s `pageObject.image` controls structured-data images and defaults to its visible post `image` when omitted. In settings, `authors` is a shared list of Person/Organization objects with site-wide `@id` values. A post’s `pageObject.author` identifies its authors, usually through `@id` references to that list or `/#identity`. When omitted, it defaults to the site organization. It controls both the byline and JSON-LD attribution. Only selected authors are emitted, and bylines display names without links. Remove references from posts, including archived posts, before removing an author from settings. In settings, `organization` is one shared native Organization or subtype.

## Forms

An input’s `name` is the key used to store its value in a form entry.

For quote/estimate request forms, require separate first and last name fields, phone, and email. Include a service selector when useful for routing; keep longer qualification questions on a dedicated form rather than burdening the hero. Configure the form’s submission actions to send leads to the established recipient or integration, write useful confirmation text explaining the next step, and include any necessary consent language grounded in the business’s actual requirements.

Options in radio and checkbox groups display their localized `label` by default. Setting `content` for a locale overrides the option’s visible label in that locale. In both cases, `label` supplies the accessible name and the label shown in admin views for form entries.

## Images and branding

Inspect the user’s supplied logo and images, including assets already available on the site. Use the logo in site settings and suitable supplied photographs in prominent, relevant places by default. Use a suitable brand asset for the favicon when available. Preserve logos’ proportions and do not replace supplied branding or useful photos with stock imagery. Identify team members accurately; ask when an image’s intended use or identity is unclear.

Actively find and incorporate relevant free web images to supplement the user’s materials where photography would improve the site. Use the agent’s available web search, browsing, and image-inspection tools. Search for the actual subject, audience, location, and quality level needed, not just the broad industry. For example, an agency targeting affluent homeowners needs polished homes appropriate to that market, not an arbitrary house photo. Choose a coherent set of images for the hero, important offerings, and articles where useful; do not add unrelated images merely to fill space.

Source images from free commercial-use stock libraries, such as Unsplash or Pexels, or verified Creative Commons/public-domain sources, such as Openverse or Wikimedia Commons. Open the original image’s source page and verify the applicable license and any restrictions before importing it. Search results, a direct image URL, or appearance on another business’s website are not evidence of permission. Exclude paid/premium results, watermarked previews, noncommercial licenses, and images whose terms cannot be verified. Prefer CC0/public-domain or CC BY images; use other licenses only when the intended use and any modifications satisfy their terms.

Import selected web images with `import_asset` using the actual image file URL, then reference the returned asset ID in the site. Import appropriate user-owned images from an existing website too. Do not hotlink remote images, invent image URLs, or assume an image is suitable without inspecting it. Confirm imported images load in the preview. If a source fails, try another source. If you cannot find usable images, tell the user.

## Styling

### Wirechunk defaults

- The site uses a system sans-serif font, a 16px body size, and a 1.65 line height. Headings have responsive sizes: H1 grows from 2rem to 3rem and H2 from 1.5rem to 2rem.
- Page sections have 3rem of top and bottom padding. Post sections use 1rem. Horizontal gutters and alignment to a centered 1184px frame are automatic.
- Sections support one to four columns. They stack into one column on small screens and become equal-width columns above 720px. Section gaps are 1.5rem on small screens and 3rem on larger screens. Columns stack components with a 1.5rem gap.
- Images preserve their natural proportions and fit within their container. Header logos use `object-fit: contain` in a 4:1 box.
- Buttons have padding, rounded corners, and bold text.
- Forms have labeled, full-width inputs and spacing between fields.
- Header navigation becomes a mobile menu at smaller widths; the desktop header CTA appears in that menu.
- The page background and text use `--neutral-1` and `--neutral-12`. Buttons use `--primary-9` and `--primary-contrast`.

### Custom CSS

Pages and posts accept `customCss`, a free-form stylesheet rendered at the end of the document head, after built-in styles and head code. Supply CSS without `<style>` tags.

### Classes

Sections, columns, every non-HTML component, individual buttons, and form fields and Markdown items accept an optional space-separated `class` string. Classes are added to the container element without replacing built-in classes.

A radio or checkbox group option’s `class` applies to its outermost element. The inner `.option-content` element contains the displayed label or custom content.

### Colors

Site settings contain `primaryColorPalette`, `secondaryColorPalette`, and `neutralColorPreset`. Each palette has a HEX `base`, 12 ordered `steps`, and a `contrast` color intended for step 9. Step 9 is the main solid-fill color. Use `generate_color_scale` to explore a base without saving and `set_site_color_palette` to generate and save a complete palette. Both return six-digit HEX colors. Saving replaces any edited steps; individual saved values can also be edited with ordinary editing tools.

The palettes expose `--primary-base`, `--primary-1` through `--primary-12`, and `--primary-contrast`, with equivalent secondary variables. Neutrals expose `--neutral-1` through `--neutral-12` and `--neutral-contrast`. Neutral presets are Gray, GreenGray, BlueGray, and GoldGray.

When editing a palette, maintain readable contrast between step 9 and its `contrast` text color in the site palette. Steps 1–2 suit backgrounds, 3–5 component states, 6–8 borders, 9–10 solid fills, and 11–12 text. Step 9 may differ from the exact base for visibility; use the base token when exact branding matters. These conventions do not guarantee arbitrary combinations are accessible. Check text, links, buttons, and form labels against their actual section backgrounds. Preserve explicit user colors and explain known contrast concerns without blocking saving or publishing.

## Visual review

For new pages or changes to layout, styling, or images, briefly inspect the affected area and fix visual problems. Check at these two sizes:

- Desktop: 1440 × 1000 pixels.
- Mobile: 390 × 844 pixels.

Small text, link, or metadata edits generally do not need browser inspection.

## Preview

For the user to review the draft, use `create_site_preview` with `siteId` and `path: "/"`, or another page path to preview that page. Share the returned `url` as a Markdown link. The requested path sets the starting page; the user can browse the entire draft of the site and see all saved edits. Editing the draft does not invalidate the preview link. The link expires 12 hours after it is created.

Form submission is intentionally disabled in the draft preview.
