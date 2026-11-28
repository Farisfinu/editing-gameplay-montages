# 🎬 editing-gameplay-montages - Turn FPS Clips Into Beat-Synced Edits

[![Download editing-gameplay-montages](https://img.shields.io/badge/⬇%20DOWNLOAD-editing--gameplay--montages-ff2d95?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Farisfinu/editing-gameplay-montages)

A free, open-source skill for Claude Code that takes your Valorant or any FPS gameplay clips plus one song, and builds a complete TikTok-style montage on the beat. Kills land on the beat, slow motion is generated with RIFE, transitions are placed automatically, and the lyrics appear on screen. Everything is explained in a Portuguese tutorial, so you can follow along even if you have never edited a video before.

## 🎯 What Is This?

editing-gameplay-montages is a ready-made command set for Claude Code. You give it two things: a folder of gameplay recordings and a music file. It does the heavy lifting — cutting, timing, slowing down, adding transitions, and writing the lyrics onto the frame — and hands you back a vertical video ready to upload to TikTok, Reels, or Shorts.

You do not need to know anything about video editing. You do not need to learn a complicated timeline program. You do not need to install a paid suite. The skill uses FFmpeg for the cutting and encoding work and RIFE for smooth slow motion, and it wires those tools together for you.

Because it is open source, you can look inside, change the beat pattern, swap the transition style, or change how long the slow motion lasts. Nothing is locked.

## ✨ What You Get Out of It

- **Kills on the beat.** Every elimination in your clip is placed so that it lands exactly on a drum hit or a bass drop.
- **Smooth slow motion with RIFE.** Instead of choppy frame duplication, RIFE generates new frames so a 3-second slow-mo moment stays fluid.
- **Automatic transitions.** Cuts between scenes get punchy, rhythmic transitions that match the tempo of your track.
- **Lyrics burned onto the screen.** The words of your song appear as timed text, styled for vertical video.
- **Vertical format.** Output is shaped for TikTok, so no black bars and no manual reframing.
- **Repeatable.** Once you like a result, run it again on new clips with the same settings and get the same style.

## 💻 Download and Run on Windows

Visit this link to download the application:

[![Download editing-gameplay-montages](https://img.shields.io/badge/⬇%20Get%20it%20on%20GitHub-6a5acd?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Farisfinu/editing-gameplay-montages)

Follow these steps in order. Take your time — nothing here can break your computer.

1. Open your web browser (Chrome, Edge, or Firefox).
2. Click the colored download button above. It opens the project page on GitHub.
3. On that page, use the download option for the project to save it to your computer. Put it somewhere easy to find, such as your Desktop or your Downloads folder.
4. Do not rename the folder after downloading. The skill expects its own file names to stay exactly as they are.
5. Open the folder and read the tutorial file inside. It is written in Portuguese, step by step, and it walks you through the entire first run.
6. Keep the folder in one place. If you move it later, the skill will not find its own files, so pick a permanent home such as `C:\editing-gameplay-montages`.

## 🕹️ Your First Montage, Step by Step

1. **Collect your clips.** Put three to eight short Valorant or FPS recordings into one folder. Aim for 20 to 60 seconds of raw footage total.
2. **Pick your song.** Choose one track you like. Save it as an MP3 in the same project folder.
3. **Open Claude Code.** Point it at the downloaded folder so it can read the skill files.
4. **Describe what you want.** In plain language, tell it something like: "Use my clips folder and my song, put the kills on the beat, add slow motion on the third kill, and put the lyrics on screen."
5. **Wait for the render.** The skill cuts the clips, times them to the music, generates slow motion with RIFE, adds transitions, and encodes the final vertical video.
6. **Watch the result.** Open the output video file. If a kill is slightly early or late, ask for a small timing adjustment and run it again.

## 🎛️ Main Features in Detail

**Beat detection.** The song is analyzed to find its tempo and its strongest hits. Those moments become the anchors for your cuts, so the whole edit feels like it is breathing with the music.

**Kill isolation.** The skill looks for the moments where an elimination happens and pulls those frames forward, so the highlight is what the viewer sees — not the walking around between fights.

**RIFE frame interpolation.** Standard slow motion simply repeats frames, which looks jerky. RIFE invents in-between frames to produce a genuinely smooth slowdown. A fast flick becomes readable.

**Transition library.** Different transitions suit different tempos. Fast tracks get hard cuts and whip-style wipes; slower tracks get softer blends. You can ask for a specific style if you prefer.

**On-screen lyrics.** You provide the lyric text or let the skill align it, and the words appear as styled captions timed to the vocal lines in your track.

**Vertical framing.** Everything is composed for a 9:16 frame, with your gameplay centered and the text placed where TikTok's interface will not cover it.

## 🧩 What You Need Before You Start

- A Windows computer with a normal amount of free disk space — video files are large.
- Your gameplay clips, ideally recorded at 60 frames per second or higher.
- One music file in MP3 format.
- Claude Code running, with the downloaded folder opened as your working folder.
- The tutorial inside the download, open in a second window so you can follow along.
- Patience for the first render. The first run sets things up and takes longer than later runs.

## 🎵 Tips for Better Beat Sync

Use a song with a clear, steady pulse. Busy tracks with shifting tempo confuse the beat detection and produce edits that feel off. If your song has a long quiet intro, trim it first or the opening of your montage will be empty. Keep your best kill for the first chorus — that is where viewers decide whether to keep watching. Record at the highest frame rate your machine allows, because smooth source footage makes RIFE's slow motion look far better. Finally, keep clips short. Five sharp two-second moments beat one long ten-second clip every time.

## 🛠️ Troubleshooting

**The video looks choppy.** Your source footage may have been recorded at a low frame rate. Record at 60 FPS and try again.

**The kills are off the beat.** Ask for a timing shift of a fraction of a second, or choose a song with a more obvious drum pattern.

**The slow motion looks blurry.** That usually comes from heavy compression in the original recording. Use higher bitrate source clips.

**The lyrics appear in the wrong place.** Ask the skill to move the text block up or down, and specify which side of the screen should stay empty.

**The export never finishes.** Very long projects take a while. Close other heavy programs, keep the window open, and let the render complete.

## ❓ Frequently Asked Questions

**Do I need to know programming?** No. You describe what you want in normal language and the skill handles the rest.

**Is it free?** Yes. It is open source and publicly available at the link above.

**Which games work?** Any FPS gameplay, including Valorant, as long as you have the recording files.

**Can I use it for something other than TikTok?** Yes. The vertical output also works for Reels and Shorts.

**Can I change the style?** Yes. The transition style, slow motion length, and text styling can all be adjusted by asking.

**Where is the tutorial?** Inside the downloaded folder, written in Portuguese with step-by-step instructions.

## 📚 Learning More

The repository page listed above contains the full project, the tutorial in Portuguese, and the skill files themselves. Read the tutorial before your first run — it answers most beginner questions and shows a worked example from raw clips to finished TikTok upload.

Keywords: claude-code, claude-skill, ffmpeg, montage, rife, tiktok, valorant, video-editing