# Creator News: my whole setup, free

One newspaper every morning that shows what is going viral in your niche, what is already crowded, and what news to talk about. Then a second-by-second look at where your own Reels lose people, so Claude can tell you which ideas to film and write the scripts. Four prompts, in the order from the video.

**Easiest way: open the page, it has a Copy button on every prompt: https://christianjohnston-ai.github.io/claude-creator-news-setup/**

## Before you start

- **A computer.** A Mac is best: everything here was made and tested on one. The newspaper should also run on Linux. The full retention check needs a Mac with an Apple chip (M1 or newer). On anything else, prompt 3 works from screenshots of your retention graphs.
- **[Claude Code](https://code.claude.com/docs/en/setup)**, which comes with a paid Claude plan. That is where you paste the prompts.
- **A free [Apify](https://apify.com) account.** Apify is what lets Claude read public posts from Instagram and TikTok. The free plan gives you $5 of use every month and needs no card.
- **15 to 25 creators** who are winning in your niche right now. If you only know five, prompt 1 finds you more.
- **For the retention check:** an Instagram Creator or Business account (Instagram only shows Reel insights to those) and [cmux](https://cmux.com), a free Mac terminal. The setup walks you through it.

## Prompt 1: Get the newspaper

> "Then you're going to give Claude this prompt above, and it's going to make you a newspaper every single morning."

```text
Install the creator-newspaper skill from https://github.com/christianjohnston-ai/claude-creator-newspaper into ~/.claude/skills/creator-newspaper. If it is already there, update it and keep my config.json, .env and data. Then read its SKILL.md and set me up, one step at a time.

My niche: [YOUR NICHE]
Creators to track: [YOUR 15 TO 25 CREATORS]

If I gave you fewer than 15 creators, find more who are winning in my niche right now, show me who they are and why, and let me pick.

The newspaper I want every morning:
1. Which posts from the last few days are going viral, with the first line they said, word for word, and why it worked.
2. Which topics are already crowded, so I do not film the same thing as everyone else.
3. The big industry news from the last 48 hours, from the web and X, and which of it none of my creators has covered yet.

Show me what it will cost before anything runs. Make my first newspaper with me now and open it. When I like it, set it up to run by itself every morning.
```

Claude asks you a few questions, helps you save your Apify key without pasting it in the chat, shows you the cost, and makes your first paper with you. If you want it every morning without asking, say yes when it offers to run by itself.

## Prompt 2: Ask it what to film

> "You can ask it questions like, what are the top 10 posts that I should film today and why?"

```text
Use my creator-newspaper skill and everything it has saved: every reel, its numbers, its transcript, what broke out, which topics are crowded, and the industry news. From now on, when I ask what to post, answer from that data and link the reel or the source behind every answer.

First question: what are the top 10 posts that I should film today, and why?

For each one give me:
- the first line I say on camera
- the proof: which reel or news story says this will work, with its real numbers
- why today and not next week
- the angle nobody in my niche has taken yet

Leave out anything you cannot prove, even if that means fewer than 10. Save the list so we can use it later.
```

You get up to 10 ideas. Each one has the first line to say, the reel or news story that backs it up, and the angle nobody took yet. If it gives you 6 instead of 10, it means only 6 had proof.

## Prompt 3: Find where you lose people

> "It's going to break down exactly where you lost the audience on every single post."

```text
I want a retention analysis of the Reels I have posted: second by second, exactly where I lost the audience, and what I was saying at that moment.

First check my computer. If it is a Mac with an Apple chip (M1 or newer) and macOS 14 or later:
1. Clone https://github.com/christianjohnston-ai/claude-retention-teardown into ~/claude-retention-teardown (git pull if it is already there).
2. Read ~/claude-retention-teardown/SETUP.md and follow it one step at a time for Instagram only (skip its TikTok steps 11 and 12). Stop at every step marked YOU DO THIS until I say done.
3. Run my first teardown. It reads up to 20 Reels per run, so tell me when to run it again until all of my Reels are in.

If my computer cannot run it, do it from screenshots instead:
1. Tell me how to open the retention graph on a Reel in the Instagram app, and ask me for a screenshot of it, plus the video or its script, for my last 10 Reels.
2. For each Reel, read the graph and list the moments where viewers left fastest, next to the words I was saying then. Say when a graph is too rough to read exactly. Never guess a number.
3. Compare my best Reels with my worst: what do the ones that held people do that the others do not?
4. Save it all in ~/retention/my-retention.md and add to it each time I send another Reel.
```

This is the longest part, so do it when you have an hour. It reads your own Reels one at a time from your own signed-in Instagram, up to 20 per run, and never posts or changes anything. You end up with one page that shows the second people left and the words you were saying.

## Prompt 4: Pick what to film, and how

> "What of these 10 ideas should I actually film, and how should I film them, and how should I communicate the concept?"

```text
Read two things: my retention analysis (~/claude-retention-teardown/instagram/accounts/, or ~/retention/my-retention.md if I used screenshots) and today's ideas from my creator newspaper (the newest file in ~/.claude/skills/creator-newspaper/ideas/).

Based on all the retention data about which of my posts did well and which did not, which of these 10 ideas should I actually film?

Work like a content team. Have one agent argue for each idea using my own retention numbers, one agent look for the second where my viewers would leave, and then pick the top 4 yourself. If my data is too thin to be sure, say so.

For each of the 4 give me:
- why it fits what already holds my viewers, with the Reel and the numbers that show it
- how to film it: what is on screen in the first second, and what changes on screen where my viewers usually leave
- the full script, word for word, in the way I actually talk (use the transcripts of my own Reels), with the hook first and one call to action at the end

Save the scripts in ~/scripts-to-film/ with today's date. I am going to film them word for word. Two days after I post one, I will ask you to check its retention against what you predicted, and you will use what we learn for the next ones.
```

You get the 4 ideas that fit your own audience best, with scripts word for word.

## Then do this every day

1. Film the scripts **word for word, even if they sound dumb**. If you change the words, Claude can't learn which words worked.
2. Post them. Two days later, run the retention check again.
3. Ask: "What did we learn, and what should I film next?"
4. Every morning: read the paper, run prompt 2, then prompt 4. Prompts 1 and 3 are only for setup.

## What it costs

- **The newspaper:** Apify charges $2.60 per 1,000 Instagram reels on the free plan. Each new reel is read twice. About 20 Instagram creators who post once a day fit inside the free $5 a month (TikTok costs about twice as much). Claude shows you the cost before every run and stops at your limit.
- **The news part:** free.
- **The retention check:** free. Notes on what is on screen are optional and need a Gemini key.
- **Claude Code:** uses your normal Claude plan. Writing the paper every morning uses some of your limit.

## If something goes wrong

**Apify says it can't pay for the run**

You used the free $5 for this month. Track fewer creators, or wait for the new month.

**The paper says "too young" or "not enough history yet"**

That is normal in the first week. A reel is judged when it is 3 days old, against at least 10 other reels from the same creator.

**A creator shows no reels**

Check the spelling of the handle, and that the account is public.

**There are no posts from X in the news**

X has no free feed. Claude looks for X posts with web search, and some days it can't open any. The other news still comes in.

**The retention setup says it needs cmux**

Install cmux, open it, start `claude` inside it, and paste prompt 3 again. It carries on where it stopped.

**I use ChatGPT, not Claude**

Codex, from the makers of ChatGPT, can read the same instructions, but I have only tested this in Claude Code.

The two tools: [claude-creator-newspaper](https://github.com/christianjohnston-ai/claude-creator-newspaper) and [claude-retention-teardown](https://github.com/christianjohnston-ai/claude-retention-teardown).

Made by Christian Johnston (@christianjohnston.ai)

MIT License
