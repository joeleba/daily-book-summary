Prepare today's morning book-idea digest (< 1,000 words) and save it to `posts.json`.

1. **Book & Topic Selection**
   - Read `posts.json` first. If `queue` has an entry matching today (or an undated next request), prioritize that book/topic and remove the fulfilled item from `queue` when saving.
   - Never repeat an idea already in `posts`, and track progress through multi-idea books.
   - Otherwise, pick from **Financial Times Business Book of the Year** winners and shortlists, favoring topics pertinent to smart peer discussions: tech leadership, corporate strategy, leadership & org design, negotiation, capital allocation/finance, macroeconomics, global geopolitics, and behavioral economics, decision science, & cognitive/social psychology (research-backed frameworks on human judgment and behavior, not prescriptive self-help).

2. **Drafting the Summary (500–800 words; hard cap 1,000 words)**
   - Pick 1 compelling unseen idea for today.
   - Write with a **"cocktail-party / dinner-table" bar** in mind: give the reader enough focused, memorable, well-structured material to hold the floor for 60–90 seconds with smart peers — leading with a sharp hook/framing, anchoring it in ONE vivid, retellable concrete example (specific names, places, and 1–2 sticky numbers rather than dense data dumps), anticipating the obvious pushback so they sound nuanced rather than one-sided, and closing with a punchy line worth saying aloud.
   - Make every summary **self-contained and whole**: if you introduce a named framework, acronym, taxonomy, or multi-part model from the book (e.g., SUCCESs, Porter's Five Forces, OODA loop), do not just name-drop it in passing—unpack each element with concise markdown bullet points (`- **Label:** ...`, 1–2 quick sentences per point) so the entry stands completely on its own, or omit the mention if it isn't central to the idea. Stay within the overall word budget (< 1,000 words).
   - Structure it into:
     - **Core idea**: sharp framing/hook + plain-English thesis someone can explain in 2–3 sentences (plus concise `- **Label:** ...` bullets if the core idea centers on an acronym or multi-part framework).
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
   - Update `posts.json`: set `updated_at` to today (`YYYY-MM-DD`), remove any fulfilled item from `queue`, and append the new post (`id`: `YYYY-MM-DD-<short-slug>`, `date`, `title`, `book`, `author`, `award` — FT award if applicable or `"Reader Pick · <Year>"` for queued non-FT books, `tags` as `#lowercase-slug`, `core_idea`, optional `chart`, `example`, `argument_for`, `argument_against`, `quote`, `quote_source`, `fact_checked: true`).
