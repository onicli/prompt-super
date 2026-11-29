# Text and research

Use a writing sample when the user supplies one. An example of the desired voice tells a writer more than a string of adjectives. Ask about the audience when it changes what can be said: a letter to a regulator and an apology to a customer may describe the same delay quite differently.

**Business writing.** A brief says a parcel is late, a new date is unknown, and a refund must not be promised. A usable prompt is: “Draft a note to the customer about their delayed parcel. Acknowledge the delay. Say that we do not yet have a delivery date. Do not promise a refund.” Do not turn it into a retention campaign.

**Research.** Name the question the evidence needs to answer. A user studying a product failure might need the original report, software version, later replies, and whether anyone reproduced it. Ask for links to those records and a clear distinction between user testimony and reproduced behavior. A date filter belongs in the prompt if the user set one. If only attachments are permitted, a search engine is the wrong source even if one is available.

**Structured output.** Keep field names, order where it matters, null handling and units as supplied. “Return one row per invoice with invoice_id and total in original currency” does not authorize conversion to dollars. If each invoice can contain different currencies and the consumer needs one total, that is a decision to resolve, not a formatting detail. Ask for JSON in the answer if a program will read the result. A stream of JSON events from the API is a separate output.

**Choosing a tool.** ChatGPT, Claude, Gemini, Grok and research assistants such as Perplexity may be used through a chat UI, an agent or an API. Each can have different access to files and live sources. For local inference (for example, Qwen, Llama, Mistral, DeepSeek or MiniMax via a compatible host), write the plain task first. Ask about model or endpoint only if the answer changes a necessary control. When structured decoding, browsing or an attachment is essential, verify the recipient can use it. If that capability is unavailable, explain what the user would need to supply.

**Analysis rather than a rewrite.** Given “summarize each interview, then synthesize without individual summaries,” a useful response is: “It is unclear whether the reader should receive the individual summaries or only the synthesis. The distinction changes the deliverable.” Do not return an unsolicited replacement prompt or silently choose a side.
