# OpenSEO plugin

The AAASEO MCP connection plus the AAASEO Agent Skills, for Claude Code, Claude Cowork, Codex, and Cursor: the SEO workflows, page copy, landing page design and conversion reviews, and two open-source packs for marketing and paid ads.

This repository is the public distribution copy of the OpenSEO plugin. It contains no application source code, and it is updated automatically from the product repository.

## Claude Code

```bash
/plugin marketplace add AayushRd7/openseo-plugin
/plugin install openseo@openseo
```

## Codex

```bash
codex plugin marketplace add AayushRd7/openseo-plugin
codex plugin add openseo@openseo
codex mcp login openseo
```

## Cursor

Add the marketplace from `AayushRd7/openseo-plugin` and install **OpenSEO**.

The plugin connects to `https://aaaseo.work-47f.workers.dev/mcp` and signs in through the hosted AAASEO OAuth flow.

## Update

In Claude Code:

```bash
/plugin marketplace update openseo
/plugin update openseo@openseo
```

Codex and Cursor pick up the new version when you update the plugin or restart. See [Update your skills](https://aaaseo.work-47f.workers.dev/docs/agent-setup#update-your-skills).

- [Documentation](https://aaaseo.work-47f.workers.dev/docs)
- [Privacy](https://aaadigital.marketing/privacy)
- [Terms](https://aaadigital.marketing/terms)
- [Support](https://aaadigital.marketing/contact)
