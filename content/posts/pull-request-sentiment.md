---
title: "Do Polite Code Reviews Get Merged Faster? Testing a Claim with GitHub Data"
date: 2019-12-02
description: "A data science project that pulled hundreds of thousands of pull request comments from GitHub to test whether a friendlier tone gets code merged sooner. It didn't."
tags:
  - projects
  - python
  - data-science
  - nlp
  - github
  - sfu
---

In November 2019, a post from Google's Testing Blog made the front page of Hacker News. It argued that code review comments which come across as unclear or harsh lead to slow reviews, blocked work and bad feelings between contributors. It sounded right, but the post offered no evidence.

For our final project in Computational Data Science at SFU (CMPT 353, Fall 2019), my two teammates, Muhammad Arslan and Abdul Ghani, and I decided to test it. We focused on one part of the claim, because tone can be measured and ambiguity really can't without knowing the code: **does a friendlier tone in pull request comments go with faster merges?**

## Getting the data

There was no ready-made data set, so we built one from GitHub's API. I built the Python scripts that pulled the pull requests and their comment threads for a mix of large, popular projects and smaller ones, along with each project's stars and forks.

The API was the first real obstacle. GitHub allows 5,000 requests an hour, and our chosen repositories held about 250,000 pull requests, each with its own comments. The scripts had to watch the rate limit, sleep until it reset, and recover from bad responses. That added up to many hours of collection. We ended up with about 790,000 rows, around 500 MB.

## Cleaning it up

The data needed a lot of cleaning before a sentiment score would mean anything:

- **Text clean-up:** stripping links, code references, @-mentions, digits and special characters, so only the words were left.
- **Bots:** CI systems, test runners and other tools post constantly on pull requests, and nobody thinks of a bot as rude or polite. There's no flag that marks an account as a bot, and a person can have "bot" in their username, so we went through the projects and built a list of bot accounts by hand.

About 40% of the raw data was gone after cleaning. Then we scored each comment's tone with NLTK's VADER sentiment analyzer and averaged the scores per pull request, per project and per user.

## What we found

We looked at the question from several angles. The main one compared each pull request's average sentiment with how long it stayed open.

![Scatter plot of pull request sentiment against hours open, with open, rejected and merged pull requests in different colours. All three groups form the same broad cloud centred slightly above neutral, with no visible slope.](/images/pr-sentiment/sentiment-vs-time-elapsed.png)

There's no slope. Pull requests with warmer comments weren't merged any faster than ones with cooler comments, and the correlation was effectively zero for open, merged and rejected pull requests alike.

The statistics did show that the three groups differed. An ANOVA test found real differences in average sentiment between open, merged and rejected pull requests, and a Tukey test showed where:

![Tukey's test comparing average sentiment for merged, rejected and open pull requests. Merged pull requests have the lowest average, rejected ones are slightly higher, and open ones are highest.](/images/pr-sentiment/tukey-hsd.png)

The surprise was the order. **Rejected pull requests were slightly more positive than merged ones**, the opposite of what we expected. We also checked whether project size or a user's own typical tone made a difference, and neither did in any meaningful way.

As a final test, I trained a random forest classifier on the closed pull requests to predict whether each would be merged or rejected. It was right 77% of the time.

## What I learned

Our hypothesis wasn't supported. That turned out to be the most interesting result, because it forced us to think about everything a tone score leaves out: whether the change is a bug fix or a feature, how complex it is, whether it's waiting on something else, and even holidays.

Looking back, two things stand out:

- **The sentiment tool wasn't built for code review.** A comment that calmly describes an error scores as negative just because it contains the word "error". Technical language needs a model trained on technical text.
- **The classifier's 77% probably owed more to time than tone.** Merged and rejected pull requests had very different typical lifetimes, and time open was one of its inputs. A fairer test would predict the outcome from the conversation alone.

Most of the effort went into extracting, cleaning and organizing the data before any analysis could start, which was a useful lesson in itself.
