# Citation Verification Stage

Purpose: mimic AIQ's citation verification and sanitization behavior manually.

## Verification Checklist

Before final output:

```text
1. Every external factual claim has a source ID or inline source.
2. Every cited source was actually read/opened.
3. Citations support the exact claim, not just the general topic.
4. Source dates/versions are included when freshness matters.
5. Invalid or unsupported citations are removed or rewritten.
6. Bare URLs in body text are moved to a Sources section when possible.
7. Source IDs are global and unique.
8. Subagent-local citation IDs are not present in the final answer.
9. Important source conflicts are preserved instead of smoothed over.
```

For `deep` mode, this checklist is a required final gate. Do not finish with
"sources looked good" as an implicit check; either complete the check or state
which citation risk remains.

## Source Section

Use:

```text
Sources
- [S1] Title - URL
- [S2] Title - URL
```

For local files, use normal file links in prose or a separate local references list when useful.

## Unsupported Claims

If a claim is useful but not directly sourced:

- label it as inference, or
- remove it, or
- gather another source.

For deep research, prefer gathering another source before finalizing if the
claim is central to the user's question.

## Conflict Handling

If sources disagree:

```text
Source A says ...
Source B says ...
Likely explanation ...
Confidence ...
```

Do not hide disagreements.
