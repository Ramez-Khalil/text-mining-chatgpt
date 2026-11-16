# Text Mining on ChatGPT Discourse

An academic exploration of how people discuss ChatGPT on Bluesky, using sentiment analysis and topic modeling to organize unstructured text into interpretable themes.

**Course context:** CIS 3252W Business Intelligence, Cal Poly Pomona, Spring 2026.

**Repository scope:** This repository currently contains a written project overview only. It does not include a dataset, executable notebook, preprocessing scripts, charts, or model outputs. The methods below summarize the submitted coursework report; they are not independently reproduced results.

## Questions explored

- How is sentiment expressed in opinion-based posts about ChatGPT?
- What themes appear in the broader collection of posts?
- What could those observations suggest about product communication, trust, and user expectations?

## Data and analysis described in the report

The coursework used a Communalytic collection of ChatGPT-related Bluesky posts, including replies. The source description covers posts from December 2025 through the start of January 2026.

The submitted report describes this workflow:

1. **Prepare the text:** remove missing or duplicate entries, normalize case, clean URLs and other non-content elements, remove stopwords, and tokenize and lemmatize text.
2. **Separate the analysis populations:** use a subjectivity-based distinction between opinion-like and other posts. Sentiment analysis is described for the opinion subset, while topic modeling uses a broader set.
3. **Classify sentiment:** organize the opinion subset into positive, negative, and neutral categories.
4. **Explore topics:** use Latent Dirichlet Allocation (LDA) to identify groups of frequently associated words, then interpret their meaning.
5. **Discuss business implications:** connect the observations to questions about reliability, transparency, and communication.

These steps describe the historical analysis, not an available software pipeline. A subjectivity score is also not a factual-verification tool: a post classified as objective is not necessarily true.

## Sample selection and interpretation

The sentiment subset is much smaller than the source collection. The intermediate row counts, exact exclusion rules, and subjectivity threshold are not reproduced here. That limits conclusions about how representative the analyzed subset is.

Sentiment in selected opinion posts should **not** be generalized to all collected posts, all Bluesky users, or public opinion about ChatGPT. Likewise, replies, repeated content, and collection choices can affect the patterns observed.

Exact sentiment percentages and topic shares are intentionally omitted because the underlying calculations cannot currently be checked from this repository.

## Methodological limitations

- **Language handling:** multilingual vocabulary can create apparent topics that reflect language rather than a meaningful subject. Language detection and language-specific preprocessing should be checked before interpreting such clusters.
- **Topic interpretation:** topic names are analyst interpretations, not objective labels. Example documents, term weights, topic counts, and model settings are needed to evaluate them.
- **Model selection:** the report discusses topic-quality measures, but this repository does not provide their values or a reproducible model comparison.
- **Sentiment validity:** sarcasm, context, and mixed sentiment may not be captured reliably. A manually reviewed sample would help assess classification quality.
- **Business conclusions:** the analysis is exploratory and does not establish causation, customer behavior, or product-market demand.

## Reproducibility and responsible data use

A reproducible version would need documented collection criteria, a preprocessing audit with row counts, model settings, analysis code, and validated output tables and figures. Those artifacts are **not included** in the current repository.

Raw social posts, handles, and instructor materials are not republished here. Any future data release should respect the source's reuse conditions and privacy considerations. A permitted source reference or appropriately licensed example dataset may be preferable to redistributing the original collection.

## Attribution

Project summary based on the author's submitted CIS 3252W text-mining coursework report. The report identifies Communalytic as the collection tool and Bluesky as the source platform. This is an academic case study, not a production deployment or a claim of independently validated findings.
