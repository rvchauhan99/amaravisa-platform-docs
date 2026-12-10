# Convert leads without an email (CRM)

**Date:** 10 Dec 2026

## What changed

Leads that only have a phone number can now be converted. Staff no longer see **Lead email required to convert** after filling in the whole convert form.

- The **Convert** dialog has an optional **Customer email** field, pre-filled from the lead. If it's left blank, the hint reads *Optional. Customer will be matched by phone.*
- The customer is matched by email first, then by phone (last 10 digits, so `+91 99048 66090` and `09904866090` are the same person). If neither matches, a new customer is created, with or without an email.
- An email typed in the dialog is saved on the lead, and on the matched customer when that customer has none.
- Lead cards and the lead side panel show a **No email** tag.
- **Convert** is disabled only when the lead has no email and no phone. API errors now show inside the dialog as well as in a toast, and the form keeps what was typed.

## Why

Walk-in, WhatsApp and phone ticket/hotel leads often never give an email. Conversion was blocked even though the phone number identifies the customer.

## Limits

- A customer created without an email can't sign in to the customer portal until an email is added.
- Email notifications (stage changes, case created, passport expiry) for those customers are logged but not sent.

## Surfaces

| Surface | Notes |
|---------|--------|
| CRM `/leads` Convert dialog | Optional email, **No email** tag, inline errors |
| `POST /api/crm/leads/{lead_id}/convert` | `LeadConvertIn.email?`; 400 only when there is no email and no phone |
| `customers` collection | `email` nullable; new `phone_digits` + `(tenant_id, phone_digits)` index |
| Migrations | `016_customer_phone_digits` (backfill), `017_customers_email_partial_unique` (legacy unique `email_1` → unique only for string emails) |

See [07-payloads-and-models.md](../07-payloads-and-models.md#leadconvertin) and [02-architecture-and-integration.md](../02-architecture-and-integration.md).
