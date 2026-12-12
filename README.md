# Wirechunk

Build a website that helps your business get recommended and contacted when customers ask AI.

People use AI agents (assistants) to find services, compare businesses, and request quotes. With Wirechunk, an assistant can search your website, learn what you offer and the areas you serve, and submit an inquiry on a customer’s behalf. People can also submit inquiries directly on your website.

Connect your Wirechunk account, then describe the website you want or start with an existing site. Ask Claude to build pages and forms, write blog posts, add photos, or adjust the design to match your brand. Whether you edit with Claude or in the Wirechunk app, your changes stay in a draft until you publish. You can preview the draft and use the edit history to undo changes.

Choose which fields visitors fill out to request a quote or a consultation. Wirechunk saves each submission and can forward it by email, through a supported CRM integration, or via a webhook.

Wirechunk has built-in multilingual support. You can translate pages, blog posts, forms, and structured data. Visitors can switch languages on your site.

Wirechunk hosts your website. You can use your own domain, connect analytics tools, and invite teammates to help manage the site.

To help AI agents find and read your content, Wirechunk automatically provides an `llms.txt` directory, Markdown versions of your pages, and Schema.org structured data. Built-in MCP and WebMCP tools let agents search your site and submit inquiries.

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
