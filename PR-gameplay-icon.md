# docs: add a gameplay tank icon and standard README header

## Summary

Use the actual tank from the app's gameplay frame as the project icon. Follow the aws-auto-approve README header layout with a 200-pixel left-floated icon, grouped badges, light grey platform badges, and a cleared introduction.

## Type of change

Documentation and generated asset update.

## Motivation

See ISSUE-gameplay-icon.md. Stephen requested an angled tank icon and explicitly asked for an actual app image after rejecting generated artwork.

## Implementation

The maintained media example crops the tank from the same seeded game frame as docs/battlezone.png and uses nearest-neighbour scaling to retain the original pixels. make readme-media regenerates docs/battlezone-icon.png alongside the existing media. No AI artwork is included. Existing download documentation and support link are preserved.

## Validation

Regenerated media, inspected the icon, and checked the rendered README in a browser using GitHub's Markdown renderer. Checked Markdown, formatting, tests, and Clippy. The crop is a reusable PNG; this change does not alter native window or packaged executable icons.

## Contributor checklist

Use a signed Conventional Commit, include only task files, preserve unrelated workspace files, and submit through a pull request. No runtime or release changes are required.
