# Changelog

## 0.13.0

1046 operations across 45 namespaces.

### Added

- `tenantLeadLists`: each list carries `instructions` and `updated_at`. `updated_at` is the value
  `editLeadList` asks for, so you can edit a list without reading it first. The unclaimed group is
  not a list and has no `updated_at`.

### Changed

- `acceptInvitation` types its 429 and 500 answers (`ApiResponse`), next to 404 and 409.
- The descriptions of `inviteToTeam`, `acceptInvitation`, `declineInvitation`, `revokeInvitation`,
  `resendCustomerportalInvitation` and `revokeCustomerportalInvitation` say what each one does: an
  invitation not answered within 30 days expires, an address already invited or already a member is
  refused, and sending a customer portal invitation again keeps its link and gives it another 30
  days.

## 0.12.0

1046 operations across 45 namespaces.

### Changed

- `importLeads` and `importLeadsPreview`: leads imported into a shared list (a list with no owner)
  start with no owner and wait there to be claimed, even when `assign_to_me` is left out.
- `assign_to_me: true` for a shared list is refused with a 422 on the `assign_to_me` field.
  `importLeadsPreview` now answers 422 as well (`PydanticDetail`), so the refusal comes at the
  preview.

## 0.11.0

1046 operations across 45 namespaces.

### Added

- Calendar subscription links for more than your own calendar: `create_team_calendar_token`,
  `create_resource_calendar_token`, `create_project_calendar_token`, `create_proposal_calendar_token`
  and `create_org_calendar_token`.
- Product lifecycle stages carry `transitions_display`, the names of the stages each one can move to.

### Changed

- `create_calendar_token` takes no body: it creates the link to your own calendar.
- Edit operations no longer fill in a default for a field you leave out; the stored value is kept.
  This covers proposals (pricing strategy, adjustments and margins), customer assets (`status`),
  leads, lead lists, custom forms and their fields, processes and their stages, products, bookings
  (`hours_per_day`), work item costs and expenses (`units`), queue rules, notification preferences and
  the support request types, severities, statuses and queues.
- The schedule's `early_start`, `early_finish`, `late_start` and `late_finish` are typed as date-times.

### Removed

- `accept_solution_external_support_request`, `reject_solution_external_support_request`,
  `edit_own_external_support_request`, `add_own_external_support_request_comment`,
  `close_external_support_request_no_longer_required` and `external_support_request_timeline_own`.

## 0.10.0

1047 operations across 45 namespaces.

### Added

- Leads analytics: `analytics_leads_kpis`, `analytics_leads_discipline`, `analytics_leads_effort`,
  `analytics_leads_speed` and `analytics_leads_yield`.
- One person's lead figures: `my_leads` for the caller, `lead_person` for a member of the team.
- `release_lead` gives up a lead you own, so that someone else can claim it.
- KPI answers that judge by a threshold list the ones they used in `terms`, and most summaries repeat
  them (for example `staleDays`, `expiringDays`, `dueDays`). Nine summaries carry a `status`: `clear`,
  `attention` or `problem`.
- Leads carry `claimed_at`, `first_list_id` and `first_list_name`; lead imports take `assign_to_me`.

### Changed

- A KPI threshold you leave out is now the one the workspace set for itself, where it set one. This
  includes `stuck_days_gte`, `threshold_count`, `days_to_deadline_lte`, `max_completion_pct`,
  `min_ticket_count` and `overloaded_threshold`, which had fixed defaults.
- `kpi_stale_proposals` counts the days without sales activity, not the days in a stage. It takes
  `stale_days` (was `days_since_update_gte`) and a new `min_value`; its summary reports
  `oldestDaysWithoutActivity` (was `oldestDaysInStage`) and each proposal `daysWithoutActivity` (was
  `daysInStage`), with its contact and last activity.
- `kpi_expiring_proposals` and `kpi_revenue_at_risk` take `expiring_days` (was `days_until_expiry_lte`).
- `kpi_won_without_project_start` takes `idle_days` (was `days_since_won_gte`).
- Decimal amounts in responses are typed as strings only, which is how they arrive.

### Removed

- `analytics_sales_leads`: use the leads analytics above.
- `kpi_proposals_without_activity`: use `kpi_stale_proposals`.

## 0.9.0

1041 operations across 45 namespaces.

### Changes

- `tenant_orgs` says more about each organization: `city`, `projects_count`, `proposals_count`,
  `contacts_count` (its active contacts) and `is_partner` (true while a partnership with it is active).

## 0.8.0

1041 operations across 45 namespaces.

### Changes

- `edit_tenant` takes `intake_owner`, `intake_role` and `intake_lead_list`: who owns a new lead from
  the public page or a public form, which role is told and which list it goes to, unless that page or
  form has its own. It answers 422 when one of them is not an active member, role or open list of the
  workspace.
- `edit_tenant_public_page_settings` takes `lead_role` and `inherits_default`, and `lead_owner: ''` now
  clears the owner; leave the key out to keep it.
- `add_public_form` and `edit_public_form` take `role` and `inherits_default`. `owner` is optional on
  `add_public_form`: a form added without choices uses the workspace's. `owner: ''` clears it.

## 0.7.0

1041 operations across 45 namespaces.

### Changes

- A lead carries `company_domain` (the domain of its email or of its website), and `tenant_lead`
  returns `company`: the customer and the other open leads at the same company, as far as the caller
  may see them (`leads`, `more`, `hidden`).
- `import_leads_preview` and `import_leads` report `company_matches`, the rows at a company that
  already has a lead or is already a customer.
- `tenant_business_process` returns `dependencies` and `enabled` (the processes it depends on and the
  ones it enables) and takes `back`, the process it was opened from. An artifact lists its `sources`.
- `edit_tenant` takes `llm_may_change_data`.

### Removed

- `add_subtenant` no longer takes `parent_id`, and `add_member_availability`,
  `add_resource_availability` and `edit_subtenant_legal_info` no longer take `tenant`: the workspace
  in the path already says it.

## 0.6.0

1041 operations across 45 namespaces.

### New namespaces

- `meetings` - accept, decline or cancel a meeting request, and edit your own meeting page
  (`accept_meeting_request`, `decline_meeting_request`, `cancel_meeting_request`,
  `edit_my_meeting_page`).
- `experiments` - beliefs and how they changed over time (`tenant_beliefs`, `tenant_belief`,
  `tenant_belief_over_time`, `add_belief`, `edit_belief`, `delete_belief`, `tenant_chain`).

### Other new operations

- Feed posts: `feed_post`, `add_feed_post`, `edit_own_feed_post`, `delete_own_feed_post`, and for feed
  moderators `edit_feed_post`, `delete_feed_post`.
- Feed post comments: `list_feed_post_comments`, `add_feed_post_comment`, `edit_own_feed_post_comment`,
  `delete_own_feed_post_comment`, and for feed moderators `edit_feed_post_comment`,
  `delete_feed_post_comment`.
- Public page: `edit_tenant_public_page_settings`, `publish_public_pages`, web links
  (`add_web_link`, `edit_web_link`, `delete_web_link`, `reorder_web_links`), public forms
  (`add_public_form`, `edit_public_form`, `delete_public_form`), `add_public_share`, and the brand
  cover (`generate_upload_url_brand_cover`, `edit_brand_cover_focus`, `mark_brand_cover_as_deleted`).
- `edit_tenant_meetings_settings`.
- Messages sent about a record: `customer_asset_messages`, `location_messages`,
  `operational_work_item_messages`, `external_support_request_messages`,
  `internal_support_request_messages`.
- `email_template_defaults`, `set_email_template_default`.
- `lead_history`, `proposal_lead_history`, `analytics_sales_leads`.

### Changes

- `send_email` on accepting, rejecting and delivering portal orders, on changing or closing an external
  support request and on its comments; `mark_project_delivered` takes an optional body with
  `send_email`.
- `record_activity` when sending a document or a proposal by email.
- Processes have `allow_take_over`, and task `actions` report `can_claim`.
- Feed events carry `comment_count`, `edited`, `can_edit` and `can_delete`; the feed says `can_post`.
- Catalog items have `available_on_public_page`; legal info has `legal_brand_name`,
  `legal_contact_email` and `legal_contact_phone`.
- Sales analytics report deals and value slower than usual and what the forecast is waiting on.
  `probability_percent` on a pipeline stage can be fractional or empty.
- `EditLead.status` may be left empty.

## 0.5.0

990 operations across 43 namespaces.

### New namespace

- `time_off` - members ask for time off, change or withdraw it, and approvers list, approve or reject
  it (`add_my_time_off`, `list_my_time_off`, `list_time_off_requests`, `approve_time_off`,
  `reject_time_off`).

### Other new operations

- `import_orgs`, `import_orgs_preview`, `import_catalog`, `import_catalog_preview` - import customers
  and catalog items, with a preview first.
- `tenant_messages_list`, `org_messages`, `proposal_messages` - the messages your workspace sent.
- `generate_upload_url_catalog_picture`, `mark_catalog_picture_as_deleted` - catalog pictures.

### Changes

- `finalize_document`: `series_id` is optional; a document from a template with no series finalizes
  without a number.
- Task lists carry `actions` and `source_*`; assets accept `next_service_date`; payments accept
  `invoiced_date`.

### Breaking changes

- Removed: `generate_download_url_member_avatar`, `generate_download_url_org_branding`,
  `generate_download_url_tenant_branding`, `generate_download_url_user_avatar`,
  `generate_upload_url_org_branding`, `mark_org_branding_as_deleted`.
- `generate_upload_url_*` no longer take `attachmentNodeId` or `attachmentNodeType`.
- `mark_member_avatar_as_deleted`, `mark_tenant_branding_as_deleted` and `mark_user_avatar_as_deleted`
  no longer take a body.
- `partner_approve_product` and `partner_reject_product` take their ids from the path only.
- `list_work_item_comments` and `list_operational_work_item_comments` no longer return `attachments`.

## 0.4.0

980 operations across 42 namespaces.

### New namespaces

- `shares` - show a customer organisation the proposals, documents and files you choose: assemble a
  share (`addShare`, `addShareProposal`, `addShareOrgDocument`, `addShareOrgFile`, ...),
  publish and unpublish it, see who opened what (`shareAccesses`).
- `sales_targets` - target schemes and their bands, and per-person sales targets
  (`addTargetScheme`, `addTargetBand`, `addSalesTarget`, ...).

### Orders and quote requests

- Customer portal: `portalOrderCatalog`, `addOrder`, `portalOrders`, `portalOrder`,
  `portalClosedOrders`, `portalCancelOrder`, `portalConfirmOrderReceipt`; quote requests with
  `portalQuoteCatalog`, `addQuoteRequest`, `portalQuoteRequests`, `portalQuoteRequest`,
  `portalWithdrawQuoteRequest`.
- Partner portal: the same flow towards a partner, from `partnerPortalOrderCatalog` and
  `addPartnerOrder` to `partnerPortalConfirmOrderReceipt`, and `addPartnerQuoteRequest`.
- Supplier side: `acceptPortalOrder`, `rejectPortalOrder`, `markPortalOrderDelivered`.
- Price lists decide which catalog items each customer and partner sees, and at what price:
  `addPriceList`, `editPriceList`, `editPriceListItems`, `deletePriceList`,
  `setOrgPriceLists`, `setBridgePriceLists`.
- Catalog items carry `available_in_customer_portal`, `available_in_partner_portals` and
  `price_lists`; customers carry `portal_ordering_enabled` and `portal_quote_requests_enabled`;
  funnels carry `used_for_orders` and `used_for_quote_requests`.

### Other new operations

- Customer portal shares: `portalShares`, `portalShare`, `portalShareProposal`, PDF downloads.
- Coordinates for locations, customer locations and assets (`setLocationCoordinates`,
  `setCustomerLocationCoordinates`, `setCustomerAssetCoordinates`); `getCustomerAsset`,
  `tenantCustomerAssets`.
- Notification preferences, for the workspace and for yourself.
- Sales: `myPipeline`, `myStageProposals`, `mySales`, `salespersonSales`,
  `listSaleActivityTypes`, `productDetails`; leads: `fastProposal`, `leadOwnerCandidates`.
- `myProfile` / `editMyProfile`, `tenantMyWorkItems`, `tenantMyBookings`,
  `myPermissionsExplain`.

### Breaking changes

- Work logs are in minutes. `addWorkLog` and `editWorkLog` take `duration` (`2`, `1h30m`, `45m`
  or `3:45`; a bare number is hours) instead of `hours`; work log responses carry `minutes`,
  `total_minutes` and `total_logged_minutes` instead of the hour fields, and delivery KPIs carry
  `minutes_logged_period` / `minutes_logged_total`.
- `projectProductDetails` is removed; use `productDetails`.
- `deleteLeadList` takes no request body.
- Member preferences no longer carry `preference_mentions`, `preference_my_number`,
  `preference_my_string` or `preference_theme`.

## 0.3.0

881 operations across 40 namespaces.

### New namespaces

- `leads` — capture leads, organise them in lists, move them through the pipeline
  (`updateLeadStatus`, `claimLead`, `rescheduleLead`, `disqualifyLead`), convert them into
  customers (`markLeadConverted`), import in bulk, log activities.
- `documents` — document templates and numbered series; generate documents for proposals,
  organisations, locations, assets and support requests (`generate*Document`); list and filter.
- `custom_forms` — form definitions, versions, steps and fields; submissions
  (`submitCustomForm`, `formSubmissions`, `editSubmissionStatus`).
- `timers` — add, edit and delete timers; list them.
- `comments` — one comment surface for work items, operational items and support requests,
  including the `Own` variants for editing and deleting your own comments.
- `kpis` — 22 KPI endpoints: overdue and upcoming payments, revenue at risk, projects at risk,
  stale and expiring proposals, lead pipeline health, open tickets and queue health, team workload,
  and more.
- `integrations` — `enrichCompany`: look up a Romanian company by CUI (name, registration number,
  VAT status, address) to auto-fill legal entity data.

### New operations in existing namespaces

- Projects: `archiveProject` / `unarchiveProject`; `tenantMyWorklist`.
- Rich query filters on `listProjects`, `orgProjects`, `listTasks` and `projectWorkItems` —
  `search`, `owner`, `customer`, `manager`, date ranges, `lifecycle_status`, tags and labels.
- Locations carry `latitude` / `longitude`; customers accept `domains`; payments accept
  `show_sources` and expose their `sources`; proposals expose `rejected_at` /
  `rejection_reason`; the workspace has a `lead_visibility` policy.

### Package

- Requires Node.js >= 20.

## 0.2.0

Initial public release.
