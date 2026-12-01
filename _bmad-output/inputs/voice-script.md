# Voice Clip Script

Record each line as its own file. Drop the finished files into `assets/voice/` at the repository root (create the folder if it does not exist). Winston or Amelia may move them later, but the filenames below are the contract the renderer will use.

## Recording guidance

- One session, same room, same distance from the mic, same energy. Consistency matters more than polish.
- Format: WAV, 48 kHz, mono, 16-bit if your recorder offers it. If you can only produce MP3, use 320 kbps. WAV avoids the small encoder delay MP3 adds, which keeps cues sample-accurate against the timers.
- Leave about half a second of silence before and after each phrase. Trimming and loudness matching happen in the build.
- Say numbers as words ("zone four", not "zone 4"). Keep each clip under two seconds except the pre-start line.
- Calm, clear, slightly upbeat. You will hear these hundreds of times.
- Filenames are lowercase, hyphenated, exactly as listed.

## Required clips (24)

### Zone warnings, spoken ten seconds before a zone change

| Filename | Script |
|---|---|
| `zone-1-in-10.wav` | "Zone one in ten seconds." |
| `zone-2-in-10.wav` | "Zone two in ten seconds." |
| `zone-3-in-10.wav` | "Zone three in ten seconds." |
| `zone-4-in-10.wav` | "Zone four in ten seconds." |
| `zone-5-in-10.wav` | "Zone five in ten seconds." |
| `zone-6-in-10.wav` | "Zone six in ten seconds." |
| `zone-7-in-10.wav` | "Zone seven in ten seconds." |

### Zone calls, spoken at the moment the zone changes

| Filename | Script |
|---|---|
| `zone-1.wav` | "Zone one." |
| `zone-2.wav` | "Zone two." |
| `zone-3.wav` | "Zone three." |
| `zone-4.wav` | "Zone four." |
| `zone-5.wav` | "Zone five." |
| `zone-6.wav` | "Zone six." |
| `zone-7.wav` | "Zone seven." |

### Phase cues

| Filename | Script |
|---|---|
| `warmup-begins.wav` | "Begin warm-up." |
| `main-set-in-10.wav` | "Main set in ten seconds." |
| `main-set-begins.wav` | "Main set begins." |
| `cooldown-in-10.wav` | "Cooldown in ten seconds." |
| `cooldown-begins.wav` | "Cooldown begins." |
| `workout-complete.wav` | "Workout complete. Nice ride." |

### Start and finish

| Filename | Script |
|---|---|
| `start-in-15.wav` | "Your workout starts in fifteen seconds. Get settled and find your cadence." |
| `ten-seconds.wav` | "Ten seconds." |
| `final-interval.wav` | "Final interval." |
| `last-ten-seconds.wav` | "Last ten seconds." |

## Optional clips (record if you want them available as preset options)

| Filename | Script |
|---|---|
| `recover.wav` | "Recover." |
| `halfway.wav` | "Halfway there." |
| `hold-zone.wav` | "Hold this zone." |
| `three.wav` | "Three." |
| `two.wav` | "Two." |
| `one.wav` | "One." |
| `go.wav` | "Go." |

## Notes for the build

- The phase cues at ten seconds (`main-set-in-10`, `cooldown-in-10`) are for phase changes that do not change the zone. When the zone also changes, the renderer plays the zone warning instead, so cues never overlap.
- `zone-N.wav` at the transition moment is optional in presets. The default preset plays the ten-second warning plus beeps and stays silent at the switch.
- `start-in-15.wav` is the only clip allowed to run longer than two seconds. The 15-second pre-start countdown exists to give it room.
