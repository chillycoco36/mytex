# MyTeX — the free LaTeX editor that's smart without the AI tax

MyTeX is a browser-based LaTeX editor built for students. The whole app is
**one HTML file** with zero dependencies, zero build step, and zero servers —
which is exactly why the free tier can stay free forever.

**Try it:** open `index.html` in any browser (double-click works — no install,
no internet needed), or host it anywhere static (GitHub Pages, Netlify, a USB
stick).

## The idea

Most "smart" editor features don't actually need AI. MyTeX's free tier feels
intelligent because of rules and parsing, not GPUs:

| Feature | How it works (no AI involved) |
|---|---|
| **Live preview** | A built-in mini LaTeX renderer (sections, lists, tables, matrices, and a real math layout engine with fractions, roots, sub/superscripts, 150+ symbols) |
| **Smart checks** | A linter that finds unclosed braces, unmatched `$`, mismatched environments, math commands used in text mode, broken `\ref`s — and explains each fix in plain English with the line number |
| **Autocomplete** | Type `\fr` and get `\frac{}{}` with the cursor placed inside; auto-closing braces, `$` pairs, and `\begin`/`\end` |
| **✨ Magic Math** | Type *"the sum from n equals 1 to infinity of 1 over n squared"* and get `\sum_{n=1}^{\infty} \frac{1}{n^2}` — a rule-based English→LaTeX translator |
| **Templates** | Homework, lab report, essay, résumé, blank article |
| **Generators** | Tables, matrices, and a searchable symbol picker |
| **Privacy** | Documents autosave to `localStorage`; nothing is ever uploaded |

## Pricing

| Tier | Price | What you get |
|---|---|---|
| **Free** | $0, forever | Everything above. No account, no ads, no limits. |
| **AI (bring your own key)** | $0 from us | Claude-powered *fix my errors*, *explain*, *generate*, and *polish*. You pay Anthropic per use — typically a few cents per request — with no markup. |
| **Pro** (planned) | $3.99/mo | Hosted AI without a key, cloud sync, PDF compilation. |

Other cloud LaTeX editors charge roughly $9–21/month for their paid tiers.
MyTeX can undercut them because the core features cost nothing to run and the
AI tier bills at provider cost.

## The AI assistant

Click **🤖 AI Assistant**, paste an Anthropic API key (get one at
[console.anthropic.com](https://console.anthropic.com)), and you get:

- **Fix my errors** — sends your document plus the linter's findings to Claude
  and returns a corrected document with an explanation of each change
- **Explain selected LaTeX** — line-by-line explanation for students
- **Generate LaTeX** — describe what you want ("a 3×3 rotation matrix") and
  insert the result at your cursor
- **Polish my writing** — grammar/clarity pass that keeps LaTeX commands intact

Implementation notes:

- Calls the Anthropic Messages API directly from the browser
  (`anthropic-dangerous-direct-browser-access` header) with streaming responses
- Model: `claude-opus-4-8` ($5 / 1M input tokens, $25 / 1M output tokens)
- The key is stored only in your browser's `localStorage` and sent only to
  `api.anthropic.com`
- Everything else in the app works without a key

## Development

There is no build. Edit `index.html`, refresh the browser. The file is
organized as: CSS → HTML → data (symbols, templates, autocomplete) → math
renderer → document renderer → linter → Magic Math → UI wiring → AI client.

A Playwright smoke test (26 checks: rendering, linting, autocomplete, Magic
Math, dialogs, AI error paths) was used during development; it drives the real
page headlessly against `file://`.

## Limitations

The preview is an approximation for fast feedback, not a TeX engine — download
your `.tex` and compile with `pdflatex`/Overleaf for camera-ready output.
Unsupported commands render as their argument text, and unknown math commands
are highlighted in red rather than breaking the page.
