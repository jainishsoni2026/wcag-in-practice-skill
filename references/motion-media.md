# Motion & Media

## prefers-reduced-motion

Every animation must have a reduced motion override. No exceptions.

```css
.modal {
  animation: slideIn 200ms ease-out;
}

@media (prefers-reduced-motion: reduce) {
  .modal {
    animation: none;
  }
}
```

For transitions:
```css
.button {
  transition: background-color 150ms ease, transform 150ms ease;
}

@media (prefers-reduced-motion: reduce) {
  .button {
    transition: none;
  }
}
```

In React with Framer Motion:
```jsx
import { useReducedMotion } from "framer-motion";

function AnimatedComponent() {
  const shouldReduce = useReducedMotion();

  return (
    <motion.div
      initial={shouldReduce ? false : { opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={shouldReduce ? { duration: 0 } : { duration: 0.3 }}
    />
  );
}
```

**Note:** Disable ALL animations under reduced motion — including opacity fades and color transitions. Do not assume subtle animations are safe.

## Autoplay Video

Never autoplay video with sound. For decorative background video:

```html
<video autoplay muted playsinline loop aria-hidden="true">
  <source src="bg.mp4" type="video/mp4" />
</video>
```

For informational video that autoplays:
```jsx
const prefersReducedMotion = window.matchMedia(
  '(prefers-reduced-motion: reduce)'
).matches;

<video
  autoPlay={!prefersReducedMotion}
  controls
  muted
  playsInline
/>
```

## Captions and Transcripts

- All pre-recorded video with speech: captions required (WCAG AA)
- All pre-recorded audio-only: transcript required
- Live video with speech: live captions required (WCAG AA)
- Purely decorative media: no requirement

Captions must be:
- Synchronized with audio
- Accurate (auto-captions alone are insufficient — review them)
- Including speaker identification and relevant sound effects

## Flashing Content (WCAG 2.3.1)

Content must not flash more than 3 times per second. This is a hard limit — flashing can trigger seizures in people with photosensitive epilepsy.

If you need an attention-grabbing animation, keep it under 3Hz and below the general flash threshold.

## Pause, Stop, Hide (WCAG 2.2.2)

For any content that:
- Moves, blinks, or scrolls automatically for more than 5 seconds
- Updates automatically

The user must be able to pause, stop, or hide it.

```jsx
function Marquee() {
  const [paused, setPaused] = useState(false);

  return (
    <div>
      <button onClick={() => setPaused(p => !p)}>
        {paused ? 'Resume' : 'Pause'} scrolling
      </button>
      <div className={`marquee ${paused ? 'paused' : ''}`}>
        ...content...
      </div>
    </div>
  );
}
```

## Audio Control

If a page plays audio automatically for more than 3 seconds, provide a mechanism to pause or stop it, or control the volume independently of the system volume.
