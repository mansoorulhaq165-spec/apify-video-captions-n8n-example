# Add captions to a video with n8n and Apify

A small n8n workflow example: submit a direct public HTTPS MP4/MOV URL in a form, add burned-in captions, optionally trim silence and center-crop to 9:16, then download the finished MP4 as binary data for your own storage or publishing step.

Disclosure: I built the [Apify Actor](https://apify.com/mansoorulha165/video-auto-captioner) this workflow calls, and Apify usage may cost money.

## What it does
- Caption styles: `hormozi`, `karaoke` or `minimal`
- Optional silence trimming
- Optional 9:16 center crop (does not track a speaker)
- Optional language code, or auto-detect
- Validates the result before downloading the MP4

## Limits
- Direct public HTTPS MP4/MOV file only — not a YouTube, TikTok or Drive viewing page
- Maximum 200 MB and 180 seconds
- Burned-in captions only: no transcript, SRT or VTT
- Private output link expires after 24 hours; output is scheduled for deletion after 2 days, so save the downloaded file promptly
- Caption quality depends on clear speech, accent and noise
- Test with a short clip first: the workflow runs synchronously and longer videos can time out

## Setup
1. Import `n8n-auto-caption-video-workflow.json` into n8n.
2. Create your own Apify API token in your Apify account.
3. In the **Run Apify caption Actor** node, add Header Auth: header name `Authorization`, value `Bearer YOUR_APIFY_TOKEN`.
4. Open the form trigger's test URL and submit a short direct MP4/MOV URL you have the right to process.
5. Connect your own Drive, Slack or publishing node after **Download captioned MP4** (the file is in binary field `data`).

## Feedback wanted
Is a form trigger useful for this, or would a Drive/storage trigger with asynchronous polling be the better example?
