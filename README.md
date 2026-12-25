# Persona Consistency Check

Verify that an AI persona/presenter asset stays the same person — and stays usable for its intended shots — across images, outfit variants, multi-angle reference sets, and generated clips.

Covers identity stability, shot usability (front-facing, mouth visible for speaking roles; intact full-body assets), multi-angle set checks, library-level curation without filler, and rights/provenance (generated or licensed likenesses only; explicit authorisation for user-supplied likeness/voice).

## What's inside

- `SKILL.md` — checks, workflow, anti-patterns, output format.

## Example

> Here are 12 candidate preset presenters with outfit variants. Run persona-consistency-check: flag identity drift, reject anything unusable for voiceover shots, and give me the coverage map of the final set.

Typical output: per-asset pass/reject with reasons, usable shot types, and a set-level duplicate/gap list.

## Install

Copy `SKILL.md` into your agent's skills directory, or paste it into your agent's instructions.

---

# 人设一致性检查（中文）

核查 AI 人设/出镜形象资产在图片、换装变体、多角度参考集与生成视频中是否始终是「同一个人」，且能胜任预定镜头。

覆盖：身份稳定性、镜头可用性（口播须正脸、嘴部可见；全身资产完整无畸变）、多角度集核查、形象库整体策展（不凑数）、权利与来源（预设须为生成的不存在的人或已授权肖像；用户上传形象/声音须明确授权确认）。

## 内容

- `SKILL.md` — 检查项、流程、反模式、产出格式。

## 示例

> 这是 12 个候选预设出镜人及换装变体。跑 persona-consistency-check：标出身份漂移，淘汰不能用于口播镜头的，给我最终形象集的覆盖图。

典型产出：逐资产通过/淘汰及理由、可用镜头类型、整集重复与缺口清单。

## 安装

将 `SKILL.md` 复制到你的智能体技能目录，或粘贴进智能体指令。

## License

Apache-2.0

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=persona-consistency-check).
