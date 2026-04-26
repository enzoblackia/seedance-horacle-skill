# Seedance Horacle Skill

Claude.ai skill for generating ByteDance Seedance 2.0 motion graphics videos via the [Horacle](https://horacle.ai) MCP connector.

## What it does

- Full pipeline from screenshot to finished promo clip
- Text-to-video, image-to-video, reference-to-video
- Resolutions: 480p / 720p / **1080p**
- Liquid glass prompting templates (Apple Vision Pro aesthetic)
- iPad / MacBook / phone product reveal patterns
- Batch generation workflow with cost estimation in EUR/credits

## Install

Download the [`seedance-horacle.skill`](./seedance-horacle.skill) file and upload it to Claude.ai:

> Settings → Capabilities → Skills → Upload

The skill activates automatically when you ask Claude to generate a Seedance video, create motion graphics, build a liquid glass ad, or animate a screenshot.

## Requirements

- Claude.ai account with Skills feature enabled
- [Horacle MCP connector](https://auth.horacle.ai) configured in Claude.ai
- Horacle credit balance (1 credit = €0,005)

## Pricing reference

Costs charged by Horacle (per second of video):

| Resolution | `seedance-2` | `seedance-2-fast` |
|---|---|---|
| 480p | ~23 cr/s ≈ €0,115/s | ~18 cr/s ≈ €0,090/s |
| 720p | ~50 cr/s ≈ €0,250/s | ~40 cr/s ≈ €0,200/s |
| **1080p** | **153 cr/s = €0,765/s** | **153 cr/s = €0,765/s** *(flat)* |

At 1080p the rate is flat — `seedance-2-fast` saves nothing. Always use `seedance-2` at 1080p.

## Source

[`SKILL.md`](./SKILL.md) is the canonical source. [`seedance-horacle.skill`](./seedance-horacle.skill) is the packaged distributable (zip archive containing SKILL.md).

## License

MIT
