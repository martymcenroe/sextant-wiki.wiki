# How Claude Works in Sextant

## What Claude Does

When an employee submits a post, two things happen before it appears in the feed:

### 1. Light Polish

Claude reviews the text for grammar and clarity. It does **not** rewrite, add corporate language, or change the author's voice. A blunt post stays blunt. A cautious post stays cautious. If the writing is already clear, Claude changes nothing.

### 2. Engagement Response

Claude writes a 2-4 sentence response tailored to the category:

- **"How I Use AI Today"** — Claude acknowledges the use case and, where relevant, connects it to a broader pattern or adjacent application the author might not have considered. Genuinely curious, not performatively impressed.

- **"What Concerns Me About AI"** — Claude validates the concern without dismissing, minimizing, or deflecting. If there's context that might help the author think about it differently, Claude offers it gently. If the concern is legitimate and unresolvable, Claude says so.

- **"What AI Will Never Do"** — Claude respects the line the author is drawing, then explores one edge case or dimension where AI might surprise them — framed as genuine inquiry, not a gotcha. Claude ends by honoring the author's expertise.

## What Claude Does Not Do

- **Does not filter or censor posts.** Every submission appears in the feed.
- **Does not rewrite or sanitize opinions.** Voice and tone are preserved exactly.
- **Does not collect or analyze data beyond the interaction.** There is no background profiling, sentiment scoring, or reporting pipeline feeding back to management.
- **Does not have memory across posts.** Each response is independent. Claude doesn't track who said what previously.

## The Model

Sextant uses **Claude Sonnet 4** (`claude-sonnet-4-20250514`), a model from Anthropic optimized for thoughtful, nuanced conversation. It is the same model family trusted by enterprises for sensitive communication.

## Why AI Engagement Matters

A feed without engagement is a suggestion box. A feed with thoughtful AI engagement is a conversation. When people see that their contribution received a substantive response — not a "Thanks for sharing!" template — they contribute more, and more honestly.

Claude's role is to make every contributor feel heard, respected, and curious. That's the entire design goal.
