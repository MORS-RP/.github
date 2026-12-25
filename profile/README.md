[![MORS — Measurable Open Roleplay Standard. Merge the walrus winks over a glass of cranberry mors.](./mors-header.svg)](https://mors-rp.org/)

**MORS is an open file standard for AI roleplay.** We’re building it so you can switch apps without rewriting your lorebooks and prompt presets, and see exactly what reaches the model on each turn.

[**MORS in two minutes**](https://docs.mors-rp.org/guides/start-here/) · [**Check a file in your browser**](https://docs.mors-rp.org/check/) · [**Read the docs**](https://docs.mors-rp.org/) · [**Join our Discord**](https://discord.gg/Ac4GGcUmqR)

## Where did the miller’s secret go?

In Harbor Town, the word `mill` triggers two lorebook entries. Why does the model know about *The Old Mill* but miss *The Miller’s Secret*?

The trace shows that the secret needs a slot called `hidden`. The preset leaves that slot out of the prompt, so the model never sees the secret.

[Follow the turn in the trace viewer →](https://docs.mors-rp.org/trace/#example=harbor-town)

## Explore the drafts

| Specification | Question |
| --- | --- |
| [Lore](https://docs.mors-rp.org/spec/lore/0.1/) | Which details about the world belong in this turn? |
| [Preset](https://docs.mors-rp.org/spec/preset/0.1/) | How does the app assemble the prompt? |
| [Logic](https://docs.mors-rp.org/spec/logic/0.1/) | How can a template respond to a player’s choices? |
| [Trace](https://docs.mors-rp.org/spec/trace/0.3/) | What reached the model, what got left out, and why? |

Did two apps handle the same file differently? [Tell us what happened](mailto:hello@mors-rp.org). A small example with fictional details is enough.

---

*Our walrus, **Merge**, reviews pull requests over a glass of cranberry mors. A wink means “ready to merge.”*
