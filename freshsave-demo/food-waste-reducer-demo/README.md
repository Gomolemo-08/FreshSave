# 🥦 FreshSave — AI Food Waste Reducer (Free Demo Version)

A fully working, standalone web app that simulates AI ingredient detection and recipe generation. **No API key. No server. No cost.**

## ✅ How to Run

### Option 1 — Just double-click
Open `index.html` in any browser. Done.

### Option 2 — Host free on GitHub Pages
1. Create a new GitHub repo
2. Upload `index.html`
3. Go to **Settings → Pages → Deploy from branch (main)**
4. Your app is live at `https://yourusername.github.io/repo-name`

### Option 3 — Host free on Netlify
1. Go to [netlify.com](https://netlify.com) → **Add new site → Deploy manually**
2. Drag and drop the `index.html` file
3. Live instantly at a `.netlify.app` URL

---

## 🎯 Features

- 📸 **Upload any food photo** — drag & drop or click to browse
- 🤖 **Simulated AI scanning** — realistic ingredient detection with freshness estimates
- ⏰ **Expiry urgency system** — colour-coded chips (red/orange/green) by days remaining
- 🥗 **Fridge score** — animated ring showing overall freshness (1-10)
- 👨‍🍳 **3 smart recipes** — picked to use your most urgent items, expandable step-by-step instructions
- 🌍 **Impact tracking** — kg of food rescued, CO₂ avoided, money saved
- 📊 **Scan history** — persisted locally, survives page refresh
- 🇿🇦 **SA context** — local food waste statistics built in

---

## 💡 Demo Mode Explained

This version uses **realistic mock data** instead of a live AI call:

1. You upload a real photo (any food image works)
2. The app simulates a 2-second AI scan delay
3. It generates a random realistic set of ingredients across 5 categories
4. It picks the 3 best recipes from a curated library based on which ingredients match
5. All stats (kg saved, CO₂, history) persist in your browser's localStorage

The output looks and behaves exactly like the real AI version — perfect for demos and portfolio presentations.

---

## 🚀 Portfolio Talking Points

**"Why did you build this?"**
> South Africa wastes 10 million tonnes of food per year worth R61.5 billion, while 1 in 5 people go hungry. I wanted to build something that solves a real, measurable problem at a household level using AI.

**"How does the real version work?"**
> It makes two sequential API calls to Claude: first a vision call where the fridge photo is base64-encoded and sent with a structured JSON prompt, which returns ingredient names, categories, and freshness estimates. The second call takes those ingredients and generates 3 recipes prioritising near-expiry items. I parse a `<GAME_STATE>`-style JSON block embedded in the AI response to extract structured data from unstructured output.

**"What was the hardest part?"**
> Engineering the prompts to return consistent, parseable JSON while still producing natural, appetising recipe descriptions. I had to balance structure with creativity.

**"Why is this technically impressive?"**
> It uses computer vision in a genuinely practical, socially relevant context, has a dual AI pipeline with state passed between calls, handles unstructured AI output parsing, and includes persistent impact tracking — all as a zero-dependency single-page app.

---

## 🔧 Upgrading to Real AI

To connect real Claude Vision AI:

1. Get a free API key at [console.anthropic.com](https://console.anthropic.com)
2. Replace the `runDetection()` and `runRecipeGeneration()` functions in the `<script>` tag with real `fetch()` calls to `https://api.anthropic.com/v1/messages`
3. The full React version with real AI is in the `food-waste-reducer/` folder (separate zip)

---

## 📁 File Structure

```
food-waste-reducer-demo/
└── index.html    ← entire app, self-contained, ~700 lines
```

Zero dependencies. Zero build step. Zero hosting cost.
