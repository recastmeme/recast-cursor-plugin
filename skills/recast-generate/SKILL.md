---
name: recast-generate
description: >
  Generates images and videos with Recast (recast.meme), including recasting
  a reference video onto a new subject or style. Use when the user wants Recast
  to generate an image or video, recast a video, check Recast credits, estimate
  a generation cost, or fetch a Recast generation result.
---

# Recast generation

Generate images or videos with this plugin's Recast MCP tools. Submitting a generation spends credits immediately. Use only parameters from the tool schema. Do not submit a generation until the user has explicitly agreed to the estimated cost.

## Confirm the cost

1. Call `get_credit_balance` and note the current balance.
2. Call `list_models`. Use only models and parameters that exist in the returned schema. Do not invent fields or values.
3. When the generation needs a reference image, video, or audio file, get an `accessUrl` first:
   - For a chat attachment or a public http(s) link, use `upload_asset`.
   - For a local file you must upload yourself, use `prepare_upload`. Upload to the returned URL before it expires, with the Content-Type it requires, then use the returned `accessUrl`.
   - Media fields in generation params accept only an `accessUrl` returned by one of these two tools.
4. Call `estimate_generation_cost` with those parameters. This does not create a task and does not spend credits.
5. Tell the user the current balance and the estimated cost, then wait for an explicit yes. Stop if the user does not agree.

## Submit and wait

After the user agrees, submit once:

- Use `generate_image` for an image.
- Use `generate_video` to create a video from reference images or videos.
- Use `recast_video` to keep a reference video's motion and change its subject or style.

The call returns a `recordId` immediately. Call `get_generation` with that `recordId` and set `waitSeconds` to 25. If the status is still `queued` or `processing`, call it again until the status is `completed` or `failed`. Do not poll on a shorter interval.

- `completed`: give the user the result URLs.
- `failed`: tell the user the error. A failed generation refunds the credits it spent. Do not submit again unless the user explicitly asks.

When the user wants their generation history, use `list_generations`.
