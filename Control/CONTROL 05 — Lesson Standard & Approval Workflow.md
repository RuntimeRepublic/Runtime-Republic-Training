CONTROL 05 — Lesson Standard & Approval Workflow

Version: 1.6
Date: 2026-12-20
Status: Draft — pending Human Engineer approval
Change: 1.6 states that a Short may stand alone without a lesson, essay or image (§2), at the Human Engineer's request. 1.5 requires a Spotify podcast episode and a YouTube video before a lesson is Published, adds a `Video:` header line, and plans Rumble as a later step (§3, §4, §7), at the Human Engineer's request. 1.4 adds a required `Disclaimer:` header line (§3, §7) at the Human Engineer's request. 1.3 keeps images in `Images/<course>/` instead of the lesson folder (§3, §5, §7). 1.2 offers three lesson lengths per series: Short, Standard and Long (§6), at the Human Engineer's request. 1.1 showed the supporting image at the top of the lesson page (§3, §5, §7).
Project: Runtime-Republic Training

---

# 1. Purpose

Defines what a lesson is, the header every lesson carries, and the steps a lesson
passes through from first draft to published podcast and video.

---

# 2. Core Principle

A lesson is written once and delivered many ways. The approved essay is the single
source: the podcast reads it exactly, word for word. Lessons teach the frameworks;
they never set framework rules (CONTROL 01 §6).

A Short (a vertical video of 16 to 90 seconds) is not a lesson. It may stand alone as a single
message, with no essay, lesson page or supporting image. Its facts still need a source, and the
Human Engineer still approves it before it is published. Short production steps live in
`docs/workflow.md` in the runtime-republic-videos repository.

---

# 3. Lesson Header

Every `lesson.md` starts with this block, before the essay text:

```
# <Lesson title>

![<Lesson title>](../../../Images/<course>/<image file>)   ← only once the image exists

Course: <course name>
Lesson: <NN> of <total>
Status: Draft | Review | Approved | Narrated | Published
Runtime: about <N> minutes
Image: Pending | <file name in Images/<course>/>
Podcast: Not recorded | Recorded <YYYY-MM-DD> | Recorded <YYYY-MM-DD> · <Spotify episode link>
Video: Not made | YouTube <video link> | YouTube <video link> · Rumble <video link>
Sources: None | <links to the canonical control documents the lesson teaches>
Approved by: — | <name>, <YYYY-MM-DD>
License: CC BY 4.0
Disclaimer: For entertainment and educational purposes only. Not legal or tax advice. Valid only as of the date approved or last checked; not valid after that date.

---
```

The essay text follows the `---` line. The image line sits in the header, above the `---`,
so the lesson page shows the picture with the essay while narration, which reads only the
text after `---`, is unchanged.

---

# 4. Status Workflow

```
Draft  →  Review  →  Approved  →  Narrated  →  Published
```

| Status | Meaning | Who may set it | Must be true |
|---|---|---|---|
| Draft | Being written | Anyone, including AI | Header complete |
| Review | Ready for the Human Engineer to read | Anyone, including AI | Header complete |
| Approved | Text is final | Human Engineer only | Image present; `Approved by` filled |
| Narrated | Podcast recorded from the approved text | Human Engineer only | Everything above; `Podcast: Recorded <date>` |
| Published | Released on RuntimeRepublic.com and BlueprintLiberty.com, as a Spotify podcast episode, and with a supporting YouTube video | Human Engineer only | Everything above; a Spotify episode link (`https://open.spotify.com/…`) on the `Podcast:` line; a YouTube link (`https://www.youtube.com/…` or `https://youtu.be/…`) on the `Video:` line |

Every lesson gets two delivery formats beyond the essay: a podcast on Spotify that reads the
approved text word for word, and a supporting video on YouTube. A Rumble copy of the video is
a later step: when it is posted, its link is added to the `Video:` line after the YouTube link.
Rumble is not yet required for Published; making it required needs a version bump of this
document.

Changing the text of an Approved lesson sends it back to Review, and any recording
made from the old text is withdrawn.

Approval authority: the Human Engineer is the sole approver until this document
names others.

---

# 5. Supporting Image

• Every lesson needs a supporting image before it can be Approved.
• The image lives in `Images/<course>/`, never in the lesson folder, and its file name is
  in the `Image:` line. Lesson folders hold text only, so a course folder stays small
  enough to add to a Claude Project as knowledge.
• Once the image exists, the header also shows it with
  `![<Lesson title>](../../../Images/<course>/<image file>)` under the title, so one link
  shows the picture and the essay together.
• `scripts/move-lesson-images.ps1` moves any image left in a lesson folder and updates
  the header link. Run it without `-Apply` first to see what it will change.
• BlueprintLiberty.com appears at the bottom center of the image, with
  RuntimeRepublic.com on the line directly below it.
• Full image standards (size, style, format) are deferred by the Human Engineer to
  Phase 1 (CONTROL 02).

---

# 6. Writing for the Ear

Lessons become podcasts, so they are written to be heard:

• Short sentences; plain words.
• No tables, footnotes or "see above" references inside the essay text.
• Each lesson ends with a short recap, so a listener can join at any lesson.
• Each series uses one of three lengths, at roughly 150 words a minute:
    – Short: about 3 minutes, 400–550 words.
    – Standard: 5–7 minutes, 850–1,000 words.
    – Long: 10–12 minutes, 1,500–1,800 words.

---

# 7. Edge Cases (must be checked)

| Case | Handling |
|---|---|
| Header line missing | `check-lessons.sh` fails |
| Status not one of the five values | `check-lessons.sh` fails |
| Approved or later with `Image: Pending` | `check-lessons.sh` fails |
| `Image:` names a file that is not in `Images/<course>/` | `check-lessons.sh` fails |
| An image file sits in a lesson folder | `check-lessons.sh` fails |
| `Image:` names a file but the header does not show it | `check-lessons.sh` fails |
| Approved or later with `Approved by: —` | `check-lessons.sh` fails |
| Narrated or later with `Podcast: Not recorded` | `check-lessons.sh` fails |
| Published without a Spotify episode link on the `Podcast:` line | `check-lessons.sh` fails |
| Published without a YouTube link on the `Video:` line | `check-lessons.sh` fails |
| `Video:` header line missing | `check-lessons.sh` fails |
| Lesson folder not named `NN-lowercase-title` | `check-lessons.sh` fails |
| `Disclaimer:` header line missing | `check-lessons.sh` fails |

---

# 8. Enforcement

`scripts/check-lessons.sh` checks every `Courses/*/*/lesson.md` against §3, §4, §5
and the naming rules in CONTROL 04 §3. `scripts/test-check-lessons.sh` proves the
check catches each edge case in §7. Both run in CI on every push and pull request.

Who set a status is checked by review, not by script: the pull request that moves a
lesson to Approved or later must be merged by the Human Engineer.

---

# 9. Relationship to Other Controls

• CONTROL 01 — Project Goal & Scope (authority of training material)
• CONTROL 02 — Development Phase Plan (image standards, podcasts)
• CONTROL 06 — Audio & Podcast Standard (how the Spotify episode is made and published)
• CONTROL 04 — Repository Structure (where lessons live, naming)
• CONTROL 08 — AI Development Interaction Protocol

---

# 10. Revision Policy

Changes require Human Engineer approval and a version bump with a one-line
`Change:` note under the header.

---

END OF DOCUMENT
