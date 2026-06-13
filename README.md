# 🐨 Koko's Math Adventure

A fun, self-contained math game for a 6-year-old. One file, no internet needed once loaded.

**Two games:**
- ➕➖ **Add & Subtract within 20** — with countable leaves and a difficulty that grows as she gets answers right
- 🔺 **Shapes & Patterns** — "tap all the triangles" and "what comes next" pattern puzzles

**Kid-friendly by design:** big touch buttons, Koko the koala cheers her on, star rewards with confetti every 5 stars, gentle "try again" (never a scary game-over), and a mute button.

## Put it on the iPad (GitHub Pages)

1. Create a GitHub repo (e.g. `koko-math`) and upload `index.html` to it.
2. In the repo: **Settings → Pages → Build and deployment → Source: "Deploy from a branch"**, branch `main`, folder `/ (root)`, then **Save**.
3. Wait ~1 minute. The page shows a link like `https://YOURNAME.github.io/koko-math/`.
4. Open that link in **Safari on the iPad**, then **Share → Add to Home Screen** → it gets a Koko icon and launches fullscreen like a real app.

## Tip: greet her by name

Open `index.html`, find this line near the top of the `<script>`:

```js
const CHILD_NAME = "";
```

Put her name in the quotes (e.g. `"Mia"`) and Koko will say hello to her by name.
