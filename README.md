# Hey, I'm Leye 👋

**AI Engineer** — production speech-to-text, translation, and local-LLM systems.

I'm a BI Architect moving into AI engineering. I build systems that do real inference work,
and I measure them against gates defined *before* I start building.

🌐 **Portfolio:** https://leyeajibola.com
📫 **Email:** leyeajibola@gmail.com
💼 **LinkedIn:** https://www.linkedin.com/in/donne4real

---

## 🧑‍🏫 New to AI? Start here

This page is written for engineers, so here's the two-minute version in plain terms.

**What I actually do.** I make software that understands speech and language, and I prove it
works by measuring it against a number I set *before* building it — not a number I picked
afterwards to look good.

**The flagship example, without the jargon.** The most widely used speech-recognition model
in the world is effectively unusable for Yoruba: it gets roughly 9 out of every 10 words wrong.
I measured that, then found a model that gets it down to about 3 in 10, and I published the
evidence — including the parts where my own attempts failed.

**Three terms you'll see here:**
- **WER (word-error rate)** — how often the model gets a word wrong. Lower is better.
- **Benchmark / baseline** — the existing system you're measuring yourself against.
- **Ship gate** — the pass mark I write down before I start, so the result can't be fudged.

Every number below links to the repository where you can check it.

---

## 🔬 Flagship — Aso Oke

**Closing the AI gap for Yoruba.** OpenAI's Whisper large-v3 scores a **92.6% word-error rate**
on Yoruba — essentially unusable for tens of millions of speakers.

I measured the baseline first, then built against it: a custom diacritic normalizer (a cleaner
that turns typed accents like "ọ̀" into plain letters so text can be compared reliably), a
per-dataset licence-audited data pipeline, and a **pre-registered ship gate** (the pass mark
written down before the work started).

The honest outcome is the interesting one — in both channels, the model I shipped was not mine:

| Model | FLEURS Yoruba test WER | Note |
|---|---|---|
| Whisper large-v3, no fine-tune | 92.6% | the floor |
| Whisper large-v3 + LoRA, 8 epochs | 61.4% | **my own fine-tune — failed the gate** |
| Omnilingual ASR LLM 1B, as-is | **32.0%** | zero Yoruba training — **cleared the ship bar** |

I chose the baseline over my own model, and documented exactly why. It also held up on unseen
local speakers (27.7% WER) and on women's voices (32.8%) — FLEURS' Yoruba test split is 100%
male, so that number did not exist until I measured it.

**Translation went the same way.** I trained a LoRA adapter for MADLAD-400, then measured it
against two off-the-shelf models and retired it — it added almost nothing. On the project's own
100 sentences it scored **27.8**, against 28.0 for the untuned base model and **41.6** for Meta's
NLLB-200 3.3B, which shipped instead. (chrF is a 0–100 character-overlap score against a human
translation — higher is better, and this one ignores tone marks.) The shipped model **passes** the
speed gate it was chosen on: 0.84s Yoruba→English and 1.35s English→Yoruba at p95 (95% of
requests finish faster than this) against a 3s limit. And a blind reader judged **68 of 100
sentences** fine, against Google's **89** on the same sentences — Google is better, so the app
says so on its face instead of pretending the gap isn't there.

Because NLLB-200 is licensed for non-commercial use only, the translation tool ships free and
non-commercial, and the licence is stated on the app rather than assumed.

4.12s p95 latency on a single T4, a $400 hard compute ceiling ($149.95 spent so far), and a
public decision log.

→ [`github.com/donne4real/aso-oke`](https://github.com/donne4real/aso-oke) · [retired adapter](https://huggingface.co/donne4real/aso-oke-madlad-lora) (kept as the record) · ships 13 Dec 2026

---

## 🚀 Live demos

| Project | What it is | Link |
|---|---|---|
| **MarketSage Unified** | 45 investing models across stocks, ETFs, mutual funds & 100-baggers + technicals, DCF/DRIP, risk & SEC 10-K AI | [marketsage.streamlit.app](https://marketsage.streamlit.app/) |
| **Bible in African Languages** | Bible reader that works with no internet connection, 22 translations, 45 tests | [bible.leyesapps.com](https://bible.leyesapps.com) |
| **Bible in African Languages — Google Play** | Published Android app, 50+ downloads. No data collected, nothing shared | [com.wordupafrica.biblereader](https://play.google.com/store/apps/details?id=com.wordupafrica.biblereader) |
| **NGX Tracker** | ~146 Nigerian Exchange stocks, tracked live | [ngx.leyesapps.com](https://ngx.leyesapps.com) |
| **Naija News Digest** | Daily automated Nigerian news digest with deduplication, LLM summaries, search & RSS | [news.leyesapps.com](https://news.leyesapps.com) |
| **Cert Mastery** | 300 questions each for AWS, Security+, CISSP, PMP, NCE, NCMHCE — the first three are the ones I'm certifying on | [certs.leyesapps.com](https://certs.leyesapps.com) |
| **Powerball Predictor** | Looks through 296 past lottery draws for patterns — hot numbers, 'due' numbers and pairs | [powerball.leyesapps.com](https://powerball.leyesapps.com) |
| **Exam Prep NG** | WAEC / NECO / JAMB practice questions across 12 subjects, checked automatically before every publish | [donne4real.github.io/exam-prep-ng](https://donne4real.github.io/exam-prep-ng/) |
| **PocketOffice** | Writer, Calc, Impress, text editor and PDF tools in a browser | [donne4real.github.io/PocketOffice](https://donne4real.github.io/PocketOffice/) |
| **Daily Plan Cockpit** | Daily and weekly plan for deadlines and routines — one file drives it, checkmarks are saved on your device | [plan.leyesapps.com](https://plan.leyesapps.com) |
| **Vocabulary App** | Vocabulary practice on a schedule that makes words stick | [vocab.leyesapps.com](https://vocab.leyesapps.com) |
| **Bible Verse Detector** | Identifies and displays Bible verses from images and text | [verses.leyesapps.com](https://verses.leyesapps.com) |
| **Sermon Listener** | Live sermon transcription, automatic Bible verse detection & AI summaries | [sermons.leyesapps.com](https://sermons.leyesapps.com) |
| **Nia The Investigator** | Interactive investigation experience | [nia.leyesapps.com](https://nia.leyesapps.com) |
| **Catalyst Radar** | Reads the day's financial news and SEC filings for the S&P 100, works out what happened and which company it affects, then measures whether the stocks it flagged really moved — and publishes the result even when the result is a null | [radar.leyesapps.com](https://radar.leyesapps.com) |

---

## 🧠 AI / ML work

| Project | What it is |
|---|---|
| [Aso Oke](https://github.com/donne4real/aso-oke) | Speech-to-text and translation for Yoruba, custom model tuning, pass marks set in advance |
| [DataInsight](https://github.com/donne4real/datainsight) | Offline local-LLM data analyst — 100% on-device, no API key |
| [Exam Prep NG](https://github.com/donne4real/exam-prep-ng) | Scripted curriculum pipeline generating question banks at scale |
| [MarketSage Unified](https://github.com/donne4real/MarketSage-Unified) | Consolidated 45-model multi-asset investing workbench with SEC EDGAR & multi-LLM synthesis |
| [Catalyst Radar](https://github.com/donne4real/catalyst-radar) | News & SEC filings event system with a published backtest against four baselines, and a null result published as one |

## 🛠 Engineering work

[Bible in African Languages](https://github.com/donne4real/bible-app) · [Cert Mastery](https://github.com/donne4real/cert-mastery) ·
[NGX Tracker](https://github.com/donne4real/ngx-tracker) · [Naija News Digest](https://github.com/donne4real/naija-news) ·
[PocketOffice](https://github.com/donne4real/PocketOffice) · [Powerball Predictor](https://github.com/donne4real/powerball-predictor) ·
[Vocabulary App](https://github.com/donne4real/vocabulary_app) · [Sermon Listener](https://github.com/donne4real/sermon-listener) ·
[Daily Plan Cockpit](https://github.com/donne4real/daily-plan) · [Catalyst Radar](https://github.com/donne4real/catalyst-radar)

---

## 🧰 Toolkit

**AI/ML** — Python · PyTorch · PEFT/LoRA · Hugging Face · Transformers · Gradio · FastAPI · Flask · W&B
**Frontend** — React · TypeScript · Tailwind · Cloudflare Workers · JavaScript · PWA
**Data/Infra** — GitHub Actions · Cloudflare Pages · Cloudflare D1 · R/Shiny · Databricks · SQL

---

## 🧭 How I work

- **Define the bar before you build.** Write the pass mark down first, then let the result decide.
- **Check the licence before you baseline.** Half my architecture calls on Aso Oke came from licence audits — one of them would have permanently blocked monetising the product if I'd found it at launch instead of in Week 1.
- **Say what doesn't work.** The model cards state the gaps as plainly as the wins.
- **Ship the boring parts too.** Automated checks that validate data before every build (CI/CD); 45-test suites; accessible, responsive UIs.

---

## 📍 Currently

- 🔨 **Building** — Aso Oke, shipping 13 Dec 2026
- 📜 **Certifying** — CISSP, Security+ and AWS, over the next year
- 📚 **Learning** — AWS AI & ML Scholars Nanodegree
- 🌍 **Based in** — Virginia, USA, working remotely

---

*Every number on this page is measured, not estimated. Source for all claims: the repositories above.*
