---
name: create-campaign
description: Build a Sellvance cold-outreach campaign end-to-end via the Sellvance MCP server — from discovery search through segments, enrichments, sequence, and campaign creation — for a specified ICP. Use this skill whenever the user asks to create a new Sellvance outreach campaign, cold-email sequence, or lead-generation pipeline. Also use it for related phrases like "set up outbound for X", "build a campaign targeting Y", "new ICP campaign", or "spin up outreach for Z" — even when the user doesn't literally say "campaign." The skill walks the canonical Prospects→Qualified onboarding flow, applies cold-email craft rules, and leaves the campaign paused for safe review.
---

# Create a Sellvance Outreach Campaign

This skill teaches you to build a complete cold-outreach campaign from scratch using the Sellvance MCP server tools. Follow it whenever the user wants a new campaign for a specific Ideal Customer Profile (ICP).

The build produces: two segments (Prospects + Qualified), a saved discovery search, filter configs, an enrichment chain that scores ICP fit before spending on contact lookups, a sequence appropriate to the goal (typically 2 or 5–7 steps), and a campaign bound to the Qualified segment. At the end the campaign is **paused** — leads only flow once the user enables the saved search and raises the campaign's `add_limit`. Activation is a deliberate multi-step flip after pilot validation, never a default-on.

## When to use

- User says "create a new campaign for [ICP]" / "build outreach for [segment]" / "spin up a new ICP".
- User describes a group of companies they want to email cold.
- User wants to clone an existing campaign targeting a different ICP (still use this flow — you build fresh per ICP).

**Do not** use for: editing copy on an existing campaign, replying to individual leads, running ad-hoc discovery queries without intent to build a campaign.

## Guiding principles

**Simulate a fresh workspace.** Even if the workspace already has segments, sequences, or automations from other campaigns, do not inspect or reuse them. Building each campaign through the same canonical flow keeps the process reproducible and prevents silent drift between ICPs. Account-level infrastructure that is genuinely shared (mailboxes, enrichment profiles, billing balances) is fair to read.

**Safe defaults.** Campaigns are created with `is_active=false`, `add_limit=0`, autopilot off, and saved search disabled. Nothing sends until the user explicitly flips switches after pilot validation.

**AI-first qualification.** The enrichment chain runs the AI ICP-fit check BEFORE spending on KDM lookup or email validation. Slightly higher AI cost per lead, but prevents wasting downstream connects on the 60–70% of leads that won't be fits.

## Phase 0 — Interview the user

Before touching any MCP tool, get these answers. Short questions, load-bearing.

1. **Sender identity.** Who appears in the "From" field? Real human name only — sender-name + brand-name mashups read as templated. If the sender is a founder, lean into founder-to-founder framing.
2. **ICP (sharply narrowed).** Which niche, which geography, which role? **Subcategory narrowing is mandatory.** Broad ICPs ("B2B SaaS", "marketing agencies", "consultants") contain multiple lifecycle stages with opposite pains. Pick ONE subcategory where the acute pain is the same across all leads. Example: not "B2B SaaS" but "bootstrapped B2B SaaS, no sales hires, post-PMF pre-Series-A." If the user gives a broad ICP, push them to narrow it before building.
3. **Audience-channel fit.** Is cold email the right channel for this audience? Be cautious about pitching cold email at cold-email professionals (sales-led growth teams, outbound agencies, BDR-heavy SaaS) — they have the highest defenses against cold email because they use it daily. Be cautious about "stop doing X manually" pitches at mature buyers who automated X years ago. If channel-audience fit looks wrong, flag it and let the user decide before building.
4. **Proof signals.** Customer metrics, testimonials, awards? If no proof yet, copy uses honest-founder framing — never fabricate.
5. **Sequence shape.** 2-step or 5–7-step? 2-step is for portfolio ICP experiments (faster signal across many audiences, used when you're still validating which ICPs work). 5–7-step is for validated ICPs where the goal is maximum reply extraction per lead. Industry data: 60–70% of replies come from follow-ups 2–4 — a 2-step under-extracts replies per ICP by design.
6. **Goal of reply.** What single action do they want the recipient to take? The only realistic cold-email CTA is yes/no. No meeting asks. No "15 minutes to learn more."
7. **Language and geography.** Virtually always English. If targeting EU, unsubscribe link is legally required (default in this skill anyway).
8. **Personalization.** Does the user want per-lead AI-generated personalization in the email — and what kind? This determines what fields the AI agent extracts beyond the ICP-fit verdict, and whether a second AI agent is needed for DB-lookup personalization.

If any answer is "I don't know," stop and resolve it. A build done on vague inputs produces copy that gets deleted on sight.

## Phase 1 — Copy craft (non-negotiable)

Before writing any email copy, consult the **`write-cold-email`** skill. It is the canonical reference for cold-email copy craft: pain sniffing, contention-tested ideas, tone calibration, body structure, subject lines, anti-patterns, and the self-check every draft must pass.

The rules apply identically to every step in the sequence. Drafts that violate them will be rejected on review — run the self-check from `write-cold-email` before presenting any draft.

### Universal voice rules

- **No marketing language anywhere.** "The only way to grow," "scale your X," "unlock," "supercharge," "transform" — all dead. Read every sentence and ask: would a real human say this in person?
- **Never use the word "free."** It signals cheap and triggers spam classifiers. To offer something at no charge, frame it as "what happens when you reply" or "for prospects who engage" — value through earned action, not freebies.
- **Fake personalization is detected.** The audience knows the `{{first_name}} I saw your post at {{company}}` pattern. Use merge fields only where the fallback is genuinely natural.
- **Exclusivity must be real.** "A few prospects a month, that's my bandwidth" only works if the sender actually caps it. Once said without a real cap, credibility erodes permanently.
- **Use timeframes that sound substantial without lying.** "Years of doing X" beats "18 months of doing X" when both are accurate.
- **From-name is the real sender's real name.** Avoid sender-name + brand-name mashups — they read as templated.
- **Match the sender's voice to the audience.** Founder-to-founder peer voice for founder audiences. Industry-insider voice for vertical audiences. Avoid corporate-vendor voice unless the audience is procurement.
- **Calibrate vocabulary per ICP — this is not a fixed template across campaigns.** Each audience has native words and jargon that reads as foreign. "Pipeline" is natural to sales-literate audiences (SaaS founders, marketing agencies) but foreign to others: staffing firms say "clients / job orders / placements"; accounting/tax firms say "clients / the practice / engagements"; trades and local services say "jobs / customers". Using the wrong register quietly undercuts the peer-credibility the whole email depends on. At Phase 0, decide whether the audience is sales-native or not, and write the opener in their words. Also mind the peer frame: "fellow founder" fits bootstrapped SaaS and scrappy agency owners, but a CPA or attorney is a "fellow business owner," not a founder — using "founder" on a professional-services principal reads wrong.

### AI inbox summary survivability (2026 constraint)

Gemini, Apple Intelligence, and Outlook Copilot now reduce many cold emails to a 1-sentence preview before the recipient ever sees the body. Test every email: *what would a 1-sentence AI summary of this say?* If the offer doesn't survive, rewrite.

- Concrete claims survive; abstractions don't. "We automate X" disappears. "47 companies in [recipient's ICP] ready to message" survives.
- The first two sentences carry the whole email. Everything after must be expendable.

### Pain → solution → offer compression (for 2-step sequences)

- Email 1 must carry pain + solution + offer in one beat. Each gets compressed.
- Pain belongs in a STATEMENT, not a question. Questions give an exit ("Need pipeline?" → "no, delete"). Statements they can't disagree with leave them in the email.
- The personalized opener can carry pain implicitly. Handing the recipient a curated list of their potential customers implicitly assumes they want pipeline — saves explicit pain-naming.
- Email 2 is the reminder, ideally with an exclusive add-on for those who engage. Frame the add-on as the consequence of replying, not as a freebie.

### Choosing the personalization wedge: vertical vs. horizontal ICPs

The "I pulled a list for you" wedge — showing the recipient a count and sample of companies matching their ICP — is powerful but only works when the recipient's clients are **vertically defined**. Judge which kind of business the ICP is at Phase 0:

**Vertically-specialized service businesses** (staffing agency focused on manufacturing, marketing agency focused on DTC e-commerce, recruiting firm for healthcare). Their clients map to a clean industry/vertical. Agent #1 can extract "who they serve" as a specific vertical, and Agent #2 can search the discovery DB for that vertical. The count-and-sample wedge works: "47 manufacturers in your region including X, Y, Z."

**Horizontal professional services** (general accounting/tax firms, general law firms, generalist consultancies). Their clients are "every business" — a manufacturer needs a CPA, so does a dentist, so does a law firm. When you ask the AI agent "who do they serve," it returns something generic ("closely held businesses", "local small and midsize businesses"), and Agent #2 either returns an absurd count (every business in the region — 220,000+) or grabs random tiny businesses (a B&B, a DJ company) that no professional firm actually wants as clients. **The count-and-sample wedge collapses for horizontal services.**

**The fix for horizontal services: the locality wedge.** Instead of matching the recipient's *vertical*, match their *geography* — the one dimension where even a generalist has a real ICP (a CPA in Rockford serves Rockford-area businesses). Changes from the standard build:

- Add a `locality` context field (city/metro phrasing, e.g. "the Rockford area", "Fairfield County"). Agent #1 extracts it from the firm's `${discovery_company.city}` / `${discovery_company.region}`.
- Agent #2 searches by **geography** (city → metro → region fallback), biased toward substantive businesses (size 11-200, has_website, exclude micro-businesses and exclude the recipient's own peer type), and returns only `matching_icp_top_3_name` — **drop the count entirely.**
- The email says "a few businesses near you — X, Y, Z, and others in [locality]" — no number. Dropping the count sidesteps the absurd-number problem completely.
- Qualification filter checks `matching_icp_top_3_name is not empty` instead of `matching_icp_count >= 10`.

This is a per-ICP judgment call made at Phase 0. If the ICP is a generalist professional-services firm, plan for the locality wedge from the start rather than discovering mid-build that the vertical wedge produces garbage.

### Subject line patterns that work in 2026

- Personalization tokens combined with a number: `${brand_name}'s ${matching_count} clients` — survives AI summarization and creates curiosity in one beat.
- Spintax across 3–5 variants. Wrap in `{variant A|variant B|variant C}`.
- Avoid: heavy spintax in the body (signals templated send), generic "Quick question" / "Following up" openers.

### Step structure depends on the sequence shape from Phase 0

**For 2-step sequences:**

- Step 1 (`delay_days=0`) — pain + solution + offer in one beat, with personalization tokens.
- Step 2 (`delay_days=14`) — reminder + exclusive add-on gated by reply.

**For 5–7-step sequences:**

- Step 1 (`delay_days=0`) — full first touch, pain-named.
- Steps 2 to N-2 — each anchored on ONE distinct pain or angle, no pitch overlap (typical cadence: +3, +4, +5, +5 days).
- Step N-1 (around day 21) — "wrong person?" bump.
- Step N (around day 26) — breakup with three-option CTA (yes / no / later) to catch inbox-guilt replies.

## Phase 2 — Build workflow

Execute these phases in order. Each phase's MCP tool calls are listed. **Get user approval before running anything that creates state.** Present parameters first, execute after a "yes".

### Phase A — Segments

Create two segments using `mcp__sellvance__segments_create`:

1. **`<ICP> — Prospects`** (priority `5000`). Raw pool that the saved search dumps leads into. Leads flow through enrichments here.
2. **`<ICP> — Qualified`** (priority `10000`). Campaign target. Only fully enriched and ICP-validated leads land here.

The segment `description` field is read by the AI message generator during per-lead email composition. Write it as **ICP context for the AI**: who the recipients are, their pain points, what the sender offers them, and the sender's voice. Do NOT put internal campaign-flow notes or administrivia in there — that pollutes the context the AI uses to write copy.

### Phase B — Context fields

Required fields for a standard outreach campaign. Check each with `mcp__sellvance__workspaces_context_fields_list` and create missing ones via `mcp__sellvance__workspaces_context_fields_create`.

**Contact-lookup outputs:**

| Key | Type | Populated by | Used for |
|---|---|---|---|
| `kdm_first_name` | string | `kdm_finder` | Body greeting `${kdm_first_name}` |
| `kdm_last_name` | string | `kdm_finder` | KDM last name |
| `kdm_title` | string | `kdm_finder` | KDM job title |
| `kdm_contact` | string | `kdm_finder` | Contact info found during KDM search |
| `kdm_email` | email | `find_email` | Verified email of the KDM |
| `email_status` | string | `find_email` | ZeroBounce validation status (valid, invalid, catch-all, unknown) |
| `email_details` | string | `find_email` | ZeroBounce validation sub-status |

**AI ICP analysis outputs:**

| Key | Type | Populated by | Used for |
|---|---|---|---|
| `icp_fit` | string | `ai_agent` #1 | Overall ICP verdict (`fit` / `too_X` / `not_X`) |
| `brand_name` | string | `ai_agent` #1 | Short brand name (1–3 words) — used in subjects |
| `company_services` | string | `ai_agent` #1 | One-sentence description of what they sell |
| `icp_description` | string | `ai_agent` #1 | Who THEY sell to (their ICP, not industry) |

**Decision-criteria fields** (each filterable individually). Add as the ICP requires:

| Key | Example values | Notes |
|---|---|---|
| `b2b` | yes/no | Do they sell to businesses? |
| `is_b2b_saas` | yes/no | B2B SaaS specifically? |
| `is_bootstrapped` | yes/no | Visible VC funding signals? |
| `team_size_estimate` | "1-10", "11-50", "51-200", "201+" | AI-estimated team size |
| `has_dedicated_sales` | yes/no | Separate sales team? |

**Personalization-output fields** (only if the email template references DB-lookup vars):

| Key | Type | Populated by | Used for |
|---|---|---|---|
| `matching_icp_count` | number | `ai_agent` #2 | Count of companies in discovery DB matching lead's ICP |
| `matching_icp_top_3_name` | string | `ai_agent` #2 | Top 3 sample names for proof-of-list |

### Phase C — Filter configs

Create FilterConfigs via `mcp__sellvance__workspaces_filter_configs_create`. The `conditions` field is a list of FilterGroup objects (AND-combined at the top level).

1. **`Is ICP Fit`** — single condition: `icp_fit = "fit"`. Gates KDM Finder so it only fires on ICP-validated leads.
2. **`Has KDM`** — AND of two conditions: `kdm_first_name is not empty` AND `kdm_last_name is not empty`. Gates `find_email`.
3. **`Is ICP Fit + Email Valid`** — AND of `icp_fit = "fit"` AND `email_status = "valid"`. Gates AI Agent #2 (market lookup). Prevents burning expensive market-lookup connects on leads whose email couldn't be validated — those leads will never be emailed regardless of how good the ICP match is. Mark this filter `is_shared=true` so it can be reused across campaigns.
4. **`<ICP> — Qualified Ready`** — full AND of all qualification conditions: `kdm_first_name not empty`, `kdm_email not empty`, `email_status = "valid"`, `icp_fit = "fit"`. **If the email template uses personalization vars from AI agent #2**, also include the count threshold (e.g. `matching_icp_count >= 10`) — otherwise emails render with "1 company in your ICP" and the wedge collapses.

### Phase D — Enrichment chain on Prospects

**Canonical order: AI ICP-fit check runs FIRST**, before any paid contact lookups. This saves connects on the 60–70% non-fit leads that the chain would otherwise enrich pointlessly.

| Order | `enrichment_type` | Config essentials | `run_filters` | `allow_overwrite` |
|---|---|---|---|---|
| 10 | `ai_agent` | Structured ICP analysis. `dst_fields`: ALL descriptive + decision + verdict fields (Phase B). `prompt`: extract each field independently, then compute `icp_fit` verdict from the criteria. `use_context`: true | — (runs on every lead) | false |
| 20 | `kdm_finder` | `positions`: newline-separated titles. `dst_first_name`/`dst_last_name`/`dst_title`/`dst_contact`: KDM context fields | **`[Is ICP Fit]`** | false |
| 30 | `find_email` | `first_name_field`/`last_name_field`/`dst_field`/`status_field`/`sub_status_field`: from Phase B. `update_lead_contact`: true | **`[Has KDM]`** | false |
| 40 | `ai_agent` (optional, market lookup) | Only if email template needs `matching_icp_count` / `matching_icp_top_3_name`. `dst_fields`: those fields. `prompt`: derive search params from `icp_description`, call discovery search tool, return count + top 3. | **`[Is ICP Fit + Email Valid]`** | false |
| 50 | `qualification` | `qualification_name`: describe the gate. `filters`: `[<ICP> — Qualified Ready]`. `dst_field`: `is_qualified`. `positive_move_to_segment`: sqid of Qualified segment. (`write_role_relevance` is on by default — leave it out) | — (uses `config.filters`) | true |

**Role relevance (compliance).** France, Finland, Canada, Australia and New Zealand allow cold email to a named person only when the offer fits their job, and the platform holds such leads back without a recorded reason. The qualification step does this by default (`write_role_relevance` defaults to true; only send `false` to turn it off): for every qualified lead without one it writes one sentence ("why this offer fits this person's job") to the lead's `role_relevance` field. Alternatively add `role_relevance` to an `ai_agent` step's `dst_fields` (it is a lead field, no context field needed; the agent gets the standard one-sentence instruction).

**Why this order matters.** Old order (KDM → email → AI) spent contact-lookup connects on every lead, including non-fits. New order spends $0.10–0.20 of AI on every lead but saves all downstream costs on the 60–70% non-fits. Net: higher precision in Qualified for similar total cost.

**Structured AI extraction (Agent #1).** Don't have the AI agent just return a single verdict. Have it extract decision-making fields independently:

- Descriptive fields (usable in email personalization): `brand_name`, `company_services`, `icp_description`
- Decision criteria (each filterable individually): `b2b`, `is_b2b_saas`, `is_bootstrapped`, `team_size_estimate`, `has_dedicated_sales`
- Overall verdict (computed from the above): `icp_fit`

Benefits: personalization vars come for free, filtering can use any individual criterion, transparency on what's driving rejections.

**Two-agent pattern for DB-lookup personalization (Agent #2).** When the email template needs vars like "X companies in Y industry including A, B, C":

- Agent #1 extracts the recipient's ICP from their website (writes to `icp_description`)
- Agent #2 queries the discovery DB with that ICP, stores count + top 3 names

Agent #2 requires the AI agent's tool layer to include `companies_search` API access. Confirm tool access before relying on this pattern in templates.

**Schema gotcha.** AI agent uses `dst_fields` (plural, list), NOT `dst_field` (singular). Common 400 error on first try.

**`allow_overwrite` varies.** AI agents and external API calls (kdm_finder, find_email) cost connects, so skip re-running. Qualification is a cheap local evaluation — free to re-evaluate, which matters if upstream values change.

**How find_email works.** Generates email candidates from the KDM name + company domain, scores them by observed email patterns, validates via ZeroBounce in priority order. Stops on the first valid or catch-all result. Both the found email and the validation status/sub-status are written in one pass.

### Phase E — Saved discovery search

**Sampling actual results is MANDATORY before committing the saved search.** Counts alone don't tell you precision. Read 5–10 company names and websites from the candidate query before saving.

Build the discovery search iteratively:

1. Look up reference IDs via `mcp__sellvance__discovery_countries_list`, `discovery_industries_list`, etc.
2. Preview matches with `mcp__sellvance__companies_search` at `limit=10`. **Read every name.** Real ICP fits, or false positives?
3. Iterate the query until 5/5 of the sampled top results look right.

**Full-text `about` parameter pitfalls.** This is the single highest source of bad campaign performance.

- Industry category labels (`about="B2B SaaS"`, `about="fintech"`, `about="agency"`) tend to catch the ECOSYSTEM around the category, not the actual products. Companies that *sell to* SaaS, write *about* SaaS, or build *for* SaaS all match `about="SaaS"`. Real measured precision: `about="SaaS"` returned 80% non-fits in sample (boilerplates, content sites, dev shops, reseller marketplaces).
- Companies rarely self-label with the analyst-style category their industry uses. They describe what they DO and WHO they serve.
- **Use self-referential product-language phrases for precision.** Patterns like `about="our platform helps"`, `about="we built"`, `about="our software"` filter for actual product companies — the possessive "our" + product noun is a signal only product companies use about themselves. Real measured precision: `about="our platform helps"` returned 5/5 real B2B SaaS products in sample.

**Layered searches into the same Prospects segment.** Multiple saved searches can share the same `add_to_segment`. The platform dedupes overlap automatically. Pattern: start with ONE high-precision search for pilot. If pilot validates the AI agent's filtering, layer additional precision-aware searches for scale. Don't layer until pilot data justifies it — wide funnels mean wide AI agent bills.

**Discovery DB caveats to expect:**

- **Size filters are unreliable.** `size=[Micro]` (1–9 employees) can return companies with 50–200+ employees, including publicly-traded ones. A measured pilot batch returned 5/5 results >10 employees despite the Micro filter (Docker, Elastic, Whatfix among them — all well-known mid/large companies). The AI agent's `team_size_estimate` check is the actual precision filter — do not trust the discovery DB's size declaration alone.
- Founded-year and industry classifications can be stale. Don't rely on them alone for qualification.
- **Implication for cost planning:** the AI agent is functionally your entire ICP filter, not a backstop. Cost-per-Qualified-lead = AI cost ÷ true fit rate. If true fit rate is 5%, expect ~$2-6 per Qualified lead before downstream KDM/email costs.

**Other filter preferences.** Country, size, and `has_website=true` are reliable hard filters. `industry` is reliable and should be used to narrow the pool. `keywords` is sparse — prefer `about`.

Once the query is right, create via `mcp__sellvance__saved_searches_create`:

- `name`: short label (e.g. `US <niche> <size descriptor>`).
- `add_to_segment`: Prospects segment sqid.
- `params_json`: JSON-encoded search params.
- `add_limit`: 10 (per-run daily cap when scheduler fires).
- `rejected_segment`: workspace's "Rejected" segment if one exists. **Company-GUID-level blocklist** — never re-suggests any person from a company in the rejected segment.
- `is_enabled`: **always `false`** at creation. Enable only after pilot validates the chain.

If creation defaults `is_enabled=true`, immediately patch it to `false` via `saved_searches_update`.

### Phase F — Sequence and steps

Create the sequence via `mcp__sellvance__sequences_create`. The `objective` field is read by the AI during message generation — include the ICP pains, the sender's value prop, the goal of the sequence, and the tone rules. Treat it as context for the AI, not marketing copy for humans.

Then add steps via `mcp__sellvance__steps_create`. The step structure depends on the sequence shape chosen in Phase 0:

**For 2-step sequences** (portfolio ICP experiments):

1. **Step 1** (`delay_days=0`) — Pain + solution + offer compressed. Personalization tokens in subject and first sentence.
2. **Step 2** (`delay_days=14`) — Reminder + exclusive add-on gated by reply.

**For 5–7-step sequences** (validated ICP):

1. **Step 1** (`delay_days=0`) — Full first touch.
2. **Steps 2 to N-2** — Each anchored on ONE distinct pain or angle (typical cadence: +3, +4, +5, +5 days).
3. **Step N-1** (around day 21) — Wrong-person bump.
4. **Step N** (around day 26) — Breakup with three-option CTA (yes / no / later).

Use `${kdm_first_name}` in the body greeting. If AI-extracted personalization is enabled, weave personalization fields (`${brand_name}`, `${icp_description}`, `${matching_icp_count}`, `${matching_icp_top_3_name}`, etc.) into subjects and bodies where they fit naturally. All subjects use spintax.

### Phase G — Campaign

Create via `mcp__sellvance__campaigns_create`. **Safe defaults are not optional — ship every campaign with these:**

| Field | Value | Why |
|---|---|---|
| `sequence` | sqid of sequence from Phase F | |
| `segment` | sqid of **Qualified** segment (NOT Prospects) | Campaign sends only to enriched, ICP-validated leads |
| `email_from_contact_name` | Real human name (no brand mashup) | Shows in From: header |
| `mailboxes` | All enabled mailbox sqids from workspace | Rotation improves deliverability |
| `is_active` | `false` | Activated explicitly after pilot |
| `is_autopilot_enabled` | `false` | Messages require manual review before send |
| `is_open_tracking_enabled` | `false` | Tracking pixels trigger Gmail warnings; hurts replies |
| `is_unsubscribe_link_enabled` | `true` | CAN-SPAM, Gmail/Yahoo bulk-sender rules, EU compliance |
| `add_limit` | `0` | No auto-enrollment until pilot validates |
| `mark_completed_after` | ~7 for 3-step, ~20 for 7-step | Days after last step send before auto-completing |

**Activation is never a default-on.** The campaign is created paused. Activation is a deliberate multi-step flip after Phase H validates everything.

### Phase H — Validate before scaling

**Phase H is two distinct validations:** the enrichment pipeline first (validates source data + AI agent), then message preview (validates rendered copy). Don't skip either, don't combine them.

**Top up enough connects for ~100 leads of processing** before any activation. Otherwise enrichments fail silently mid-batch.

**Cost shape per lead** with AI-first ordering:

- Non-fit lead: ~$0.10–0.20 (AI triage only — gates stop everything else)
- Fit lead: ~$0.30–0.50 (AI triage + KDM + email + market-lookup AI if used)
- Pilot of 100 leads: ~$15–40 total

#### Step 1 — Test the enrichment pipeline (per saved search)

**Do this BEFORE scaling — broken source data is cheap to fix at this stage and expensive after.**

For each saved search you've created:

1. Use `mcp__sellvance__saved_searches_add_now` with `count=3-5` to pull a small batch into the Prospects segment. `add_now` bypasses `is_enabled` so you don't need to flip the search on first.
2. Wait 60-90 seconds for AI Agent #1 to complete on each lead (the chain runs async per lead).
3. Check `mcp__sellvance__segments_enrichments_logs` on the Prospects segment — confirm AI Agent #1 ran successfully on each lead, no errors.
4. For each lead, inspect the AI agent output via `mcp__sellvance__leads_automation_logs`:
   - Read the extracted `brand_name`, `company_services`, `icp_description` — are they accurate to the actual company?
   - Read the decision criteria (`b2b`, `is_bootstrapped`, `team_size_estimate`, etc.) — do they reflect reality?
   - Read the `icp_fit` verdict — does it match what a human would say after looking at the company's website?

**Two failure modes to distinguish:**

- **AI agent classifies incorrectly.** If the verdict doesn't match reality on multiple leads (e.g. classifies a real bootstrapped 5-person SaaS as `too_funded`), the prompt needs work. Tighten the criteria or add clarifying examples.
- **Source data is wrong despite filters.** If the AI verdict is correct but every lead is getting rejected (e.g. 5/5 `too_big` even though you filtered for Micro size), the discovery DB filter is leaking. Read the actual company names — if they're well-known mid/large companies, the source data is broken, not the agent. **If 0/N leads in your test batch are "fit," the saved search query is fundamentally broken — fix it before scaling, otherwise you'll burn AI connects on continuous rejections with zero Qualified output.**

**Multiple saved searches feeding the same Prospects segment:** test each one separately. Fit rates can vary dramatically by `about` phrase — a 60% fit rate on one search and 0% on another is informative and tells you which searches to keep, prune, or refine.

#### Step 2 — Preview rendered messages

Only after the enrichment pipeline validates:

1. Run `mcp__sellvance__messages_preview` on the sequence against fit leads — read the rendered output.
2. Verify all `${...}` tokens resolved. Empty substitutions kill the wedge.
3. Read each message as the recipient would. Does it sound like a real human wrote it? Does the offer survive the first two sentences (the AI-summary test)?
4. If anything looks off, fix BEFORE scaling. Common issues:
   - AI agent verdict correct but personalization vars empty (Agent #2 didn't run, threshold filter blocked, etc.)
   - Spintax not resolving — verify subject template syntax
   - Discovery DB returns stale data for token substitution (e.g. wrong brand_name)

#### Step 3 — Limited activation

Only after both validations pass:

- Raise `add_limit` to 5–10/day for ramp.
- Call `mcp__sellvance__campaigns_activate`.
- For the first batch of generated messages, manually review in the UI before approving (autopilot is off by default).

**Expected failure modes** to budget for after activation:

- `find_email` validates all candidates and marks them `invalid` / `mailbox_not_found`. Common at older companies — the matched person may have left. Expect 40–70% attrition here.
- `kdm_finder` finds no match when the discovery DB has no people records for the company. Widen the `positions` list if this happens often.
- AI agent silently skips if its `run_filter` excludes the lead.

If overall yield is below 30% qualified after enrichment, do **not** scale further. Diagnose first.

## Enrichment prompt variables

Inside `ai_agent` prompts (and template-capable enrichment fields generally), these variables are available:

**Lead-level shortcuts:** `${first_name}`, `${company_name}`, `${email}`, plus any workspace context field by its key (e.g. `${kdm_first_name}`, `${icp_fit}`).

**Company (`${discovery_company.*}`):** `.name`, `.website_url`, `.about`, `.industry.name`, `.num_employees`, `.founded_year`, `.city.name`, `.region.name`, `.country.name`, `.profiles_for_ai` (compact AI-ready profile bundle).

**Person (`${discovery_person.*}`):** `.first_name`, `.middle_name`, `.last_name`.

The MCP `ai_agent` schema's help text only mentions `${first_name}`, `${company_name}`, `${email}` — the fuller `${discovery_*}` namespace isn't always documented but is available. Use it so the AI doesn't redundantly "research" facts the discovery record already has.

## Naming conventions

- **Segments:** `<ICP> — Prospects` and `<ICP> — Qualified`. Em-dash separator pairs them visually.
- **SavedSearch:** short label (e.g. `US <niche> <size descriptor>`).
- **Sequence:** `<ICP> — <angle>`.
- **Campaign:** plain ICP name, matching the sequence stem.
- **Context field keys:** `snake_case`.
- **Filter configs:** human phrase describing the gate ("Email is valid", "Is ICP Fit", "Ready for Qualification").

## Re-enriching existing leads after a prompt or config change

When you change an AI-agent prompt, add a new output field, or rework the wedge mid-build, the leads already in the Prospects segment hold stale values. Getting them re-enriched cleanly is not obvious — here is the procedure that works.

**Why the naive approaches fail:**

- `segments_enrichments_run_all` with `allow_overwrite=true` may **skip** leads that already have some output fields populated. A newly-added output field (e.g. `locality`) never gets written on existing leads because the agent sees the *other* fields populated and skips.
- Historically `run_all` also raced on lead-context writes (parallel per-enrichment tasks losing each other's fields). Even after that's fixed, the skip-on-partial-data behavior can remain.

**The reliable procedure:**

1. **Clear each lead's context** down to bare provenance using `leads_update` with a full `context` replacement: `{"source": "<original source string>"}`. This wipes all enrichment output. The `discovery_company_guid` link is a top-level field and is preserved automatically — do not touch it. (`leads_update` replaces the whole context dict; `leads_context_merge` only merges, so use `leads_update` here.)
2. **Re-add the leads to the Prospects segment** with `leads_bulk_add_to_segment_bulk` (body `{segment_sqid, lead_sqids: [...]}`). Adding a lead to a segment triggers the **sequential** per-lead enrichment flow (`process_leads_for_segment`), which runs enrichments in `order` and does not race — this is the correct path, unlike the bulk `run_all`.
3. **Wait and verify** via `leads_get` that the full context is populated (all agent fields, `locality` if applicable, KDM/email, `is_qualified`).

**Alternative when leads are badly contaminated:** `segments_purge` the segment (empties membership, keeps leads in workspace), then pull a completely fresh batch via `saved_searches_add_now`. Fresh leads have no prior context so they flow through the sequential chain cleanly with no skip issue. This is often less effort than clearing leads one at a time, but you lose the specific companies unless you captured their sqids.

**Capture lead sqids before purging.** If you might want specific leads back, record their sqids from the enrichment logs first — after a purge, orphaned leads (in the workspace but no segment) are hard to re-find without their sqids, and the saved-search dedup may not re-surface them.

## Known MCP gotchas

Flag these to the user when you hit them. The list is a living record — each gap discovered and fixed makes the skill stronger.

- **SavedSearch auto-enable.** Creation may set `is_enabled=true` server-side before enrichments exist. If you create the saved search before the enrichment chain, it may start dumping un-enriched leads. Safe order: create saved search LAST, or create early and immediately patch `is_enabled=false`.
- **`rejected_segment` granularity.** Blocklist is at the **company-GUID level**, not per-person. One lead rejection excludes every person at that company.
- **`mark_completed_after`** is measured from the **last step's send date**, not from lead enrollment.
- **`companies_search.about` is full-text, not category-aware.** Industry labels catch ecosystem, not the products themselves. Sample results before committing.
- **`companies_search` size filter leaks.** A `size=[1]` filter sometimes returns companies with 28, 50, 130 employees. The AI agent's team-size check is the precision step.
- **`find_email` needs a name.** Gate it with `[Has KDM]`.
- **AI agent dst_field schema.** It's `dst_fields` (plural, list), not `dst_field` (singular). Common 400 error on first try.
- **`run_all` vs. sequential flow.** The `segments_enrichments_run_all` path historically raced on context writes and can skip partially-populated leads even with `allow_overwrite=true`. Prefer the sequential per-lead flow (triggered by adding leads to a segment) for re-processing. See the re-enrichment procedure above.
- **AI agent numeric fields must be typed correctly.** If a `matching_icp_count` field is declared `number` but the agent returns a JSON string, the enrichment fails with a Pydantic validation error. Either declare the field `string` and format server-side, or ensure the prompt returns a raw integer.

## Activation checklist

Before calling `campaigns_activate`, verify each item:

- Qualified segment sqid is bound to the campaign (NOT Prospects).
- At least one enabled mailbox is attached.
- `email_from_contact_name` is a real human name, no brand mashup.
- All enrichment automations are created, ordered (AI-first), and enabled on the Prospects segment.
- Filter configs are wired correctly: `kdm_finder` gated by `[Is ICP Fit]`, `find_email` gated by `[Has KDM]`, qualification uses the full `[<ICP> — Qualified Ready]` filter including ICP-fit and any threshold conditions.
- Sequence has the right number of steps for the chosen shape (2 or 5–7).
- Pilot batch of 3–10 leads produced non-zero output in Qualified segment with all personalization tokens resolved.
- `messages_preview` output on a fit lead reads as a real human wrote it.
- Copy passes the self-check from Phase 1 and the `write-cold-email` skill.
- Connects balance covers expected pilot batch cost (~$15–40 for 100 leads).

When all boxes are ticked, activate. The campaign is live but empty; the user controls the "go" by raising `add_limit` and/or enabling the saved search.

## Final hand-off

When the build is done, write the user a short summary:

- Table of all created objects with their sqids (segments, filters, context fields, sequence, steps, automations, saved search, campaign).
- Current state (paused, empty).
- Explicit next-actions they control: top up connects, preview saved search, run pilot batch, inspect AI agent verdicts, run `messages_preview`, raise `add_limit`, activate.
- Any MCP gaps or quirks hit during the build they should know about or fix for next time.
