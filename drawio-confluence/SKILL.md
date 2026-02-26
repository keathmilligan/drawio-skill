---
name: drawio-confluence
description: Download, upload, and update draw.io diagrams on Confluence pages using the sooperset/mcp-atlassian MCP server. Supports downloading existing diagrams for editing, uploading new diagrams, updating diagrams in place, and managing diagram pages.
---

# Draw.io Confluence Skill

Download, upload, and update draw.io diagrams on Confluence using the
`sooperset/mcp-atlassian` MCP server (Atlassian MCP). This skill covers
three core workflows:

1. **Download** -- Retrieve existing `.drawio` diagrams from Confluence for
   viewing or editing locally
2. **Upload** -- Publish new `.drawio` diagrams to Confluence pages
3. **Update** -- Replace an existing diagram attachment with a new version

## Prerequisites

This skill requires the [`sooperset/mcp-atlassian`](https://github.com/sooperset/mcp-atlassian)
MCP server -- **not** the official Atlassian Rovo MCP server
(`mcp.atlassian.com`). The official server does not support attachment
operations (upload, download, list, delete), which are essential for
managing `.drawio` diagram files on Confluence pages.

The `sooperset/mcp-atlassian` server must be configured with the
`confluence_attachments` toolset enabled (it is **not** in the default
toolset).

```
TOOLSETS=default,confluence_attachments
```

### Required MCP Tools

| Tool                                   | Toolset                  | Purpose                                 |
|----------------------------------------|--------------------------|-----------------------------------------|
| `confluence_search`                    | `confluence_pages`       | Find pages by title/CQL                 |
| `confluence_get_page`                  | `confluence_pages`       | Read page content and metadata          |
| `confluence_create_page`               | `confluence_pages`       | Create a new page                       |
| `confluence_update_page`               | `confluence_pages`       | Update page content                     |
| `confluence_get_attachments`           | `confluence_attachments` | List attachments on a page              |
| `confluence_download_attachment`       | `confluence_attachments` | Download a single attachment by ID      |
| `confluence_upload_attachment`         | `confluence_attachments` | Upload a file as an attachment          |
| `confluence_upload_attachments`        | `confluence_attachments` | Upload multiple files at once           |
| `confluence_delete_attachment`         | `confluence_attachments` | Permanently delete an attachment        |

---

## 1. Workflow: Download an Existing Diagram

Use this workflow to retrieve a `.drawio` diagram from Confluence so it can
be viewed, edited, or used as a starting point for a new diagram.

### Step 1: Find the Page

Search for the page containing the diagram:

```
confluence_search(query="title = \"System Architecture\" AND space = \"DEV\"")
```

Note the `page_id` from the results.

### Step 2: List Attachments

Find the diagram attachment on the page:

```
confluence_get_attachments(
  content_id="<page_id>",
  filename="system-architecture.drawio"
)
```

If you don't know the exact filename, omit `filename` to list all
attachments, then look for files ending in `.drawio` or `.drawio.xml`.

The response includes metadata for each attachment: `id`, `title` (filename),
`file_size`, `media_type`, and version info. Note the attachment `id` --
you'll need it for downloading.

### Step 3: Download the Diagram

Download the attachment content:

```
confluence_download_attachment(attachment_id="<attachment_id>")
```

The tool returns the file content as **base64-encoded** data via the MCP
`EmbeddedResource` type. Decode the base64 content and write it to a local
`.drawio` file.

**Size limit:** Attachments larger than 50 MB cannot be downloaded via this
tool.

### Step 4: Save Locally

Write the decoded content to a local file:

```
system-architecture.drawio
```

The file can now be opened in draw.io, edited with the `drawio` skill, or
used as a reference.

### Complete Download Example

```
# 1. Find the page
confluence_search(query="title = \"System Architecture\" AND space = \"DEV\"")
# -> page_id: "123456789"

# 2. List .drawio attachments
confluence_get_attachments(content_id="123456789", filename="system-architecture.drawio")
# -> attachment id: "att987654321", title: "system-architecture.drawio"

# 3. Download
confluence_download_attachment(attachment_id="att987654321")
# -> base64-encoded .drawio XML content

# 4. Write to local file
# (agent writes decoded content to ./system-architecture.drawio)
```

---

## 2. Workflow: Upload a New Diagram

Use this workflow to publish a new `.drawio` diagram to a Confluence page.

### Step 1: Generate the Diagram

Use the `drawio` skill to generate a `.drawio` or `.drawio.xml` file.
The file must be saved to disk before uploading.

### Step 2: Find or Create the Target Page

Always search first to avoid creating duplicates:

```
confluence_search(query="title = \"Architecture Diagrams\" AND space = \"DEV\"")
```

If the page exists, note the `page_id`. If not, create it:

```
confluence_create_page(
  space_key="DEV",
  title="Architecture Diagrams",
  content="## Architecture Diagrams\n\nThis page contains system architecture diagrams.",
  parent_id="12345678"
)
```

The `content` parameter accepts **Markdown** by default. Other formats:
`"wiki"` or `"storage"` (via `content_format`).

### Step 3: Upload the Diagram

```
confluence_upload_attachment(
  content_id="<page_id>",
  file_path="./diagrams/system-architecture.drawio",
  comment="System architecture diagram - initial version"
)
```

If an attachment with the same filename already exists, a **new version**
is created automatically (the old version is preserved in history).

### Step 4: Embed the Diagram on the Page

For the best user experience, export the diagram to PNG and embed it inline
on the page. See **Embedding Options** below for all approaches. The
recommended approach (Option A) embeds the PNG image inline and provides a
download link to the editable `.drawio` source.

If you cannot export to PNG (no draw.io CLI available), fall back to
Option B (downloadable attachment link).

### Embedding Options

**IMPORTANT:** Always ask the user which embedding option they prefer. If
they don't have a preference, use Option A (inline image) as it is the most
reliable and universally supported approach.

#### Option A: Inline Image -- RECOMMENDED (Most Reliable)

Export the diagram to PNG or SVG, upload the image as an attachment, and
embed it using Confluence storage format. This approach:

- Works on **every** Confluence instance (no app dependencies)
- Renders inline on the page without user interaction
- Is the most reliable option available via the API

**Step 1: Export the diagram to PNG**

Use the `drawio` CLI to export the `.drawio` file to PNG. If the CLI is
not available, the user can export manually from draw.io desktop or web.

```bash
# Export using draw.io CLI (if available)
drawio --export --format png --output system-architecture.png system-architecture.drawio

# Or with xvfb for headless environments
xvfb-run drawio --export --format png --output system-architecture.png system-architecture.drawio
```

If the `drawio` CLI is not installed, tell the user to export manually and
provide the PNG file path back to you. Do NOT attempt to render the XML
to an image programmatically -- the draw.io CLI or app is required.

**Step 2: Upload both the `.drawio` source and the `.png` image**

Upload both files so the source is available for future editing:

```
confluence_upload_attachment(
  content_id="<page_id>",
  file_path="./system-architecture.drawio",
  comment="Diagram source (editable in draw.io)"
)
confluence_upload_attachment(
  content_id="<page_id>",
  file_path="./system-architecture.png",
  comment="Diagram image (rendered from .drawio source)"
)
```

**Step 3: Embed the image in the page**

Use Confluence storage format to embed the PNG inline:

```
confluence_update_page(
  page_id="<page_id>",
  title="Architecture Diagrams",
  content="<h2>System Architecture</h2><ac:image ac:width=\"1200\"><ri:attachment ri:filename=\"system-architecture.png\"/></ac:image><p><em>Source: <ac:link><ri:attachment ri:filename=\"system-architecture.drawio\"/><ac:plain-text-link-body><![CDATA[system-architecture.drawio]]></ac:plain-text-link-body></ac:link> (open in <a href=\"https://app.diagrams.net/\">draw.io</a> to edit)</em></p>",
  content_format="storage",
  version_comment="Added architecture diagram"
)
```

This embeds the PNG visually and provides a download link to the editable
`.drawio` source file below it.

#### Option B: Downloadable Attachment Only (Simplest)

Reference the file by name in the page content. Users download and open in
draw.io. This always works and requires no special Confluence apps, but the
diagram is **not rendered inline** -- users must download and open it.

```
confluence_update_page(
  page_id="<page_id>",
  title="Architecture Diagrams",
  content="## System Architecture\n\nSee the attached diagram: `system-architecture.drawio`\n\nDownload and open in [draw.io](https://app.diagrams.net/) to view and edit.",
  version_comment="Added system architecture diagram"
)
```

#### Option C: Draw.io Confluence App Macro (Unreliable via API)

**WARNING: This approach is unreliable when creating pages via the API.**
The `drawio` structured macro depends on the draw.io Confluence app being
installed AND requires specific internal state that is normally set up by
the app's interactive editor. When you insert the macro via the storage
format API, the macro often **cannot find the attachment** and shows a
"file was not found" error, even when the attachment exists on the page.

**Known failure modes:**

1. `diagramName` parameter without the file extension -- the macro cannot
   resolve the attachment
2. `diagramName` parameter with the file extension -- may still fail
   because the macro expects internal metadata (revision tracking, macro
   ID mapping) that is only created when the diagram is inserted through
   the draw.io app's interactive UI in the Confluence editor
3. Using `<ac:plain-text-body>` with embedded XML -- may work on some
   instances but behavior is inconsistent

If the user specifically requests this approach, use the full filename
(including `.drawio` extension) as the `diagramName`:

```xml
<ac:structured-macro ac:name="drawio" ac:schema-version="1">
  <ac:parameter ac:name="diagramName">system-architecture.drawio</ac:parameter>
  <ac:parameter ac:name="width">1200</ac:parameter>
  <ac:parameter ac:name="simple">0</ac:parameter>
</ac:structured-macro>
```

This must use `content_format="storage"`. **Do NOT omit the `.drawio`
extension from the `diagramName` parameter.**

Be prepared for this to fail. If it does, fall back to Option A (inline
image).

---

## 3. Workflow: Update an Existing Diagram

Use this workflow to modify an existing diagram on Confluence. This is the
most common workflow: download, edit, re-upload.

### Step 1: Download the Current Version

Follow the download workflow (Section 1) to get the current `.drawio` file.

### Step 2: Edit the Diagram

Modify the diagram locally -- either manually or using the `drawio` skill
to make changes to the XML.

### Step 3: Re-Upload

Upload the modified file with the **same filename**. The MCP server
automatically creates a new version of the existing attachment:

```
confluence_upload_attachment(
  content_id="<page_id>",
  file_path="./diagrams/system-architecture.drawio",
  comment="Updated: added cache layer and message queue"
)
```

### Step 4: Update Page Content (If Needed)

If the page content needs to reflect the changes (e.g., updated description),
update it. Remember that `title` is required even if unchanged:

```
confluence_update_page(
  page_id="<page_id>",
  title="Architecture Diagrams",
  content="## System Architecture\n\nUpdated to include cache layer and message queue.\n\nSee attached: `system-architecture.drawio`",
  version_comment="Updated diagram description"
)
```

---

## 4. Batch Operations

### Upload Multiple Diagrams at Once

Use `confluence_upload_attachments` (plural) to upload several files in a
single call:

```
confluence_upload_attachments(
  content_id="<page_id>",
  file_paths="./diagrams/system-arch.drawio,./diagrams/api-sequence.drawio,./diagrams/order-flow.drawio",
  comment="Architecture diagram set"
)
```

Note: `file_paths` is a **comma-separated string**, not an array.

### Download All Attachments from a Page

Use `confluence_download_content_attachments` to retrieve everything:

```
confluence_download_content_attachments(content_id="<page_id>")
```

Returns a summary plus base64-encoded content for each attachment. This
downloads **all** attachments, not just `.drawio` files -- filter locally
by filename extension.

---

## 5. Tool Reference

### Page Tools (toolset: `confluence_pages`, enabled by default)

#### `confluence_search`

| Parameter | Type     | Required | Description                               |
|-----------|----------|----------|-------------------------------------------|
| `query`   | `string` | Yes      | CQL query string                          |

Common CQL patterns:
- `title = "Page Title" AND space = "DEV"` -- exact title in space
- `title ~ "architecture" AND space = "DEV"` -- fuzzy title search
- `type = "page" AND space = "DEV" ORDER BY lastModified DESC` -- recent pages

#### `confluence_get_page`

| Parameter          | Type      | Required | Description                           |
|--------------------|-----------|----------|---------------------------------------|
| `page_id`          | `string`  | No       | Page ID (preferred)                   |
| `title`            | `string`  | No       | Page title (use with `space_key`)     |
| `space_key`        | `string`  | No       | Space key (use with `title`)          |
| `include_metadata` | `boolean` | No       | Include labels, version, dates        |

#### `confluence_create_page`

| Parameter                | Type      | Required | Description                          |
|--------------------------|-----------|----------|--------------------------------------|
| `space_key`              | `string`  | Yes      | Space key (e.g., `"DEV"`)           |
| `title`                  | `string`  | Yes      | Page title                           |
| `content`                | `string`  | Yes      | Page content (Markdown by default)   |
| `parent_id`              | `string`  | No       | Parent page ID for hierarchy         |
| `content_format`         | `string`  | No       | `"markdown"` / `"wiki"` / `"storage"` |
| `enable_heading_anchors` | `boolean` | No       | Auto-generate heading anchors        |

#### `confluence_update_page`

| Parameter         | Type      | Required | Description                              |
|-------------------|-----------|----------|------------------------------------------|
| `page_id`         | `string`  | Yes      | Page ID to update                        |
| `title`           | `string`  | Yes      | Page title (**required even if unchanged**) |
| `content`         | `string`  | Yes      | New page content                         |
| `content_format`  | `string`  | No       | `"markdown"` / `"wiki"` / `"storage"`   |
| `is_minor_edit`   | `boolean` | No       | Skip notification emails                 |
| `version_comment` | `string`  | No       | Version history comment                  |

### Attachment Tools (toolset: `confluence_attachments`, must be enabled)

#### `confluence_get_attachments`

| Parameter    | Type      | Required | Description                                   |
|--------------|-----------|----------|-----------------------------------------------|
| `content_id` | `string`  | Yes      | Page ID to list attachments for               |
| `filename`   | `string`  | No       | Filter by exact filename                      |
| `media_type` | `string`  | No       | Filter by MIME type                           |
| `start`      | `integer` | No       | Pagination start index (default: `0`)         |
| `limit`      | `integer` | No       | Max results per request, 1-100 (default: `50`)|

Returns metadata only (ID, title, file size, type, version). Does **not**
download file content.

#### `confluence_download_attachment`

| Parameter       | Type     | Required | Description                              |
|-----------------|----------|----------|------------------------------------------|
| `attachment_id` | `string` | Yes      | Attachment ID (e.g., `"att123456789"`)   |

Returns base64-encoded file content as an `EmbeddedResource`. Get the
attachment ID from `confluence_get_attachments` first. 50 MB size limit.

#### `confluence_download_content_attachments`

| Parameter    | Type     | Required | Description                              |
|--------------|----------|----------|------------------------------------------|
| `content_id` | `string` | Yes      | Page ID to download all attachments from |

Returns a summary plus base64-encoded content for every attachment on the
page. 50 MB per-file size limit.

#### `confluence_upload_attachment`

| Parameter    | Type      | Required | Description                              |
|--------------|-----------|----------|------------------------------------------|
| `content_id` | `string`  | Yes      | Page ID to attach the file to            |
| `file_path`  | `string`  | Yes      | Path to the file (absolute or relative)  |
| `comment`    | `string`  | No       | Attachment version comment               |
| `minor_edit` | `boolean` | No       | Skip watcher notifications               |

If a file with the same name already exists, a new version is created.

#### `confluence_upload_attachments`

| Parameter    | Type      | Required | Description                              |
|--------------|-----------|----------|------------------------------------------|
| `content_id` | `string`  | Yes      | Page ID to attach files to               |
| `file_paths` | `string`  | Yes      | Comma-separated file paths               |
| `comment`    | `string`  | No       | Comment applied to all uploads           |
| `minor_edit` | `boolean` | No       | Skip watcher notifications               |

#### `confluence_delete_attachment`

| Parameter       | Type     | Required | Description                              |
|-----------------|----------|----------|------------------------------------------|
| `attachment_id` | `string` | Yes      | Attachment ID to delete                  |

**Permanently** deletes the attachment and all its versions. Use with caution.

#### `confluence_get_page_images`

| Parameter    | Type     | Required | Description                              |
|--------------|----------|----------|------------------------------------------|
| `content_id` | `string` | Yes      | Page ID to retrieve images from          |

Returns base64-encoded image data for image attachments only (PNG, JPEG,
GIF, WebP, SVG, BMP). Useful for reviewing exported diagram images.

---

## 6. Common Mistakes

| Mistake                                    | Fix                                              |
|--------------------------------------------|--------------------------------------------------|
| Missing `confluence_attachments` toolset   | Set `TOOLSETS=default,confluence_attachments`     |
| Creating duplicate pages                   | Always search first with `confluence_search`      |
| Forgetting `title` on `update_page`        | `title` is required even if unchanged             |
| Using `page_id` for attachment tools       | Attachment tools use `content_id` (same value)    |
| Downloading without getting attachment ID  | Use `confluence_get_attachments` first to get IDs |
| Uploading before creating the page         | Create the page first, then upload attachments    |
| Overwriting page content on update         | Read existing page first if you need to append    |
| Missing `version_comment`                  | Always include for traceability                   |
| `file_paths` as array in batch upload      | Must be a comma-separated **string**, not array   |
| Using `drawio` macro via API for embedding | The draw.io macro is unreliable via API -- use inline PNG instead (Option A) |
| Omitting `.drawio` extension in `diagramName` | Always include the full filename with extension |
| Assuming draw.io app is installed          | Always prefer Option A (PNG) unless user confirms the app is installed AND wants the macro |

---

## 7. Space Key Discovery

If you don't know the Confluence space key, search for it:

```
confluence_search(query="type = \"space\"")
```

Or ask the user -- the space key is the short uppercase code visible in
Confluence URLs: `https://example.atlassian.net/wiki/spaces/DEV/...`
