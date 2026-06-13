# 🐨 Koko's Math Adventure

A fun, self-contained math game for a 6-year-old. One file, no internet needed once loaded.

**Four games:**
- ➕➖ **Add & Subtract within 20** — shown in vertical/stacked column form (number on top, number below the line), with countable leaves and a difficulty that grows as she gets answers right
- 🍎 **Story Problems** — read-and-solve word problems ("Koko has 5 apples, she gives 2 to Mimi — how many are left?"), with picture hints
- 🔢 **Skip Counting** — fill the missing number when counting by 2s, 5s, and 10s (3s appear later in the journey)
- 🔺 **Shapes & Patterns** — "tap all the triangles" and "what comes next" pattern puzzles

**The journey 🗺️:** It's a 10-stop adventure. Before each stop, a **Mario-style world map** shows the straight path of 10 stops — where Koko is now, which animal lives at this stop, and the **castle 🏰 at the end** as the goal. Every **5 correct answers** completes a stop, where Koko meets a new animal friend (Bonnie the Bunny, Felix the Fox, … Leo the Lion). Koko and that friend appear together during the stop's questions, a little map shows how far she's come, and she can keep going or pick another game at each stop. Finish all 10 stops and **every friend comes out to cheer** — then she can play again. Progress carries across games, so she can mix activities along the way.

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
