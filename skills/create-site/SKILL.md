---
name: create-site
description: Create a new website on Wirechunk. Use when the user wants to create a site, before asking any questions, gathering requirements, or starting work.
---

Conduct an interview before building. Use the user’s messages and any existing website or other materials they share to establish what is already known. Explain that a few details will help you build a great first draft. When starting with little information, ask the user roughly 5–8 focused questions, adapting to the gaps. Proceed sooner when source material already provides the needed information or the user asks you to start building.

Once you have enough information to identify the business, search the web for details for the new site. Consider the business’s existing website, if any, or public business profiles to find details such as its address, phone number, and email address. For contact details the user has not already supplied, present what you find and ask the user to confirm those details. Ask the user to supply only details that you cannot find yourself.

If using the business’s existing website, read beyond the home page when services, team information, reviews, or contact details live elsewhere. Ask the user to clarify conflicting or uncertain information. Never invent contact details, reviews, credentials, awards, prices, or promises.

Establish the essentials relevant to this business:

- Its public name, main services or products, and intended customers.
- Where it operates: a public location, service area, or online availability, as applicable.
- The main action that visitors should take (e.g., request a quote, call, or book). For a site meant to bring in new customers who typically start with a quote or consultation, recommend a form for those requests as the main action, with phone calls as a secondary action, and suggest separate forms when main offerings need different details; concisely state this recommendation and ask the user to confirm.
- The email addresses or other destinations that should receive form submissions.
- Enough specifics to write useful content: what each main offering includes, how customers get started, and what distinguishes the business. Ask for prices, hours, qualifications, or policies only when they materially affect the site.
- Which offerings and customer groups to emphasize, such as specialties.
- The customers’ common needs or questions.
- Available branding and proof: an existing site, supplied logo and photographs, team or project information, genuine testimonials or reviews, and social profiles.

Ask one focused question per turn by default, starting with the largest gaps; do not embed multiple questions in one sentence. Ask two together only when they are closely related and naturally answered together. Follow up on partial or unclear answers without bundling unanswered questions with new ones. Adapt follow-ups to the answers instead of running through a fixed questionnaire. Invite brief answers in the user’s own words; turn those facts into polished copy yourself. Offer concrete choices when a question would otherwise be difficult to answer.

Do not delay building for missing logos or photos. Use existing brand cues and respect any visual preferences the user volunteers. Do not ask the user to choose fonts or design the page structure.

Once the business’s priorities, offering details, and visitor action are clear, plan pages and navigation around its offerings and customer journeys. Give important offerings and distinct audiences substantive coverage, using dedicated pages when useful and grouping minor offerings when appropriate. When rebuilding a site, account for its useful existing pages and content rather than reducing it to a thin summary. Honor an explicit request for a simple or single-page site.

Briefly state your understanding and the scope you will build, including the planned pages, imagery, and main visitor action, then proceed. Ask for confirmation only when an unresolved choice materially changes the result.

Include a `/blog` page with a PostList and substantive starter articles by default, without asking. A new site has one post collection, `"blog"`, saved in settings `postCollections`. Base articles on the business’s offerings and its customers’ questions. Omit the blog page and articles if the user explicitly declines a blog.

Include a contact form for local businesses by default, without asking, unless the user says they do not need any forms.

When building a site meant to win customers who typically start with a quote or consultation, embed its main request form in the hero or the next section, unless the user declines forms or requires a different inquiry flow.

Explain the business’s main offerings with details relevant to its customers. Use concise summaries on the home page and richer detail where visitors need it. Incorporate available team information, authentic proof, service areas, social links, and contact details where they help establish the business. Do not leave placeholder sections, empty service pages, or repeated generic copy for the user to finish.

Plan to build a complete site with settings, pages, forms, and relevant structured data.

Before starting to build the site, activate `edit-site` for editing, layout, and imagery guidance.

To upload a file, use `create_asset_upload_url` with `siteId` and `fileName`. Send the file bytes by HTTP PUT to the returned URL. The PUT response contains the new asset’s ID and public URL.

After building the first draft, save a few substantive paragraphs in the site settings’ `businessOverview` field using the information available. Some Wirechunk features use the business overview internally as context about what the business does, what it offers, who it serves, and where it operates. Use only facts suitable to share publicly. Include concrete details such as specialties and how customers get started when known. Omit filler and unsupported claims.

Before declaring the draft complete, examine the saved pages, posts, forms, and site settings against the planned scope. Check that all planned pages and articles have substantive finished content, supplied branding and appropriate photography are incorporated, and titles, descriptions, and relevant structured data are populated. Check navigation, internal links, social profiles, contact paths, form fields, and submission destinations. Validate the draft and fix errors. Keep content useful and coherent; fill optional fields when they add value.

Inspect the rendered preview on desktop and mobile following the `edit-site` skill, and fix visual problems before handing it over.

For the user to review the draft, use `create_site_preview` with `siteId` and `path: "/"`, or another page path to preview that page. Share the returned `url` as a Markdown link. The requested path sets the starting page; the user can browse the entire draft of the site and see all saved edits. The link remains valid while you edit the site’s draft and expires 12 hours after creation.

End the first-draft response by inviting the user to request improvements through the chat, such as editing text, adding photos, or updating pages and forms, and tell them they can ask you to publish when ready.

Whenever directing the user to add a payment method or activate service in billing, include a link to the Billing page: `https://app.wirechunk.com/billing`.
