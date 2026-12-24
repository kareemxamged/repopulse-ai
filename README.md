# RepoPulse AI

RepoPulse AI is my own product. When a developer pushes code to GitHub, it reads the change and writes a review that a manager can follow. More about it on [my site](https://kareemamgad.com/work/repopulse-ai).

## Who it is for

People who pay for code and cannot read it. They ask "is it going well?" and get a list of commits. RepoPulse answers in plain words, and it hides keys and tokens before the code reaches any AI company.

## From a push to a review

1. GitHub sends a message for each push. Its signature is checked first, on the raw text, before anything is read.
2. The same message can arrive twice. The second one is ignored.
3. Lock files, minified files and vendor folders are dropped. They cost money to read and say nothing.
4. Payment keys, GitHub tokens and private keys are replaced with a marker.
5. Only then does the model see the change.

## What I used, and why

**Python and FastAPI.** Most of the work is reading and cleaning text, and Python is good at that. FastAPI receives the messages from GitHub.

**PostgreSQL on Supabase, with Row Level Security.** Several customers share one database. The rules that keep them apart are switched on and forced on all 7 tables, so they do not depend on one query being written well.

**Tests that attack it.** One customer asks for another's repositories, opens another's reports, or tries to raise their own role. Each attempt has to fail. There are 81 automated tests, and all of them passed on 24 December 2026.

## What is not here

The code is private while I am still building the product. [`structure/review-steps.md`](structure/review-steps.md) shows the order of the steps. If you are hiring and want to see the tests run, ask me and I will share my screen.

Kareem Amged, [kareemamgad.com](https://kareemamgad.com), kareem@kareemamgad.com
