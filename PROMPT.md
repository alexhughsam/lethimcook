# lethimcook — weekly meal ideas for me and Nancy

## The goal

Every week, my partner Nancy and I struggle to decide what to cook. Build us an app that ends that: each week it hands us meal ideas so right for us that picking dinner stops being a chore. You're starting from nothing in this repo (`lethimcook`).

What makes a recommendation good for us, in order of importance:

1. **It matches our tastes.** This is the heart of the whole thing. Everything else exists in service of it.
2. **It knows what we ate in recent weeks** — so nothing feels like a rerun, and so the app keeps learning what we actually liked, not just what it suggested.
3. **It draws inspiration from the channels and creators we already follow** for cooking ideas.

Two more things are on the horizon — design so they can arrive later without upheaval, but taste comes first: restaurants we've enjoyed as another taste signal, and a "we only have these groceries, what can you make" mode.

Form factor: a web app we can put on our phones (installable, feels at home there). It's for exactly two people on a weekly rhythm — no accounts-for-the-world complexity, no features our life doesn't need.

Be clear about where the difficulty lives: the recommendation quality **is** the product. A beautiful app with mediocre suggestions is a failure. A plain app whose suggestions make us say "yes, that one, tonight" is a success.

## House rules

These hold no matter how you get there:

- **Taste is reasoned about, never hard-coded.** No if-else rules like "they liked pasta, suggest more pasta." Describe our profile and history to a model and let it reason about what we'd love next. When you're tempted to bolt on a special case, improve the description of the behavior instead.
- **Never fabricate.** No invented history, no fake ratings, no placeholder recommendations dressed up as real ones. If the app doesn't know something about us yet, it behaves like it doesn't know.
- **Solve the cold start.** On day one the app knows nothing about us. How you solve that is your call — but the very first week's suggestions already have to feel like ours, not like a food blog's front page.
- **Our data stays ours.** It's a two-person app; don't ship our tastes and history to anywhere they don't strictly need to go.

## The bar for "done"

Not "high quality" — these, checked against the real running app:

- Installed on a phone, a full weekly cycle works end to end: get ideas → pick one → cook it → tell the app how it went → next week's ideas are visibly smarter for it.
- The recommender wins a blind test you design: seed realistic taste profiles and several weeks of history, then have a judge who sees only the profile and history compare your app's weekly suggestions against strong generic baselines — popular recipes, random picks from the same channels. Yours must win clearly and repeatedly, including on repetition fatigue: nothing that feels like a recent rerun unless it's a declared favorite.
- If you're unsure how to measure "feels like ours," inventing the measuring stick is the first piece of work — show it in the progress doc before you lean on it.
- **You never grade your own work.** Every check above is run by a separate fresh-context sub-agent pointed at the actual running app, whose one job is to prove it does *not* pass.

## How to run

Work in a loop: build, let the fresh grader attack it, take the biggest gap it found, close it, go again. You don't get to decide you're finished — stop only when the graders genuinely can't find anything left, or when I say stop. Keep a progress doc updated as you work so I can glance at it from my phone and leave comments.

Make your own calls on stack, architecture, and design — you're better at those decisions than I am, and every choice I dictated here would just be my worse judgment overriding yours. API keys live in `.env`; if something you need costs money, you have a modest budget — use it without asking.

Come back to me only for what only Nancy and I can answer. One of those is real from the start: the app needs a seed of our actual tastes and the list of channels we follow. So before you write code, ask me everything of that kind in one batch — then run without stopping.
