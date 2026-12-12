---
name: Eleventy design rules
description: Eleventy design edit rules. Use when editing Eleventy source from Design Mode or for design changes in that stack.
trigger: manual
---
# Eleventy: Design Mode edit rules

Eleventy. Layouts and includes live in _includes/ (or src/_includes per the config's dir.input). Pages are Markdown or templates with front matter.
Change classes in the template markup; keep {% %} tags, {{ }} output and front matter intact.
Page text in Markdown files is content: edit the Markdown, not the layout.
