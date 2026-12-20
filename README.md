# 📰 NewsDigest: your morning news in one short page

[![CI](https://github.com/sharatchandrasai999-sketch/newsdigest/actions/workflows/ci.yml/badge.svg)](https://github.com/sharatchandrasai999-sketch/newsdigest/actions/workflows/ci.yml) ![Python](https://img.shields.io/badge/python-3.10%2B-blue) ![Works offline](https://img.shields.io/badge/works-offline-brightgreen) ![License](https://img.shields.io/github/license/sharatchandrasai999-sketch/newsdigest) [![Live demo](https://img.shields.io/badge/live%20demo-run%20in%20browser-brightgreen)](https://sharatchandrasai999-sketch.github.io/newsdigest/)

**Ten feeds, forty headlines, half of them the same story. What actually happened today?**

NewsDigest fetches one or more RSS feeds, **drops near-duplicate stories** (title similarity of 0.85 or more), writes a one-line summary for each item and **groups everything by topic** (AI, science, business, other) into a clean markdown digest. If a feed is down it falls back to a bundled sample feed, so it always produces a digest, even offline.

| | |
|---|---|
| ▶️ **Live demo** | [sharatchandrasai999-sketch.github.io/newsdigest](https://sharatchandrasai999-sketch.github.io/newsdigest/) (runs this repo's real Python code in your browser) |
| 💻 **Code** | this repo, `src/newsdigest/` |
| ✅ **Tests** | 9 passing in CI on every push |

![NewsDigest live demo: a digest grouped into AI, science, business and other](docs/screenshots/demo.png)

---

## The problem

News feeds repeat themselves. The same launch shows up under three slightly different headlines, and the one science story you care about is buried under business news. A digest should be short, de-duplicated and sorted by topic.

## What it does

| Stage | How |
|---|---|
| **Fetch** | `requests` with a 10-second timeout; on failure, or with no `--feed`, it uses the bundled sample feed (`data/sample_feed.xml`, 8 generic tech/AI headlines) |
| **Parse** | `xml.etree.ElementTree` from the standard library |
| **Dedupe** | titles with a `difflib.SequenceMatcher` similarity of 0.85 or more collapse to one item; the sample feed includes two near-duplicates to show this |
| **Summarise** | first sentence of each description, or its first 25 words when there is no sentence boundary |
| **Group** | keyword rules on title plus description: AI, science, business, other |
| **Write** | markdown with a dated header, to stdout or `--out digest.md` |

**Honest note:** the "summariser" is a mock backend, extractive only. **No LLM is called anywhere in this project**, and the digest says so in its header.

## How it works

```mermaid
flowchart LR
    A[RSS feed URLs] --> B{Fetch OK?}
    B -- yes --> C[Parse XML]
    B -- no --> S[Bundled sample feed] --> C
    C --> D[Dedupe near-identical titles<br/>similarity >= 0.85]
    D --> E[Extractive summary<br/>first sentence]
    E --> F[Topic rules<br/>AI / science / business / other]
    F --> G[Markdown digest]
```

## Example output

```markdown
# Daily News Digest — 2026-11-08

Summaries are extractive (first sentence of each description) — mock backend, no LLM call.

## AI

- [New open-source model cuts inference costs for small teams](https://example.com/news/open-model-costs) — A community-released model runs on a single GPU and uses less memory than earlier small models.
- [Researchers release a toolkit for testing chatbot safety](https://example.com/news/chatbot-safety-toolkit) — The toolkit checks chatbots for rude replies, leaked instructions, and hallucinated facts.

## science

- [Astronomers spot a bright comet in the early morning sky](https://example.com/news/morning-comet) — The comet should stay visible to the naked eye for another week before it fades.

## business

- [Venture funding for AI tools stays strong this quarter](https://example.com/news/ai-funding-quarter) — Investors continue to back small firms building tools on top of large language models.
```

## Project layout

```
newsdigest/
├── src/newsdigest/
│   ├── feed.py         # fetch with timeout, parse RSS, sample-feed fallback
│   ├── digest.py       # dedupe, summarise, topic rules, markdown
│   ├── cli.py          # `newsdigest` command
│   └── data/sample_feed.xml
├── data/sample_feed.xml
├── tests/test_digest.py
├── .github/workflows/ci.yml
└── pyproject.toml
```

## Run it yourself

```bash
git clone https://github.com/sharatchandrasai999-sketch/newsdigest.git
cd newsdigest
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -e .

newsdigest                                    # sample feed, offline
newsdigest --feed https://example.com/feed.xml --feed https://example.com/other.xml
newsdigest --feed https://example.com/feed.xml --max-items 5 --out digest.md
```

Default output goes to stdout; `--out` writes a markdown file. A note on stderr says when the sample feed was used.

## Tests

```bash
pip install pytest
python -m pytest
```

9 tests cover parsing, de-duplication, both summary paths, topic grouping, the offline fallback, `--max-items` and `--out`.

## Limitations and next steps

- Extractive summaries are only as good as each feed's first sentence.
- Topic rules are keyword lists checked in a fixed order (AI, science, business), so a story that fits two topics lands in whichever keyword matches first.
- Parses RSS `<item>` elements; Atom feeds are not supported yet.
- Next: plug a real summariser in behind the same `summarize()` function, and add Atom support.

## License

MIT, see [LICENSE](LICENSE).
