# Wirechunk

Build a website that helps your business get recommended and contacted when customers ask AI.

People use AI assistants to find services, compare businesses, and request quotes. With Wirechunk, an assistant can search your website, learn what you offer and where you work, and submit an inquiry on a customer’s behalf. Visitors can browse the same content and fill out the same forms on your site.

Connect your Wirechunk account and describe the website you want. An existing website or a set of notes can be the starting point. Through conversation, you can build service pages, write blog posts, add photos, and adjust the design to match your branding. Preview the result and ask for changes before publishing.

Forms can collect quote requests, consultation inquiries, and other details your team needs to respond. You choose the fields. Submissions are saved in Wirechunk and can reach your team through email, supported CRM integrations, or webhooks.

You can update your services, hours, policies, and other content whenever they change. Edits stay in a draft until you publish. Previews and editing history let you review your changes and undo an action when needed.

Wirechunk’s built-in multilingual support lets you translate your entire website. Visitors can switch languages to learn about your business and submit an inquiry.

Wirechunk hosts your website and automatically provides Markdown versions of pages and Schema.org structured data. An llms.txt directory helps agents find your content. MCP and WebMCP tools let them search it and submit inquiries.

You can use your own domain, connect analytics tools, and invite teammates to help manage the site. Your website is also available to edit in the Wirechunk app.

## Install

In Claude Code, run:

```
/plugin install wirechunk --marketplace wirechunk/wirechunk-claude-plugin
```

Or from your shell:

```bash
claude plugin install wirechunk --marketplace wirechunk/wirechunk-claude-plugin
```

## Get started

After installing, run `/mcp` in Claude Code and authenticate the `wirechunk` server to connect your Wirechunk account. Wirechunk requires an account: [sign in](https://app.wirechunk.com/sign-in) or [create an account](https://app.wirechunk.com/sign-up).

Try asking:

- Build a website for my business on Wirechunk.
- Help me update my Wirechunk website.
- Review my Wirechunk site and help improve its content and design.

## What the plugin connects to

The plugin connects Claude to Wirechunk's MCP server at `https://app.wirechunk.com/mcp`, which you sign in to with your Wirechunk account. Claude sends the content you ask it to create or change to Wirechunk, and it can read and act on your sites, forms, form submissions, and account. The plugin runs no local code.

## Support

- Website: https://wirechunk.com/
- Support: https://wirechunk.com/contact
- Privacy policy: https://wirechunk.com/privacy
- Terms of service: https://wirechunk.com/terms

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
