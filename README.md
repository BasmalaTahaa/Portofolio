# Basmala Taha — Living Digital Twin

A static, dependency-light portfolio. One WebGL particle system is both the portrait and every other scene:
the points that draw the twin fly apart and re-form as the research universe, the papers, the knowledge graph and the career helix.

## Run it

It is plain HTML/CSS/JS. Open `index.html`, or serve the folder:

    python3 -m http.server 8000

## Host it (GitHub Pages)

1. Create a repository, for example `BasmalaTahaa.github.io`, and push this folder to it.
2. Settings → Pages → deploy from the `main` branch, root folder.

## Files

| File | What it holds |
| --- | --- |
| `js/data.js` | **All content.** Profile, domains, projects, publications, skills graph, timeline, the lines the twin speaks. Edit here only. |
| `js/twin.js` | The particle engine (Three.js r128): portrait sampling, formations, shaders, camera, blink and speech. |
| `js/app.js` | Views, navigation, labels pinned to 3D anchors, boot sequence. |
| `js/demos.js` | The five live project demos. |
| `js/chat.js` | "Talk to the twin". |
| `js/twin-image.js` | The illustrated avatar the twin is sampled from (360×494 PNG as a data URI). It is a drawing, not a photograph. |
| `avatar.svg` | The source drawing of the avatar. It is now the anime-style hijab portrait. Re-export to a 360×494 transparent PNG and paste it into `js/twin-image.js`. |

## Updating the avatar

The site contains no photograph. `js/twin-image.js` is a 360×494 RGBA PNG of the illustrated avatar stored as a data URI.
Any illustration with a transparent background works (for example one commissioned from an artist).
If you replace it, also update the face landmarks at the top of `sample()` in `js/twin.js`
(face ellipse, eye centres, mouth line, all in 0–1 image coordinates) so the blink and the speaking jaw line up.

## Talk to the twin: three modes

The panel always states which mode is running.

1. **Claude artifact**: when the page is opened as a Claude artifact, it asks Claude through the artifact's `sample` capability.
   The model only receives the facts in `js/data.js` and is told to refuse anything outside them.
2. **Your own LLM endpoint** (for GitHub Pages or any other host): add this before `js/chat.js` in `index.html`:

       <script>window.BT_CHAT_ENDPOINT = "https://your-server.example/twin";</script>

   The page POSTs `{question, history, rules, knowledge}` and expects `{ "text": "..." }`.
   Keep the API key on that server (a small Cloudflare Worker or Vercel function that forwards to the Anthropic or OpenAI API is enough).
   Never put an API key in this repository: everything here is public.
3. **Offline retrieval** (default elsewhere): no language model. A keyword search over verified facts built from `data.js`.
   English only. It says so when it has no answer.

## What is real and what is a toy

- Every number in the dossiers, publications, timeline and the Skintelix diagram comes from the CV.
- The COMO-RL, safe-exploration, predictive-maintenance and wavefront demos are small models that really run in the browser
  (max-flow + tabular Q-learning, a three-path queueing simulation, a rolling detector on a synthetic signal, classic WFA).
  Each is labelled "Toy model" and is not presented as a result of the research.

## Accessibility and performance

- `prefers-reduced-motion`: no flights, no idle sway, no typing effect, demos do not autoplay their transitions.
- Phones and low-core devices get a lighter particle budget (about half).
- Everything reachable in 3D is also reachable from ordinary buttons (rails, dock, keys 1–7, Esc, ← → on the timeline).
- Without WebGL the page falls back to the flat avatar illustration and the same panels.
