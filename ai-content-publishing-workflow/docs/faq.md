# FAQ

**Why do you use two prompts (excerpt + HTML)?**  
Separation improves control, allows different models, and simplifies testing.

**How do you guarantee heading levels?**  
`html_prompt.txt` enforces rules (no H1, start at H2 for major sections, H3 for subpoints).

**Will links and code blocks be preserved?**  
Yes — the HTML prompt instructs to keep inline links and convert code fences to `<pre><code>` blocks.

**What about images inside the Doc?**  
Add a step to fetch images and upload via the WP Media API; replace the `src` with the returned URL.

**Can I throttle to avoid rate limits?**  
Yes — batch rows (`limit 3`) and add sleep/retry modules where needed.

**Can I publish to multiple WordPress sites?**  
Yes — parameterize the base URL and credentials; loop over targets.
