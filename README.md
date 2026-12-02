# Video Creator

A browser tool for short animated videos (15 or 30 seconds) for social media, built on Remotion templates with optional AI-written copy.

**Live demo:** https://remotion-video-creator-mu.vercel.app

## What it does

- Starts from one of five templates: Product Launch, Social Media Promo, Text Animation, Testimonial / Quote and Company Intro.
- Lets you edit the text of every scene and set the primary colour, accent colour and font style.
- Optionally writes the scene copy from a short concept description, using Claude through your own Anthropic API key. The templates work without a key.
- Previews the video live in the browser with the Remotion Player (16:9).
- Exports an MP4 video (720p or 1080p) or one PNG frame per scene as a ZIP download.

## How it works and where your data goes

The app is a static front end. There is no server of ours and no database. Rendering happens in your browser, not on a render server.

- The video is drawn by Remotion components in the Player. For export, the app captures frames from the preview, records them with the browser's `MediaRecorder` and converts the result to MP4 with `@remotion/webcodecs`. Nothing is uploaded.
- If you use the AI copy feature, your concept text and the chosen template are sent from your browser directly to the Anthropic API (`api.anthropic.com`) with your own API key. Anthropic processes that request under your account and its own terms.
- Your API key is stored in your browser's `localStorage` (key `agenticsis_video_creator_api_key`) and is sent only to Anthropic. Anyone with access to your browser profile can read it, so use a key with a spend limit and remove it on shared computers.
- Your project is held in memory in the open tab. It is not saved: refreshing or closing the tab erases it, so export what you want to keep.
- The page loads its fonts from Google Fonts, so Google sees an ordinary page request from your browser.
- The repository contains no analytics code.

## Run it locally

```bash
npm install
npm run dev      # development server
npm run build    # type-check and production build into dist/
npm run preview  # serve the production build
```

No environment variables are needed: the key, if you use one, is entered in the app. Node.js 18 or newer is recommended.

## Stack

React 19, TypeScript, Vite, Tailwind CSS, Remotion 4 (Player, transitions, shapes, WebCodecs), html-to-image, lucide-react. The AI copy feature calls the Anthropic Messages API with `claude-haiku-4-5-20251001`.

## Limitations

- Export is done in real time in the browser by capturing frames, so it takes about as long as the video and depends on your device. If the MP4 conversion fails or takes too long, the app falls back to a WebM file.
- Export needs a recent desktop browser with `MediaRecorder` and WebCodecs support; Chrome and Edge are the safest choice.
- Five fixed templates and 16:9 only. There is no timeline editor, audio track or custom media upload.
- Remotion has its own license terms for commercial use by companies. Check them before you use this code commercially.
- There are no automated tests.

## Status

Stable free tool. Issues are welcome; there is no feature roadmap.

## License

The code in this repository is licensed under [Apache-2.0](LICENSE). You may use, copy and change it.

This tool depends on [Remotion](https://www.remotion.dev), which is not open source and has its own license: free for individuals and small companies, while larger companies need a Remotion company license. Check https://www.remotion.dev/license before commercial use.

Built by Sofía Salazar Mora with Claude Code as pair programmer. A free tool by [Agenticsis](https://agenticsis.ch).
