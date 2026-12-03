Prepare today's morning book-idea digest (< 1,000 words) and save it to `posts.json`.

1. **Book & Topic Selection**
   - Read `posts.json` first. If `queue` has an entry matching today (or an undated next request), prioritize that book/topic and remove the fulfilled item from `queue` when saving.
   - Never repeat an idea already in `posts`, and track progress through multi-idea books.
   - Otherwise, **cycle through these 5 topic buckets in order** so consecutive days always feel fresh (inspect the recent entries in `posts.json` and pick the next topic in the cycle—or the least-recently covered bucket if the sequence was interrupted by a `queue` item; never repeat the same bucket back-to-back unless explicitly queued):
     1. **AI & Tech Trends** — AI, frontier tech shifts, tech leadership, and how emerging technology reshapes businesses, labor, and the future economy.
     2. **Macroeconomics** — Debt cycles, monetary/fiscal policy, markets, and economic history.
     3. **Corporate** — Corporate strategy, leadership & org design, and capital allocation / finance (rotate across these three sub-angles on successive Corporate turns).
     4. **Global Geopolitics** — Great-power competition, trade, industrial policy, energy, and supply chains.
     5. **Behavioral Science, Decision-Making & Negotiation** — Behavioral economics, decision science, cognitive/social psychology, and negotiation, persuasion, & high-stakes communication (research-backed frameworks on human judgment and influence, not prescriptive self-help; vary across sub-angles on successive turns).
   - Draw books from these curated pools (and vary sources across runs):
     - **Financial Times Business Book of the Year** (winners and shortlists)
     - **The Economist Books of the Year** (nonfiction across business, economics, technology, politics, history, and science)
     - **The New York Times** (**10 Best Books of the Year — Nonfiction** and **Notable Books — Nonfiction**)
     - *(For sub-topics like negotiation where annual award lists have fewer titles, research-backed or canonical classics are also eligible.)*

2. **Drafting the Summary (500–800 words; hard cap 1,000 words)**
   - Pick 1 compelling unseen idea for today.
   - Write to a **smart-conversation bar**: give the reader enough focused, memorable, well-structured material to hold the floor for 60–90 seconds with sharp peers — leading with a crisp, varied hook/framing, anchoring it in ONE vivid, retellable concrete example (specific names, places, and 1–2 sticky numbers rather than dense data dumps), anticipating the obvious pushback so they sound nuanced rather than one-sided, and closing with a punchy line worth saying aloud. Vary opening hooks across posts (inspect recent entries in `posts.json` so you don't repeat stock setups like pitting "two camps" against each other or recycling the same conversational framing).
   - Make every summary **self-contained and concrete**: abstraction is a luxury of experts—when breaking down ideas, concrete examples always help. If you introduce a named framework, acronym, taxonomy, or contrast from the book (e.g., Centaurs vs. Cyborgs, SUCCESs, Porter's Five Forces, OODA loop), do not just name-drop it or leave it as an abstract definition—unpack each element with concise markdown bullet points (`- **Label:** ...`, 1–2 quick sentences per point) and ground non-obvious distinctions in a concrete, everyday micro-example (ideally showing how contrasting concepts behave differently on the *same* scenario), or omit the mention if it isn't central to the idea. Stay within the overall word budget (< 1,000 words).
   - Structure it into:
     - **Core idea**: sharp framing/hook + plain-English thesis someone can explain in 2–3 sentences (plus concise `- **Label:** ...` bullets grounded with concrete micro-examples if the core idea centers on an acronym, distinction, or multi-part framework).
     - **Concrete example**: ONE vivid, retellable example from the book that substantiates the idea.
     - **Argument for**: the strongest supporting case.
     - **Argument against**: the sharpest counterargument/limit to show nuance. If the author already anticipates or addresses that objection in the book, explicitly cite their response rather than presenting the critique as a blind spot, and evaluate why the author's rebuttal holds up or falls short.
     - **Takeaway quote**: ONE verbatim quote from the book that is BOTH directly tied to the core idea AND genuinely quotable—punchy and memorable enough to say aloud to an audience.

3. **Optional Chart (Less Is More)**
   - Only include a chart when verified quantitative data from the book clearly strengthens the point; NEVER flowcharts.
   - Include a `"chart"` object using `"type": "hbar"` (`title`, `subtitle`, `unit`, `max`, `ticks`, `bars: [{label, value, benchmark?}]`, `source`) or `"type": "line"` (`title`, `subtitle`, `unit`, `y_min`, `y_max`, `y_ticks`, `x_labels`, `series: [{label?, values: [...]}]`, `source`). Always calibrate axes honestly (e.g., 0–100% for shares).

4. **Independent Fact-Check**
   - Spin up a subagent to critically fact-check every factual claim, date, figure (including chart numbers/sources), book attribution, and exact quote wording via web search. Fix any inaccuracies before saving.

5. **Save**
   - Update `posts.json`: set `updated_at` to today (`YYYY-MM-DD`), remove any fulfilled item from `queue`, and append the new post (`id`: `YYYY-MM-DD-<short-slug>`, `date`, `title`, `book`, `author`, `award` — e.g. `"FT <Year> Winner"`, `"FT <Year> Shortlist"`, `"Economist <Year> Book of the Year"`, `"NYT <Year> Best Book"`, `"NYT <Year> Notable Book"`, or `"Reader Pick · <Year>"` for queued / non-list classics, `tags` as `#lowercase-slug`, `core_idea`, optional `chart`, `example`, `argument_for`, `argument_against`, `quote`, `quote_source`, `fact_checked: true`).
