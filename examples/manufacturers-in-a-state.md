# List manufacturers in one industry in one state

A common first question: *who are all the plastics manufacturers in Ohio?* This example uses only search tools, so it costs nothing and needs only a read-only key (`discovery:read`).

## The prompt

```text
Find plastics and rubber manufacturers in Ohio with 10–249 employees that have a website.
Show name, city, size and website for the first 25, and tell me how many there are in total.
```

## The calls the agent makes

1. **Industry.** Free text doesn't match the industry filter, so the agent looks up the tag first:

   `discovery_industry_tags_list(q="plastic")` → `plastics-rubber` (Plastics & Rubber: moulding, extrusion, packaging film, seals, composites)

2. **State.** `discovery_regions_list(name="Ohio")` → region `8`

3. **Search.**

   ```json
   companies_search({
     "industry_tags": "plastics-rubber",
     "regions": [8],
     "size": [2, 3],
     "has_website": true,
     "limit": 25
   })
   ```

   `size` 2 is 10–49 employees, 3 is 50–249. The response has the total count and the first page of companies. On 3 December 2026 this search found 191 companies.

## Ways to narrow it

| You want | Add |
| --- | --- |
| Only the company that buys, not branches of a group | `"independent": true` |
| Companies hiring right now | `"has_signal": "hiring", "signal_within_days": 30` |
| By official code instead of tag | `"stat_codes": "naics2022:326"` (plastics and rubber products). Official codes are filled for fewer US companies than tags, so expect a much shorter list |
| Sites running a given technology | `"web_has": "ecommerce"`, or `"cms:wordpress"` |
| Only countries where cold B2B email is allowed | `"email_allowed": true` |
| Mentions of a product in the description | `"about": "\"injection moulding\""` |

## Next steps

- **People:** `company_persons_list` for a company shows who works there.
- **Keep the list:** `segments_create` and `leads_bulk_add_to_segment` pull chosen people into a segment (this uses connects).
- **Keep it updated:** `saved_searches_create` with the same filters adds new matches to the segment on a schedule.
- **Turn it into a campaign:** see [campaign-from-claude-code.md](campaign-from-claude-code.md).
