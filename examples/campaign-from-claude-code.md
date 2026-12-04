# Build a campaign from Claude Code

What you need: Claude Code connected to Sellvance (see the README), the `create-campaign` and `write-cold-email` skills in `~/.claude/skills/`, and at least one mailbox connected in Sellvance.

## The prompt

```text
Set up a Sellvance campaign for independent dental clinics in Texas with 2–10 dentists.
I sell a patient reminder app. Sender: Alex Morgan, founder. Two-step sequence.
```

## What happens

**1. The interview.** Before calling any tool, the agent asks what it can't guess: who signs the email, how narrow the audience is (all clinics, or only ones without online booking?), what proof you have, and what single yes/no answer you want back. A vague brief gets pushed back here, not discovered after 500 sends.

**2. The search.** The agent resolves "dental" to an industry tag with `discovery_industry_tags_list`, Texas to a region ID with `discovery_regions_list`, and runs `companies_search` with `independent=true` and a size band. It reads 5–10 real results before saving the query, because a count alone doesn't show whether the search found the right companies.

**3. The structure.** It creates two segments (`segments_create`): *Prospects* for everything the search finds and *Qualified* for leads that passed the checks. Then a saved search (`saved_searches_create`) that keeps Prospects filled, created disabled.

**4. The research chain.** On Prospects it adds enrichments (`workspaces_segments_automations_create`) in this order:
   1. an AI agent that reads the clinic's website and decides whether it fits, field by field (independent? how many dentists? online booking already?);
   2. only for fits: find the decision maker, then find and verify their email;
   3. a qualification step that moves ready leads to Qualified.

   Fit is checked first, so you don't pay to find contacts at clinics that will be thrown out.

**5. The copy.** Using `write-cold-email`, the agent writes the sequence (`sequences_create`, `steps_create`): short, plain, one question at the end, written to survive an AI inbox summary.

**6. The campaign.** `campaigns_create` binds the sequence to the Qualified segment with safe defaults: paused, autopilot off, open tracking off, unsubscribe link on, no automatic enrolment.

**7. The pilot.** The agent runs the chain on 3–10 leads, shows you what the AI decided and why, and renders real messages with `messages_preview`. You read them.

**8. The hand-off.** A table of everything it created, the current state (paused, empty), and the steps left to you: top up connects, enable the saved search, raise the enrolment limit, activate.

Nothing is sent in this example. Sending starts when you activate the campaign and approve messages (or turn on autopilot yourself).

## After it runs

Ask the same agent later:

```text
How is the Texas dental campaign doing? Is it a delivery problem or an offer problem?
```

It reads `campaigns_stats` and `campaigns_signals`. Sellvance checks delivery before interest: if auto-replies from business addresses are missing, the mail probably isn't reaching inboxes, and rewriting the offer won't help.
