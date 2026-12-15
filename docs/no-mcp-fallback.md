# Using BlendIcons without MCP

Prefer the MCP server. When it is not available (a chat without connectors, a script, a model that cannot call tools), two plain HTTPS endpoints work today. Both are the same ones the official BlendIcons plugins use. They are read-only, anonymous and CORS-enabled.

**Be polite:** at most 24 results per call, one call at a time, cache what you get, no crawling, no bulk download. The license forbids building a competing icon library from the icons.

## 1. Search

```
GET https://blendicons.com/plugin-api/icons?page=1&limit=24&regex=<keyword>&styles=<style>&color=all_colors&shape=all_shapes
```

| Param | Value |
|---|---|
| `regex` | one short keyword (60 characters max). It is treated as a regular expression, so escape `. * + ? ^ $ { } ( ) | [ ] \\` |
| `styles` | `light`, `regular`, `bold`, `color`, `filled-line`, `duotone`, `fresh`, `solid-line`, or empty for all styles |
| `limit` | 24 (do not go above 24) |
| `page` | 1, 2, 3 ... keep it under 5 |

Example:

```bash
curl -s 'https://blendicons.com/plugin-api/icons?page=1&limit=24&regex=rocket&styles=regular&color=all_colors&shape=all_shapes'
```

Response: `{ "message": "...", "data": { "allIcons": 4, "icons": [ ... ] } }`. For each icon use `_id`, `title`, `keywords`, `style.name` and `file.foreignKey` (for example `LiOFrZs7Da_ObMLc65fV.svg`).

## 2. The SVG

```
GET https://blendicons.com/plugin-svg/<file.foreignKey>
```

```bash
curl -s https://blendicons.com/plugin-svg/LiOFrZs7Da_ObMLc65fV.svg
```

SVG files are immutable and cached for a week, so reuse them. Strip the `<?xml ... ?>` header before inlining. For monochrome styles you can set `fill` and `stroke` to `currentColor`.

## 3. The icon page

Every icon has a page for humans: `https://blendicons.com/icon/<_id>`, with downloads (SVG, PNG) and copy buttons (SVG, HTML, JSX, CSS, Base64). Search for humans: `https://blendicons.com/free-icons/all-styles?search=<keyword>`, or one style: `https://blendicons.com/free-icons/bold?search=<keyword>`.

## Not available over HTTP

Style switching of a given icon, JSX/Vue output, resizing and recoloring are done by the MCP server. Without it, do those in your own code.

License: https://blendicons.com/page/licence
