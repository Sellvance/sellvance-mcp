# Tools

Generated from the live server on 2026-12-16: **317 tools**. Every tool is one call to the Sellvance REST API (`/api/v1/`), so this list follows the product: a new API endpoint becomes a new tool without a release of this repository.

Your client sees only the tools your key or connector allows (see *Scopes* in the README). Workspace tools are on `/mcp/` (or `/mcp/ws/<workspace>/` with an account-level key), account tools on `/mcp/account/`.


## Company and people search (30)

| Tool | Scope | What it does |
| --- | --- | --- |
| `companies_get` | discovery:read | Get a single company by GUID |
| `companies_get_details` | discovery:read | Get enriched details for a company |
| `companies_search` | discovery:read | Search the company database |
| `company_persons_get` | discovery:read | Get one person-at-company record |
| `company_persons_list` | discovery:read | List people at a company |
| `discovery_countries_list` | discovery:read | List countries |
| `discovery_countries_retrieve` | discovery:read | Get one country |
| `discovery_domains_list` | discovery:read | List company domains |
| `discovery_domains_retrieve` | discovery:read | Get one domain |
| `discovery_industries_list` | discovery:read | List legacy industries |
| `discovery_industries_retrieve` | discovery:read | Get one legacy industry |
| `discovery_industry_tags_list` | discovery:read | List the industry taxonomy |
| `discovery_industry_tags_retrieve` | discovery:read | Retrieve one industry tag by slug |
| `discovery_keywords_list` | discovery:read | List company keywords |
| `discovery_keywords_retrieve` | discovery:read | Get one keyword |
| `discovery_localities_list` | discovery:read | List localities (cities, towns) |
| `discovery_localities_retrieve` | discovery:read | Get one locality |
| `discovery_reference_countries_json_gz_retrieve` | discovery:read | All countries in one download |
| `discovery_reference_industries_json_gz_retrieve` | discovery:read | All legacy industries in one download |
| `discovery_reference_industry_tags_json_gz_retrieve` | discovery:read | All industry tags in one download |
| `discovery_reference_localities_json_gz_retrieve` | discovery:read | All localities in one download |
| `discovery_reference_regions_json_gz_retrieve` | discovery:read | All regions in one download |
| `discovery_regions_list` | discovery:read | List regions (states, provinces) |
| `discovery_regions_retrieve` | discovery:read | Get one region |
| `discovery_stat_codes_list` | discovery:read | List Layer 1 statistical codes |
| `discovery_stat_codes_retrieve` | discovery:read | Get one statistical code |
| `discovery_watched_parameters_list` | discovery:read | List the watched website parameters |
| `persons_get` | discovery:read | Get a single person record |
| `workspaces_company_access_list` | core:read | List discovery companies accessible to this workspace |
| `workspaces_person_access_list` | core:read | List discovery persons accessible to this workspace |

## Leads (36)

| Tool | Scope | What it does |
| --- | --- | --- |
| `lead_activities_cancel` | core:write | Cancel an open follow-up task |
| `lead_activities_complete` | core:write | Mark a follow-up task done |
| `lead_activities_create` | core:write | Log an action on a lead, or create a follow-up task |
| `lead_activities_delete` | core:write | Delete an activity or task |
| `lead_activities_get` | core:read | Get one activity or task |
| `lead_activities_list` | core:read | List logged actions and follow-up tasks |
| `lead_activities_update` | core:write | Edit an activity, or reschedule an open task |
| `lead_add_to_segment` | leads:write | Add a lead to a segment. |
| `lead_remove_from_segment` | leads:write | Remove a lead from a segment. |
| `leads_assign_discovery` | leads:write | Link an existing lead to a discovery company and/or person |
| `leads_automation_logs` | leads:read | Automation run logs for a lead |
| `leads_bulk_add_to_segment_bulk` | leads:write | Bulk add leads to a segment. |
| `leads_bulk_archive` | leads:write | Archive leads and stop any campaign still running at them |
| `leads_bulk_delete` | leads:write | Permanently delete leads |
| `leads_bulk_remove_from_segment` | leads:write | Bulk remove leads from a segment. |
| `leads_bulk_reset_to_new` | leads:write | Reset leads back to NEW so they can be re-enrolled |
| `leads_bulk_selection_action` | leads:write | Run a bulk action on every lead a list shows (all pages) |
| `leads_campaign_log_change_status` | leads:write | Change a campaign log's status |
| `leads_campaign_logs` | leads:read | Campaign logs for a lead |
| `leads_clear_business_use` | leads:write | Withdraw a business-use confirmation |
| `leads_confirm_business_use` | leads:write | Confirm a personal mailbox is the lead's business contact |
| `leads_context_merge` | leads:write | Merge custom context fields into a lead |
| `leads_create` | leads:write | Create a single lead manually |
| `leads_delete` | leads:write | Delete a lead |
| `leads_get` | leads:read | Get a single lead (detail view) |
| `leads_run_automation` | leads:write | Run automation(s) on a single lead |
| `leads_timeline` | leads:read | A lead's history: campaigns, messages, logged actions, tasks, status changes |
| `leads_typeahead` | leads:read | Look up leads by name prefix (for pickers) |
| `leads_update` | leads:write | Update lead fields (partial) |
| `workspaces_files_list` | core:read | List uploaded and exported files |
| `workspaces_files_retrieve` | core:read | Get one file |
| `workspaces_leads_facets` | leads:read | Get value distribution for a lead field |
| `workspaces_leads_list` | leads:read | List leads with filtering, search, and pagination |
| `workspaces_view_configs_columns_retrieve` | leads:read | List the columns a view can show |
| `workspaces_view_configs_list` | leads:read | List saved lead-table views |
| `workspaces_view_configs_retrieve` | leads:read | Get one saved lead-table view |

## Segments (24)

| Tool | Scope | What it does |
| --- | --- | --- |
| `leads_bulk_add_to_segment` | leads:write | Turn discovery people into leads and add them to a segment |
| `segments_automations_copy` | leads:write | Copy automations from another segment |
| `segments_automations_reorder` | leads:write | Reorder automations within a segment |
| `segments_compliance_summary` | leads:read | How many of a segment's contacts can be emailed |
| `segments_create` | leads:write | Create an empty segment |
| `segments_delete` | leads:write | Delete a segment |
| `segments_enrichments_create_view` | leads:write | Create a lead-list view showing enrichment outputs |
| `segments_enrichments_logs` | leads:read | Latest enrichment run logs for a segment |
| `segments_enrichments_run` | leads:write | Run one enrichment over every lead in a segment |
| `segments_enrichments_run_all` | leads:write | Run every enabled enrichment for a segment |
| `segments_export` | leads:write | Export a segment's leads to an Excel or CSV file |
| `segments_facets` | leads:read | Get value distribution for a segment field |
| `segments_get` | leads:read | Get a single segment |
| `segments_list` | leads:read | List segments in the workspace |
| `segments_pin` | leads:write | Pin segment to the top of the UI list |
| `segments_purge` | leads:write | Remove all leads from a segment |
| `segments_relationships` | leads:read | Get the segment relationship graph for a workspace |
| `segments_unpin` | leads:write | Unpin a segment |
| `segments_update` | leads:write | Update segment fields |
| `workspaces_segments_automations_create` | leads:write | Attach an enrichment to a segment |
| `workspaces_segments_automations_destroy` | leads:write | Remove an automation from a segment |
| `workspaces_segments_automations_list` | leads:read | List a segment's automations |
| `workspaces_segments_automations_partial_update` | leads:write | Update an automation |
| `workspaces_segments_automations_retrieve` | leads:read | Get one automation |

## Saved searches (7)

| Tool | Scope | What it does |
| --- | --- | --- |
| `saved_searches_add_now` | leads:write | Run a saved search immediately |
| `saved_searches_bulk_toggle` | leads:write | Bulk enable/disable saved searches |
| `saved_searches_create` | leads:write | Create a saved discovery search |
| `saved_searches_delete` | leads:write | Delete a saved search |
| `saved_searches_get` | leads:read | Get one saved search |
| `saved_searches_list` | leads:read | List saved discovery searches |
| `saved_searches_update` | leads:write | Update a saved search |

## Context fields and filters (19)

| Tool | Scope | What it does |
| --- | --- | --- |
| `context_fields_bulk_set_type` | core:write | Set the declared type of many fields at once |
| `context_fields_bulk_toggle` | core:write | Turn 'Include in AI context' on or off for many fields |
| `context_fields_facets` | core:read | Get value distribution for a context field column |
| `context_fields_purge` | core:write | Delete a context field and strip it from every lead |
| `context_fields_references` | core:read | What else references this context field's key |
| `context_fields_rename` | core:write | Rename a context field and remap it on every lead |
| `context_fields_template_variables` | core:read | All variables available in message templates |
| `workspaces_context_fields_create` | core:write | Declare a context field |
| `workspaces_context_fields_destroy` | core:write | Delete a context field definition |
| `workspaces_context_fields_list` | core:read | List the workspace's custom context fields |
| `workspaces_context_fields_partial_update` | core:write | Update a context field definition |
| `workspaces_context_fields_retrieve` | core:read | Get one context field |
| `workspaces_filter_configs_create` | leads:write | Create a filter configuration |
| `workspaces_filter_configs_destroy` | leads:write | Delete a filter configuration |
| `workspaces_filter_configs_list` | leads:read | List filter configs |
| `workspaces_filter_configs_metadata_retrieve` | leads:read | Get available fields, operators, and types for building filters |
| `workspaces_filter_configs_partial_update` | leads:write | Update a filter configuration |
| `workspaces_filter_configs_related_objects_retrieve` | leads:read | Get segments and automations using this filter |
| `workspaces_filter_configs_retrieve` | leads:read | Get a single filter configuration |

## Enrichments (AI research and qualification) (9)

| Tool | Scope | What it does |
| --- | --- | --- |
| `enrichments_logs` | leads:read | Workspace-wide enrichment run log |
| `workspaces_enrichment_profiles_create` | leads:write | Create a custom API enrichment profile |
| `workspaces_enrichment_profiles_destroy` | leads:write | Delete a custom API enrichment profile |
| `workspaces_enrichment_profiles_list` | leads:read | List API enrichment profiles |
| `workspaces_enrichment_profiles_partial_update` | leads:write | Update a custom API enrichment profile |
| `workspaces_enrichment_profiles_retrieve` | leads:read | Get one API enrichment profile |
| `workspaces_enrichments_oauth_disconnect_create` | leads:write | Delete an OAuth2 connection. |
| `workspaces_enrichments_oauth_status_retrieve` | leads:read | Check if an OAuth2 connection exists for a given provider_key. |
| `workspaces_enrichments_schema_retrieve` | leads:read | Return JSON schema for all enrichment types, describing their form fields. |

## Experiment plans (10)

| Tool | Scope | What it does |
| --- | --- | --- |
| `experiment_plans_count_segment` | outreach:write | Count the companies matching a plan's criteria |
| `experiment_plans_create` | outreach:write | Create an experiment plan |
| `experiment_plans_delete` | outreach:write | Delete an experiment plan |
| `experiment_plans_estimate` | outreach:write | Estimate an experiment without saving it |
| `experiment_plans_export` | outreach:read | Export a plan as a markdown document |
| `experiment_plans_get` | outreach:read | Get an experiment plan |
| `experiment_plans_list` | outreach:read | List experiment plans in the workspace |
| `experiment_plans_share` | outreach:write | Share a plan by public link |
| `experiment_plans_unshare` | outreach:write | Stop sharing a plan |
| `experiment_plans_update` | outreach:write | Update an experiment plan |

## Sequences (13)

| Tool | Scope | What it does |
| --- | --- | --- |
| `sequences_copy` | outreach:write | Duplicate a sequence (with all its steps) |
| `sequences_create` | outreach:write | Create a sequence (usually with steps) |
| `sequences_delete` | outreach:write | Delete a sequence |
| `sequences_get` | outreach:read | Get one sequence |
| `sequences_list` | outreach:read | List reusable email sequences |
| `sequences_update` | outreach:write | Edit a sequence's name/metadata |
| `steps_create` | outreach:write | Add a step to a sequence |
| `steps_delete` | outreach:write | Remove a step from a sequence |
| `steps_get` | outreach:read | Get one step of a sequence |
| `steps_list` | outreach:read | List steps within a sequence |
| `steps_reorder` | outreach:write | Reorder the steps of a sequence |
| `steps_test_run` | outreach:write | Run an API step once against one lead (real call) |
| `steps_update` | outreach:write | Update a step in a sequence |

## Campaigns (34)

| Tool | Scope | What it does |
| --- | --- | --- |
| `action_items_list` | core:read | Leads that need a person: failed API steps, due manual steps, emails rerouted to tasks |
| `campaigns_action_executions` | outreach:read | Attempt history of an API step for one lead |
| `campaigns_action_mark_done` | outreach:write | Mark an API or manual step done for one lead |
| `campaigns_action_retry` | outreach:write | Retry a failed API step for one lead |
| `campaigns_action_retry_failed` | outreach:write | Retry every failed lead on an API step |
| `campaigns_action_skip` | outreach:write | Take a lead held on an API step out of the campaign |
| `campaigns_activate` | outreach:write | Start (or resume) a campaign |
| `campaigns_add_leads` | outreach:write | Manually enrol selected leads into a campaign (bypasses daily cap) |
| `campaigns_approve_messages` | outreach:write | Approve generated messages for delivery on a campaign step |
| `campaigns_archive` | outreach:write | Archive a finished campaign (the alternative to deleting it) |
| `campaigns_autopilot_run` | outreach:write | Run the autopilot lead-acquisition pass for a campaign now |
| `campaigns_cancel` | outreach:write | Permanently stop a campaign (includes queue) |
| `campaigns_create` | outreach:write | Create a campaign (start paused, review, then activate) |
| `campaigns_delete` | outreach:write | Delete a campaign |
| `campaigns_facets` | outreach:read | Get value distribution for a campaign field |
| `campaigns_generate_messages` | outreach:write | Generate messages for selected pending leads on a campaign step |
| `campaigns_get` | outreach:read | Retrieve one campaign with live stats |
| `campaigns_list` | outreach:read | List campaigns in the workspace |
| `campaigns_merge` | outreach:write | Merge this campaign into another (consolidate similar outreach) |
| `campaigns_messages_chart` | outreach:read | Aggregated daily message counts for a campaign |
| `campaigns_pause` | outreach:write | Pause a running campaign |
| `campaigns_pin` | outreach:write | Pin campaign to the sidebar navigation |
| `campaigns_pipeline` | outreach:read | Diagnose why a campaign is or isn't filling its daily quota |
| `campaigns_preflight` | outreach:read | Compliance pre-flight report for a campaign |
| `campaigns_preflight_acknowledge` | outreach:write | Acknowledge a campaign's compliance pre-flight report |
| `campaigns_signals` | outreach:read | Three-signal statistical diagnostic for one campaign |
| `campaigns_stats` | outreach:read | Per-step funnel breakdown and KPI sparklines for a campaign |
| `campaigns_step_logs` | outreach:read | List lead enrolment logs for a campaign step |
| `campaigns_typeahead` | outreach:read | CRUD + actions for campaigns. |
| `campaigns_unarchive` | outreach:write | Restore an archived campaign (comes back paused) |
| `campaigns_unpin` | outreach:write | Unpin a campaign from the sidebar |
| `campaigns_update` | outreach:write | Update campaign settings (not sequence/segment) |
| `workspaces_signals` | core:read | Three-signal statistical diagnostic for the whole workspace |
| `workspaces_stats` | core:read | Workspace KPI cards and top campaigns for a time window |

## Messages (21)

| Tool | Scope | What it does |
| --- | --- | --- |
| `messages_acknowledge` | outreach:write | Mark an inbound reply as acknowledged |
| `messages_approve` | outreach:write | Approve a draft message for sending |
| `messages_bulk_approve` | outreach:write | Approve multiple draft messages at once |
| `messages_bulk_delete` | outreach:write | Delete multiple draft messages |
| `messages_bulk_send_now` | outreach:write | Send multiple approved messages immediately |
| `messages_bulk_unapprove` | outreach:write | Move approved messages back to review |
| `messages_compose` | outreach:write | Compose a manual outbound message |
| `messages_create` | outreach:write | Create a one-off message (outside a campaign) |
| `messages_delete` | outreach:write | Delete a draft message |
| `messages_get` | outreach:read | Get one message |
| `messages_list` | outreach:read | List messages (the unified outreach inbox) |
| `messages_mark_bounced` | outreach:write | Mark a message as bounced (after out-of-band signal) |
| `messages_mark_replied` | outreach:write | Record that the lead replied to this message |
| `messages_mark_sent` | outreach:write | (Admin) Manually mark a message as SENT |
| `messages_preview` | outreach:write | Render preview messages against sample leads (before launching a campaign) |
| `messages_send_now` | outreach:write | Bypass scheduling and send ASAP |
| `messages_send_test` | outreach:write | Send a test copy to your own inbox |
| `messages_source` | outreach:read | Get the exact email that was sent |
| `messages_templates` | outreach:read | List available message templates |
| `messages_unapprove` | outreach:write | Revert an approved message to draft |
| `messages_update` | outreach:write | Edit subject/body of a message before it is sent |

## Mailboxes (25)

| Tool | Scope | What it does |
| --- | --- | --- |
| `placement_tests_bulk_delete` | core:write | Delete several placement tests at once |
| `placement_tests_create` | core:write | Send a placement probe and start tracking it |
| `placement_tests_delete` | core:write | Delete a placement test from the log |
| `placement_tests_get` | core:read | Get one placement test with the received email |
| `placement_tests_list` | core:read | List inbox placement tests |
| `workspaces_mailboxes_archive_create` | core:write | Archive a mailbox (stops sending; auto-deleted after 30 days) |
| `workspaces_mailboxes_bulk_archive_create` | core:write | Bulk archive ({"sqids": [...]}) — same effect as the single archive action. |
| `workspaces_mailboxes_bulk_delete_create` | core:write | Bulk delete archived mailboxes. |
| `workspaces_mailboxes_bulk_toggle_create` | core:write | Bulk toggle is_enabled on mailboxes. |
| `workspaces_mailboxes_bulk_unarchive_create` | core:write | Bulk unarchive ({"sqids": [...]}); managed mailboxes come back in errors. |
| `workspaces_mailboxes_bulk_update_create` | core:write | Bulk-set mailbox fields (name, signature, forward_to_email, delete_after_days). |
| `workspaces_mailboxes_create` | core:write | Connect your own mailbox |
| `workspaces_mailboxes_destroy` | core:write | Delete an archived mailbox permanently |
| `workspaces_mailboxes_health_check_create` | core:write | Run a health check on a mailbox |
| `workspaces_mailboxes_health_retrieve` | core:read | Last health check result for a mailbox |
| `workspaces_mailboxes_list` | core:read | Rich list with paginator + filter + meta. |
| `workspaces_mailboxes_partial_update` | core:write | Update a mailbox |
| `workspaces_mailboxes_provision_create` | core:write | Provision a Sellvance-managed mailbox (charges connects monthly) |
| `workspaces_mailboxes_provision_info_retrieve` | core:read | Info for the create-managed-mailbox UI |
| `workspaces_mailboxes_resume_create` | core:write | Resume a mailbox the compliance monitor paused |
| `workspaces_mailboxes_retrieve` | core:read | Get one mailbox |
| `workspaces_mailboxes_send_limits_retrieve` | core:read | Daily sending counts for a mailbox |
| `workspaces_mailboxes_signals_retrieve` | core:read | Delivery signal for a sending mailbox, by recipient segment |
| `workspaces_mailboxes_test_connection_create` | core:write | Test a mailbox's enabled SMTP/IMAP connections |
| `workspaces_mailboxes_unarchive_create` | core:write | Restore an archived mailbox (comes back disabled) |

## Domains (31)

| Tool | Scope | What it does |
| --- | --- | --- |
| `workspaces_domain_purchases_cancel_create` | core:write | Cancel a domain purchase |
| `workspaces_domain_purchases_create` | core:write | Start a domain purchase |
| `workspaces_domain_purchases_destroy` | core:write | Delete an unpaid domain purchase |
| `workspaces_domain_purchases_execute_create` | core:write | Confirm a PayPal payment for a domain purchase |
| `workspaces_domain_purchases_list` | core:read | List domain purchases |
| `workspaces_domain_purchases_retrieve` | core:read | Get one domain purchase |
| `workspaces_domain_purchases_retry_payment_create` | core:write | Reset a FAILED purchase back to PENDING_PAYMENT with a new PayPal order. |
| `workspaces_domain_registrations_contact_partial_update` | core:write | Change the registrant contact of a domain |
| `workspaces_domain_registrations_list` | core:read | List domain registrations |
| `workspaces_domain_registrations_retrieve` | core:read | Get one domain registration |
| `workspaces_domain_registrations_retry_create` | core:write | Retry a failed domain registration |
| `workspaces_domains_bulk_set_redirect_create` | core:write | Set or clear redirect_url on multiple domains at once. |
| `workspaces_domains_create` | core:write | Add an external domain |
| `workspaces_domains_destroy` | core:write | Remove a domain |
| `workspaces_domains_dmarc_retrieve` | core:read | DMARC aggregate reports for a domain |
| `workspaces_domains_dns_records_create` | core:write | List DNS verification records (GET) or create one (POST, managed) |
| `workspaces_domains_dns_records_delete_create` | core:write | Delete a DNS record on a managed domain |
| `workspaces_domains_dns_records_list` | core:read | List DNS verification records (GET) or create one (POST, managed) |
| `workspaces_domains_dns_records_live_retrieve` | core:read | Live, editable DNS records from the registrar (DNS editor) |
| `workspaces_domains_dns_records_update_create` | core:write | Change a DNS record on a managed domain |
| `workspaces_domains_fix_dns_create` | core:write | Re-run DNS setup (email + redirect A/AAAA) on a managed domain |
| `workspaces_domains_link_checks_retrieve` | core:read | Provider link-check rates for a sending domain |
| `workspaces_domains_list` | core:read | List sending domains |
| `workspaces_domains_partial_update` | core:write | Update a domain |
| `workspaces_domains_postmaster_connect_create` | core:write | Connect a domain to Google Postmaster Tools (or re-verify) |
| `workspaces_domains_postmaster_retrieve` | core:read | Google Postmaster Tools data for a domain |
| `workspaces_domains_retrieve` | core:read | Get one domain |
| `workspaces_domains_signals_retrieve` | core:read | Delivery signal for a sending domain, by recipient segment |
| `workspaces_domains_suggest_create` | core:write | Return a page of alternate-domain suggestions with availability. |
| `workspaces_domains_tlds_retrieve` | core:read | List domain zones you can buy |
| `workspaces_domains_verify_create` | core:write | Check a domain's DNS now |

## Compliance (15)

| Tool | Scope | What it does |
| --- | --- | --- |
| `compliance_country_rules` | compliance:read | Country rules for business email (tiers per country) |
| `compliance_decisions_list` | compliance:read | List compliance decisions (audit log) |
| `compliance_lia_confirm` | compliance:write | Confirm the workspace's legitimate interest assessment |
| `compliance_lia_draft` | compliance:read | Draft legitimate interest assessment (EEA/UK outreach) |
| `compliance_privacy_notice_draft` | compliance:read | Draft GDPR Art. |
| `compliance_privacy_notice_host` | compliance:write | Let Sellvance host the workspace's privacy notice |
| `consents_bulk` | compliance:write | Add up to 1000 consent records (JSON) |
| `consents_create` | compliance:write | Add one consent record |
| `consents_get` | compliance:read | Get one consent record |
| `consents_list` | compliance:read | List consent records |
| `consents_revoke` | compliance:write | Revoke a consent record |
| `suppressions_create` | compliance:write | Add an address or domain to the do-not-contact list |
| `suppressions_delete` | compliance:write | Remove a hard-bounce entry |
| `suppressions_get` | compliance:read | Get one do-not-contact entry |
| `suppressions_list` | compliance:read | List the workspace's do-not-contact entries |

## Jobs and API keys (5)

| Tool | Scope | What it does |
| --- | --- | --- |
| `jobs_cancel` | core:write | Cancel a running background job |
| `jobs_get` | core:read | Poll a single background job |
| `jobs_list` | core:read | List background jobs for this workspace |
| `workspaces_api_keys_list` | core:read | List this workspace's API keys |
| `workspaces_api_keys_retrieve` | core:read | Get one workspace API key |

## Account (account endpoint) (38)

| Tool | Scope | What it does |
| --- | --- | --- |
| `account_api_keys_list` | core:read | List account-wide API keys |
| `account_api_keys_retrieve` | core:read | Get one account-wide API key |
| `account_dashboard` | core:read | Account-wide dashboard data |
| `account_oauth_consents_list` | core:read | List + revoke OAuth consents for the caller's account. |
| `account_oauth_consents_retrieve` | core:read | List + revoke OAuth consents for the caller's account. |
| `account_oauth_consents_revoke_create` | core:write | Revoke this consent and its outstanding tokens. |
| `account_partial_update` | core:write | Update account profile |
| `account_policies` | core:read | Which policy versions the account has accepted |
| `account_policies_accept` | core:write | Accept the current policy versions (a signed-in person only) |
| `account_retrieve` | core:read | Get account details |
| `account_users_list` | core:read | List account users |
| `account_users_partial_update` | core:write | Update account user profile |
| `account_users_retrieve` | core:read | Get account user details |
| `account_workspace_kpis` | core:read | Per-workspace KPI comparison |
| `billing_balance` | billing:read | Get current connects balance and today's spend |
| `billing_invoices_list` | billing:read | List invoices |
| `billing_invoices_retrieve` | billing:read | Get invoice details |
| `billing_limits` | billing:read | Effective account limits (plan capped by platform limits) |
| `billing_operations_log` | billing:read | Connects spending history (last 1000 entries) |
| `billing_plans_list` | billing:read | Public subscription plans (connects per month + limits) |
| `billing_pricelist` | billing:read | Public pricing — connects packs + per-operation cost table |
| `billing_purchase_connects` | billing:write | Purchase connects (invoiced accounts only) |
| `billing_spend_chart` | billing:read | Daily connects spend broken down by workspace (last N days) |
| `billing_subscription_cancel` | billing:write | Cancel at the end of the current period |
| `billing_subscription_change_plan` | billing:write | Upgrade now or downgrade at period end |
| `billing_subscription_get` | billing:read | Current subscription, billing period and usage vs limits |
| `billing_subscription_resume` | billing:write | Undo a pending cancellation |
| `billing_subscription_subscribe` | billing:write | Subscribe to a plan (invoiced: immediate; PayPal: approval URL) |
| `engagement_track_create` | outreach:write | Record a reply from outside the inbox |
| `onboarding_cancel` | onboarding:write | Cancel the current onboarding |
| `onboarding_skip` | onboarding:write | Skip the current onboarding step |
| `onboarding_start` | onboarding:write | Start the onboarding flow |
| `onboarding_state` | onboarding:read | Get current onboarding state |
| `workspaces_create` | core:write | Create a new workspace |
| `workspaces_destroy` | core:write | Delete a workspace |
| `workspaces_list` | core:read | List all workspaces in the account |
| `workspaces_partial_update` | core:write | Update workspace settings |
| `workspaces_retrieve` | core:read | Get workspace details |
