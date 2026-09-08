# QNET Discourse Analysis

An NLP analysis of public discussion about QNET on X (Twitter): what users say
about the company, how sentiment splits, and which themes recur.

> **Status: analysis written up, code not yet published.** The scraping and
> analysis notebooks are being cleaned of credentials before they go in here.
> Until then this repository holds the write-up only.

## Question

QNET is a direct-selling company that attracts strongly polarised commentary.
The question was whether that polarisation is visible in the data: do the
complaints and the endorsements cluster into distinct, describable themes, or is
the discussion diffuse?

## Approach

1. Scrape public posts mentioning the company
2. Clean and deduplicate; drop bot-like accounts
3. Sentiment classification
4. Topic modelling to surface recurring themes
5. Read the themes back against the posts to check they mean what they look like

## Findings

<!-- TODO Shehab: two or three paragraphs of what you actually found, plus a
     chart or two. This is the part a reader wants; the method above is table
     stakes. -->

## Caveats

Public-post samples are not representative of customers, employees or the
general public — they over-represent people motivated enough to post. Nothing
here is a claim about the company, only about what is said publicly.

## License

MIT
