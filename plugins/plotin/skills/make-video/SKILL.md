---
name: make-video
description: Make a short AI video (product video, launch clip, ad) or a vertical mini-drama series with Plotin. Use when the user asks for a video, a product video, a promo clip, an ad, a short drama or series episodes, or mentions Plotin.
---

# Make a video with Plotin

Plotin turns a brief into a short video. Use the `plotin` MCP tools in this order:

1. **Plan (free).** Call `create_project` with the brief: what the video is for, who it's for, the look, and the
   frame shape if the user said one (16:9, 9:16 or 1:1). Show the user the plan (shots, length) and the prices it
   returns. Use `send_message` to change the plan if they want changes.
2. **Drafts (paid: $0.15 each).** Only after the user agrees to the price, call `make_drafts` with 1 to 4 drafts
   (suggest 2 to 4 so they can choose). Drafts take about 2 minutes: wait, then call `get_project`. Don't poll faster
   than every 20 seconds.
3. **Pick.** Show the draft links and let the user choose. Call `pick_draft` with the number.
4. **Final (paid).** Call `get_quote` (1080p by default, 720p is cheaper), tell the user the exact price, and only
   after they say yes call `render_final` with that price as `expected_usd`. It takes a few minutes; then call
   `get_project` and give the user the final video link and the `open_in_studio` link. `get_download_link` gives
   an .mp4 download.

## A series (vertical mini-drama with a fixed cast)

1. **Plan (free).** `create_project` with `kind: "series"` and the premise. The assistant writes the story bible,
   the cast and episode 1. Read it with `get_series`; change the story, cast or episodes with `send_message`.
2. **Each paid step:** call `series_price` (action `cast`, `frames`, `episode` or `retake`, plus the episode
   number), tell the user the price, and only after they say yes call `series_start` with that price as
   `expected_usd`. Suggest `frames` first (cheap shot pictures) so they can check faces and scenes before the clips.
3. **Episode.** `episode` makes every clip and joins them with sound and subtitles. Then `get_series` gives the
   episode video. `retake` redoes one shot (`what`: `frame` or `video`). `ads` cuts free ad clips from a made episode.

Rules:
- Never call `make_drafts`, `render_final` or `series_start` without the user's OK on the price. Both spend their Plotin credit.
- If a tool says the balance is too low, tell the user and give them https://plotin.io/ui/settings#credits.
- If the content check blocks a brief, tell the user plainly and suggest a different brief; don't try to get around it.
- `get_balance` shows the credit left. Planning, status, quotes and lists are free.
