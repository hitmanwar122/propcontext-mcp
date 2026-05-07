# PropContext MCP — Bangalore Real Estate Intelligence

> India's only government-verified real estate MCP server. Gives AI assistants live access to 2,700+ RERA-registered projects in Bangalore with pricing, commute data, amenities, and site visit booking.

---

## Connect

Add this URL to any MCP-compatible client (Claude Desktop, Cursor, Windsurf, etc.):

```
https://propcontext-production.up.railway.app/mcp
```

### Claude Desktop

Add to `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "propcontext": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://propcontext-production.up.railway.app/mcp"
      ]
    }
  }
}
```

### Cursor / Windsurf

Add a new MCP server with the URL:
```
https://propcontext-production.up.railway.app/mcp
```

---

## What it does

PropContext gives your AI assistant real-time access to Bangalore's real estate market — sourced directly from the Karnataka RERA government portal. Every project is RERA-verified.

**Ask things like:**

- *"Show me 3 BHK apartments in Whitefield under ₹1.5 Cr with possession before 2027"*
- *"What projects does Prestige have in North Bangalore? What's their track record?"*
- *"I work at Manyata Tech Park. Show me projects within 5 km."*
- *"What launched in the last 30 days near Sarjapur Road?"*
- *"Book a site visit for Prestige Primrose Hills"*

---

## Tools

| Tool | Description |
|------|-------------|
| `search_projects` | Filter by builder, project name, or locality |
| `get_project` | Full project detail — pricing, amenities, possession, commute distances |
| `search_fulltext` | Natural language search across all 2,700+ projects |
| `get_builder_projects` | All projects by a builder + track record |
| `get_recent_registrations` | New RERA registrations in the last N days |
| `search_by_commute` | Find projects within X km of Electronic City, Whitefield, Manyata, or Sarjapur |
| `book_site_visit` | Book a site visit — captures name, phone, date, and sends confirmation |

---

## Data coverage

| Field | Coverage |
|-------|----------|
| Projects | 2,700+ RERA-registered, Bangalore |
| Source | Karnataka RERA government portal |
| Pricing | Price/sqft, min/max unit price |
| Configuration | BHK types, area range, total units, total floors |
| Amenities | Swimming pool, gym, clubhouse, and 20+ more |
| Commute | Distance to 4 major IT hubs + nearest BMRCL metro station |
| Photos | Google Places verified |
| Possession | Dates, project status, RERA expiry |

---

## No setup required

PropContext runs as a hosted remote MCP server — no API keys, no local installation, no Docker. Just add the URL and start querying.

---

## About

Built for home buyers and real estate investors researching Bangalore's new launch market. Data is refreshed continuously from RERA Karnataka.

For support or feedback: [homepins.in](https://homepins.in)
