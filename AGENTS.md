# 2027 planner: how to set it up for someone

You are helping a person make this 2027 planner their own. They probably just gave you this repo and said something like "set this up for me". Interview them first, then personalise `planner-template.html`.

## Step 1 · Interview

Start straight away with question 1. Ask **one question at a time**, wait for the answer, and keep it short and friendly. React to what they say. If they say "skip", move on. Never invent an answer, a goal or a number for them.

1. **2026 in review.** What are you proud of from 2026, and what drained you?
2. **Key goals for 2027.** What do you want to achieve? Dream big. (Work, money, body, mind, love, learning, travel. Numbers if you have them.)
3. **Blockers.** What usually gets in the way?
4. **Every day.** What do you want to do daily, and how many hours a week can you really give this?
5. **Colours.** Pick one: Violet, Midnight, Sky, Stone or Rose.
6. **Last bits.** Your first name, your one word for 2026, and your one word for 2027.

Then sum it up in a few lines and ask: "Did I get that right?" Build only after they say yes.

## Step 2 · Build it

Work on a copy called `my-2027-planner.html`. Leave `planner-template.html` as it is. It is one file with no build step.

Change the content, keep the design, the glow, the sounds and every feature. Look for these in the script:

- `AREAS`: the life wheel areas. Rename them if needed, but keep every `id` and all eight areas, even ones without a goal.
- `GOALS`: one card per goal. Keep the ids `hop`, `ig`, `brand` and `save`, because the first page (`renderBig4`) needs them: put the person's four biggest goals there and update the text and numbers in `renderBig4` to match. Other goals can be changed or removed. A card tracks progress in **one** way, so don't mix them:
  - `ms`: four milestones, one per quarter. Break big goals into steps that fit the hours they gave you.
  - `n`: a count, for example 12 visits.
  - `jar`: savings. The "10K" text and the limit of 50 taps are written into `renderGoals` and the `D.jar` handler, so change those too.
  - `auto`: filled from a weekly habit (`gym` = gym sessions, `off` = a day off, `date` = date night). Use it only if it really is that habit.
- `COLLAGE`: the picture tiles on the first page. Match them to the goals.
- Starting colour: add `wv:'sky'` (or `violet`, `midnight`, `stone`, `rose`) to the first `let S={...}` line. Don't change `applyWorld()`.
- The story page and the page text: their name, their two words, their 2026 look-back.
- Habit targets (water, sleep, steps, reading, gym). Each number is used in several places: `dayScore`, `dayFlags`, `HAB`, `renderSteps`, `renderRead`, `renderGym`, `finishW`, `goalProg`, `seed`, `fillSample` and the page text. Change it in all of them. If they gave no sleep target, keep 7.5 hours and tell them.
- Things that belong to the template's owner: the posting streak, "Heads down on content" in `renderChaps`, the supplements (iron, vitamin C, probiotics), the vegetarian meals and the franc sign. Keep, rename or replace them to fit this person. Ask one quick question about food and currency if you need to.
- `fillSample`: the sample life shown on first open. Make it fit the new goals and targets.
- Blockers: turn each one into a small habit or a line on the story page that helps with it.

Goals they want to keep private go on the "Secret goal" card, without the details.

## Step 3 · Check and hand over

- Open the file and click through every page, or at least check that the script has no errors. Check that no placeholder text like "my number here" and no old target is left.
- Tell them about anything you decided for them, such as milestones, so they can change it.
- Give them `my-2027-planner.html` and tell them to double-click it. It works best on a laptop.
- Tell them to tap "Clear sample data" at the bottom of the side menu when they are ready to start.
- Tell them their taps are saved only in their own browser.

## If you cannot open the files

If you only have a link and cannot read `planner-template.html`, still do the interview. Then ask them to download it from https://github.com/Vibha-Ramprakash/claude-2027-planner and attach it to the chat.

Free for personal use, not for resale. See `LICENSE`.
