# Add captions, transcript and SRT to a video with n8n and Apify

A small n8n workflow example: submit a direct public HTTPS MP4/MOV URL in a form, add burned-in captions, optionally trim silence and center-crop to 9:16, then download the finished MP4 as binary data. The same result also includes the full transcript, SRT, VTT, timed segments and word timestamps when alignment is available.

Disclosure: I built the [Apify Actor](https://apify.com/mansoorulha165/video-auto-captioner) this workflow calls, and Apify usage may cost money.

## What it does
- Caption styles: `hormozi`, `karaoke` or `minimal`
- Optional silence trimming
- Optional 9:16 center crop (does not track a speaker)
- Optional language code, or auto-detect
- Validates the full result bundle before downloading the MP4
- Exposes `transcript`, `srt`, `vtt`, `segments` and `words` beside the MP4 binary

## Limits
- Direct public HTTPS MP4/MOV file only — not a YouTube, TikTok or Drive viewing page
- Maximum 200 MB and 180 seconds
- Private output link expires after 24 hours; output is scheduled for deletion after 2 days, so save the downloaded file promptly
- Caption and transcript quality depends on clear speech, accent and noise
- Word timestamps need alignment support for the language; otherwise segment timestamps are still returned
- Test with a short clip first: the workflow runs synchronously and longer videos can time out

## Setup
1. Import `n8n-auto-caption-video-workflow.json` into n8n.
2. Create your own Apify API token in your Apify account.
3. In the **Run Apify caption Actor** node, add Header Auth: header name `Authorization`, value `Bearer <your Apify token>`.
4. Open the form trigger's test URL and submit a short direct MP4/MOV URL you have the right to process.
5. Connect your own Drive, Slack or publishing node after the download step. The MP4 is in binary field `data`; transcript/SRT/VTT fields stay on the same item.

## Feedback wanted
Is a form trigger useful for this, or would a Drive/storage trigger with asynchronous polling be the better example?
