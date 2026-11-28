# Symptom Dash

MenoHello's standalone, responsive Frogger-style menopause game.

## Files

- `index.html` — page structure and script/style references.
- `css/game.css` — colors, layout, typography, and responsive styling.
- `js/config.js` — editable level names, messages, links, characters, symptoms, power-ups, and humor.
- `js/game.js` — movement, collisions, scoring, animations, controls, local best score, and sharing.

## Easy edits

Most routine content edits belong in `js/config.js`. Change a level title or message in `levels`, a destination in that level's `links`, or gameplay wording in `humor`. Visual changes belong in `css/game.css`.

## Publish with GitHub Pages

Repository Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/(root)` → Save.

The game URL will be https://menohello.github.io/Symptom-Dash/

## Embed in Pixpa

After Pages publishes, add this to a Pixpa HTML block:

```html
<div style="width:100%;margin:0 auto;">
  <iframe src="https://menohello.github.io/Symptom-Dash/" title="MenoHello Symptom Dash" loading="lazy" allow="clipboard-write" style="display:block;width:100%;height:950px;border:0;"></iframe>
</div>
```

Adjust iframe height after testing the actual Pixpa page on desktop and mobile.

## Scores and analytics

The personal best is stored in browser localStorage on the GitHub Pages origin. It is local to that browser/device, not a global leaderboard. The game pushes `mhg_*` events to its own dataLayer and sends optional events to the MenoHello parent page using postMessage. A parent-page listener is needed to forward those events into Pixpa's GTM data layer.

No framework, backend, account system, or external JavaScript dependency is required. The game is for entertainment only, not medical advice.
