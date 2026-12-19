# How people discussed ChatGPT on Bluesky

**Business Intelligence coursework · CIS 3252W · Cal Poly Pomona · Spring 2026**

I used two different groups of posts to answer two questions. What themes appeared across the collection? And among people expressing an opinion, what sentiment did their posts convey?

The coursework used ChatGPT-related posts and replies collected through Communalytic from December 2025 into early January 2026.

## Method

I removed missing and duplicate entries, normalized the text, cleaned URLs, removed stopwords and lemmatized tokens.

| Question | Posts included | Method |
| --- | --- | --- |
| What themes recur? | Broader cleaned collection | Latent Dirichlet Allocation to find groups of words that appeared together |
| How did people express sentiment? | Posts selected for subjective language | Positive, negative and neutral classification |

## Interpretation

The opinion subset was much smaller than the full collection. A sentiment percentage calculated on that subset would describe selected opinions only. A subjectivity score also says nothing about whether a statement is true.

Topic labels required judgment. For example, words may cluster because they share a language. I would check the language mix and representative posts before interpreting a cluster as a distinct concern about reliability or trust.

This is a summary of my coursework report. The original posts, analysis code, exclusion counts and model settings are unavailable here, so the exact sentiment percentages and topic shares cannot be reproduced from this page.
