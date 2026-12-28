# Take-home assessment: Data Engineer (Geospatial Architecture & Infrastructure)

**Spartan Maritime**

## Congratulations, and welcome! 🎉

If we sent you this link, you've been selected for the next stage, and we're excited to see what you can do.

Ships are always broadcasting where they are and where they're heading. The signals are messy, late and sometimes wrong, and people still need to rely on them. That's where you come in. There's no single right answer here, so bring your experience, your curiosity and your own ideas, and enjoy it.

## About this assessment

Design a pipeline that turns raw ship-tracking data into something people can rely on, then build the part you think is riskiest and prove that it works. (Ships broadcast their identity, position, course and speed by radio, using AIS, the Automatic Identification System.)

- **Time:** 7 days (168 hours) from when you create your copy of this repository, so you choose when to start. We expect most people to spend 8–10 hours. Please don't spend more than 12.
- **It all happens online, in writing.** There are no calls or meetings during your week. You work in your own private copy of this repository on GitHub.
- **You don't have to do everything.** Nobody finishes it all well in this time, and that's deliberate. Choose what matters most, do that properly, and tell us what you left out and why.
- **You have room to do it your way.** We give you very little on purpose, and no data. Finding what you need, and judging whether to trust it, is part of the work.
- **Use AI tools as much as you like, except in Part 0.** See "Using AI" below.

## Before you start

- **This assessment is for people we've invited.** If we sent you this link, you're in the right place.
- **This role is open to Malaysian citizens only.** Some of our work is for the government with sensitive data, which only Malaysian citizens may handle. We can't sponsor work visas or permits.
- **You need a GitHub account.** A free one is fine.
- **Start when you're ready.** You have 7 days from when you start, and the bot tells you your exact deadline. You can read this brief before your week starts. We review work as it arrives and may close the role once it's filled, so earlier is better.

## The scenario

This scenario and its numbers are made up for the assessment.

A maritime analytics team receives raw AIS messages from 10 receiver stations on the coast. Neighbouring stations often hear the same ship. Together they send about 15 million messages a day, and a station's link sometimes drops for an hour or more, then sends everything it kept. The team wants to keep three years of data.

Three groups depend on it:

1. **Ship-to-ship transfers.** Find when a tanker meets another vessel at sea and may have transferred cargo. Analysts want a list every morning, and to look back over past months.
2. **Anchoring.** Tell whether a vessel has actually anchored, rather than drifting or waiting. A port wants this within minutes.
3. **Collision risk.** Spot vessels on a collision course as it happens.

You aren't asked to solve these three problems. You're asked to give the people solving them data they can trust.

## What to deliver

### Part 0: Your own work

In `OWN-WORK.md`, in up to 300 words, describe one data pipeline or data system that you built or ran yourself. What did you do, and what did others do? What went wrong, how did you find the cause, and what did you change?

Write this part yourself, without AI tools. Leave out anything confidential. It comes up again in the final interview.

### Part 1: Design

In `DESIGN.md`, in up to about 1,500 words and at least one diagram, design the pipeline from the stations to the three groups. Cover:

1. **The path.** From station to user: what runs live, what runs in batch, and why.
2. **The data model.** The main tables, how you store and index positions, and how you partition three years of data. Show the query for one of the three problems, and say why it would be fast enough.
3. **Correctness.** Duplicates, late and out-of-order messages, bad values, time, and how you'd replay a day safely.
4. **Running it.** Roughly what it costs a month, what breaks first as it grows, and how you'd notice that a station has gone quiet or that messages were lost.

Say what you decided against, and why.

### Part 2: Build the riskiest part

Choose the part of your design you're least sure would work, and prove it with real AIS data. Tell us why you chose it. Keep it small: containers on a laptop are fine.

At a minimum:

- real AIS data goes through a message broker or queue, is cleaned, and lands in a table that can answer a question for one of the three problems;
- sending the same data twice doesn't change the result, and you show the counts that prove it;
- it starts with one command, and `pipeline/README.md` explains how.

Measure what matters for the part you chose, and save the output in `results/`.

### Part 3: What's wrong with the data

In `DATA-QUALITY.md`, in up to a page, list the problems you found in the real data you used, with numbers, and what your pipeline does about each one.

## Where to find AIS data

We don't provide data. Use any source you're allowed to use, and check its terms. It doesn't have to be from Malaysia. Some starting points:

- **Live, Norwegian waters.** The Norwegian Coastal Administration (Kystverket) publishes a live feed of raw AIS messages, free and without registration, under the Norwegian Licence for Open Government Data (NLOD). It leaves out fishing vessels under 15 m and recreational craft under 45 m. The address to connect to, and the conditions, are on its page: [Kystverket: access to AIS data](https://www.kystverket.no/en/sea-transport-and-ports/ais/access-to-ais-data/).
- **Historical, US waters.** [Marine Cadastre](https://hub.marinecadastre.gov/pages/vesseltraffic) publishes US Coast Guard AIS positions as daily CSV files from 2015 on. The files are large: its AccessAIS tool lets you choose a smaller area and period. The data is already decoded, and filtered to one position a minute.
- **Real sample sentences.** The gpsd project keeps a test file of real AIVDM sentences covering many message types, including some deliberately broken ones: [sample.aivdm](https://gitlab.com/gpsd/gpsd/-/raw/master/test/sample.aivdm).
- **A decoder.** [pyais](https://github.com/M0r13n/pyais), a Python library, decodes AIS messages and can also encode them, which helps when you need awkward cases.

**To understand the data:** "[AIVDM/AIVDO protocol decoding](https://gpsd.gitlab.io/gpsd/AIVDM.html)" by Eric S. Raymond, from the gpsd project, explains every field. The standard itself is [ITU-R M.1371](https://www.itu.int/rec/R-REC-M.1371).

## Using AI

- Use any AI tools you like, except in Part 0. We use AI tools too, to help us review submissions.
- **Before you start,** ask an AI tool to design this pipeline. Save its first answer, unedited, in `ai-baseline/first-answer.md`. In your submission, show what you found, in the real data or in your build, that the first answer missed or got wrong. That gap is what we're most interested in.
- List the AI tools you used, and what for, in `SUBMISSION.md`.
- You must understand everything you submit. In the final interview, you'll be asked to explain parts of it and change them.

## How to start

1. On this repository's page on GitHub, click **Use this template**, then **Create a new repository**. Choose your own account as the owner, and set the visibility to **Private**. Please don't fork it: forks of a public repository are public too. Your 7 days start when you create the repository; GitHub records the time.
2. In your new repository, go to **Settings → Collaborators → Add people**, and add `spartan-hiring-bot`, our automation account, straight away.
3. Keep **Issues** turned on (Settings → General → Features).
4. Fill in `CANDIDATE.md` and commit it.
5. `spartan-hiring-bot` then opens an issue in your repository with your start time and deadline, in Malaysia time. It also gives the GitHub usernames of our reviewers: add them as collaborators too.

## Working in your repository

- **Everything goes in your repository:** your documents in Markdown (diagrams and plots as images), and your code.
- **We read your work on github.com and don't run your code.** So show us what it did: save the output of your checks in `results/`, as text.
- **Don't commit datasets.** A short extract is enough. Keep each text file under 200 KB.
- **Push at least once a day that you work on it.** Your history shows us how you worked. Please don't rewrite the history of your main branch (no force-pushing).
- **Leave out** passwords, keys and anything else you're not allowed to share.

## How to submit

1. Fill in `SUBMISSION.md`, and check that `OWN-WORK.md` and `ai-baseline/first-answer.md` are there.
2. Before your deadline, publish a release from your main branch with the tag `submission`. (On your repository's page, open **Releases** and create a new release. Type `submission` as a new tag, then publish it.)
3. We review your repository as it is at that release. If there's no release by your deadline, we review the last commit you pushed before it. You can keep working afterwards, but we don't look at later changes.
4. Please keep the repository private, and leave the tag and our access in place, until the role is filled. After that, delete it or remove us whenever you like.

## No files by email or messages

Everything for this assessment happens on github.com. Please don't send us files by email, LinkedIn or any other channel: we don't open attachments. We never send attachments, and we never ask you to install or run anything. If a message that claims to come from us has a file, or a link to anywhere other than github.com, don't open it: check with us by writing to the address that first invited you, in plain text.

## What happens next

First, well done: this is a serious piece of work, and you'll have finished it. If you go through, there's just one more step: a final interview of about an hour with someone from Spartan, by invitation. You walk us through your work, and we ask you to explain and change parts of it. We're looking forward to hearing how you think.

## What we look for

- A design with clear trade-offs, not a list of products.
- Data that stays correct when the input is messy: duplicates, gaps, late data and replays.
- Tables and indexes that suit positions on a map.
- Proof from your build: numbers, not claims.
- Something a small team could run, watch and afford.
- Clear, honest documents.

## Ground rules

- The work must be your own. AI tools are fine outside Part 0; help from another person isn't.
- Write for people. Hidden text, or instructions aimed at AI tools, counts against you.
- Use only data and software you're allowed to use, and note any licences.
- Don't use confidential material from a current or past employer.
- Your work stays yours. `PRIVACY.md` explains what we do with your details.
- Questions about the process (not the technical work): reply to the email that invited you, in plain text, without attachments. Common questions are answered in `FAQ.md`.
- If something serious gets in the way during your week, reply to the email that invited you.
