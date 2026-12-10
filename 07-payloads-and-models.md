# Payloads and models

Source: `visaconsultantcrm-backend/models.py` and a few route-local Pydantic models. Optional fields are marked `?`. Enums are listed as allowed values.

Machine-readable JSON Schema for many of these is in [`openapi/openapi.json`](openapi/openapi.json) under `components.schemas`.

**Customer frontend Out shapes** (product detail, fee log, checkout, status, account) are documented in [12-customer-response-shapes.md](12-customer-response-shapes.md) — prefer that file when binding UI. This document remains the source for **request** models and shared enums.

## Auth

### CustomerRegisterIn
`email` (email), `password` (min 6), `full_name`, `phone?`

### CustomerVerifyOtpIn
`pending_token`, `code` (exactly 6 characters)

### CustomerResendOtpIn
`pending_token`

### LoginIn
`email`, `password`

### CustomerGoogleIn
`id_token` (min 10), `mode`: `login` | `signup` (default `login`)

### CustomerForgotPasswordIn
`email`

### CustomerForgotPasswordResetIn
`email`, `code` (6), `new_password` (min 6)

### Verify2FAIn
`temp_token`, `code` (6)

### TwoFactorCodeIn
`code` (6)

### TwoFactorGenerateIn
`issuer?`

### Staff login success
```json
{
  "access_token": "<jwt>",
  "token_type": "bearer",
  "user": {
    "id": "uuid",
    "email": "staff@example.com",
    "full_name": "Name",
    "role": "admin",
    "role_name": "Admin",
    "menu_keys": ["dashboard", "role_master"],
    "unrestricted_scope": true,
    "country_codes": [],
    "two_factor_enabled": false
  }
}
```

Customer login returns `access_token`, `token_type`, `user` with `id`, `email`, `full_name` (no menu keys).

## Staff / roles

### StaffCreateIn
`email`, `password` (min 6), `full_name`, `role` (slug, default `consultant`), `country_codes[]`, `manager_id?`

Non-admin roles require at least one country code.

### StaffUpdateIn
`email`, `full_name`, `role`, `country_codes[]`, `manager_id?`, `password?` (min 6 if set)

### RoleCreateIn
`name`, `slug` (`^[a-z][a-z0-9-]{1,62}$`), `menu_keys[]`

`unrestricted_scope` is always false on create.

### RoleUpdateIn
`name?`, `menu_keys?`, `active?`

### StaffManagerIn
`manager_id?`

### BulkReassignIn
`to_consultant_id`, `country_code?`

### ReassignTargetIn
`target_consultant_id`

### ReassignCountriesIn
`target_consultant_id`, `new_country_codes[]`

### StaffProfileIn
`full_name?`

### ChangePasswordIn
`current_password`, `new_password` (min 6), `confirm_password` (min 6)

### CaseNumberFormatIn
`segments[]` (1–12) each:
- `type`: `FIXED` | `DATE` | `SERIAL`
- `fixed_text?`
- `date_format?`: `DD` | `MM` | `YY` | `YYYY` | `Mmm` | `MMM`
- `width?`
- `reset_interval?`: `""` | `DAILY` | `MONTHLY` | `YEARLY`

## Customer profile and travelers

### CustomerProfileIn (`PATCH /api/customers/me`)
`full_name?`, `phone?`, `dob?` (YYYY-MM-DD), `anniversary_date?`

### TravelerProfileIn
`full_name`, `relationship` (`self` | `spouse` | `child` | `parent` | `other`), `dob?`, `passport_number?`, `passport_issue_date?`, `passport_expiry_date?`, `gender?`, `nationality?`, `phone?`, `email?`

Passport numbers are encrypted at rest and masked on list.

## Catalog

### VisaProductIn
`country_code`, `country_name`, `visa_type` (`tourist` | `business` | `transit` | `other_general`), `visa_format?` (`visa_free` | `visa_on_arrival` | `e_visa` | `sticker_visa`), `title`, `banner_image_url?`, `validity_days`, `processing_time_days`, `passport_min_validity_months?` (default 6), `display_order?`

`country_code` must be an ISO 3166-1 alpha-3 code from `GET /api/visa-products/countries`, or the custom code `SCH` (Schengen Europe). Staff `country_codes[]` use the same vocabulary.

### Country option (`GET /api/visa-products/countries`)
`code` (ISO-3 or `SCH`), `name`, `flag` (emoji). Full world list (~250); priority destinations sort first. With `limit`, response is paged `{ items, total, has_more }`; without `limit`, a flat array. Query `id` hydrates by country code (not UUID).

### VisaProductDocumentIn / PassportProductDocumentIn
`doc_key`, `doc_name?`, `description?`, `required?`, `formats_allowed?` (`pdf` | `jpg` | `png`), `max_file_size_mb?`, `sample_file_url?`, `display_order` (default 0)

### VisaProductFieldIn / PassportProductFieldIn
`field_key`, `label?`, `field_type?` (`text` | `date` | `dropdown` | `number` | `file`), `required?`, `options?`, `validation_regex?`, `display_order`

### VisaProductFeesIn
`govt_fee`, `service_fee`, `currency` (default `INR`), `reason` (required, 10–500 chars after strip — shown on the public fee change history page), `variant_id?` (omit → **default** variant; single-SKU compat)

### VisaProductVariantIn
`label?`, `validity_days`, `max_stay_days?`, `entry_type` (`single` | `double` | `multiple`, default `multiple`), `processing_time_days`, `is_default` (default false), `display_order` (default 0), `status` (`active` | `inactive`, default `active`)

### VisaProductVariantPatchIn
All fields optional: `label?`, `validity_days?`, `max_stay_days?`, `entry_type?`, `processing_time_days?`, `is_default?`, `display_order?`, `status?`

### Variant public shape (on catalog / schema)
`id`, `visa_product_id`, `label`, `validity_days`, `max_stay_days?`, `entry_type`, `processing_time_days`, `is_default`, `display_order`, `status`, `fees?` (`govt_fee`, `service_fee`, `currency`)

**Compatibility:** every product has ≥1 **default active** variant after migration `015`. Product-level `validity_days` / `processing_time_days` / `fees` remain populated from the default variant. Multi-SKU UX is opt-in when `variant_count > 1`.

### PassportProductFeesIn
`govt_fee`, `service_fee`, `currency` (default `INR`) — passport fees do not yet require a public reason

### Fee change log response (`GET /api/visa-products/fee-change-log`)
- Query: `country?` (ISO-3), `search?` / `q?` (code or country name)
- `country`: `{ code, name, flag }` or `null` when unresolved
- `items[]`: `changed_at`, `product_id`, `product_title`, `visa_type`, `variant_id?`, `variant_label?`, `fee_type` (`govt_fee` | `service_fee`), `from_amount`, `to_amount`, `difference`, `currency`, `reason` (legacy rows without stored reason use `Fee schedule updated`)
- Derived by diffing consecutive `visa_product_fees` rows **per variant stream** for each published product in that country

### PassportProductIn
`title`, `passport_service_type` (`fresh` | `reissue` | `damaged` | `lost` | `minor` | `tatkal`), `processing_time_days` (default 7), `banner_image_url?`

### ReorderItemIn
`id`, `display_order`

### DocumentMasterIn
`default_name`, `default_description?`, `default_formats_allowed[]` (default pdf/jpg/png), `default_max_file_size_mb` (10), `default_required` (true), `vault_eligible` (false), `is_basic` (false), `category?` (`identity` | `financial` | `travel` | `other`), `active` (true)

`doc_key` is generated server-side.

`GET /api/admin/document-master?q=` searches `doc_key`, `default_name`, `default_description`, and `category`. Omit `limit` for the full list (CRM master select does this); with `limit`, response is `{ items, total, has_more }`.

### FieldMasterIn
`default_label`, `default_field_type` (default `text`), `default_options?`, `default_required`, `validation_regex?`, `is_basic`, `active`

`field_key` is generated server-side.

`GET /api/admin/field-master?q=` searches `field_key`, `default_label`, `default_field_type`, options text, and `validation_regex`. Omit `limit` for the full list (CRM master select does this); with `limit`, response is `{ items, total, has_more }`.

## Cases

### CaseDraftIn
`visa_product_id`, `variant_id?` (omit → server resolves **default** active variant — single-SKU compat), `traveler` (object — primary / legacy), `travelers?` (array of party members, 1–6; each may include traveler fields plus `id?`, `field_values?`, `document_uploads?`), `field_values` (object — primary), `document_uploads[]` (`doc_key`, `file_url`, `filename`). When `travelers` is omitted, singular `traveler` creates a one-member party.

### CaseDraftPatchIn
same optional fields plus `step?`, `active_traveler_id?`, `travelers?`, `variant_id?`

### MockCheckoutIn
`draft_id`, `outcome`: `success` | `failure`

### PaymentConfirmIn
`draft_id`, `order_id?`, `payment_id?`, `signature?`, `outcome`: `success` | `failure`, `payment_method?`: `neft` | `upi` | `imps` (default `neft`), `payment_proof?` (`file_url`, `filename`, `storage_key?`)

Checkout is `bank_transfer` until both `CASHFREE_CLIENT_ID` and `CASHFREE_CLIENT_SECRET` are set. Bank transfer requires `payment_proof`; cases are created `payment_status=pending`, with no ledger row yet. Cashfree checkout sends `order_id` after the hosted checkout; the API confirms the order is `PAID` with Cashfree, then creates cases `payment_status=paid`. Success returns `case_id` (primary), `case_ids[]`, `case_group_id?`, `primary_case_id`, `traveler_count`, `payment_mode`, `payment_status`. Idempotent on `source_draft_id`.

`POST /api/cases/checkout/create-order` body `MockCheckoutIn`. When Cashfree is configured the response adds `payment_session_id` and `cashfree_env` (`sandbox` or `production`).

`POST /api/cases/checkout/cashfree/create-order` body `draft_id`, `return_url?`. Same session payload. Customer phone is normalized; a missing phone is sent as a placeholder so Cashfree can still open. Orders use Cashfree API version `2025-01-01`. `CASHFREE_APP_ID` / `CASHFREE_SECRET_KEY` are aliases for the client id and secret.

`POST /api/cases/checkout/cashfree/verify` body `draft_id`, `order_id`. Confirms the order is paid with Cashfree, then creates the paid cases. Safe to call again.

Customer re-upload: `POST /api/cases/{case_id}/payment-proof` body `PaymentProofIn`.

### CrmPaymentConfirmIn
`reference` (UTR, required), `method`: `neft` | `upi` | `imps` (default `neft`), `note?`

`POST /api/crm/cases/{case_id}/payment/confirm` (`pipeline`). Marks the case and group siblings paid, writes one ledger row (`notes=bank_transfer_confirm`), fires `payment_confirmed`. 400 if already paid.

### CrmPaymentRejectProofIn
`reason`

`POST /api/crm/cases/{case_id}/payment/reject-proof` (`pipeline`). Keeps `pending`, stores `payment_proof_rejection`. Customer re-uploads from status.

### PaymentBankDetails (GET `/api/payment/bank-details`)

Customer JWT. Fields from env (unset or blank → `null`): `bank_name`, `account_name`, `account_number`, `ifsc`, `branch_name`, `upi_id`. `PAYMENT_CUST_ID` is staff-only and is **not** returned here. Empty `upi_id` hides the QR on `/apply`.

### OfflineCaseIn
`visa_product_id`, `customer_email`, `customer_full_name`, `customer_phone?`, `traveler`, `travelers?` (1–6), `field_values`, `document_uploads[]`, `payment_status` (`pending` | `paid`), `payment_method?`, `payment_reference?`

Response: `case_id` (primary), `case_ids[]`, `case_group_id?`, `traveler_count`.

### Case groups (linked multi-traveler bookings)
Collection `case_groups`: `id`, `tenant_id`, `customer_id`, `visa_product_id`, `traveler_count`, `unit_fees_snapshot`, `total_fees`, `payment_status`, `order_id?`, `status` (`draft` | `paid` | `cancelled`), `created_at`.

Cases linked via `case_group_id?`, `traveler_index` (0-based), `is_primary`. Cap: `APPLY_MAX_TRAVELERS` (default 6). Existing singleton cases keep `case_group_id = null`.

CRM case list enrichment adds `traveler_count`, `group_has_lagging_sibling`, `group_members[]` (`id`, `case_number`, `stage`, `stage_label`, `traveler_index`, `is_primary`, `traveler_name`). Case detail returns `case_group` + `sibling_cases`. Client recent work / history items include `case_group_id` when set.

### StageChangeIn
`target_stage` (`new` | `docs_pending` | `ready_to_submit` | `submitted` | `decision` | `closed`), `note?`

### DocumentVerifyIn
`note?`

### DocumentRejectIn
`reason`

### DocumentResubmitIn
`file_url`, `filename`

### ReassignIn
`consultant_id`

### DecisionIn
`outcome`: `approved` | `rejected` | `rfi`, `note?`

### TaskIn
`case_id?`, `description`, `due_date?`, `assigned_to?`, `priority`: `low` | `normal` | `high`, `category?`

### BulkCasesIn
`case_ids[]`, `action`: `reassign` | `stage`, `consultant_id?`, `target_stage?`

### CaseNoteIn
`body`

### CaseFieldEditIn
`field_key`, `value`

### PassportRenewalCaseIn
`customer_id`, `passport_number?`, `traveler_name?`, `passport_expiry_date?`, `preferred_service?` (default `reissue`), `passport_product_id?`

Case stages move `new` → `docs_pending` → `ready_to_submit` → `submitted` → `decision` → `closed`.

## Leads and commercial

### LeadIn
`full_name`, `email?`, `phone?`, `alternative_phone?`, `city?`, `country_code?`, `visa_type?`, `source?`, `notes?`, `assigned_to?`, `status` (`new` | `contacted` | `qualified` | `converted` | `lost`), `service_type` (`visa` | `passport` | `hotel_booking` | `ticket` | `package` | `travel_insurance` | `car_booking`), `service_details` (object), `lead_group_id?`, `language_preference?`, `lead_value` (default 0)

`service_details` shapes:

- **visa:** `visa_product_id?`, `adults`, `children`, `infants`, `country_code?`, `visa_type?`, fees, `gst_percent`, `total_amount?`, `refusal_faced`, `refusal_details?`
- **passport:** `passport_product_id?`, `passport_service_type?`, `applicants_count`, fees
- **hotel_booking:** `destination?`, `check_in?`, `check_out?`, `rooms`, `guests`, `budget?`, `notes?`
- **ticket:** `trip_type?`, `origin?`, `destination?`, `destination_country_code?`, `departure_date?`, `return_date?`, `passengers`, `budget?`, `notes?`
- **package:** `destination?`, `destination_country_code?`, `travel_date?`, `duration_days?`, `travelers`, `budget?`, `notes?`
- **travel_insurance:** `destination_country_code?`, `travel_start?`, `travel_end?`, `travelers`, `coverage_amount?`, `budget?`, `notes?`
- **car_booking:** `pickup_location?`, `drop_location?`, `pickup_date?`, `drop_date?`, `car_type?`, `budget?`, `notes?`

### LeadBatchCreateIn
Shared contact fields plus `services[]` (`service_type` + `service_details`), min 1 service.

### LeadConvertIn
`email?`, `visa_product_id?`, `passport_product_id?`, `traveler?`, `service_details?`, `create_case` (true), `create_order` (true)

Email is **optional** on convert (`POST /api/crm/leads/{lead_id}/convert`). The customer is resolved in this order:

1. `email` from the request, else the lead's email → match `customers.email` (lowercased).
2. Otherwise, or when no email match exists, the lead's `phone` → match `customers.phone_digits` (last 10 digits, so `+91 99048 66090` and `09904866090` are the same customer).
3. No match → create a customer. `email` may be `null`; `phone_digits` is stored.

When `email` is sent and differs from the lead, it is saved on the lead and filled in on a matched customer that has no email (never stolen from another customer). A lead with neither an email nor a phone of at least 10 digits returns **400** `Add an email or a phone number (at least 10 digits) to convert this lead`. The old `Lead email required to convert` error is gone.

Customer records (collection `customers`): `email` is nullable; new field `phone_digits` (indexed with `tenant_id`). Phone-only customers cannot sign in to the customer portal until an email is added, and email notifications for them are logged but not sent.

### LeadFollowUpIn
`contacted_at?`, `channel` (`phone` | `whatsapp` | `email` | `in_person` | `other`), `outcome` (`follow_up` | `callback` | `no_answer` | `switched_off` | `interested` | `not_interested` | `wrong_number` | `invalid` | `converted`), `notes?`, `next_follow_up_at?`, `forced_status?`

### AppointmentIn
`lead_id?`, `case_id?`, `customer_id?`, `scheduled_at`, `duration_minutes` (30), `mode` (`in_person` | `phone` | `video`), `notes?`, `assigned_to?`

### QuotationIn
`lead_id?`, `case_id?`, `customer_id?`, `country_code?`, `visa_product_id?`, `line_items[]`, `currency` (`INR`), `notes?`

### InvoiceIn
`case_id?`, `customer_id?`, `quotation_id?`, `amount`, `currency`, `due_date?`, `notes?`, `line_items[]`

### PaymentLedgerIn
`amount`, `payment_type` (`payment` | `refund`), `method?`, `reference?`, `notes?`

### CommunicationIn
`case_id?`, `lead_id?`, `customer_id?`, `channel` (`email` | `whatsapp` | `sms` | `call` | `portal` | `other`), `direction` (`inbound` | `outbound`), `subject?`, `body`, `status?` (default `logged`)

### QaReviewIn
`case_id`, `checklist[]`, `notes?`, `outcome?` (`pass` | `fail` | `needs_correction`)

### ServiceOrderStageIn
`target_stage` (`new` | `in_progress` | `completed` | `cancelled`), `note?`

### ServiceOrderReassignIn
`consultant_id`

### BulkServiceOrdersIn
`order_ids[]`, `action` (`reassign` | `stage`), `consultant_id?`, `target_stage?`

## Uploads

### `POST /api/documents/upload` and `/staff-upload`
`multipart/form-data` field `file`. Optional query `doc_key`. Customer upload also accepts optional query `session_id` (JWT **or** `session_id` required). Returns a signed `file_url` (+ `storage_key` / `key`). When `session_id` is set, broadcasts `document_uploaded` on the session WebSocket.

### Mobile upload session (QR phone ↔ laptop)

#### `POST /api/documents/notify-upload` — `UploadNotificationIn`
`session_id`, `doc_key`, `document_type?`, `name?`, `status?`, `file_url?`, `filename?`, `storage_key?`, `progress?`, `details?`

#### `GET /api/documents/session/{session_id}`
Optional query `draft_id`. Returns `{ session_id, documents: { [doc_key]: event } }`.

#### `POST /api/documents/session/{session_id}/sync` — `SessionSyncIn`
`documents[]` with `doc_key`, `file_url?`, `filename?`, `storage_key?`, `name?`. Primes in-memory session cache (no broadcast).

#### `WS /api/documents/ws/{session_id}`
Events: `document_uploaded`, `session_sync`. Client may send text `ping` → `pong`.

### `POST /api/documents/scan-passport`
`multipart/form-data` field `file` (JPG/PNG/WebP/PDF). Customer JWT. In-process MRZScanner + TD3.
Response includes `full_name`, `passport_number`, dates, `gender`, `nationality`, `ocr_confidence`,
`request_id`, `warnings`, optional `fields` / `quality`, and `document.pageIndex` (0-based PDF page
where a valid MRZ was found). Timeout default 45s.

### `POST /api/media/product-banner`
Staff JWT. Multipart image. Requires public R2 bucket config. Returns a public WebP URL.

### Razorpay webhook
`POST /api/cases/webhooks/razorpay` — raw JSON, header `X-Razorpay-Signature`. No Bearer token.

### Cashfree webhook
`POST /api/cases/webhooks/cashfree` — raw JSON, headers `x-webhook-signature` and `x-webhook-timestamp`. No Bearer token. Signature is base64 HMAC-SHA256 of `timestamp + raw body` using `CASHFREE_CLIENT_SECRET`. `PAYMENT_SUCCESS_WEBHOOK` re-checks the order with Cashfree before marking the draft paid. Other event types are ignored.
