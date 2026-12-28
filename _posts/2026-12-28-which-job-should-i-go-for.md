---
title: "Which Job Should I Go For? Diff Yourself Against the Market"
date: 2026-12-28T00:00:00-04:00
author: Dewan Ahmed
excerpt: "Collect 20 to 30 job postings, turn them into one list, and diff it against yourself. What's left is your plan."
header:
  teaser: "/assets/images/2026/which-job-should-i-go-for.jpg"
  og_image: "/assets/images/2026/which-job-should-i-go-for.jpg"
  og_image_alt: "Which job should I go for? Dewan Ahmed next to a checklist of job requirements, some marked Have it and one marked Learn this next"
tags:
  - career
  - ai
---

> "I'm thinking of switching jobs. Which role should I go for?"

A few years ago, I wrote about [going beyond "do you know of any open positions?"]({% post_url 2023-07-12-do-you-know-of-any-open-positions %}). That question at least assumes you know what you're looking for. Lately, more people ask me the question that comes before it: which job should I even aim for?

I can't answer that for you. I don't know what you're good at, what you enjoy, or what you can put up with on a Monday morning. What I can give you is a method. If you've ever used `diff` to compare two files, you already know how it works. If you haven't, it's simply this: put two lists side by side and look at what's different.

![Animation of the method: collect job postings, merge them into one target list, compare it with your own skills, and plan how to close each gap](/assets/images/2026/job-diff.gif)

*The numbers here are made up. Yours will come from real postings.*

## Step 1: Research four things

Write down a few honest lines on each:

1. **Your skills.** What can you do today, without a tutorial open?
2. **Your experience.** What have you done, for whom, and for how long?
3. **What jobs exist today.** Not five years ago, and not in a "top 10 careers" video.
4. **What you're trying to go for.** Which roles would you be happy to do on an ordinary Tuesday?

People tend to skip one of these. Skip the third and you prepare for a job nobody is hiring for. Skip the fourth and you land a job you want to leave.

Come out of this step with two or three candidate roles. You don't have to pick one yet.

## Step 2: Match or gap?

Compare the roles you want with the skills and experience you have.

- **It's a match.** Great, you can skip the gap work. Before you apply, read my [earlier post]({% post_url 2023-07-12-do-you-know-of-any-open-positions %}) on how to ask people for help.
- **There's a gap.** This is where most people land, and it's fine. "I'm not qualified" is a feeling. A gap is a list, and you can work through a list.

The next three steps turn the feeling into the list.

## Step 3: Let the market tell you what it wants

Go to LinkedIn Jobs and search for `YOUR_EXPECTED_ROLE` in `YOUR_AREA`. For example:

- "Forward Deployed Engineer" in San Francisco
- "Quality Assurance" in Ontario

Ideally, you'll find 20 to 30 or more open postings. Copy the text of each one into a single document.

If you only find four, that tells you something too. Try other titles for the same work (I wrote about [how similar tech titles differ]({% post_url 2021-10-04-dear-tech-recruiters %})), widen the area, or include remote roles. If the number stays low, ask yourself whether this is the right role for where you live.

Why so many? Because a single posting is one hiring manager's wish list. Thirty postings show you what the market wants.

## Step 4: Create the diff

Give that document to the AI tool of your choice:

```text
Below are job postings for [ROLE] in [AREA].

Create one de-duplicated list of the skills they ask for, and a
separate list of the experience they require. Merge items that mean
the same thing. Next to each item, show how many postings mention it.
Sort from most to least common. Use only what is in the postings.
```

You'll end up with something like 25 skills and 5 to 10 required experiences. This is your **TARGET** list.

Keep the counts. A skill that shows up in 26 of 28 postings is a requirement. One that shows up twice is somebody's preference.

Now create your **SOURCE** list: your current skills and experience. You don't have to start from a blank page. Attach your current resume and a snapshot of your LinkedIn profile (a PDF or screenshots) so the AI tool has more context:

```text
Attached are my resume and my LinkedIn profile. Create a SOURCE list
of my skills and experience. Next to each item, add the proof you
found. If there is no proof, write "no proof" instead of guessing.
```

Then go through the list yourself. The AI only knows what you've written down, so add what's missing and remove what you can't back up. "SQL" is weak. "SQL: wrote the monthly sales report queries for two years" is something you can defend in an interview.

Then ask for the diff:

```text
Compare my SOURCE list with the TARGET list. Sort every item into:

1. MATCH: I have it, and my proof supports it
2. PARTIAL: I have something close (explain what is missing)
3. GAP: I don't have it
4. EXTRA: I have it, but the postings don't ask for it

Keep the posting counts. Do not assume skills I haven't listed.
```

Each group has a use. Matches go at the top of your resume, starting with the [summary statement]({% post_url 2021-04-08-writing-resume-summary %}). Partials are often the quickest wins. Extras can move down the page, or off it, which also helps you [keep the resume short]({% post_url 2022-06-30-one-page-resume %}). Gaps go to the next step.

Since the AI tool already has your resume and LinkedIn profile, ask it to improve them too:

```text
Based on the diff, suggest changes to my resume and LinkedIn profile
for this role. Show me the current text and your suggested text.
Do not add any skill or experience I don't have.
```

Treat these as suggestions. If a line doesn't sound like you, or you couldn't explain it in an interview, leave it out.

Two cautions. Remove your address, phone number, and anything confidential about your employer before you paste or attach anything. And check the output against a few postings yourself, since AI tools can miscount and merge things that aren't the same.

## Step 5: Turn the gap into a plan

```text
Create a plan to close my GAP and PARTIAL items. I have [N] hours a
week for [N] weeks. Start with the items most postings ask for.
For each one, give me something small to build or do that I could
show an employer, not only a course to watch.
```

Treat the two kinds of gap differently:

- **Skill gaps** close with practice. Say you're going for QA and missing API testing, test automation, and CI/CD. That's one project: test a public API, automate those tests, and run them on every commit. Three gaps, one repo you can link to.
- **Experience gaps** need somebody to give you a chance. No course gets you "3 years in a customer-facing role". Look for a project at your current job, volunteer work, freelance work, [open source contributions]({% post_url 2021-03-04-getting-started-open-source %}), or a stepping-stone role that gets you closer.

You also don't need to reach zero. Once you have most of the items that nearly every posting asks for, start applying, and keep learning while you do.

## "But all the jobs are in San Francisco"

It can look that way, especially for the newer tech roles. So do you have to move to San Francisco?

Well, not quite. Look carefully and you'll find quite a few roles outside San Francisco, and tech jobs outside the United States too. Some are remote, and some are with companies in your own city. The salary might not be as high, but the jobs are there.

The method doesn't change. Only the search does:

1. Search for your role in **your** area: your city, then your province or state, then your country.
2. Search again with LinkedIn's remote filter on. Read the location line in each posting, because "remote" often means remote within one country or time zone.
3. List the skills and experience those postings ask for, write down yours, create the diff, and go from there.

Don't reuse a TARGET list built from San Francisco postings. Employers in your area may ask for different things, and you want to close the gap for the jobs you can actually take.

When you compare salaries, compare the cost of living as well. A smaller number in a cheaper city can leave you with more at the end of the month.

## So, which job should you go for?

Run this for each of your two or three candidate roles and compare the diffs. One might be three months of evenings away. Another might be three years away. Neither is wrong, but now you're choosing with the cost in front of you.

My suggestion: **go for the role whose gap you'd actually enjoy closing.** If the list of things to learn makes you want to close the laptop, the job probably will too.

You don't need me, or anyone else, to do any of this. The postings are public, and an AI tool can build the diff and the plan. So start with one role and one search today.

Once you know which job you're going for, the next question is how to get it without disappearing into a pile of applications. That's part two: [Found the Right Job? Don't Just Click Easy Apply]({% post_url 2026-12-28-dont-just-click-easy-apply %}).
