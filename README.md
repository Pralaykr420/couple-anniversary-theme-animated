<div align="center">

# 🎬 14 FEBRUARY

### *One date, one town, and a hundred little moments.* 💛

**Aru × Mimi** — an interactive animated web film about a fictional small-town love story,
told in **12 touch-driven scenes** with music generated live in your browser. 🎧✨

[![Live Demo](https://img.shields.io/badge/▶_Live_Demo-couple--anniversary--theme--animated.vercel.app-e2607a?style=for-the-badge)](https://couple-anniversary-theme-animated.vercel.app/)
[![HTML5](https://img.shields.io/badge/HTML5-vanilla-e8843c?style=for-the-badge&logo=html5&logoColor=white)](#-tech-stack)
[![CSS3](https://img.shields.io/badge/CSS3-animations-1f7a72?style=for-the-badge&logo=css3&logoColor=white)](#-tech-stack)
[![JavaScript](https://img.shields.io/badge/JavaScript-no_framework-f2b04e?style=for-the-badge&logo=javascript&logoColor=black)](#-tech-stack)
[![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-23204d?style=for-the-badge&logo=vercel&logoColor=white)](#-deploy)

📱 **Best experienced on a phone** — open the live demo, turn the sound on, and tap your way through five years.

</div>

---

## 💌 What is this?

**14 FEBRUARY** is a mobile-first, interactive animated short film that runs entirely in the browser — no app, no build step, no backend.

It follows **Arjun ("Aru")** and **Meera ("Mimi")**, a fictional couple from the fictional town of **Shantinagar**:

> 📚 **3 March 2020** — a borrowed sketchbook, one brave first message, and the great sketchbook negotiation.
> 🌳 Park-bench afternoons, festival lights, evening rides, silly fights and even sillier make-ups.
> 💍 **14 February 2022** — down on one knee by the lake bench, a rose in hand.
> 🎉 **14 February 2027** — five years on, and every lane in town is theirs.

Every scene asks you to *do* something — scratch a card, press a shutter, answer a sulky phone call, hunt for hidden hearts — before the story moves on. The soundtrack and sound effects are synthesised in real time with the Web Audio API, so the whole film ships as a handful of static files.

> 🎭 **Fictional demo:** Arjun, Meera and Shantinagar are invented characters in an invented town, created as a portfolio / theme demo of an anniversary web-film format. Any resemblance to real people is coincidental.

> 🤖 **AI-generated imagery:** every image in this project — the animated character renders, the scene artwork and the photo-style frames — is AI-generated artwork of the fictional characters. No real photographs of real people are used anywhere in this repository.

---

## 🎞️ The Twelve Scenes

| # | Scene | The moment |
|---|-------|------------|
| 1 | 🌅 **Before It Began** | A small town, a quiet rooftop, and a story about to start |
| 2 | 💬 **The First Message** | *"Hi"* — 3 March 2020, 8:17 pm, and one borrowed sketchbook |
| 3 | 🌳 **The Park Bench** | First time, just the two of them |
| 4 | 📞 **The Sulky Phone Call** | Angry — yet she called. Pick up, if you dare |
| 5 | 👀 **The Jealousy Test** | A little test, a lot of drama |
| 6 | 💍 **14 February 2022** | Scratch the card to reveal the proposal by the lake bench |
| 7 | 🏍️ **Every Lane Became Ours** | Evening rides through Shantinagar |
| 8 | 🌆 **Seen From Afar** | Festival lights and a familiar face in the crowd |
| 9 | 🌧️ **Fights and Making Up** | Because no love story is complete without both |
| 10 | 🌱 **Building a Life** | Careers, dreams, and growing up together |
| 11 | 📸 **Personal Cameraman** | Three favourite frames of Mimi — try the shutter yourself |
| 12 | 🎆 **Five Years** | Memory orbs, a letter, and a reply you can send back |

---

## ✨ Features

- 👆 **A touch interaction in every scene** — scratch cards, a camera shutter with flash, a ringing phone call, choices, hidden hearts to find, and more
- 🎵 **Browser-generated soundtrack** — background music and SFX synthesised live with WebAudio; no audio files to download
- 🖼️ **AI-generated artwork throughout** — animated character renders plus photo-style frames of the fictional couple
- 📱 **Mobile-first phone frame** — designed for portrait phones, with a decorative stage on desktop
- 🔓 **Progressive story unlock** — scenes unlock as you play; a progress bar tracks your journey
- 💌 **Send-a-reply finale** — the closing letter ends with a reply box that uses the device share sheet / clipboard
- 🔗 **Rich link previews** — a dedicated `/api/og` endpoint serves a generated Open Graph card so the link looks beautiful on WhatsApp, Facebook and X
- ⚡ **Idle-time image warm-up** — artwork is preloaded gently in idle time (and skipped on Save-Data / 2G)
- ♿ **Reduced-motion aware** — respects `prefers-reduced-motion`

---

## 🛠️ Tech Stack

| Layer | Choice |
|-------|--------|
| Markup / styling / logic | Vanilla **HTML + CSS + JavaScript** — zero frameworks, zero build step |
| Imagery | AI-generated artwork, embedded as base64 data URIs in split `imgdata-*.js` files (~1.2 MB each) so the repo pushes through a text-only flow |
| Audio | **Web Audio API** — music and SFX generated in-browser |
| Link previews | One tiny serverless function, `api/og.js`, serving a generated JPEG card |
| Hosting | **Vercel** (static site + the OG function) |
| Environment variables | None — see `.env.example` |

---

## 🚀 Run Locally

```bash
git clone https://github.com/Pralaykr420/couple-anniversary-theme-animated.git
cd couple-anniversary-theme-animated
python3 -m http.server 8000
# open http://localhost:8000
```

Any static file server works. (The `/api/og` preview endpoint only runs on Vercel or `vercel dev`; the film itself needs nothing but the static files.)

## ☁️ Deploy

1. Push this repository to GitHub.
2. Import it into [Vercel](https://vercel.com/new) — no framework preset, no build command, no environment variables.
3. Deploy. Vercel serves `index.html` + `imgdata-*.js` statically and `api/og.js` as a serverless function.

If you deploy under a different domain, update the canonical / Open Graph URLs in `index.html`, plus `robots.txt` and `sitemap.xml`.

---

## 📁 Structure

```
.
├── index.html        # the whole film: markup, styles and scene logic
├── imgdata-01.js     # AI-generated artwork (base64), split for size
├── imgdata-02.js
├── imgdata-03.js
├── imgdata-04.js
├── imgdata-05.js
├── api/
│   └── og.js         # generated Open Graph preview card (JPEG)
├── robots.txt
├── sitemap.xml
├── vercel.json
└── .env.example      # no variables required
```

---

## 🎨 Make It Yours

This project is a **theme demo**: swap the names, dates, town, dialogue and artwork in `index.html`, replace the images in the `imgdata-*.js` files with your own (keeping the same `img-*.jpg` / `img-*.webp` keys), update the preview card in `api/og.js`, and you have your own anniversary film. 💐

---

<div align="center">

**14 FEBRUARY — Aru × Mimi** 💛
*One borrowed sketchbook, one small town, and a hundred little moments.*

[▶ Live demo](https://couple-anniversary-theme-animated.vercel.app/) · [💻 Source](https://github.com/Pralaykr420/couple-anniversary-theme-animated)

</div>
