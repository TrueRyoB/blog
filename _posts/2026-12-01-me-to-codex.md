---
layout: post
title: "me to codex: can you summarize the mistakes you made"
date: 2026-12-01
tags: [rant]
description: "this might help design a better harness with less human interventions."
---

You had to correct several avoidable assumptions I made:

- I treated acknowledgement as a replacement for the dashboard at first, instead of a separate, optional inbox reached from the sidebar.
- I over-generalized acknowledgement to every undated task. That blurred “arrived because it rang” with “available now,” which defeated the screen’s purpose.
- I designed cards around implementation data rather than decisions: list names, per-card capacity, numeric scale implications, and prominent ring-time presentation all added noise.
- I initially optimized completion for no reload by updating cards in place, but that broke the intended queue ordering. I should have preserved ordering with an optimistic local re-sort from the start.
- I made the completion transition too instantaneous, then added the pause inconsistently. The add-task pane closing before the transition finished was another sign I focused on mechanics rather than the perceived interaction sequence.
- I left 皿に乗せる dependent on an already-created plate, forcing an unnecessary prerequisite instead of letting the action create the first plate.
- I exposed cognitive-load controls even though they added friction and were not needed for the immediate workflow.
- My notification privacy implementation initially handled only the whole-task marker and missed inline spoiler spans. That was incomplete threat-modeling of the existing title syntax.
- I reported some fixes as complete based on compilation and logic without a full local GUI interaction test. The future-timed-task issue is the clearest example: I should have been more cautious about claiming behavioral completion.

The common failure was making product assumptions too quickly. The better standard here is: preserve the user’s mental model, minimize visible state changes, and validate the full interaction flow—not just the individual code path.
