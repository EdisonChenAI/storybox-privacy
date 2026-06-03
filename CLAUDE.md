# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is a minimal static website hosting the privacy policy for **宝宝故事盒子** (Baby Story Box), a Chinese-language mobile app that generates personalized AI bedtime stories for children with voice synthesis.

The entire codebase is a single file: `index.html`.

## No Build System

There are no build steps, package managers, test suites, or dependencies. To preview changes, open `index.html` directly in a browser.

## Content Conventions

- The page is written in **Simplified Chinese**.
- The "last updated" date near the top (`最后更新日期`) must be updated manually whenever content changes.
- Third-party service referenced: **Minimax** — used for AI story generation, voice cloning, and voice synthesis.
- Contact email listed: `kabuershop@gmail.com`
- The policy states that all story content and audio files are stored locally on the user's device and never uploaded to any server.

## Inline Styling

All CSS is contained in a `<style>` block in the `<head>`. The layout uses a centered, max-width-700px column with system font stack (`-apple-system, sans-serif`). Keep styling minimal and self-contained — no external stylesheets or JavaScript.
