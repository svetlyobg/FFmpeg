# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A personal command cheat sheet, not a software project. The only content is [README.md](README.md): ready-to-paste commands for **FFmpeg**, **yt-dlp** and **ExifTool**, with headings in Bulgarian. There is nothing to build, lint or test.

## Structure of README.md

- Three top-level sections, in this order: `# FFmpeg`, `# yt-dlp`, `# Exiftool`. FFmpeg and yt-dlp each start with a download link (`[Изтегли](...)`); sections are separated by `***`.
- Each recipe is a `##` heading in Bulgarian describing the task, followed by the command(s) as plain lines (not in code fences), one blank line between commands. A fenced block is used only for an explanatory note.
- Placeholders are written inline: `<URL>`, `<видео_линк>`, `input.mp4`, `bg.mkv`, etc.
- New recipes go under the matching tool's section (FFmpeg recipes after the last FFmpeg entry, before `***`).

## Commit conventions

- One recipe per commit; the commit message is the recipe's Bulgarian `##` heading, verbatim.
- Work directly on `main` (that is how all history was made).

## When adding or editing commands

- The target user is on Windows (PowerShell / cmd) and often needs output that plays on iPhone / QuickTime (H.264 + AAC in MP4, `-tag:v hvc1` for HEVC, `-movflags faststart`). Use double quotes for arguments; they work in both shells.
- Check a command is valid before adding it (e.g. no option left without its value, the codec matches what the heading promises).
