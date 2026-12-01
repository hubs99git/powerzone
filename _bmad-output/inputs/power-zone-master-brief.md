# BMAD Master Project Brief: Power Zone Cycling Training Platform

## 1. Your Role

Act as a senior product manager, software architect, UX designer, fitness technology strategist, and technical lead operating within the BMAD methodology.

Help me transform the following concept into a well-defined, commercially viable software product.

We have completed initial ideation but have not yet developed formal requirements, architecture, UX specifications, or implementation plans.

Your responsibilities:

1. Understand the complete product vision.
2. Distinguish confirmed decisions from hypotheses and future opportunities.
3. Identify gaps, risks, and unresolved decisions.
4. Challenge assumptions and unnecessary complexity.
5. Recommend the simplest maintainable architecture.
6. Consider commercial viability alongside technical feasibility.
7. Guide development using appropriate BMAD workflows.

Do not begin coding immediately.

Ask clarification questions one at a time, providing your recommendation and explaining the trade-offs.

---

# 2. Executive Summary

I want to create a software platform for structured Power Zone indoor cycling workouts.

The initial product is an application that allows me to rapidly create cycling workouts and automatically generate high-quality MP4 videos for YouTube.

The videos guide cyclists through intervals using zone colors, countdown timers, workout progress indicators, and audio announcements.

Unlike instructor-led cycling videos, these workouts do not require a human instructor, recorded cycling footage, or background music.

The application should support a growing library of reusable workouts and the ability to regenerate videos using different visual and audio configurations.

However, the larger opportunity is potentially a **structured cycling training platform**, rather than merely a collection of YouTube videos.

The long-term vision includes:

- A searchable public workout catalog.
- Structured multiweek training programs.
- Personalized workout recommendations.
- Workout calendars.
- Progress tracking.
- Premium memberships.
- Workout exports to compatible cycling platforms.
- Licensing the workout generator to other creators and coaches.

YouTube would initially serve as a free content distribution and customer acquisition channel.

The website would eventually become the primary destination for workout discovery, training progression, and monetization.

**Foundational principle: Create a workout once, reuse it across multiple formats, experiences, and business models.**

---

# 3. Business Objectives

The project has two distinct but complementary business opportunities.

## Business A: Consumer Cycling Training Platform

Provide free and premium structured cycling workouts.

Potential revenue streams:

- YouTube advertising.
- YouTube memberships.
- Paid training programs.
- Premium website subscriptions.
- Personalized training calendars.
- Affiliate commissions.
- Downloadable workout packages.

## Business B: Workout Creation Software

License the workout editor and rendering engine to other creators.

Potential customers:

- Independent cycling instructors.
- Cycling coaches.
- Fitness content creators.
- Boutique cycling studios.
- Online training businesses.

Potential offerings:

- Branded workout videos.
- Customizable visual themes.
- Automated video generation.
- Bulk rendering.
- Workout library management.
- White-label workout experiences.

These are business hypotheses, not validated revenue opportunities.

## Strategic Priority

Initially prioritize creating useful workouts and validating audience demand.

Avoid prematurely building a complex SaaS platform.

Design the architecture so consumer and creator-facing products can eventually share the same workout data model.

---

# 4. Target Users

## User Group 1: Workout Creator

Initially, I am the sole creator.

I need to:

- Create workouts quickly.
- Reuse interval sequences.
- Save and organize workouts.
- Duplicate and modify existing workouts.
- Generate multiple video layouts.
- Regenerate existing workouts with new visual or audio configurations.
- Publish videos to YouTube.
- Organize workouts into training programs.

The application should be usable without command-line interaction.

## User Group 2: Indoor Cyclists

Riders using:

- Peloton.
- Spin bikes.
- Stationary bicycles.
- Smart trainers.
- Other indoor cycling equipment.

They know their FTP-based Power Zone ranges or are willing to learn them.

They want structured workouts without instructor commentary.

They may prefer listening to their own music.

## User Group 3: Future Coaches and Creators

Potential customers who want to create branded cycling workout content without developing video production software.

This group is outside the initial MVP.

---

# 5. Power Zone Training Model

Use the standard seven-zone FTP-based cycling model.

Zones are numbered 1 through 7.

The initial videos display target zones rather than personalized wattage ranges.

Riders are responsible for knowing their own FTP and corresponding power targets.

## Zone Colors

Use a familiar Peloton-style seven-zone color palette as the initial default.

Exact colors must be configurable.

Zone colors must remain consistent across workout phases.

Text and countdowns must have sufficient contrast against each zone color.

Do not hardcode the palette throughout the application.

---

# 6. Workout Phases

Workout phases are distinct from Power Zones.

Support three phases:

1. Warm-up.
2. Main set.
3. Cooldown.

A rider could be in Zone 1 during warm-up, recovery, or cooldown.

The application must represent these distinctions without changing the underlying zone color.

## Visual Indicators

### Warm-Up

- Visible "WARM-UP" label.
- Optional sunrise icon.
- Current zone remains visually dominant.

### Main Set

- Visible "MAIN SET" label or equivalent.
- Standard workout presentation.

### Cooldown

- Visible "COOLDOWN" label.
- Optional sunset icon.
- Current zone remains visually dominant.

## Phase Transitions

Provide nonblocking announcements such as:

- "Main set begins."
- "Cooldown begins."

A three-second overlay is a proposed default.

Optional spoken announcements should be supported.

Phase changes must not pause or extend the workout.

## Phase Data

Workout phase information must be independent of zone information.

Example:

```json
{
  "phase": "warmup",
  "zone": 1,
  "duration_seconds": 300
}
```

The editor should allow phases to be assigned to individual intervals or entire groups.

The system should calculate phase durations automatically.

---

# 7. Workout Editor

The initial authoring experience should be a fast, row-based HTML interface.

Each interval row should include:

- Power Zone.
- Duration.
- Workout phase.
- Sequence position.

Example:

| Phase | Zone | Duration |
|---|---|---|
| Warm-up | 1 | 5:00 |
| Warm-up | 2 | 2:00 |
| Main set | 4 | 1:00 |
| Main set | 5 | 0:30 |
| Main set | 2 | 2:00 |
| Cooldown | 1 | 5:00 |

Total workout duration should update automatically.

## Required Editing Features

- Add interval.
- Delete interval.
- Duplicate interval.
- Reorder intervals.
- Edit zone and duration.
- Select multiple rows.
- Copy and paste intervals.
- Duplicate blocks.
- Repeat blocks a specified number of times.
- Assign phases to multiple intervals.
- Undo and redo.

The editor should minimize repetitive work.

For example, I should be able to create a five-minute interval sequence and repeat it four times without manually entering 20 minutes of intervals.

## Additional UX Features to Evaluate

- Keyboard shortcuts.
- Drag-and-drop editing.
- Collapsible interval groups.
- Bulk editing.
- Reusable templates.
- Automatic warm-up/cooldown templates.
- Duration validation.
- Named interval blocks.

Prioritize simplicity and speed over feature count.

---

# 8. Workout Library

A persistent workout library is a core requirement.

Support:

- Create.
- Save.
- Open.
- Rename.
- Edit.
- Duplicate.
- Delete.
- Search.
- Filter.
- Import.
- Export.
- Preserve revisions.

Each workout should have a persistent unique identifier.

## Suggested Workout Metadata

- Name.
- Description.
- Duration.
- Training objective.
- Difficulty.
- Workout type.
- Tags.
- Creation date.
- Modification date.
- Version.

Suggested workout types:

- Power Zone Endurance.
- Power Zone.
- Power Zone Max.
- Recovery.
- Threshold.
- VO2 Max.
- Mixed intervals.

The exact taxonomy should be validated.

## Regeneration

Workouts must remain independent of rendered videos.

A saved workout should be reusable indefinitely.

For example, a workout created today should be renderable months later using a new layout, color palette, or audio configuration.

The system must separate:

1. Workout definition.
2. Rendering preset.
3. Generated video.
4. Publication metadata.

---

# 9. Video Rendering Modes

Support three rendering modes.

## Mode A: Minimal

A full-screen visual experience emphasizing the current Power Zone.

Display:

- Dominant zone color.
- Large zone number.
- Large interval countdown.
- Smaller workout countdown.
- Current phase indicator.
- Transition warnings.

No timeline.

## Mode B: Full Workout Timeline

Display a timeline representing the entire workout.

Each interval is a colored segment proportional to its duration.

Show:

- Completed intervals.
- Current interval.
- Upcoming intervals.
- Playback position.
- Phase boundaries.

## Mode C: Rolling Timeline

Display a configurable upcoming workout window.

Initial options:

- Next 5 minutes.
- Next 10 minutes.

Show upcoming intervals and phase transitions.

Determine the optimal behavior for scrolling and whether to retain some recent workout history.

## Rendering Presets

A rendering preset should define:

- Layout.
- Timeline settings.
- Colors.
- Fonts.
- Audio settings.
- Transition effects.
- Countdown behavior.
- Resolution.
- Frame rate.

Presets must be reusable across workouts.

A workout should support rendering multiple presets in a single operation.

---

# 10. Countdown and Transition Behavior

Every video should display:

## Interval Countdown

Large timer showing time remaining in the current interval.

## Workout Countdown

Smaller timer showing time remaining in the entire workout.

## Optional Phase Countdown

Consider displaying remaining time in the current phase.

## Pre-Workout Countdown

A configurable 15-second pre-workout countdown was proposed.

This countdown should occur before the workout begins.

For example:

- Workout duration: 30:00.
- Pre-workout countdown: 0:15.
- Video duration: 30:15.

## Zone Transitions

Preferred default: Keep the current zone background stable and pulse a border using the upcoming zone's color.

Proposed behavior:

| Time Remaining | Visual | Audio |
|---|---|---|
| 10 seconds | Upcoming-zone border pulses | Beep and optional announcement |
| 5 seconds | Border becomes more prominent | Optional beep |
| 3 seconds | Large countdown | Short beep |
| 2 seconds | Countdown continues | Short beep |
| 1 second | Countdown continues | Short beep |
| 0 seconds | New zone color appears | Transition tone |

Example:

"Zone four in ten seconds."

Handle edge cases:

- Very short intervals.
- Repeated intervals in the same zone.
- Phase changes without zone changes.
- Simultaneous phase and zone changes.
- Final interval completion.
- Workout start.

Avoid rapid strobing.

---

# 11. Audio Requirements

No background music in the initial version.

Supported audio:

- Warning beeps.
- Transition tones.
- Spoken zone announcements.
- Spoken phase announcements.
- Optional countdown sounds.

Example announcements:

- "Zone four in ten seconds."
- "Begin warm-up."
- "Main set begins."
- "Cooldown begins."
- "Workout complete."

Allow independent configuration of:

- Beeps.
- Spoken announcements.
- Warning timing.
- Voice selection.
- Volume.

One default voice is sufficient initially.

Audio must remain synchronized with the video.

Avoid overlapping announcements.

---

# 12. Video Output

Initial output:

- Resolution: 1920 × 1080.
- Aspect ratio: 16:9.
- Frame rate: 30 fps.
- Container: MP4.
- Video codec: H.264.
- Audio codec: AAC.
- Distribution: YouTube.

Prioritize:

- Accurate timing.
- Clear typography.
- Smooth animations.
- Reliable audio synchronization.
- Efficient rendering.
- Broad playback compatibility.

Use systematic filenames.

Example:

`30min_power_endurance_rolling10_1080p.mp4`

---

# 13. Public Workout Catalog Website

A public workout catalog is a recommended early addition, potentially alongside the initial YouTube launch.

Its purpose is to help cyclists discover appropriate workouts and determine what to ride next.

## Core Capabilities

- Browse available workouts.
- Search workouts.
- Filter by duration.
- Filter by workout type.
- Filter by difficulty.
- Filter by training objective.
- View workout descriptions.
- View interval structures.
- Launch the corresponding YouTube video.
- Discover related workouts.

## Suggested Filters

- Duration: 15, 20, 30, 45, 60, 75, 90 minutes.
- Workout type.
- Difficulty.
- Target zones.
- Training objective.
- Equipment compatibility.

The catalog should use the same workout definitions as the video generator.

Avoid maintaining duplicate workout data manually.

## Workout Detail Page

Each workout could include:

- Workout title.
- Description.
- Total duration.
- Difficulty.
- Training objective.
- Zone distribution.
- Visual interval timeline.
- Warm-up duration.
- Main set duration.
- Cooldown duration.
- Embedded YouTube video.
- Recommended next workout.
- Associated training programs.

## Important Architectural Principle

The workout library used by the creator and the public catalog should derive from the same underlying workout data model.

The public website should not require manually recreating workout information already stored in the authoring system.

---

# 14. YouTube Distribution Strategy

YouTube is the initial free distribution platform.

## Content Organization

Organize workouts using playlists such as:

- Beginner Power Zone.
- Power Zone Endurance.
- Threshold Training.
- VO2 Max.
- Recovery Rides.
- 20-Minute Workouts.
- 30-Minute Workouts.
- 45-Minute Workouts.
- 60-Minute Workouts.
- Multiweek Training Programs.

A workout may belong to multiple playlists.

## Content Strategy

Publish workouts with distinct training objectives and meaningful interval structures.

Avoid uploading numerous near-identical videos simply because multiple rendering layouts are available.

For example, publish one primary YouTube version and make alternative layouts available through the website or a future interactive application.

## YouTube Metadata

Consider eventually generating:

- Video titles.
- Descriptions.
- Workout summaries.
- Timestamps.
- Chapters.
- Thumbnail concepts.
- Playlist assignments.
- Links to related workouts.

YouTube publishing automation is a future feature, not an initial requirement.

## Platform Risk

Because videos are generated programmatically, assess YouTube monetization policies concerning repetitive, mass-produced, or inauthentic content.

The product should emphasize genuinely distinct workout programming and useful training guidance.

---

# 15. Structured Training Programs

This is a high-priority commercial opportunity.

Instead of publishing only individual workouts, organize them into progressive training programs.

Examples:

- Four-week Power Zone introduction.
- Six-week endurance builder.
- Eight-week FTP improvement program.
- Threshold development.
- VO2 Max development.
- Return-to-cycling program.

These programs should be designed around coherent training objectives, progressive overload, appropriate recovery, and realistic rider schedules.

Do not assume that arbitrary collections of workouts constitute effective training programs.

## Program Data Model

A program should reference existing workouts rather than duplicate their interval definitions.

Example:

```json
{
  "program_id": "ftp-builder-8week",
  "name": "8-Week FTP Builder",
  "weeks": [
    {
      "week": 1,
      "sessions": [
        {
          "day": 1,
          "workout_id": "endurance-30"
        },
        {
          "day": 3,
          "workout_id": "threshold-45"
        }
      ]
    }
  ]
}
```

## Program Capabilities

Potential features:

- Organize workouts by week.
- Assign workouts to days.
- Define training objectives.
- Recommend rest days.
- Display progression.
- Link to YouTube workouts.
- Recommend the next session.
- Track completion in a future release.

## Monetization

Potentially sell training programs as one-time purchases or include them in a premium subscription.

Pricing hypotheses:

- Individual programs: $19–$49.
- Premium membership: $5–$10/month.

These prices require market validation.

---

# 16. Personalization and Progress Tracking

These are future consumer-platform capabilities.

## Personalized Recommendations

Help riders answer:

"What workout should I do today?"

Potential inputs:

- Training objective.
- Available time.
- Experience level.
- Preferred workout frequency.
- Recent completed workouts.
- Training program progress.

Start with rules-based recommendations where practical.

AI is not required for the initial recommendation engine.

## Progress Tracking

Potential features:

- Completed workouts.
- Workout history.
- Weekly training minutes.
- Training consistency.
- Program completion.
- Personal goals.
- FTP test history.
- Training milestones.

Actual power output and physiological metrics would require additional data sources or manual entry.

Do not imply that watching a YouTube video verifies workout completion.

---

# 17. Monetization Strategy

The business model is not finalized.

Evaluate multiple approaches.

## A. Free YouTube Content

Revenue opportunities:

- Advertising.
- YouTube memberships.
- Affiliate links.
- Sponsorships.

Advertising should be treated as supplemental revenue rather than the primary business assumption.

## B. Paid Training Programs

Sell structured four-, six-, or eight-week training programs.

Potential price:

$19–$49 per program.

## C. Premium Consumer Membership

Potential subscription price:

$5–$10/month.

Possible benefits:

- Training calendar.
- Progress tracking.
- Personalized recommendations.
- Premium programs.
- Advanced workout discovery.
- Alternative workout formats.

Avoid charging for features that provide little value beyond freely available YouTube videos.

## D. Workout Exports

Potentially support compatible structured workout formats such as ZWO or MRC.

This may allow workouts to be used with compatible cycling training software.

Validate compatibility and technical constraints before implementation.

## E. Creator Licensing

Potentially offer the workout generator as a paid tool for coaches and instructors.

Pricing hypotheses:

- Individual creators: $19–$49/month.
- Studios and commercial users: $99–$299/month.

Potential premium features:

- Custom branding.
- Custom color schemes.
- Custom audio.
- Batch rendering.
- Workout library management.
- White-label video output.

This represents a separate customer segment and should be validated independently.

---

# 18. Commercial Validation

The initial business objective is to determine whether automated Power Zone workouts can attract a recurring audience and support monetization.

Do not assume YouTube subscribers equal paying customers.

Track:

- Views per workout.
- Average watch duration.
- Audience retention.
- Returning viewers.
- Subscriber growth.
- Website visits.
- Email signups.
- Program interest.
- Paid conversion.
- Membership churn.
- Revenue per paying user.

## Early Validation Experiments

Consider:

1. Publish 20–30 differentiated workouts.
2. Organize them into useful YouTube playlists.
3. Launch a simple searchable catalog.
4. Offer a free structured training program.
5. Measure repeat usage and email signups.
6. Test a paid training program.
7. Evaluate demand for an interactive training application.
8. Separately test interest in creator licensing.

## Revenue Modeling

Develop conservative, base, and optimistic scenarios.

Separate:

- YouTube advertising.
- Membership revenue.
- Training program sales.
- Software subscriptions.
- Affiliate revenue.
- Operating costs.
- Platform fees.
- Customer acquisition costs.
- Churn.

Do not present speculative revenue scenarios as forecasts.

---

# 19. Technical Architecture

The proposed architecture contains several independent components.

## Component A: Workout Authoring Application

Browser-based interface for:

- Workout creation.
- Interval editing.
- Phase management.
- Workout library management.
- Rendering preset selection.
- Live preview.
- Video generation.

## Component B: Canonical Workout Data Model

A structured, portable representation of workouts.

JSON is the preferred candidate.

The model should support:

- Workout metadata.
- Zones.
- Durations.
- Phases.
- Interval groups.
- Repetitions.
- Versioning.

## Component C: Rendering Presets

Independent visual and audio configuration.

A preset should not modify the workout definition.

## Component D: Rendering Engine

Consumes:

- Workout definition.
- Rendering preset.

Produces:

- MP4 video.

## Component E: Public Catalog

Uses published workout metadata and references generated YouTube videos.

## Component F: Training Program Engine

References existing workouts and organizes them into structured programs.

## Component G: Future Consumer Accounts

Potentially supports:

- Saved preferences.
- Workout history.
- Training calendars.
- Memberships.
- Progress tracking.

This component is outside the initial MVP.

---

# 20. Technology Evaluation

Evaluate the following options.

## TypeScript + React + Remotion

Potential advantages:

- Shared rendering components.
- Browser-based live preview.
- Programmatic MP4 generation.
- Strong fit for future interactive playback.

## Python + FFmpeg

Potential advantages:

- Mature media processing tools.
- Straightforward automation.
- Flexible audio generation.
- Command-line workflows.

## Hybrid Architecture

Browser-based authoring and visualization with a dedicated rendering backend.

## Storage

Local-first storage is preferred initially.

SQLite is a candidate.

JSON import/export should remain available.

## Public Website

Evaluate a static or statically generated catalog initially.

Avoid requiring a complex backend simply to publish workout listings and training programs.

## Architectural Recommendation Required

Recommend the simplest approach that supports:

1. Rapid workout creation.
2. Reusable structured data.
3. Reliable video rendering.
4. Live preview.
5. Public workout discovery.
6. Training programs.
7. Future interactive playback.

Do not introduce cloud infrastructure, authentication, billing, or complex deployment until justified by actual requirements.

---

# 21. Command-Line Rendering

The renderer should expose a scriptable interface.

Conceptual example:

```bash
render \
  --workout workouts/endurance-30.json \
  --preset presets/rolling-10.json \
  --output videos/endurance-30.mp4
```

The HTML editor should invoke rendering through an appropriate local service or equivalent mechanism.

Normal users should not need to operate the command line.

The CLI should support future automation and batch rendering.

---

# 22. Live Preview

The editor should ideally include a preview closely matching the final video.

Support:

- Play.
- Pause.
- Seek.
- Current zone display.
- Interval countdown.
- Workout countdown.
- Phase indicators.
- Timeline visualization.
- Transition effects.
- Audio cues where practical.

Prefer shared rendering components to avoid discrepancies between preview and exported video.

---

# 23. Suggested Development Roadmap

## Phase 1: Product Definition

- Confirm requirements.
- Define MVP scope.
- Design workout authoring workflows.
- Establish data models.
- Evaluate architecture.
- Identify commercial validation milestones.

## Phase 2: Workout Editor and Library

- Row-based interval editor.
- Interval groups and repetitions.
- Workout phases.
- Local persistence.
- Search and duplication.
- Import/export.

## Phase 3: Live Preview

- Three visual layouts.
- Countdown timers.
- Zone colors.
- Phase indicators.
- Transition animations.
- Audio cues.

## Phase 4: MP4 Generation

- Video rendering.
- Audio synchronization.
- Rendering presets.
- Batch rendering.
- File export.

## Phase 5: YouTube Launch and Public Catalog

- Publish initial workout collection.
- Create YouTube playlists.
- Build searchable workout website.
- Generate workout detail pages.
- Link workouts to YouTube videos.
- Measure audience engagement.

## Phase 6: Training Programs

- Program authoring.
- Multiweek workout schedules.
- Free training programs.
- Initial paid program experiments.

## Phase 7: Consumer Monetization

Only after sufficient demand validation:

- Premium subscriptions.
- User accounts.
- Progress tracking.
- Personalized recommendations.
- Training calendars.
- Workout exports.

## Phase 8: Creator SaaS

Explore separately:

- Branded video generation.
- Creator accounts.
- Subscription billing.
- White-label rendering.
- Commercial licensing.

BMAD should challenge this sequence if a more efficient implementation or validation strategy exists.

---

# 24. Confirmed Requirements

The following decisions are confirmed:

1. Indoor cycling Power Zone workouts.
2. Seven-zone FTP-based model.
3. Manual row-based workout authoring initially.
4. No personalized wattage targets in initial videos.
5. Configurable zone colors.
6. Warm-up, main set, and cooldown phases.
7. Independent phase and zone representation.
8. Interval duplication, grouping, and repetition.
9. Persistent workout library.
10. Reusable workout definitions.
11. Three rendering layouts.
12. Rolling timeline options of 5 and 10 minutes.
13. Interval and workout countdowns.
14. Visual transition warnings.
15. Beeps and spoken announcements.
16. No background music initially.
17. 1080p, 16:9, 30 fps MP4 output.
18. YouTube-first distribution.
19. Scriptable rendering interface.
20. Potential future interactive HTML playback.

---

# 25. Recommended Additions Requiring Validation

These have been discussed favorably but are not fully specified or committed to the initial MVP:

- Public workout catalog website.
- Workout detail pages.
- YouTube playlist organization.
- Structured multiweek training programs.
- Program authoring interface.
- Workout recommendations.
- Automated YouTube metadata.
- Email list.
- Paid training programs.
- Consumer subscriptions.
- Progress tracking.
- Workout export formats.
- Creator licensing.

Evaluate these by user value, development effort, commercial potential, and dependencies.

---

# 26. Product Design Principles

**Fast authoring:** Minimize repetitive work when building workouts.

**Clarity:** Riders must immediately understand their current zone, phase, and remaining time.

**Separation of concerns:** Workouts, rendering presets, generated videos, and publication records are independent entities.

**Reuse:** Create once, render and publish many times.

**Training quality:** Programs must have coherent progression, not arbitrary workout collections.

**Commercial discipline:** Validate willingness to pay before investing heavily in subscription infrastructure.

**Local-first development:** Avoid unnecessary recurring infrastructure costs.

**Deterministic timing:** Every interval and transition must be accurately synchronized.

**Extensibility:** Preserve reasonable paths toward interactive workouts and creator software.

**MVP focus:** Prioritize shipping useful software over speculative features.

---

# 27. Key Open Questions

BMAD should investigate:

- Best technical architecture.
- Exact workout JSON schema.
- Interval grouping and repeat representation.
- Workout phase modeling.
- Workout versioning.
- Rendering preset structure.
- Video rendering performance.
- Audio generation and synchronization.
- Live preview architecture.
- Public catalog implementation.
- Training program data model.
- Workout taxonomy and metadata.
- YouTube publishing workflow.
- Content differentiation.
- Commercial positioning.
- Pricing and willingness to pay.
- Membership conversion assumptions.
- User retention strategy.
- Creator licensing demand.
- Intellectual property and branding considerations.

---

# 28. Your Initial Assignment

Do not begin implementation.

First:

1. Summarize your understanding of the product in no more than 250 words.
2. Identify the three most important unresolved product or architectural risks.
3. Distinguish the minimum viable video-generation product from the broader consumer training platform.
4. Recommend the appropriate BMAD workflow.
5. Ask the single most important clarification question.

Ask subsequent questions one at a time.

For each question:

- Explain the decision.
- Give your recommendation.
- Describe the principal trade-offs.
- Wait for my response.

Once key decisions are resolved, produce the appropriate BMAD planning artifacts:

- Product Requirements Document.
- UX specification.
- Technical architecture.
- Epics.
- Implementation stories.
- Acceptance criteria.
- Initial commercial validation plan.

The goal is to build a useful, maintainable Power Zone workout generation system that can evolve into a commercially viable cycling training platform.

**Begin with product understanding, scope definition, and gap analysis. Do not begin coding.**

---

# 29. Clarifications (2026-12-01, from the creator)

- **First rider:** someone who wants simplification. Jump on the bike and go, YouTube playing in the background. Simplicity is the design driver, not training analytics.
- **Commercial intent:** this is offered as a service, not built to make money. Revenue is welcome but not a goal. If riders buy a subscription later, great; it does not gate any decision.
- **Implications agreed with the BMad Agent:** skip business validation (no lean canvas, pricing, or willingness-to-pay work). Treat as a solo tool plus free content. Defer programs, accounts, subscriptions, recommendations, exports, and creator licensing indefinitely. Keep the shared workout data model so they stay possible.

# 30. Pre-build decisions (2026-12-01, from the creator)

1. **Stack:** TypeScript + React + Remotion, as long as it stays free for a solo creator. Revisit only if a licence cost appears.
2. **Voice:** the creator records all spoken cues in their own voice. Phrase list, filenames, and recording guidance are in `_bmad-output/inputs/voice-script.md`. No text-to-speech dependency, local or cloud.
3. **Platform:** must run on Windows. macOS is the development machine today but is not the target. No macOS-only tools (no `say`, no AppleScript, no bash-only launch scripts). Use Node scripts for the CLI and launcher. Desktop packaging (Electron, Tauri) is out of scope.
4. **Naming:** "Power Zone" is treated as industry terminology. The creator is not concerned about the Peloton association. The Peloton-style palette stays the default theme and remains configurable.
5. **Version control:** git, hosted on the creator's personal GitHub account, developed for now on a work laptop. Commits for this project must use a personal identity, set per repository.
6. **Settled by default:** first spike renders the Minimal layout only; first release ships no catalog website; audio cues are beeps plus the recorded voice clips.
