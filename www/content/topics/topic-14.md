---
date: 2026-12-02
classdates: '2026-12-02'
draft: false
title: 'Final Hackathon'
concept: "The course as one toolkit: ten challenges that each need a different part of it — files and hashing, pandas, plotting, simulation, search, graphs, and a first model — on data that is different for every student."
practice: "In-class hackathon on ARC: solve the challenges in a Jupyter notebook, check each answer with unlock(), send it with ifi8410-test, and watch your alias move up the leader board."
weight: 140
numsession: 14
---
The last session is a hackathon. Ten challenges, each built on something from this course: reading files and hashing, cleaning and joining tables, plotting, simulation with a confidence interval, fast lookup, shortest paths, and a model that has to beat a baseline. Every student gets their own data, so every student has their own answers. AI assistants are allowed, but they can't solve a challenge for you without your data: you still have to run the code, look at the results, and notice when something is off. Each challenge you solve is checked off on the class leader board within about a minute.
<!--more-->

{{<figure src="imgs/middle-earth-hackathon-800.png" alt="Figure: Machine Learning" >}}

## How the game works

The challenges form a gate and three tracks:

```text
                    ┌──▶  2 ──▶ 3 ──▶ 4     Track A: tables
   1  (the gate) ───┼──▶  5 ──▶ 6 ──▶ 7     Track B: pictures and chance
                    └──▶  8 ──▶ 9 ──▶ 10    Track C: algorithms and models
```

- **Challenge 1 is the gate.** Solving it opens the first challenge of all three tracks.
- **Inside a track, each answer opens the next challenge.** You can't see challenge 3 until you have solved challenge 2.
- **The tracks are independent.** Stuck on one? Work on another and come back.
- **The challenges are on the server, not in your project,** under `/data/public/hackathon/`. Each has a `README.txt` that says exactly what to find and how to write the answer. Only challenge 1's folder is known at the start: `/data/public/hackathon/c01/`. Every other folder is printed for you when you solve the step before it.

For every challenge:

1. **Read** its `README.txt`.
2. **Solve** it in your notebook.
3. **Check** your answer with `unlock(step, answer)`. A right answer prints the next folder; a wrong one tells you so.
4. **Save** it with `save_answer("cNN", answer)`.
5. **Send** it from a terminal with `ifi8410-test -m "c01"`.

`unlock` only tells you that an answer is right. It counts on the leader board once you send it with `ifi8410-test`.

## Rules

- **Work on your own.** Your data and answers are yours alone, so a classmate's answer won't work for you. Talking about *how* to approach a challenge is fine.
- **AI tools are allowed.** Run the code yourself, on your own data, and check that the result makes sense.
- **Use the course environment.** Everything you need is already installed in `conda-python3.12` on ARC. Don't install packages.
- **Send early, send often.** Run `ifi8410-test` after every challenge you solve. Only what you have sent counts.
- **Some challenges need a file as well as an answer:** a plot for challenge 5, `lookup.py` for challenge 8, and a predictions file for challenge 10. The challenge's README says which.
- **The pipeline checks the format, not the answer.** A green pipeline means your answers are well-formed. Whether they are right is decided by the leader board.
- **Stuck?** Ask. The instructor and TAs have clues for every challenge.

## Getting started

In a terminal on ARC:

```bash
ifi8410-status --auto
ifi8410-update
cd Assignments/Hackathon
mkdir -p submission/notebooks
cp starter/hackathon_start.ipynb submission/notebooks/
```

Open `submission/notebooks/hackathon_start.ipynb` in Jupyter and start with challenge 1. The full instructions are in your project at `Assignments/Hackathon/instructions/hackathon_instructions.md`.

## The leader board

Follow the race at [https://apps.insight.gsu.edu/pmolnar-projects/leader-board/board](https://apps.insight.gsu.edu/pmolnar-projects/leader-board/board). The board doesn't show names. Every student appears under an alias, such as "Polar Coyote". **Your alias is in the iCollege grade sheet.** Look it up before class so you can find yourself on the board.

A challenge is checked off on the board about a minute after you send a right answer with `ifi8410-test`. If it doesn't appear after a few minutes, check that your pipeline on GitLab is green, then ask.
