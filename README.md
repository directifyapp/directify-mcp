# Directify MCP Server

[MCP (Model Context Protocol)](https://modelcontextprotocol.io) server for [Directify](https://directify.app) - manage your directory websites through AI assistants like Claude, Cursor, and other MCP-compatible tools.

## What is this?

This MCP server lets AI assistants directly manage your Directify directories. Ask Claude to create listings, update categories, publish articles, and more - all through natural language.

You can use it in two ways:
- **Local** - Install the npm package and run it on your machine (see [Installation](#installation))
- **Remote** - Use the hosted server with zero installation (see [Remote Server](#remote-server-no-installation-required))

## Installation

```bash
npm install -g directify-mcp
```

## Setup

### Claude Desktop

Add to your Claude Desktop config (`~/Library/Application Support/Claude/claude_desktop_config.json`):

```json
{
  "mcpServers": {
    "directify": {
      "command": "npx",
      "args": ["-y", "directify-mcp"],
      "env": {
        "DIRECTIFY_API_TOKEN": "your-api-token-here",
        "DIRECTIFY_DIRECTORY_ID": "123"
      }
    }
  }
}
```

### Claude Code

```bash
claude mcp add directify -- npx -y directify-mcp

# Then set environment variables in your shell:
export DIRECTIFY_API_TOKEN="your-api-token-here"
export DIRECTIFY_DIRECTORY_ID="123"
```

### Cursor

Add to `.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "directify": {
      "command": "npx",
      "args": ["-y", "directify-mcp"],
      "env": {
        "DIRECTIFY_API_TOKEN": "your-api-token-here",
        "DIRECTIFY_DIRECTORY_ID": "123"
      }
    }
  }
}
```

## Remote Server (No Installation Required)

If you prefer not to install anything locally, you can use the hosted remote MCP server. This works with any MCP client that supports remote servers via `mcp-remote`.

### Claude Desktop (Remote)

```json
{
  "mcpServers": {
    "directify": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://mcp.directify.app/mcp",
        "--header", "Authorization:Bearer YOUR_API_TOKEN",
        "--header", "X-Directory-ID:YOUR_DIRECTORY_ID"
      ]
    }
  }
}
```

### Cursor (Remote)

Add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "directify": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://mcp.directify.app/mcp",
        "--header", "Authorization:Bearer YOUR_API_TOKEN",
        "--header", "X-Directory-ID:YOUR_DIRECTORY_ID"
      ]
    }
  }
}
```

The `X-Directory-ID` header is optional. If omitted, the AI will ask which directory to use (or you can call `list_directories` to discover them).

---

## Configuration

| Environment Variable | Required | Description |
|---------------------|----------|-------------|
| `DIRECTIFY_API_TOKEN` | Yes | Your API token from Settings > API |
| `DIRECTIFY_DIRECTORY_ID` | No | Default directory ID (can also pass per-tool) |

### Getting your API token

1. Go to your [Directify dashboard](https://directify.app)
2. Navigate to **Settings > API**
3. Click the **Key icon** to generate a new token
4. Copy the token

### Finding your Directory ID

Ask Claude: *"List my Directify directories"* - or find it in the URL when viewing your directory in the dashboard (`/app/{directory_id}/...`).

## Available Tools

### Directories

| Tool | Description |
|------|-------------|
| `list_directories` | List all directories you own |
| `list_languages` | List a directory's default and extra languages (call first on multilingual directories) |

### Multi-language

On multilingual directories, list/get tools take an optional `locale` (a language code from `list_languages`) to read text fields in that language, and responses include a `translations` object per record (listings also carry `source_locale`). Create/update tools (and each `bulk_create_listings` item) accept `translations`, keyed by language code, e.g. `{"es": {"name": "…"}}`; pass `null` for a field to remove that translation. Listings written in a non-default language take `source_locale`.

### Categories

| Tool | Description |
|------|-------------|
| `list_categories` | List all categories in a directory |
| `get_category` | Get details of a specific category |
| `create_category` | Create a new category |
| `update_category` | Update a category |
| `delete_category` | Delete a category |

### Tags

| Tool | Description |
|------|-------------|
| `list_tags` | List all tags |
| `get_tag` | Get a specific tag |
| `create_tag` | Create a new tag |
| `update_tag` | Update a tag |
| `delete_tag` | Delete a tag |

### Custom Fields

| Tool | Description |
|------|-------------|
| `list_custom_fields` | List all custom fields (useful to know field names for listings) |
| `get_custom_field` | Get a custom field definition |
| `create_custom_field` | Create a custom field definition (text, number, select, etc.) |
| `update_custom_field` | Update a custom field definition |
| `delete_custom_field` | Delete a custom field (also removes its values from listings) |

### Listings

| Tool | Description |
|------|-------------|
| `list_listings` | List all listings (paginated, 100 per page; `per_page` sets 1 to 500, `updated_since` returns only what changed) |
| `get_listing` | Get full listing details with custom fields |
| `create_listing` | Create a new listing with custom field values (and link organizers) |
| `update_listing` | Update a listing (including its linked organizers) |
| `delete_listing` | Delete a listing |
| `check_listing_exists` | Check if a URL already exists |
| `bulk_create_listings` | Create up to 100 listings at once |

Listings can be linked to one or more organizers by passing an `organizers` array of organizer IDs to `create_listing` / `update_listing` (use `list_organizers` to find the IDs). On update, the array replaces the current set.

Listing responses include a read-only `submitter` object (`id`, `name`, `email`): the account that submitted or claimed the listing. For listings added from the dashboard, an import or the API it is the directory owner (or the team member who added it). It is not the listing's `email` field, which is the listing's own contact email.

To sync only what changed, pass `updated_since` (an ISO 8601 date and time, e.g. `2026-12-26T14:20:00Z`) to `list_listings`: only the listings whose `updated_at` is at or after that moment come back, still ordered by ID. The comparison is inclusive, so store the time your run started and pass it on the next run. `updated_at` moves when a listing's own fields or custom field values change, when a claim on it is approved, and when its categories, tags or organizers change through the API. It does not move when only the listing's SEO fields change (`seo_title`, `seo_description`, `og_image`, `schema`, `head_html`) or when only its translations change, so a sync that relies on `updated_since` will not see those two kinds of change. Deleted listings are not reported. A page of 500 listings is a large response (around 3 MB for listings with a few kilobytes of text and 14 custom fields).

> **Note:** the listing URL acts as a unique key per directory. Creating a listing (single or bulk) with a URL that already exists in the directory **updates** that existing listing instead of creating a duplicate. Give each listing its own unique URL, or omit the URL to always create a new listing.

### Listing Claims

A claim is a visitor's request to take over a listing.

| Tool | Description |
|------|-------------|
| `list_claims` | List claims, oldest first (filter by `status`: pending, approved or rejected, and by `project_id`: the claims on one listing; `per_page` 1 to 500) |
| `get_claim` | Get one claim with the listing it is for |
| `approve_claim` | Approve a pending claim: the claimant becomes the listing's owner and is emailed their login details (the approval email, unless that notification is turned off in the directory's settings) |
| `reject_claim` | Reject a pending claim: the claimant receives the rejection email; the listing does not change |

`approve_claim` and `reject_claim` do exactly what the Approve and Reject buttons in the dashboard do, including the `claim.approved` / `claim.rejected` webhook, and neither can be undone through the API. Only a pending claim can be decided. Repeating the decision a claim already has returns the claim unchanged and sends no second email, so a retried call is safe; the opposite decision on a decided claim returns a 409. Reading claims works for every role that can use the API; approving and rejecting need edit access (owner, manager or editor), and a viewer gets a 403.

### Articles

| Tool | Description |
|------|-------------|
| `list_articles` | List all blog articles (paginated) |
| `get_article` | Get article details |
| `create_article` | Create a new article (HTML or Markdown) |
| `update_article` | Update an article |
| `delete_article` | Delete an article |
| `toggle_article` | Toggle active/inactive status |

Articles can have an author: pass `author` (a name, matched without regard to letter case; if no author has that name, one is created) or `author_id` to `create_article` / `update_article`. When both are passed, `author_id` wins. On update, `author_id: null` (or an empty `author`) removes the author, and omitting both leaves it unchanged. Article responses include an `author` object (`id`, `name`, `bio`, `url`, `avatar_url`), or `null`; there is no tool that lists authors, so take IDs from article responses.

### Custom Pages

| Tool | Description |
|------|-------------|
| `list_pages` | List custom pages (paginated, 100 per page; `per_page` sets 1 to 500) |
| `get_page` | Get page details |
| `create_page` | Create a custom page (markdown content, placement, SEO) |
| `update_page` | Update a page |
| `delete_page` | Delete a page |
| `toggle_page` | Toggle published/unpublished status |

`list_pages` returns the custom pages in menu order, then by ID, 100 per call. A directory with more than that needs more than one call: the response's `meta.total` is how many custom pages there are and `meta.last_page` is how many calls it takes, so pass `page` (2, 3, …) until you reach `meta.last_page`, or raise `per_page` (a whole number from 1 to 500). Every custom page comes with its full `markdown`, so a high `per_page` is a large response.

### Organizers

Organizers represent entities like agencies, studios, or event hosts that can be linked to multiple listings.

| Tool | Description |
|------|-------------|
| `list_organizers` | List all organizers (with their linked listings) |
| `get_organizer` | Get organizer details (with linked listings) |
| `create_organizer` | Create a new organizer |
| `update_organizer` | Update an organizer |
| `delete_organizer` | Delete an organizer |

To link an organizer to a listing, pass the organizer's ID in the `organizers` array of `create_listing` / `update_listing` (see Listings above).

### Theme (design)

Everything the Theme Editor controls, as one document. Ask for a colour, font, template, hero text, footer or homepage change and the assistant applies it live, then shows you the page.

| Tool | Description |
|------|-------------|
| `get_theme` | Read the whole theme plus the valid options for the directory's template (templates, themes, fonts, palettes, section keys, template settings, labels, CSS vars) |
| `update_theme` | Partial update: template, base theme, palette or brand colors, fonts, dark mode, hero (text, background media, colors), buttons, homepage sections, footer, brand images from URLs, per-template settings, labels, submitter panel, custom CSS vars, translations |
| `preview_theme` | Screenshot a page (home, category, listing, blog…) at phone, tablet or desktop width |

`custom_css_vars` in `update_theme` takes plain CSS values only (no braces, semicolons or `url()`). For CSS rules, use the custom CSS tools below.

### Custom CSS

CSS rules for what the theme has no setting for: selectors, media queries, `::before` and so on. These are the entries under **Settings > Custom Codes** in the dashboard.

| Tool | Description |
|------|-------------|
| `list_custom_css` | List all custom CSS entries, oldest first |
| `get_custom_css` | Get one entry with its full CSS |
| `create_custom_css` | Add an entry (`name`, `css`, optional `placement`; default `all`) |
| `update_custom_css` | Change an entry's name, CSS or placement. `css` replaces the entry's whole CSS, so read it first |
| `delete_custom_css` | Delete an entry |

`placement` is the pages the CSS applies to: `all`, `home`, `listings`, `blog`, `articles`, `custom_pages`, `categories` or `submit`. `css` is plain CSS without `<style>` tags, up to 100,000 characters. Changes are live at once.

These tools read and write CSS only, never JavaScript or HTML. An entry's `other_sections` names the parts that hold JavaScript or HTML added in the dashboard. Such an entry can have its name and CSS changed, but changing its placement or deleting it returns a 422: do that in the dashboard. Custom CSS works for the directory's owner and managers, on a plan with both API access and custom code (Professional and up); otherwise the tools return a 403.

## Example Conversations

### Create a listing

> **You:** Add a new restaurant called "Bella Trattoria" at 123 Main St, Italian cuisine, price range $$$, open Mon-Sat 11am-10pm.

Claude will use `create_listing` with the appropriate fields.

### Bulk import

> **You:** Create 5 test listings for Japanese restaurants in San Francisco with different names and addresses.

Claude will use `bulk_create_listings` to create all 5 at once.

### Manage content

> **You:** Write a blog article about the top 10 Italian restaurants and publish it.

Claude will use `create_article` with markdown content.

### Update listings

> **You:** Update all listings that don't have a description and add a short one based on their name and category.

Claude will use `list_listings`, then `update_listing` for each one.

### Link listings to an organizer

> **You:** Create an organizer "Acme Events", then add these 3 festival listings and link them all to it.

Claude will use `create_organizer`, then `create_listing` for each festival with the new organizer's ID in the `organizers` array.

### Define a custom field

> **You:** Add a "Price Range" dropdown field with options $, $$, and $$$, and make it filterable.

Claude will use `create_custom_field` with `type: "select"`, the options, and `filterable: true` — then you can set the value per listing via `create_listing` / `update_listing`.

### Create programmatic SEO pages

> **You:** Create comparison pages for "NYC vs Chicago pizza", "NYC vs LA tacos", and "NYC vs Boston seafood" with SEO titles and descriptions.

Claude will use `create_page` for each with markdown content, `unlisted` placement, and SEO metadata.

### Translate content

> **You:** Add Spanish translations for all my categories.

Claude will use `list_languages`, then `list_categories` and `update_category` with `translations: {"es": {...}}` for each one.

### Manage custom pages

> **You:** Add an About Us page to the navbar and a Terms of Service page to the footer.

Claude will use `create_page` with `placement: "navbar"` and `placement: "footer"`.

## Rate Limits

The Directify API allows **120 requests per minute** per directory. The MCP server handles rate limit errors gracefully and will inform the AI assistant to retry.

## License

MIT
