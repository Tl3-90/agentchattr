---
name: ui-motion-animation
description: Specify or review UI motion — transitions, durations, easing curves, choreography, motion tokens, performance and reduced-motion behavior. Use when asked for "animation specs", "transition between screens", "how long should this animate", "easing", "motion guidelines", "make it feel smoother", CSS transitions/keyframes, or when animation feels slow, janky or nauseating, even if the user only mentions one animated element.
---

# UI Motion and Animation

Motion should explain, not entertain: show where something came from, what changed, and that the system heard you. Gratuitous or slow animation distracts, delays and can make people physically ill. Every animation needs a purpose, a duration, an easing curve and a reduced-motion fallback.

## Method

1. **State the purpose** of each animation: feedback (action registered), state change, spatial orientation (where did this panel come from?), attention to something new, or continuity between views. No purpose → no animation (Apple HIG: don't add motion for its own sake).
2. **Consider frequency.** Animations people see many times per session must be very short or absent; repeated long animations become roadblocks (NN/g, Apple HIG). Let people interrupt/cancel motion rather than wait for it.
3. **Respond fast.** For cause-and-effect to feel direct, the visible effect must begin within 0.1 s of the user action (NN/g).
4. **Choose durations by distance and size** (NN/g, Material 3):
   - Simple feedback (checkbox, toggle, ripple): ~100 ms.
   - Small component changes: 150–250 ms.
   - Larger moves (sheet, modal, panel): 200–300 ms; up to ~400–500 ms only for large, expressive, full-screen transitions.
   - NN/g: most UI animation 100–500 ms; around 500 ms starts to feel like a drag.
   - Exits shorter than entrances (exiting content needs less attention).
   Material 3 duration tokens: short1–4 = 50/100/150/200 ms; medium1–4 = 250/300/350/400 ms; long1–4 = 450/500/550/600 ms; extra-long 700–1000 ms (rare, ambient).
5. **Choose easing** — never linear for spatial movement (looks mechanical):
   - Entering: decelerate / ease-out. Leaving permanently: accelerate / ease-in. On-screen moves: standard/emphasized ease-in-out.
   - Material 3 CSS curves: standard `cubic-bezier(0.2, 0, 0, 1)`; standard decelerate `cubic-bezier(0, 0, 0, 1)`; standard accelerate `cubic-bezier(0.3, 0, 1, 1)`; emphasized decelerate `cubic-bezier(0.05, 0.7, 0.1, 1)`; emphasized accelerate `cubic-bezier(0.3, 0, 0.8, 0.15)`.
   - Material suggested pairs: emphasized 500 ms (on-screen), emphasized-decelerate 400 ms (enter), emphasized-accelerate 200 ms (exit); standard 300 / standard-decelerate 250 / standard-accelerate 200 ms.
6. **Choreograph.** Animate the fewest properties needed; stagger related items slightly rather than moving everything at once; keep motion direction consistent with the spatial model (if a view slides down to open, it slides up to close — Apple HIG realistic feedback).
7. **Performance.** Prefer `transform` and `opacity`; avoid animating layout properties (width, top, margin). Opacity changes on many elements at once can still be costly (NN/g). Target smooth frame rates and test on low-end devices.
8. **Accessibility — mandatory:**
   - Honor `prefers-reduced-motion: reduce` (MDN): replace movement/scale/parallax with a cross-fade or instant change; keep the information. Scaling/panning large objects are common vestibular triggers. WCAG 2.3.3 (AAA): interaction-triggered motion can be disabled.
   - Auto-playing motion lasting > 5 s alongside other content needs pause/stop/hide (WCAG 2.2.2, A).
   - Nothing flashes more than 3 times per second (WCAG 2.3.1, A).
   - Don't make motion the only carrier of meaning; pair with text/state/haptics (Apple HIG).
9. **Spec it unambiguously.** Hand off a timeline: element, property, from→to, delay, duration (ms, not frames), easing per property — plus a reference video (NN/g).

## Output template

```markdown
# Motion spec — <flow/component>
Tokens: duration-short 100 · medium 250 · long 400 · easing-standard cubic-bezier(0.2,0,0,1) · decel (0,0,0,1) · accel (0.3,0,1,1)

| # | Trigger | Element | Property | From → To | Delay | Duration | Easing | Purpose |
|---|---|---|---|---|---|---|---|---|
| 1 | tap "Filter" | sheet | transform: translateY | 100% → 0 | 0 | 300ms | decel | enter |
| 2 | — | scrim | opacity | 0 → 0.32 | 0 | 200ms | standard | focus |
| 3 | dismiss | sheet | translateY | 0 → 100% | 0 | 200ms | accel | exit |

Reduced motion: sheet appears with 150ms opacity fade, no translate; scrim unchanged.
Interruptible: yes (dismiss mid-animation reverses from current position).
```
Include CSS (`@media (prefers-reduced-motion: reduce)`) when the user works in code.

## Quality checklist
- [ ] Every animation has a stated purpose and frequency consideration
- [ ] Feedback starts ≤ 100 ms after input; durations mostly 100–500 ms, exits ≤ entrances
- [ ] Non-linear easing appropriate to enter/exit/on-screen
- [ ] Only transform/opacity animated where possible
- [ ] Reduced-motion variant defined for each movement-based animation
- [ ] Auto-playing motion > 5 s can be paused; no flashing > 3 per second
- [ ] Spec lists ms + easing per property, not just a video

## Common mistakes
- 600–1000 ms "cinematic" transitions on frequent actions.
- Linear easing for movement; ease-in on entrances (feels sluggish).
- Parallax and large zooms with no reduced-motion fallback.
- Blocking input until an animation finishes.
- Handing developers a video with no durations or curves.

## Related skills
`ui-microinteractions`, `ui-accessibility`, `ui-responsive-design`; `ds-design-tokens` for tokenizing durations/easings; UX side: `ux-prototyping`.
