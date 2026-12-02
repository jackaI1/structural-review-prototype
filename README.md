# Structural Review Prototype

I built this prototype during my engineering co-op. It reads a house's framing
drawings, builds a structural model from them and checks every member under load,
with an engineer approving each step.

https://github.com/user-attachments/assets/348eca62-70fb-4e97-a164-1fd147c58ca4

*The video uses a fictional house and simplified values. No real drawings appear,
and it is not engineering output.*

## Why there's no code

The source code, design methods and project drawings belong to the firm and are
confidential. This repository only shows the project: the video above and the
explanation below. I'm happy to walk through the architecture and design decisions
in an interview, within those limits.

## What it does

The beams and other supporting parts of a house appear on several drawing sheets,
one floor at a time. To check them, an engineer has to connect those sheets, follow
how the weight passes down through the floors, and check each part against the load
it carries. The prototype brings those steps into one workflow.

## How it works

1. Read the line work from the drawing PDFs.
2. Pick out the lines that show structural members.
3. Stack the floors into one three-dimensional structural model.
4. Show that interpretation to an engineer, who reviews and approves it.
5. Carry gravity loads down through the structure.
6. Check each member against its load and show the results, including suggested
   member changes, for review.

Reading a drawing doesn't prove the load path is right, so nothing is calculated
until an engineer accepts the model. The engineer stays responsible for the design.

## Results

In testing, a residential gravity review went from four hours to ten minutes, with
an engineer verifying the workflow. That is a reported measurement, not a public
benchmark, and the video can't reproduce it.

## Running it and tests

There is nothing to install or run here, and no test suite, because the code isn't
published. The video is the demonstration.

## Licence

No code or software licence is published here, and this page grants no rights to the
firm's confidential material. My projects with public code are on my
[GitHub profile](https://github.com/jackaI1).
