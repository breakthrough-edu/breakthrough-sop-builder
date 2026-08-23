# Breakthrough SOP Builder

**The process is already in your head. This gets it onto paper without asking you to write.**

A Claude Code skill that turns one process a business owner performs by feel into a document a new hire can follow on their second day. It runs as a conversation in six beats, roughly 40 to 60 minutes, and you can stop anywhere: the next session picks up exactly where you left off.

## Install

```bash
npx skills add breakthrough-edu/breakthrough-sop-builder
```

Then open Claude Code and say:

> write an SOP for how we handle a new order

## The six beats

1. **You talk.** Describe the process out loud. Nothing interrupts you, nothing gets organized while you speak.
2. **I organize.** A structure comes back, with the uncertain parts marked. Then the holes get filled one question at a time, never a list of five.
3. **We draw it.** A swimlane map opens in your browser: rows are people, columns are stages, every arrow says which system the work lands in.
4. **You fix it.** You look at the picture and correct it. Correcting is far easier than describing, which is the whole reason the picture exists.
5. **Holes poked.** A fresh reader, with no memory of the last four beats and nothing to agree with, reads the map cold and proposes at most five findings. You rule on each one.
6. **We lock it.** Every step is checked for a verb and a visible finished thing, then it becomes a step-by-step RACI table with the map filed beside it.

## What you end up with

One markdown note with frontmatter a machine can query, a RACI table with a "done looks like" column, and three honest sections at the bottom: what only the owner can do, the special cases, and what is still unresolved. Beside it sits the swimlane map as an HTML file, for the people who would rather look than read.

Findings you declined are written down too, not dropped. They are still there the next time anyone opens the file.

## Requirements

- [Claude Code](https://claude.com/claude-code)
- A browser, for looking at the map
- A second-brain vault is optional. With one, the SOP files itself in the right place and keeps the process menu current. Without one, the skill asks for the context it cannot read and files everything into a folder you choose.

## License

MIT. Built and maintained by [Breakthrough EDU](https://github.com/breakthrough-edu).

This skill directs an AI agent running on your machine to read and modify your own files. Review what it proposes before approving it, keep backups of anything you care about, and note that everything here is provided as is, without warranty of any kind (see LICENSE).
