---
name: notizy-broadcast
description: Plans, sends and measures a WhatsApp broadcast in Notizy, including audience, template, cost check and results. Use when the user wants to send a promotion, announcement or reminder to many Notizy contacts, or asks how a broadcast did.
---

# Send a Notizy broadcast

Reply in the user's language. A broadcast reaches real customers and can cost money, so nothing is sent without a clear yes to the final summary in step 4.

1. **Audience.** Turn the user's words into conditions, using `list_tags`, `list_contact_fields` and `list_segments` for the names that really exist. Call `count_contacts`. An empty audience `{}` means every subscribed contact: never use it unless the user said everyone. Contacts who opted out are always skipped.
2. **Template.** Look in `list_templates` for an approved one that fits. If there is none, draft one, show it, and submit it with `create_template` after approval. WhatsApp reviews it, usually in minutes but up to 24 hours, so stop here until it is `APPROVED`. Promotions belong in the `MARKETING` category; calling them `UTILITY` gets them rejected or recategorized. For an image, video or PDF on the user's device, get its url with `request_file_upload` and `get_uploaded_files`; pass it through `upload_template_example` for a new template's header, or use it as `header_media` when sending.
3. **Account, variables and quota.** Choose the sending account with `list_whatsapp_accounts`. Fill each variable from a contact field with a fallback, or with a fixed value. Check with `get_usage` that enough messages are left.
4. **Final summary, then ask:** sending account, audience in plain words, number of contacts, the message as a customer will read it, and the time with its time zone. Without `scheduled_at` it is sent immediately; for a large audience, suggest scheduling it.
5. **Send** with `create_broadcast` using exactly what was approved. If anything changes, ask again. Never repeat the call after a timeout: check `list_broadcasts` first, or customers may get it twice. `cancel_broadcast` stops what hasn't been sent yet.

## Results

Use `get_broadcast` for the numbers and `list_broadcast_recipients` with status `FAILED` for the reasons. Group the failures by reason and say what to do about each. Read receipts can be switched off, so the read count is a minimum.
