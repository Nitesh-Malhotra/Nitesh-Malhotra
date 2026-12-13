# IOQM result template and result engine

Status: in use at Narayana Prodigy for NSAT, IOQM and the olympiads.

## Problem

Students who sat IOQM mock tests got a result that said little more than marks, percentage and scholarship. That tells a student where they stand, not what to do next.

## What I built

An offline Python result engine that I conceived and vibe-coded with Claude, plus a new result template.

Each student's report now shows:

- total marks, percentage, percentile and rank
- subject-wise performance (for IOQM, maths areas such as algebra, geometry and combinatorics), with marks, percentage, percentile and each subject's share of the total
- the topper's score in each subject, for comparison
- topic-wise accuracy and difficulty analysis
- clear improvement areas for that student
- scholarship eligibility

The same engine was then used for NSAT and other olympiads, so students across exams get the same depth of analysis.

## How it works

1. Takes the answer key and each student's responses.
2. Maps every question to its subject, topic and difficulty.
3. Scores each student and computes percentiles and ranks across the cohort.
4. Generates one report per student from the template.

It runs offline, without depending on an online service.

## My role

I conceived the tool, defined the report and the analysis logic, and built it with Claude. The code isn't public because it runs on real student data.
