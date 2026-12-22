---
name: notizy-set-up-ai-agent
description: Sets up a Notizy AI agent that answers customers, from instructions and knowledge to testing and switching it on. Use when the user wants to create a Notizy AI agent or chatbot, or teach one from a website or documents.
---

# Set up a Notizy AI agent

Reply in the user's language. Write the agent's texts in the language its customers use.

1. **See what exists.** Call `list_accounts` and `list_ai_agents`. If an agent already answers the account the user means, ask whether to improve that one or make a new one.
2. **Gather the facts.** What the business does, what customers ask most, the tone, and when a person must take over. Ask only for what the user hasn't said, in one message. Never invent prices, opening hours or policies.
3. **Draft the texts and show them**: `business_introduction`, `behavior`, `assign_to_human_condition` and `handover_message`. Customers get these answers without anyone checking, so wait for approval before `create_ai_agent`. A new agent answers nobody yet.
4. **Add knowledge** with `add_knowledge`:
   - Website: `find_website_pages`, then propose the pages customers ask about (products, prices, shipping, FAQ). Leave out login, cart and legal boilerplate. Each page is one item.
   - Documents: PDF, Word (.docx), text, Markdown, CSV or image, up to 10 MB each. For a file on the user's device, give them the `upload_url` from `request_file_upload`, wait until they say they are done, then add each `url` from `get_uploaded_files` as it is. A public https link to a file works too.
   - Short facts: one question and answer per item.

   Then check with `list_knowledge` that the items are ready.
5. **Test before it goes live.** Say that each `test_ai_agent` call costs AI credits, then try 3 to 5 realistic questions, including one the knowledge doesn't cover and one that should reach a person. Leave `use_tools` off unless the user agrees: its tools really run. Show question and answer side by side, and fix what is wrong.
6. **Switch it on.** Name the account and ask. After a yes, call `set_account_ai_agent` with `active: true`. If another agent is connected to that account, say that this one replaces it.

End with what is live, on which account, and what is still missing from its knowledge.
