# RFI Writer: a free Claude skill for construction RFIs

Turn messy field notes, photos or a voice memo into a clean, answerable RFI, the way an experienced construction PM would write it.

**What it does**
- Writes a short subject line that names the location and the conflict
- Asks **one** specific, answerable question (never "please advise") and splits multi-question notes into separate RFIs
- Cites drawing sheets, details and spec paragraphs exactly, and **never invents them**. Missing references become bracketed blanks like `[SHEET E-201]`, listed at the end
- Frames a proposed solution as "Contractor proposes…" so the designer can just approve it
- Adds impact language that protects you ("reserves the right to submit for cost and schedule impact")
- Includes a needed-by date tied to the activity that's waiting

## Install

**Claude apps (web, desktop, mobile):** download [`rfi-writer.zip`](rfi-writer.zip), then open Settings > Capabilities > Skills, upload the zip and turn it on.

**Claude Code:** copy the `rfi-writer` folder into `~/.claude/skills/` (or your project's `.claude/skills/`).

Then just ask: *"Write an RFI from these notes: …"*

## Example

> **Notes:** "L2 grid C/4 the 24x12 duct hits the cable tray, tray is at 10'-6" per E-301, duct BOD 10'-4" per M-201. need answer by friday, electricians are there monday"

**Subject:** Level 2 gridline C/4: supply duct conflicts with cable tray elevation
**Question:** Can the cable tray at Level 2, gridline C/4 be lowered to [ELEV] to clear the 24x12 supply duct, or should the duct be rerouted?
**Background:** E-301 shows the cable tray at 10'-6" AFF. M-201 shows the 24x12 supply duct with a bottom at 10'-4" AFF at the same location. The two cannot occupy the same space as drawn…
*(full output also includes References, Proposed Solution, Impact, Needed By, Attachments and a "fill in before sending" list)*

## More skills for construction PMs

This is one of five skills in the **Construction PM Skill Pack**: Spec to Submittal Register, Daily Report, Change Order Review, and Meeting Minutes + Action Log.
👉 https://payhip.com/fieldpmtoolkit

## License

MIT for the RFI Writer skill in this repository. Outputs are drafts. Review every RFI before you send it.
