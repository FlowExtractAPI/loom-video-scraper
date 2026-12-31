[![Loom Scraper workflow](https://raw.githubusercontent.com/FlowExtractAPI/loom-video-scraper/main/image/Screenshot%20of%20Loom%20interface%20with%20scraper%20workflow%20visualization.png)](https://apify.com/dz_omar/loom-video-scraper?fpr=smcx63)

**[Loom Scraper](https://apify.com/dz_omar/loom-video-scraper?fpr=smcx63)** turns your **Loom videos into searchable, downloadable archives**: complete metadata, transcripts and comments from individual videos and entire folders, with the video file itself on request. Paste a Loom link and start. **1,000 videos cost $0.30, Apify usage included.**

Perfect for **content creators**, **educators** and **business teams** who need to archive, analyze or repurpose their Loom content without coding.

## What does Loom Scraper do?

- **Video metadata** — ID, title, description, thumbnails, creation date and duration of every video
- **Engagement** — views, reactions, comment count, and every comment **with its replies**
- **Transcripts** — the clean transcript text in every result, plus SRT, VTT, TXT or XML files with precise timestamps on request
- **Video files** — download as **MP4** (HD, with audio), or get a direct streaming link
- **Folders and libraries** — whole public folders, or your own Loom library with date filters and sorting
- **Resumable** — interrupted runs continue where they stopped, without repeating finished videos

### What data can you extract from Loom videos?

| Category | Fields |
|---|---|
| Video | `video.id`, `video.title`, `video.description`, `video.url`, `video.thumbnails`, `video.created_at`, `video.duration_seconds` |
| Engagement | `video.views`, `video.reactions`, `video.comments_count`, `comments` (with `replies`) |
| Creator | `video.owner`, `video.avatars` |
| Video file | `video.download.available`, `video.download.url`, `video.download.cdn_url`, `video.download.format`, `video.download.error` |
| Transcript | `transcript.text`, `transcript.download.url`, `transcript.download.format` |

### Why use Loom Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring** and **integrations** (Make, Zapier, n8n, webhooks) without managing infrastructure. Archive online courses and tutorial libraries, back up team presentations and meeting recordings, or build a searchable knowledge base from your video content.

## How to scrape Loom videos

1. Open [Loom Scraper](https://apify.com/dz_omar/loom-video-scraper?fpr=smcx63) in Apify Console.
2. Paste one or more Loom video or folder links into **Loom URLs**, one per line.
3. Turn on **Download Transcript Files** and pick a **Transcript Download Format** if you want subtitle files; the clean transcript text is always included.
4. Turn on **Download Video Files** for the MP4 file, or **Return Direct Video URL** for a link only.
5. For private videos or your own library, paste your Loom **Browser Cookies** (see [Do I need a Loom account?](#do-i-need-a-loom-account)).
6. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape Loom videos?

**1,000 videos cost $0.30, or $0.45 with transcripts, Apify's platform usage included.** You pay only for what is actually delivered, plus $0.00005 for each run.

| Price per 1,000 | No paid plan | Starter | Scale | Business and higher |
|---|---|---|---|---|
| Video scraped (metadata and all comments) | $0.30 | $0.30 | $0.27 | $0.24 |
| Transcript extracted (only when one is returned) | $0.15 | $0.15 | $0.135 | $0.12 |
| Video file downloaded (only when the file is stored) | $0.50 | $0.50 | $0.45 | $0.40 |

- **100 videos with transcripts** cost about **$0.045**, or **$0.036** on Business.
- Failed, deleted, private and password-protected videos are never charged.
- **Video files:** each download runs the [Universal File Downloader](https://apify.com/dz_omar/universal-downloader?fpr=smcx63) in your account, which is billed separately from this Actor. Want to avoid it? Use `returnVideoUrl: true` and download the link yourself.
- When your maximum run cost is reached, the run stops before starting a video it cannot pay for.

## Input and output examples

### Input

```json
{
  "url": [
    "https://www.loom.com/share/954d916643754027a3889fd5bf7f24dd",
    "https://www.loom.com/share/folder/FOLDER_ID"
  ],
  "downloadTranscript": true,
  "outputFormat": "srt",
  "downloadVideo": false,
  "returnVideoUrl": false
}
```

| Input field | Default | What it does |
|---|---|---|
| `url` | — | Loom video or folder links (see the supported links below) |
| `downloadTranscript` | `false` | Also store a subtitle/transcript file with a download link (the clean text is always included) |
| `outputFormat` | `"srt"` | `srt` (most compatible), `vtt` (HTML5 players), `txt` (clean text, no timestamps), `xml` (full structure with metadata) |
| `downloadVideo` | `false` | Store the video file (MP4, or WEBM for some 2019–2020 recordings) with a permanent download link |
| `returnVideoUrl` | `false` | Return a video link in `video.download.cdn_url` without storing the file |
| `includeAccountVideos` | `false` | Also process every video in your own Loom library (needs cookies) |
| `startDate` / `endDate` | — | Upload date range for your library (`YYYY-MM-DD`) |
| `videoSortOrder` | `"ASC"` | Library order: `ASC` oldest first, `DESC` newest first |
| `maxVideos` | `0` | Cap how many videos are processed (`0` = no limit) |
| `customCookies` | — | Your Loom browser cookies, for private videos and your library (stored encrypted) |
| `pollMultiplier` | `0.02` | Advanced: how long to wait while Loom prepares a private download |

### Supported links

Paste any of these into `url` — one per line, mixed freely:

| Link type | Example |
|---|---|
| Share link | `https://www.loom.com/share/954d916643754027a3889fd5bf7f24dd` |
| Share link with title or tracking | `https://www.loom.com/share/My-Demo-Video-954d9166...?sid=...` |
| Embed link | `https://www.loom.com/embed/954d9166...?hide_owner=true` |
| Short link | `https://www.loom.com/v/954d9166...` |
| Video ID only | `954d916643754027a3889fd5bf7f24dd` |
| Folder | `https://www.loom.com/share/folder/FOLDER_ID` |

The same video listed twice is processed once. Links that are not Loom video or folder links are skipped with a warning in the log.

### Output

[![Loom Scraper sample output](https://raw.githubusercontent.com/FlowExtractAPI/loom-video-scraper/main/image/Sample_Output.png)](https://apify.com/dz_omar/loom-video-scraper?fpr=smcx63)

### Video record

```json
{
  "video": {
    "id": "954d916643754027a3889fd5bf7f24dd",
    "title": "Product Demo",
    "description": "A quick tour of the new feature.",
    "url": "https://www.loom.com/share/954d916643754027a3889fd5bf7f24dd",
    "thumbnails": "https://cdn.loom.com/sessions/thumbnails/...",
    "created_at": "2025-07-11T09:47:40.065Z",
    "duration_seconds": "2m 3s",
    "views": 120,
    "reactions": 7,
    "comments_count": 2,
    "owner": "Jane Doe",
    "avatars": "https://cdn.loom.com/avatars/...",
    "download": {
      "available": true,
      "url": "https://api.apify.com/v2/key-value-stores/xxx/records/video-Product_Demo_954d9166...mp4?signature=abc",
      "direct_download": null,
      "cdn_url": "https://luna.loom.com/id/954d9166.../resource/hls/playlist.m3u8?Policy=...&Signature=...",
      "format": "mp4"
    }
  },
  "transcript": {
    "text": "Alright, this is the new feature. So what does it do...",
    "download": {
      "format": "SRT",
      "url": "https://api.apify.com/v2/key-value-stores/xxx/records/transcript-Product_Demo_954d9166....srt",
      "available": true
    }
  },
  "comments": [
    {
      "id": "100664080",
      "username": "John Smith",
      "content": "Great walkthrough!",
      "created_at": "2025-07-11T10:58:55.610Z",
      "replies": [
        {
          "id": "100664112",
          "username": "Jane Doe",
          "content": "Thanks!",
          "created_at": "2025-07-11T11:02:10.000Z"
        }
      ]
    }
  ]
}
```

### When a video file is not available

`video.download.available` is `true` only when the file was actually stored. Otherwise `video.download.error` explains why:

| `error` | Meaning |
|---|---|
| `NO_VIDEO_FILE` | Loom has no playable file for this video (never finished processing, or the source was removed) |
| `PRIVATE_VIDEO` | The video is private: add cookies from an account that can view it |
| `DOWNLOAD_FAILED` | The link was found but the file could not be stored (see the log) |
| `BUDGET_LIMIT` | Your maximum run cost was reached, so the file was not downloaded |

Deleted and password-protected videos are skipped with a clear message in the log.

### How `downloadVideo` and `returnVideoUrl` work together

| `downloadVideo` | `returnVideoUrl` | What happens |
|---|---|---|
| `false` | `false` | No video file or link |
| `false` | `true` | Video link only (**no** Universal Downloader run) |
| `true` | `false` | Video file stored, with a download link |
| `true` | `true` | Video file stored + the original Loom link in `cdn_url` |

The link in `cdn_url` is an **HLS playlist (`.m3u8`)** for most videos — it plays in VLC, ffmpeg or any HLS player — and a direct file link for older MP4/WEBM recordings. Links are signed and **expire after about 24 hours**. Save one with `ffmpeg -i "<link>" -c copy video.mp4`.

### Your own library, filtered by date

```json
{
  "includeAccountVideos": true,
  "downloadTranscript": true,
  "outputFormat": "vtt",
  "startDate": "2024-01-01",
  "endDate": "2024-12-31",
  "videoSortOrder": "DESC",
  "customCookies": [
    { "name": "connect.sid", "value": "s%3A123abc...", "domain": ".loom.com", "path": "/" }
  ]
}
```

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Universal Downloader](https://apify.com/dz_omar/universal-downloader?fpr=smcx63)** | Any File, Headers, Proxies & HLS to MP4 |
| **[YouTube Transcript & Metadata Extractor](https://apify.com/dz_omar/youtube-transcript-metadata-extractor?fpr=smcx63)** | Timestamped transcripts, full metadata & comments from any video or Short, also as a live API |
| **[Skool Scraper Pro](https://apify.com/dz_omar/skool-scraper-pro?fpr=smcx63)** | Skool communities by keyword: courses, lessons, posts, comments & video downloads |
| **[TikTok Transcript & Video Scraper](https://apify.com/dz_omar/tiktok-video-downloader?fpr=smcx63)** | SRT, Stats & No Watermark |
| **[Zoom Scraper](https://apify.com/dz_omar/zoom-scraper?fpr=smcx63)** | Downloader & Transcript |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Do I need a Loom account?

**Public videos and public folders need no account and no cookies.**

For **private or workspace-only videos**, and to scan **your own library** (`includeAccountVideos`), provide the cookies of a Loom account that can view those videos. The important cookie is `connect.sid`.

```json
{
  "customCookies": [
    {
      "name": "connect.sid",
      "value": "s%3A123abc...",
      "domain": ".loom.com",
      "path": "/",
      "secure": true,
      "httpOnly": true
    }
  ]
}
```

### How do I get my Loom browser cookies?

1. Install a cookie extension:

<table>
  <tr>
    <td align="center">
      <strong>
        <a href="https://cookie-editor.com/" target="_blank" rel="noopener noreferrer">🍪 Cookie-Editor Extension</a>
      </strong>
    </td>
    <td align="center">
      <strong>
        <a href="https://chromewebstore.google.com/detail/copy-cookies/jcbpglbplpblnagieibnemmkiamekcdg" target="_blank" rel="noopener noreferrer">📋 Copy Cookies Extension</a>
      </strong>
    </td>
  </tr>
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/FlowExtractAPI/loom-video-scraper/main/image/add_Cookie_Editor.gif" width="100%">
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/FlowExtractAPI/loom-video-scraper/main/image/add_Copy_Cookies.gif" width="100%">
    </td>
  </tr>
</table>

2. Go to loom.com and log in.
3. Use the extension to export your cookies as JSON.
4. Paste them into `customCookies`.

If private videos stop working, export fresh cookies — logging out of Loom invalidates them.

### Cookie security and encryption

- **Encrypted at rest**: `customCookies` is a secret input. Apify stores it encrypted and it is only decrypted inside your run.
- **Never logged or returned**: cookie values are never written to the log (not even in debug mode), the dataset, or any stored file.
- **Only sent to Loom**: cookies are used only for requests to loom.com. Video files are fetched with Loom's signed links, so your cookies are never passed to the Universal File Downloader.
- **Revoke any time**: logging out of Loom in the browser you exported from ends that session.

### What is the difference between account videos and individual URLs?

- **Account videos** (`includeAccountVideos: true`) processes **all videos in your Loom library**, with date filtering (`startDate`, `endDate`) and sorting (`videoSortOrder`). It needs your browser cookies.
- **Individual URLs** (the default) processes **only the links you provide**, in the order you list them. Date filters and sort order are ignored, and public videos need no login.

### How are video files downloaded?

Loom streams most videos in small pieces. The scraper hands the stream to the [Universal File Downloader](https://apify.com/dz_omar/universal-downloader?fpr=smcx63), which joins it into a single **MP4** file (with audio, at the best quality Loom offers, up to 1080p) without re-encoding. Some recordings from 2019–2020 exist only as **WEBM** and are delivered as WEBM (`format` tells you which). Short videos take seconds; a 45-minute video takes about 8 minutes.

**This Actor needs very little memory** — about 50 MB in every test — because the video work happens in that separate run. Its memory is fixed between **128 MB and 512 MB** (default 256 MB). Each download gets its own memory automatically: the scraper estimates the file size and starts the downloader with enough memory, capped at your Apify plan's limit:

| Apify plan | Universal Downloader max | Longest video that fits (typical) |
|------|--------------------------|-----------------------------------|
| **Free plan** | **4 GB** | about 60 minutes |
| **Paid plans** | **16 GB** | several hours |

If a download still runs out of memory, the scraper retries once with the next memory size; if your plan limit is already reached, the log explains what happened. [Learn more about Apify usage and resources](https://docs.apify.com/platform/actors/running/usage-and-resources).

### What happens if a run is interrupted?

Progress is saved after every video. If the platform restarts the run, it continues where it stopped without repeating — or re-charging — finished videos. One failing video never stops the rest of the run.

### Why did a video fail or come back without a transcript?

| Situation | What you see | What to do |
|---|---|---|
| Private or workspace-only video | `PRIVATE_VIDEO`, or the video fails | Export **fresh cookies** from a browser where you are logged in, from an account that can open the video, and check `connect.sid` is among them |
| Password-protected video | Skipped, with a message in the log | Not supported yet |
| Empty transcript | `transcript.text` is empty | Loom has no transcript for that video (no speech, transcription turned off by the owner, or an unsupported language) |
| Run timed out | The run stops before the last video | Raise the run timeout (default 1 hour) when downloading many or long videos |
| Out of memory on a download | `DOWNLOAD_FAILED` with an explanation in the log | The video may be too large for your plan's limit: [upgrade your plan](https://console.apify.com/billing/subscription), or use `returnVideoUrl: true` and download the link yourself |
| Large folders | Long runs | Use `maxVideos`, or split them into smaller batches |

### What does `pollMultiplier` do?

It is only used by a rarely needed fallback for private videos, when Loom has to prepare a file first; public videos never use it. Increase it (e.g. `0.05`) only if the log reports a timeout while waiting for Loom to prepare a download.

### Is it legal to scrape Loom videos?

Loom Scraper reads videos anyone with the link can watch, and private videos only with cookies from an account you are authorized to use. Transcripts and comments can contain names and other personal data, so handle results in line with GDPR, CCPA and the terms that apply to you. This is not legal advice.

### Can I use Loom Scraper in Make, Zapier, n8n or my own code?

Yes. Start runs and read results through the [Apify API](https://docs.apify.com/api/v2), the JavaScript and Python client libraries, or the Make, Zapier and n8n integrations.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data, or your own access** — reads videos anyone with the link can watch; private videos only with cookies from an account you are authorized to use.
- **Rate limiting** — one video at a time, with back-off between retries.
- **Data protection** — returns only what Loom shows for each video; no unauthorized data collection. Cookie values are never logged or stored.
- **Commercial use** — suitable for archiving, research and business intelligence.
- No affiliation with or endorsement by Loom or Atlassian is implied.

---

*Loom Scraper — by FlowExtract API. Turn any website into structured data.*
