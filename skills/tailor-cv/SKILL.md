---
name: tailor-cv
description: Assess and tailor a CV or resume to a specific job posting with the MaxCV tools (score_cv, tailor_cv). Use when the user wants to know how well their CV matches a job offer, which requirement phrases from the posting their CV covers or misses, or wants a version of their CV rewritten for that job, optionally with role-fit notes, interview preparation and a cover letter. Needs the CV text and the job posting text.
---

# MaxCV: assess and tailor a CV to a job posting

MaxCV compares a CV with one job posting. It measures how many of the
posting's requirement and duty phrases the CV already covers, and it can
rewrite the CV in the posting's own wording while keeping to the experience the
CV actually describes. The tools come from the `maxcv` MCP server that this
plugin configures at `https://maxcv.ai/mcp`. No account or sign-in is needed.

## What the user needs to supply

Both tools take two plain-text fields:

- `cvText`: the CV or resume. At least 80 characters.
- `jobDescription`: the job posting. At least 80 characters.

Each field can hold up to 20,000 characters, and the two together must fit in
20,000 UTF-8 bytes once encoded as JSON. When the user gives a file, read its
text first. When the user gives a job link, fetch the page and pass the posting
text, without the site's navigation and footer.

Contact details (name, email, phone, address) and sensitive identifiers are not
needed for the assessment, so they can be left out of `cvText`. MaxCV also masks
contact details before its AI models see the CV.

## Pick the tool

| The user wants | Tool |
| --- | --- |
| A match score, or the list of covered and missing phrases, without changing the CV | `score_cv` |
| A rewritten CV for this job, before/after scores, role-fit notes, interview preparation or a cover letter | `tailor_cv` |

`score_cv` is fast (seconds) and has the larger allowance. `tailor_cv` takes
longer (often 20–60 seconds, sometimes up to two minutes) and is limited to 2 calls per day per network.
When the user only asks "how well does my CV fit?", `score_cv` answers it.
Before spending a `tailor_cv` call, make sure you have the final CV text and
the right posting.

## Typical flows

**Check the fit, then decide.** Run `score_cv`. Report the score and what
is missing: the missing phrases (`offer-phrase-coverage-v1`) or the unmet
requirements (`jev-probability-v1`). Then ask which gaps reflect experience the user really has
but did not write down, and which are genuine gaps. Only the first kind belongs
in the CV.

**Tailor for one application.** Run `tailor_cv`. Show the tailored CV, the
before and after scores, and the role-fit notes. Point out what changed, so the
user can check each change against their real experience. Offer the interview
preparation and cover letter when they are present.

**Several offers.** Run `score_cv` once per posting and compare the results,
then tailor only for the offer the user picks.

## Reading the results

- `score_cv` returns `matchScore`, an `assessment` and `method`. With
  `offer-phrase-coverage-v1` the assessment has phrase counts and the matched
  and missing phrase lists; `phraseCount` is the denominator.
- With `jev-probability-v1` the assessment lists requirements with
  probabilities (`matchedCount`, `requirements`); there are no phrase lists.
- Phrase matching is literal: "Built APIs" does not match the offer phrase
  "Build APIs". A missing phrase can mean the CV says the same thing in other
  words.
- `tailor_cv` returns `originalScore`, `tailoredMatchScore`, `tailoredCV`,
  `jobAnalysis`, `roleFit`, `interviewPrep` and, when available,
  `coverLetter`.
- A score describes how these two documents match. It is not an
  employer's ATS score and not a probability of being hired; present it that
  way.

## When a call does not return a CV

- **Role mismatch.** `tailor_cv` returns a `roleMismatch` payload when the CV
  and the posting are too far apart to tailor honestly. Explain the reasons it
  gives; the user may want a different posting or a different CV.
- **`FABRICATION_DETECTED`.** MaxCV withheld the tailored CV because it might
  add claims or drop facts from the original. Tell the user; do not write a
  substitute CV that adds experience.
- **Input limits.** `CV_TOO_LONG`, `JOB_DESCRIPTION_TOO_LONG` and
  `INPUT_TOO_LONG` mean the text needs shortening, for example by removing old
  roles or the posting's company boilerplate.
- **Temporary errors.** `ENGINE_TIMEOUT` and `AI_PROVIDER_UNAVAILABLE` are
  marked retryable; one retry after a minute is reasonable.
- **Rate limits.** Free use allows 10 assessments per hour and 2 tailorings per
  day per network, and shared global limits apply. When a limit is reached,
  say when it resets and mention that more tailorings and PDF export are
  available at https://maxcv.ai.

## Keep the CV truthful

- Never add skills, employers, dates, numbers or qualifications that are not in
  the user's CV, even when the posting asks for them. Present those as gaps.
- AI can make mistakes. Ask the user to read every change before sending the
  CV anywhere.
- These tools work on text only. They do not save documents to a MaxCV
  account, export PDFs or submit applications. PDF and Word export and saved
  history are available in the web app at https://maxcv.ai.
