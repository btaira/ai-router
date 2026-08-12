# Model catalog status

Tracks whether each model in `backend/config/providers.yaml`'s `models:`
catalogs is still valid/callable, and what it costs. Update this whenever
you re-verify the catalog (see "How to refresh" below) — it's the record of
*why* the YAML looks the way it does, so future edits don't have to
re-derive it from scratch.

**Last verified:** 2026-08-12, via 7 parallel research passes (one per
vendor: Anthropic, OpenAI, Google, DeepSeek, MiniMax, Moonshot, plus one for
the shared OpenRouter any-vendor block). Previous full pass: 2026-07-14, via
8 passes (6 one per vendor, plus 2 follow-ups for OpenAI/Google).
**DeepSeek/MiniMax/Moonshot catalogs expanded 2026-07-20** — see
"OpenRouter: any-vendor picks" below.

## Policy: always keep 4+ working models per vendor

Every provider's catalog carries **5 entries** on purpose, not 4 — one
spare beyond the minimum of 4 the UI is meant to always offer. That way a
single model going deprecated (as happened to `gemini-2.5-pro` below)
doesn't drop a vendor below 4 working choices; there's already a buffer
entry to fall back on. When you next refresh this file, if any vendor drops
below 5 *working* entries (i.e. a second one in the same vendor goes
deprecated), research and add a replacement immediately rather than waiting
for the next scheduled audit. This is the floor, not the ceiling — DeepSeek,
MiniMax, and Moonshot each carry well more than 5 now (see below), since
they can pick from any OpenRouter-hosted model, not just their own vendor's.

## OpenRouter: any-vendor picks (2026-07-20, refreshed 2026-07-20)

DeepSeek, MiniMax, and Moonshot all route through the same
`OPENROUTER_API_KEY` (see the note at the top of `providers.yaml`), so
unlike Anthropic/OpenAI/Google — each locked to their own vendor's models —
these three can each be pointed at *any* OpenRouter-hosted model. Their
`models:` catalogs now carry their original vendor-specific lineup **plus**
a shared block covering the **top 15 models on OpenRouter's [LLM
Leaderboard](https://openrouter.ai/rankings#leaderboard-table)** by weekly
usage, excluding anything from Anthropic/OpenAI/Google (pick those from
their own native slot — better feature support) and anything already
covered by one of the three vendor-specific lists in this file (so e.g.
`deepseek/deepseek-v4-pro` doesn't appear twice in DeepSeek's own dropdown
— it's already there). That's why the shared block below is 9 entries, not
15: of the top 15 leaderboard entries, 6 are Anthropic/OpenAI/Google
(excluded) and 6 more are already vendor-list duplicates
(`deepseek-v4-flash`, `deepseek-v4-pro`, `deepseek-v3.2`, `minimax-m3`,
`kimi-k2.6`, `kimi-k3`), leaving these 9 net-new entries. Pricing verified
the same day via OpenRouter's public `/api/v1/models` endpoint:

| Rank | Model | Pricing (in/out per M) |
|---|---|---|
| 1 | `tencent/hy3` | $0.14 / $0.58 |
| 2 | `xiaomi/mimo-v2.5` | $0.14 / $0.28 |
| 5 | `z-ai/glm-5.2` | $0.959 / $3.014 |
| 6 | `nvidia/nemotron-3-ultra-550b-a55b:free` | $0 / $0 |
| 13 | `stepfun/step-3.7-flash` | $0.20 / $1.15 |
| 15 | `poolside/laguna-m.1:free` | $0 / $0 |
| 17 | `xiaomi/mimo-v2.5-pro` | $0.435 / $0.87 |
| 29 | `x-ai/grok-4.5` | $2.00 / $6.00 |
| 33 | `mistralai/mistral-nemo` | $0.019 / $0.03 |

(Rank = position on the LLM Leaderboard as of 2026-07-20, before excluding
Anthropic/OpenAI/Google/already-covered entries — included so this list can
be re-derived from a future leaderboard snapshot without redoing the whole
selection from scratch.)

**Update 2026-07-21:** `tencent/hy3:free` was retired by OpenRouter within
a day of being added — confirmed gone entirely from
`/api/v1/models`, and calling it returned an HTTP 404 pointing at
`tencent/hy3` (the paid version, $0.14/$0.58) as the replacement. Swapped
in `providers.yaml` (catalog entry and the OpenRouter 1 slot's active
`model:`, which had been set to the dead slug). **Lesson for next
refresh:** the `:free` variants in this shared block
(`nvidia/nemotron-3-ultra-550b-a55b:free`, `poolside/laguna-m.1:free`)
carry the same risk — OpenRouter's free tiers can disappear with no
notice, unlike paid ones. Re-verify both still resolve before relying on
this file being current; as of 2026-07-21 both are still confirmed live.

**Update 2026-07-21 (later):** `poolside/laguna-m.1:free` turned out to be
unreliable beyond just the retirement risk above — live-tested across this
session it failed three different ways (HTTP 500, HTTP 400 "Server tool
request failed", and HTTP 429 rate-limit) with the app's exact
`reasoning.effort: xhigh` + `openrouter:web_search` tool combo, including
one case where it still failed after the tools-retry fallback. A 3x
back-to-back retest of the free tier confirmed it's just flaky capacity,
not a one-off. Switched the OpenRouter 3 slot's active `model:` to
`z-ai/glm-5.2` (3/3 clean in the same retest, vs. `xiaomi/mimo-v2.5`'s 1/3
HTTP 500 in the same test — picked GLM over the cheaper Xiaomi entry for
that reason). `poolside/laguna-m.1:free` is left in the catalog as a
selectable option, just no longer the default.

Also added `moonshotai/kimi-k3` ($3.00 / $15.00) directly to Moonshot's own
lineup — it was listed as "rumored, not released" the last time this file
was verified (2026-07-14); it's out now and ranks #23 on the leaderboard
and #3 on the Artificial Analysis Intelligence Index. Notably pricier than
the rest of Moonshot's lineup, so it was added as an available pick, not
made the default.

**Update 2026-08-12 (full refresh):** Re-verified all 9 shared-block
entries and the fresh top-20 leaderboard snapshot via a dedicated research
pass. The leaderboard composition itself didn't change — no new non-
Anthropic/OpenAI/Google vendor cracked the top 20 beyond what's already
vendor-covered. Two real changes:

- `z-ai/glm-5.2` (the OpenRouter 3 slot's active model) got repriced
  ~49% cheaper: $0.959/$3.014 → $0.49/$1.54. Confirmed directly via
  `/api/v1/models`, not just the research pass.
- `tencent/hy3` (OpenRouter 1's active model) repriced slightly cheaper:
  $0.14/$0.58 → $0.132/$0.528.
- **`poolside/laguna-m.1:free` is now fully retired** — confirmed absent
  from `/api/v1/models` entirely (not just deprioritized). This is the same
  model that got swapped out as OpenRouter 3's *active* selection back on
  2026-07-21 for being unreliable (500/400/429 failures); it had stayed in
  the catalog as a selectable-but-not-default option until now. Poolside's
  free tier moved to a new "2.1" generation (`laguna-s-2.1:free`,
  `laguna-xs-2.1:free`); swapped the catalog entry to `laguna-s-2.1:free`
  (262K context, rank #10 by weekly usage) so the slug at least resolves,
  but it inherits no reliability track record from the old one — worth a
  live-testing pass before trusting it the way `laguna-m.1` was trusted.
- `nvidia/nemotron-3-ultra-550b-a55b:free` (OpenRouter 2's active model)
  confirmed still alive and free, unchanged pricing, slipped from rank #6
  to #9 by weekly usage but that doesn't affect its availability.
- `xiaomi/mimo-v2.5`, `stepfun/step-3.7-flash`, `xiaomi/mimo-v2.5-pro`,
  `x-ai/grok-4.5`, `mistralai/mistral-nemo`: all unchanged.

## Local LLMs (LM Studio) — added 2026-07-20

Two provider slots, `local1`/`local2` (`local: true` in `providers.yaml`),
talk to a local OpenAI-compatible server (LM Studio by default) instead of
a hosted vendor API. No `models:` catalog and no pricing tracking here —
by design, since the whole point is that a local server's model list
changes as the user loads/unloads models, and the app queries it live via
`GET /api/config/providers/{key}/local-models` rather than tracking it in
this file. See the "Local LLMs (LM Studio)" section in `README.md` for the
full behavior (live model dropdown, `host.docker.internal` networking,
$0/M pricing).

**Update 2026-08-12:** Re-checked both active selections against the live
model list. `local1` (`deepseek/deepseek-r1-0528-qwen3-8b`) is unchanged —
still present, still the only dedicated reasoning-tuned model currently
downloaded.

`local2` was briefly swapped from `openai-gpt-oss-20b-abliterated-
uncensored-neo-imatrix` to `qwen3.6-35b-a3b-uncensored-hauhaucs-aggressive`
(newer generation, larger, and a MoE architecture with only ~3B active
params per token — looked like a safe upgrade on paper) and then reverted
the same day after live-testing: it hung for 25+ minutes on a single
one-sentence prompt with no response, while LM Studio's own server stayed
responsive to other requests in the meantime (confirmed via a lightweight
`GET /v1/models` call), meaning it wasn't a crash — the model was just
impractically slow/heavy on this hardware. **Lesson: a MoE model's "active
params" figure (e.g. the "a3b" in a model name) describes compute cost per
token, not memory footprint — the full weight set generally still needs to
be resident or paged in for routing to reach any expert, so it is not a
reliable proxy for whether a large local model will actually run
acceptably.** Reverted to the previously-confirmed-working
`openai-gpt-oss-20b-abliterated-uncensored-neo-imatrix` and live-verified
a normal-speed response before committing. Future refreshes: always
live-test a new local-model pick with a real run before keeping it, not
just confirm it appears in the live model listing — being downloaded
doesn't mean it's runnable at a usable speed.

## Summary

28 of 30 *originally-curated* catalog entries (5 per vendor × 6 vendors,
before the OpenRouter any-vendor expansion above) are confirmed working.
Two are deprecated, both Google, both already superseded by working entries
already in the catalog:

| Provider | Model | Status | Notes |
|---|---|---|---|
| Google | `gemini-2.5-pro` | ⚠️ **deprecated** | Shuts down 2026-10-16. Replacement: `gemini-3.1-pro-preview` (already in the catalog, now the active default). |
| Google | `gemini-2.5-flash-lite` | ⚠️ **not added** — considered and rejected | Also shuts down 2026-10-16 (~3 months out, fails our 6-month buffer bar) and reported throwing intermittent 404s as of 2026-07-09. Deliberately not added to the catalog; noted here so nobody re-adds it without checking first. |

Everything else below is `working` with pricing verified against the
provider's own current docs / OpenRouter model pages, unless noted.

## Anthropic

| Model | Status | Pricing (in/out per M) | Notes |
|---|---|---|---|
| `claude-opus-4-8` | working | $5.00 / $25.00 | No longer the recommended Opus default — docs now point to `claude-opus-5`. Tentative retirement not before 2027-05-28. |
| `claude-sonnet-5` | working | $2.00 / $10.00 | **$2/$10 confirmed permanent** as of 2026-08-12 — the scheduled bump to $3/$15 on 2026-09-01 will not occur. Tentative retirement corrected to not before **2027-06-30** (2027-02-17, the prior value here, is actually Sonnet 4.6's date). |
| `claude-haiku-4-5` | working | $1.00 / $5.00 | Tentative retirement not before 2026-10-15. |
| `claude-opus-4-7` | working | $5.00 / $25.00 | On Anthropic's "legacy models" table but not deprecated. Tentative retirement not before 2027-04-16. |
| `claude-fable-5` | working | $10.00 / $50.00 | Top-tier flagship, above Opus 4.8/5, GA since 2026-06-09. 1M context, always-on adaptive thinking. Tentative retirement not before 2027-06-09. |
| `claude-opus-5` | working | $5.00 / $25.00 | **Added 2026-08-12.** Released 2026-07-24 — now Anthropic's recommended default over `claude-opus-4-8` for complex agentic/enterprise work ("close to Fable 5 on many tasks at half the price"). Same pricing as Opus 4.8, 1M context, 128K max output. Tentative retirement not before 2027-07-24. Added as the 6th/buffer entry, not swapped in as the active model. |

Sources: platform.claude.com/docs/en/about-claude/models/overview, platform.claude.com/docs/en/about-claude/model-deprecations, platform.claude.com/docs/en/about-claude/pricing

## OpenAI

| Model | Status | Pricing (in/out per M) | Notes |
|---|---|---|---|
| `gpt-5.6-sol` | working | $5.00 / $30.00 | Flagship of the GPT-5.6 family (launched 2026-07-09). Also usable as replacement for `gpt-5-pro-2025-10-06`/`o3-pro-2025-06-10` via `reasoning.mode: pro`. |
| `gpt-5.6-terra` | working | $2.00 / $12.00 | **Repriced 2026-07-30** (was $2.50/$15.00, ~20% cut). Mid-tier; "competitive with GPT-5.5 at half the cost" per OpenAI. |
| `gpt-5.6-luna` | working | $0.20 / $1.20 | **Repriced 2026-07-30** (was $1.00/$6.00 — output cut ~80%). Cheapest GPT-5.6 tier by a wide margin now. |
| `gpt-5.5` | working | $5.00 / $30.00 | Still active, no sunset date. |
| `gpt-5.4-mini` | working | $0.75 / $4.50 | Prior generation, smaller/cheaper size class — deliberately distinct from the four GPT-5.6/5.5 entries above. Added as the 5th/buffer entry. Confirmed not on the deprecation list (only cited as the *migration target* for retiring `gpt-5-mini-2025-08-07` and `o4-mini-2025-04-16`). |

No newer generation than GPT-5.6 has shipped as of 2026-08-12 (unconfirmed
rumors of a next model — possibly "Astra," possibly branded GPT-5.7/GPT-6 —
are circulating but nothing public; not a catalog change).

**Retiring 2026-12-11 (not in our catalog, but worth knowing if anyone hand-edits a model string):** `gpt-5-2025-08-07`, `gpt-5-mini-2025-08-07`, `gpt-5-nano-2025-08-07`, `gpt-5-pro-2025-10-06`, `o3-2025-04-16`, `o3-pro-2025-06-10`. Confirmed unchanged 2026-08-12.

Sources: developers.openai.com/api/docs/pricing, developers.openai.com/api/docs/deprecations, developers.openai.com/api/docs/models/gpt-5.4-mini

## Google Gemini

| Model | Status | Pricing (in/out per M, ≤200K tokens) | Notes |
|---|---|---|---|
| `gemini-3.1-pro-preview` | working | $2.00 / $12.00 | Flagship; still officially "Preview" despite being out since 2026-02-19 (no graduation announced as of 2026-08-12). Doubles to $4/$18 above 200K tokens (not tracked by our cost estimator). **Active default model.** |
| `gemini-3.6-flash` | working | $1.50 / $7.50 | **Swapped in 2026-08-12**, replacing `gemini-3.5-flash` — released 2026-07-21, same input price, ~17% cheaper output, 1M context, better coding/long-context/computer-use benchmarks. Straight upgrade. |
| `gemini-3.1-flash-lite` | working | $0.25 / $1.50 | Stable, released 2026-05-07. Routine ~1yr shutdown date of 2027-05-07 (not urgent). |
| `gemini-3-flash-preview` | working | $0.50 / $3.00 | Older preview tier (released 2025-12-17) that `gemini-3.6-flash` eventually supersedes, but "no shutdown date announced" as of 2026-08. |
| `gemini-2.5-pro` | ⚠️ **deprecated** | $1.25 / $10.00 | Shuts down 2026-10-16 (date confirmed unchanged 2026-08-12). Replacement: `gemini-3.1-pro-preview`. Kept in the catalog (not deleted) with `status: "deprecated"`. **New as of 2026-08:** multiple forum reports of early 404s ("no longer available to new users") on new GCP projects, ahead of the official shutdown date — existing projects appear unaffected so far. |
| `gemini-3.5-flash-lite` | working | $0.30 / $2.50 | **Added 2026-08-12.** Released 2026-07-21 alongside `gemini-3.6-flash`. Added as the 6th/buffer entry to restore a 5th *working* option now that `gemini-2.5-pro` is deprecated. |

**Considered and rejected:** `gemini-2.5-flash` and `gemini-2.5-flash-lite`
(the old flash-lite, not the new one added above) — both shut down
2026-10-16. Their intermittent-404 issue (first reported 2026-07-09) has
**not been resolved and has gotten worse** as of 2026-08-12: both are now
actively returning "no longer available to new users" for new API keys
ahead of the official shutdown. Do not add either.

Sources: ai.google.dev/gemini-api/docs/models, .../pricing, .../deprecations, .../changelog, discuss.ai.google.dev (404 report threads)

## DeepSeek (via OpenRouter)

| Model | Status | Pricing (in/out per M) | Notes |
|---|---|---|---|
| `deepseek/deepseek-v4-pro-0813` | working | $0.435 / $0.87 | **Swapped in 2026-08-12.** The original `deepseek/deepseek-v4-pro` slug (still callable) got repriced to $1.168/$2.336 — a 2.68x hike, confirmed directly via `/api/v1/models`. This dated slug is explicitly the GA release of the same model, still at the original launch pricing. Re-check whether this dated slug itself gets repriced on the next refresh. |
| `deepseek/deepseek-v4-flash-0731` | working | $0.08 / $0.18 | **Swapped in 2026-08-12.** Same situation as v4-pro — the original `deepseek-v4-flash` slug got repriced to $0.14/$0.28 (~1.6x). This dated slug is a "re-post-trained revision" (OpenRouter's own description) at close to the original price. |
| `deepseek/deepseek-r1` | working | $0.70 / $2.50 | Original R1 (2025-01-20), still live. Unchanged. |
| `deepseek/deepseek-v3.2` | working | $0.269 / $0.40 | Sparse-attention model, released 2025-12-01. Unchanged since the 2026-07-20 correction. |
| `deepseek/deepseek-r1-0528` | working | $0.50 / $2.15 | Newer point release of R1, cheaper than the base R1 entry above. Unchanged. |

No DeepSeek model newer than V4 exists yet as of 2026-08-12 (no "V4.1"/"V5"
in the live OpenRouter listing).

Source: `curl -s https://openrouter.ai/api/v1/models`, cross-checked against openrouter.ai/deepseek

## MiniMax (via OpenRouter)

| Model | Status | Pricing (in/out per M) | Notes |
|---|---|---|---|
| `minimax/minimax-m2.7` | working | $0.30 / $1.20 | **Repriced 2026-08-12** (was $0.24/$0.96). 205K context, released 2026-03-18. Note: OpenRouter's own vendor page still shows the old promo price — `/api/v1/models` (used here) is authoritative. |
| `minimax/minimax-m2` | working | $0.255 / $1.02 | Coding/agentic-focused, released 2025-10-23. Unchanged. |
| `minimax/minimax-m3` | working | $0.30 / $1.20 | Flagship — multimodal, 1M context, released 2026-05-31. Unchanged; still the flagship as of 2026-08-12. |
| `minimax/minimax-m1` | working | $0.55 / $2.20 | **Input repriced 2026-08-12** (was $0.40; output unchanged). Oldest of the lineup, superseded in capability but not deprecated. |
| `minimax/minimax-m2.5` | working | $0.22 / $0.90 | **Input repriced 2026-08-12** (was $0.15; output unchanged). |
| `minimax/minimax-m3:batch` | working | $0.15 / $0.60 | **Added 2026-08-12.** Batch-processing variant of the M3 flagship at half price (and half context — 524K vs M3's 1M). Now the cheapest MiniMax tier, cheaper than m2.5 above. Added as the 6th/buffer entry. |

Source: `curl -s https://openrouter.ai/api/v1/models`, cross-checked against openrouter.ai/minimax

## Moonshot AI / Kimi (via OpenRouter)

| Model | Status | Pricing (in/out per M) | Notes |
|---|---|---|---|
| `moonshotai/kimi-k2-thinking` | working | $0.60 / $2.50 | Released 2025-11-06. Unchanged. |
| `moonshotai/kimi-k2.6` | working | $0.5795 / $2.44 | **Repriced cheaper 2026-08-12** (was $0.66/$3.41). Released 2026-04-20. |
| `moonshotai/kimi-k2.7-code` | working | $0.67 / $3.40 | **Repriced slightly cheaper 2026-08-12** (was $0.719/$3.49). Flagship (coding-focused), released 2026-06-12. |
| `moonshotai/kimi-k2` | working | $0.57 / $2.30 | Original K2 (2025-07-11, aka "K2 0711"). Unchanged. |
| `moonshotai/kimi-k2-0905` | working | $0.60 / $2.50 | Mid-point release between K2 and K2.6. Unchanged. |
| `moonshotai/kimi-k3` | working | $3.00 / $15.00 | Unchanged. Re-confirmed 2026-08-12 still ranked #3 on the Artificial Analysis Intelligence Index, "comparable to Opus 4.8 and GPT-5.5" — still worth keeping as the pricier 6th option. |

**Update 2026-07-20:** Kimi K3 is out — see "OpenRouter: any-vendor picks"
above. It's in the catalog at $3.00 / $15.00, added as an extra option
(not the default).

**Update 2026-08-12:** No Moonshot model newer than K3 exists yet. Found
(but did not add) `moonshotai/kimi-k2.5` ($0.57/$2.85, released
2026-01-27) — it predates K3 and doesn't clearly improve on the existing
lineup, just fills a chronological gap.

Source: `curl -s https://openrouter.ai/api/v1/models`, cross-checked against openrouter.ai/moonshotai

## How to refresh this file

Have 7 agents research in parallel: one per vendor (Anthropic, OpenAI,
Google, DeepSeek, MiniMax, Moonshot), each given that vendor's current
catalog entries and asked to verify status/pricing and flag a newer
flagship — plus one more covering the shared "OpenRouter: any-vendor
picks" block specifically (leaderboard re-check, reliability check on any
`:free` entries, since those can vanish without notice). Then, for any
vendor that drops below 4 *working* entries, spawn one more targeted agent
to find a replacement immediately (see the OpenAI/Google follow-up passes
above for the prompt shape). Then:

1. Update pricing numbers in `backend/config/providers.yaml` for anything
   that changed.
2. Add `status: "deprecated"` to any catalog entry a vendor has sunset (see
   the `gemini-2.5-pro` entry for the exact format) — this is what the UI
   uses to refuse selecting it (`PUT /api/config/providers/{key}/model`
   rejects it with a 400, and the dropdown greys it out). Don't delete the
   entry — keeping it with a status is the record of why it's gone.
3. If the *currently active* `model:` for a provider becomes deprecated,
   switch it to the vendor's recommended replacement so the running config
   never defaults to a dying model.
4. If a vendor is down to fewer than 5 total entries (i.e. you removed one
   instead of flagging it), add a new 5th entry to restore the buffer.
5. Update this file's tables and "Last verified" date.
