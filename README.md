# SpritePhaseBerth

[配布ZIPをダウンロード](./SpritePhaseBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Switch unequal-duration Godot sprite loops without losing authored semantic phase.**

Two skins or action variants may contain different frames, per-frame dwell times, FPS and loop starting points. Copying frame index and progress blindly can land before/after the intended contact or lift cue. This offline tool maps the exact fraction between matching semantic cues on cyclic timelines and returns a direction-aware target frame/progress plus local playback speed that matches the time to the next directional cue. New proof project only; does not modify an existing game.

## Run
Python 3.10+ (standard library planning):

    python3 sprite_phase_berth.py examples/walk-variant.json my-plan.json

READY requires identical unique cue ID sets and cyclic order (rotation allowed), and computed speed within the supplied band at all listed samples. HOLD means cue identity/order or speed checks fail. Per-sample report shows source/target phase, cue interval, target frame/progress, signed target speed, seconds until next directional cue, naive frame/progress error and proportional cycle-time error. Numbers such as [13,2] are exact rational numerator/denominator. A HOLD cannot be exported; no overwrite.

Generate a new native demo using Godot 4.8 on PATH:

    python3 godot_export.py examples/walk-variant.json my-plan.json my-proof

my-proof must not exist. Exporter recomputes the plan, runs the actual F5 entry headless at fixed 120 fps, checks actual SpriteFrames metadata and same-node animation handoff (play then set_frame_and_progress), selected actual 1/120-second local steps, UI selection, and changed-resource refusal. Writes 7 project files only after success. Open project.godot/F5. Select a sample to inspect the two actual AnimatedSprite2D frame snapshots and timeline positions. Orange = source, teal = target. Synthetic numbered strips are authored by the program; not character art. The demo pauses snapshots. Native report provides the actual measured frame/progress/speed.

The phase_math.gd helper is a reusable example for the **approved** spec and one AnimatedSprite2D with named 'source' and 'target' animations in the same SpriteFrames resource. The helper captures the actual playing state, checks source and target FPS, durations, frame counts and LOOP_LINEAR mode, computes the handoff, then invokes target play and sets direction-canonical frame/progress. It refuses stopped/paused sprite, speed_scale other than 1, zero speed, wrong current animation, changed resource metadata or out-of-band local speed before changing animation. Validate your own asset correspondence and cue list first; no arbitrary project parser. Actual frame/animation changed signals may be emitted during handoff; do not use the helper as a transactional signal suppression mechanism.

## Specification
Use six example specs as templates. Schema sprite-phase-berth-v1; name; source/target clip objects; speed_band4; samples.
- Each clip: integer fps 1–60, durations (2–16 frame relative dwell ticks, each 1–16), cues (2–8 unique ASCII identifier + unique integer tick in [0,total duration−1]). Every tick duration is 1/fps seconds. Cues may lie inside frames. Both clip loops must use linear repeat (not ping-pong/one-shot). Same IDs and cyclic order required; different loop start allowed.
- Each sample: unique id, frame (valid source frame index, 0-based), progress16 (0..16 meaning fraction of the current frame from its start), direction (1 or −1), speed4 (1..8 custom speed magnitude in quarters). Progress is always coordinate in forward frame direction, also during reverse playback; reverse travel decreases progress. Input representations 0 and 1 of adjacent frames can denote the same phase.
- speed_band4: inclusive positive target-speed magnitude limits in quarters (1..32). All samples must fit. It is a sample gate, not a global proof for every possible speed or phase.
- Compute source absolute tick modulo cycle. Find the outgoing cue interval in playback direction; map the fraction along the positive-oriented interval to the target's corresponding interval and reduce modulo target duration. At exact cue choose the outgoing interval toward actual playback direction. For target at exact frame boundary, forward chooses next frame/progress0; reverse chooses preceding frame/progress1 (including loop seam). Sprite's displayed frame is intentionally direction-canonical.
- Signed target custom speed = signed source custom speed × target interval duration in seconds / source interval duration in seconds. This preserves remaining time to next directional semantic cue and local semantic phase velocity **within this interval only**. Re-evaluate or adopt your own speed after crossing an anchor; the helper does not continually warp, drive, or auto-correct later speed.
- Naive error is shortest cyclic target tick distance between blindly copied same source frame/progress and correct target tick; invalid when source frame index exceeds target frame count. Proportional error compares normalized whole-cycle phase, not semantics. Neither identifies a visual pose match without author-confirmed cues.

## Synthetic results
- walk-variant: source 10 ticks at 8 fps, target 12 ticks at 10 fps, target beginning rotated to lift. Blind copying differs at 11/11 samples, proportional whole-cycle also 11/11. Contact forward source 0 maps to target tick5/frame3/progress0/speed6/5; reverse same phase maps frame2/progress1/speed−2/5. Lift forward target frame0/progress0; reverse frame4/progress1 at seam.
- short-target: six source frames to two target frames, two direct copies out-of-range, two valid direct copies drift.
- same-timing: identical timing and cues yields zero drift, though reverse exact boundaries use canonical preceding-frame representation.
- rate-hold: tight target speed band [1,1] rejects all 11 sampled handoffs.
- order-hold, missing-hold: incompatible cyclic semantic order or IDs, no handoff rows emitted.

## Reproduce
    bash tests/verify_release.sh /tmp/sprite-phase-proof-new

Godot 4.8 and ReportLab required for full replay. See VERIFICATION.md. Three runnable projects in examples/projects. Native calibration includes 200 generated legal clip pairs and 850 same-node handoffs. Calibrated floats are checked with tolerance ≤3e−5; actual steps ≤4e−5. The source is mathematically exact rational code, not a physical real-time latency guarantee.

## Boundaries / distinction
Only SpriteFrames LOOP_LINEAR with constant signed custom speed and speed_scale=1, two compatible authored semantic cue rosters, discrete fixture progress, finite speed range; no ping-pong, one-shot, reverse semantic ordering, paused/zero playback, asynchronous switching, frame crossing/cue crossing step guarantees, automatic cue inference, animations other than SpriteFrames, sound/music, real-time device performance, GPU screenshot or actual character art. Actual timing-step test remains within frame and cue interval (canonical start even if input source representation was noncanonical). Distinct from FrameAccord (CFR timing/duration compilation), PhaseMorph (polygon correspondence), RangeBerth (PathFollow distance) and NlaWindowDock (Blender NLA cue windows): this directly transfers semantic phase and local speed across actual Godot sprite clip variants. No patent or absolute novelty claim. MIT.

Primary docs: [AnimatedSprite2D](https://docs.godotengine.org/en/stable/classes/class_animatedsprite2d.html), [SpriteFrames](https://docs.godotengine.org/en/stable/classes/class_spriteframes.html), [public engine implementation](https://github.com/godotengine/godot/blob/master/scene/2d/animated_sprite_2d.cpp). Native installed Godot 4.8 behavior directly verified. No network or paid API.
