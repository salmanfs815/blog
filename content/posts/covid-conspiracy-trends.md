---
title: "Tracking COVID-19 Conspiracy Theories Through Tweets and Searches"
date: 2020-08-10
description: "A data mining project that combined 170,000 geo-tagged tweets with Google search trends to see how pandemic conspiracy theories rose and fell in 2020."
tags:
  - projects
  - python
  - data-mining
  - nlp
  - sfu
---

In the summer of 2020, the pandemic was a few months old and a vaccine was still a hope. Public health officials were already worried about something beyond the virus: misinformation. Claims that 5G towers spread the virus, that hydroxychloroquine was a cure, that Bill Gates planned to microchip people through vaccines, and the viral video "Plandemic" were all spreading fast. If people didn't trust a vaccine, it couldn't do its job.

For my data mining course at SFU (CMPT 459, Summer 2020), I built an end-to-end project around that problem. The question was: what were people saying and searching for about the pandemic, and how did interest in conspiracy theories change over time? The answers are the kind of thing public health teams could use to aim their outreach.

## The data

I combined two data sets:

- **Tweets:** an IEEE DataPort data set of geo-tagged tweets about COVID-19, compiled by Rabindra Lamsal, covering March 20 to August 9, 2020. Twitter only allows tweet IDs to be shared, so I used twarc and the Twitter API to "hydrate" each ID back into the full tweet, with its text, time and location. That came to **169,820 tweets**.
- **Search interest:** Google Trends data for the WHO, as a baseline for general COVID-19 interest, alongside four conspiracy topics: 5G, hydroxychloroquine, Bill Gates and Plandemic.

## The pipeline

Built in Python, in a Jupyter notebook:

1. **Hydrate** the tweets and score each one's sentiment with TextBlob.
2. **Clean** the text: strip links and punctuation, lowercase everything, split into words and drop common stop words.
3. **Mine frequent itemsets:** encode each tweet as a set of words and run the Apriori algorithm (from mlxtend) to find words that kept showing up together. That shows what people were actually talking about, not just single trending words.
4. **Visualise** search interest and sentiment over time with pandas and matplotlib.

## What the searches showed

![Google search interest from February to August 2020. WHO searches peak in mid-March, hydroxychloroquine spikes in late March, 5G peaks in early April, Plandemic spikes in early May, and Bill Gates searches stay low but steady.](/images/covid-conspiracy-trends/google-search-trends.png)

The pattern is striking. Searches for the WHO, the baseline, jump in mid-March as the pandemic takes hold. Within days, the conspiracy theories follow: hydroxychloroquine spikes in late March, 5G climbs to its peak in early April, and Plandemic flares up when the video goes viral in early May. Hydroxychloroquine flares up twice more over the summer. Misinformation didn't trickle in slowly. It arrived almost as soon as the public's attention did.

## Looking back

This project took me from a list of tweet IDs all the way to charts a non-specialist could read, and much of the work was in the plumbing: hydrating tweets, cleaning messy text and shaping nearly 170,000 rows for analysis.

If I did it again, I'd aggregate sentiment by day across the whole date range before plotting it. My sentiment chart averaged the tweets in the order the files loaded, so it ended up covering only a few hours of one day rather than the full five months, and it couldn't show the trend I was after. It's a good reminder that a chart deserves the same testing as code.
