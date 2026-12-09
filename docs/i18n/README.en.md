# Dimensional Drawing — Project overview

**English** | [日本語](README.ja.md) | [한국어](README.ko.md) | [简体中文](README.zh-CN.md)

This page is a project overview, not a complete translation. Follow the linked primary documentation for detailed commands and current behavior.

Dimensional Drawing is a pair of agent skills for turning UI components into measured technical sheets and animating those sheets. This repository is a fork of [enesozturk/dimensional-drawing](https://github.com/enesozturk/dimensional-drawing).

## What it provides

- Monochrome sheets describe padding, gaps, corner radii, layers, and placement using variables and labeled views.
- The drawing skill accepts references such as source files, Storybook stories, URLs, and screenshots; unknown dimensions remain `[TBD]`.
- The motion skill animates a finished sheet, with a Claude Motion path and a Playwright/ffmpeg headless adapter.

## Getting started

Read the [main README](../../README.md) and open the HTML examples before choosing a drawing or motion workflow. The [headless adapter guide](../../skills/dimensional-drawing-motion/adapters/headless/README.md) documents Node.js 18+, ffmpeg, dependency installation, and rendering commands.

## Support and limits

- The sheets focus on component structure; text content is deliberately omitted. Missing measurements must not be invented.
- The upstream README documents the Claude Motion and headless paths; other animation libraries are listed as untested. The original MIT license and attribution apply.

## Frequently asked questions

### Can I create a drawing from a screenshot?

The skill accepts screenshots as references. Any dimension that cannot be established from the reference must remain unknown rather than being presented as measured.

### Do I need Claude to render a video?

The repository also includes a headless adapter that uses Playwright, Chromium, and ffmpeg. Follow its own setup instructions; it is a separate rendering path.

## Documentation

- [README](../../README.md)
- [Drawing skill](../../skills/dimensional-drawing/SKILL.md)
- [Motion skill](../../skills/dimensional-drawing-motion/SKILL.md)
- [Headless renderer](../../skills/dimensional-drawing-motion/adapters/headless/README.md)
- [Examples](../../skills/dimensional-drawing/examples)
- [License](../../LICENSE)
