# n8n AI Content Pipeline

A two-workflow [n8n](https://n8n.io) pipeline that turns a new YouTube video into (1) an X content packet reviewed by Grok and finished by Claude, and (2) a WordPress blog **draft** with SEO meta and a Grok Imagine featured image.

Nothing auto-publishes. The X packet lands in Google Drive and the blog post lands in WordPress as a `draft`, and a human reviews both.

Built with n8n, Claude (Anthropic API) and Grok (xAI API) by Chance Dite. The blog workflow has been running daily in a live n8n instance.

## What it does

**Workflow 1: Source video to X content packet** (`workflows/01-source-video-to-x-packet.json`, 19 nodes)

1. Runs on a daily schedule and pulls the newest video from a configured YouTube channel.
2. Skips videos it has already processed (dedup list kept in n8n workflow static data).
3. Fetches the transcript through the [Supadata](https://supadata.ai) API and video details through the YouTube Data API. It also pulls any reference links from the video description.
4. Saves the raw transcript to Google Drive.
5. **Claude (Sonnet)** reads the transcript plus a brand brief from Drive and writes an X content packet: a standalone post, a 5 to 6 post mini-thread, hook variations and caution notes. It picks one angle and builds only around that.
6. **Grok** reviews the packet for "X fit": reply probability, mobile readability, first-line strength, and a flag for hooks that open with mechanism instead of reader stakes. Grok is advisory only and does not rewrite.
7. **Claude** acts as final editor. It uses Grok's ratings to choose the Post 1 hook and writes a Grok Imagine image prompt.
8. Saves the combined packet (Claude draft, Grok review, final copy) to Drive, updates the dedup list, emails a notification, and triggers Workflow 2.

**Workflow 2: Blog draft generator** (`workflows/02-blog-draft-generator.json`, 27 nodes)

1. Receives the video metadata and the Drive IDs of the transcript and the X packet from Workflow 1 (Execute Workflow trigger).
2. Downloads both documents and pulls the chosen angle and hook variations out of the packet with a regex.
3. **Claude (Sonnet)** writes the article as HTML, with a fixed structure, word range and category slug. Separate Claude calls write the title and the SEO meta title and description.
4. Creates a WordPress post with status `draft`, then sets the SEO meta fields through the WP REST API.
5. **Claude (Haiku)** writes a literal, photographable image prompt from the article. **Grok Imagine** (`grok-imagine-image-quality`) generates the image. The image is renamed, uploaded to the WP media library and set as the featured image.
6. Logs the run to Google Sheets and emails a "draft ready" notice with preview and edit links.

A rate-gate node is in the flow as a pass-through (throttling is currently switched off and every run proceeds). It is kept so throttling can be restored.

## Flow

```mermaid
flowchart TD
    subgraph W1["Workflow 1: Source video to X packet"]
        A[Daily schedule] --> B[Fetch newest video<br/>YouTube API]
        B --> C{Already processed?<br/>dedup list}
        C -- new --> D[Transcript<br/>Supadata API]
        D --> E[Video details + references<br/>YouTube API]
        E --> F[Save raw transcript<br/>Google Drive]
        F --> G[Claude Sonnet<br/>X content packet]
        A --> BB[Download brand brief<br/>Google Drive] --> G
        G --> H[Grok reasoning model<br/>X-fit review, advisory]
        H --> I[Claude Sonnet<br/>final copy + image prompt]
        G --> I
        I --> J[Save packet<br/>Google Drive]
        J --> K[Update dedup list]
        K --> L[Email notification]
        L --> M[Trigger Workflow 2]
    end

    subgraph W2["Workflow 2: Blog draft generator"]
        N[Execute Workflow trigger] --> O[Rate gate<br/>pass-through]
        O --> P[Download transcript + packet<br/>Google Drive]
        P --> Q[Claude Sonnet<br/>article HTML]
        Q --> R[Claude Sonnet<br/>title]
        R --> S[WordPress draft]
        S --> T[Claude Sonnet<br/>SEO meta]
        T --> U[Set SEO meta<br/>WP REST API]
        U --> V[Claude Haiku<br/>image prompt]
        V --> W[Grok Imagine<br/>featured image]
        W --> X[Upload + set featured image<br/>WP REST API]
        X --> Y[Log to Google Sheets]
        Y --> Z[Email: draft ready]
    end

    M --> N
```

## Models used

| Step | Model |
|---|---|
| X content packet, final copy, article, title, SEO meta | `claude-sonnet-4-6` |
| Blog image prompt | `claude-haiku-4-5-20251001` |
| X-fit review (advisory) | `grok-4.20-0309-reasoning` (via the n8n xAI Grok chat model node) |
| Featured image | `grok-imagine-image-quality` (xAI images API, called with an HTTP Request node) |

The design splits the work by role: Claude owns the content, and Grok grades the packaging and makes the images.

## Import and set up

1. In n8n, go to **Workflows > Import from file** and import both JSON files (`02` first, so you have its ID to paste into `01`).
2. Create these credentials and attach them to the nodes that need them. The exported files contain empty credential IDs, so each credential ID in the JSON is a YOUR_... placeholder; n8n will ask you to select a real credential:
   - Anthropic API
   - xAI API (for the Grok chat model node)
   - HTTP Header Auth with `Authorization: Bearer <your xAI key>` (for the Grok Imagine request)
   - YouTube OAuth2
   - Google Drive OAuth2, Google Sheets OAuth2 and Gmail OAuth2
   - WordPress API (application password)
3. Replace the placeholders. Search each file for these:
   - `YOUR_YOUTUBE_CHANNEL_ID`: the YouTube channel to watch.
   - `YOUR_SUPADATA_API_KEY`: your Supadata key. Moving it into an n8n credential is better than leaving it in the node.
   - `YOUR_BRAND_BRIEF_FILE_ID`, `YOUR_DRIVE_FOLDER_ID`, `YOUR_GOOGLE_SHEET_ID`, and `YOUR_BLOG_WORKFLOW_ID`: your Drive brand brief, Drive output folders, logging Sheet, and Workflow 2 ID.
   - `YOUR_WORDPRESS_DOMAIN`: your WordPress domain.
   - `YOUR_EMAIL`: where notifications go.
4. Fill in the prompt placeholders, which look like `<<BRAND_NAME>>`, `<<TARGET_AUDIENCE>>` and `<<VOICE_RULES>>`. The prompts keep the original structure (angle selection, character limits, section layout, HTML-only output) with the brand-specific voice and rules removed. In `Parse Article`, map your own category slugs to your WordPress category IDs.
5. Run Workflow 1 manually once with a test video and check the Drive packet and the WordPress draft before turning on the schedule.

## Responsible use

Only point this at channels you own or have permission to repurpose, and keep the attribution policy in the article prompt (`<<ATTRIBUTION_POLICY>>`) consistent with that. The pipeline is built for human review: everything it produces is a draft or a Drive document.

## Notes

- Dedup state lives in n8n workflow static data, so it only persists when the workflow is active, not during manual test runs.
- A separate reply-drafting workflow lives in the `n8n-x-reply-drafter` repo.

## Author

Chance Dite, [chancedite.com](https://chancedite.com), [@chancedite](https://x.com/chancedite)

## License

All rights reserved. No license is granted to copy, modify or redistribute this code without permission. Viewing is welcome.
