# MicroLearn

**An AI-powered Chrome extension that replaces on-page ads with short, AI-generated micro-learning content.**

MicroLearn repurposes the attention people already spend on advertising. Instead of competing for new attention with yet another study app, the extension detects ad containers on live webpages and replaces them with glanceable, AI-generated learning prompts — so routine browsing becomes an opportunity to learn.

Built as a senior capstone project (T INFO 482, University of Washington Tacoma) by a five-person team.

---

## What it does

- **Detects and replaces ads** on live webpages with learning cards that match the original container's dimensions, so page layouts aren't disrupted.
- **Generates content with AI** via the Anthropic Claude API, producing short, flashcard-style prompts on the user's chosen topics.
- **Two content modes:**
  - *Educational* — technical facts, definitions, and comparisons (rotates to avoid repetition).
  - *Behavioral / wellness* — evidence-based reframes, breathing techniques, and self-compassion prompts (repeats for reinforcement).
- **Personalization** — users pick a content mode, learning path, and subjects, and configure their own API key.
- **Learning activity dashboard** — daily, weekly, and monthly breakdowns of lessons viewed by topic.
- **Privacy-first** — runs entirely client-side with no backend; the only outbound request is the content-generation call to the Claude API.

---

## How it works

MicroLearn is a Manifest V3 Chrome extension with three main pieces:

- **Content script** — scans the DOM for ad containers using CSS-selector and keyword matching, filters out sub-threshold elements (tracking pixels, etc.), and injects learning cards sized to the original ad. Uses a `MutationObserver` plus polling to handle lazy-loaded and dynamically-inserted ads.
- **Background service worker** — handles all AI content generation: constructs prompts, calls the Claude API, and manages a pooling system.
- **Preferences page** — onboarding, mode/path/subject selection, theming, API key management, and the activity dashboard. Preferences persist via the Chrome Storage API.

### AI content pipeline

- Lessons are generated in **pools of 30**, in **parallel batches of 5**, using the `claude-haiku-4-5` model.
- Each request includes the **10 most recent lessons** as a deduplication signal, since the API is stateless — this keeps content from converging on repeats.
- The pool **auto-regenerates** when depleted or when the user changes topics.
- Prompts are tightly constrained (short, glanceable, "signage not reading material") to mirror the way ads communicate.

---

## Tech stack

- **JavaScript (ES6), HTML5, CSS3**
- **Chrome Extension APIs** — Manifest V3, content scripts, service worker, Chrome Storage API, `MutationObserver`
- **Anthropic Claude API** (`claude-haiku-4-5`) for content generation
- Ad-detection patterns informed by EasyList / uBlock Origin filter lists

---

## Validation

Manually tested across 10 major sites (CNN, BBC, Amazon, Expedia, YouTube, Reddit, Facebook, LinkedIn, Quora, Google) for detection accuracy, layout stability, content-load performance, and coexistence with existing ad blockers.

---

## Setup

1. Clone or download this repository.
2. Go to `chrome://extensions`, enable **Developer mode**, and choose **Load unpacked**.
3. Select the project folder.
4. Open the extension's preferences page, enter an Anthropic API key, and choose your content mode and subjects.

> Note: MicroLearn requires the user to supply their own Anthropic API key. Content is generated on demand and stored locally.

---

## Team

Capstone project by Harman Banwait, Dave Jenks, Diyahnara Lockhart, Omar Schwartz, and Amanda Wartick.
Advisor: Professor Ankur Suri, University of Washington Tacoma.

## Status & future work

Working prototype demonstrated at the capstone colloquium. Known limitations and next steps include a pre-built offline content library (to remove the per-user API-key requirement), more robust ad detection, additional browser support, and a formal user study measuring retention.


