## Research Questions
1. To what extent do developers understand the impact of the commits they review?
   - What code and resources do reviewers look at? 
   - How do developers navigate during review?
2. What assumptions do developers make about the code they are reviewing?
3. To what extent does a lack of understanding impact code review outcomes?
4. What features can help developers better understand code changes during review?

Lucas Version

1. What code and resources do reviewers look at? (What do they look at)
   1. How do developers navigate during review? (When do they look at it)
   2. What information are developers getting? (Why do they look at it)

2. How thorough are developers when doing a review/what information may be missed? (What don't they look at)

3. What features can help developers better understand code changes during review? (What do they want to look at)

- ~~Our hypothesis is that reviewers skim structural (line) changes, and fail to develop a deeper understanding of impact (e.g., on control/data flow)~~
- ~~We want to determine if this affects code review outcomes~~
#### Other thoughts from brainstorm
- Reviews don't look at: Expandable code sections (same file), other files, API docs etc.
- Reviewers skim over small lines, get hung up on long/complex lines (boolean logic, chained method calls, etc.)
- Reviewers will look more at the larger blocks, control/information flow
- If/when reviewers _do_ leave the diff, what is it for?
- Reviewers make assumptions about correctness (i.e., they trust certain aspects of the change)

## Procedure
- Greeting/Introduction
  - Introduce ourselves
  - We’re investigating how developers do code reviews
  - Thanks for taking the time to help us
  - (Very quickly) To set up we will will need to plug in the eye tracker, run its setup software and do the calibration, then install a chrome extension
- Setup steps
  - Tobii software (Hopefully off of flash drive)
  - Calibration
  - Check C++ extension
  - Download chrome extension
  - Double check settings are okay
  - Test output
- Instruction
  - Ask participant to think out loud about what they’re doing when possible
  - Please commit to split or unified diffs, don't switch between
  - Reiterate that they should do whatever they normally would, don’t have to speed up or slow down for us or anything, be honest when narrating
  - Mention mouse cursor for calibration??
  - Mention sitting position?

- During the study, we will observe what reviewers look at:
  - Parts of the file unaffected by structural changes?
  - Other files that are unaffected by structural changes?
  - External sources of info (e.g. API docs, stack overflow)?
  - Also noting what they mention when thinking aloud
- Followup interview to ask reviewers about what what implicit assumptions they made during review, and what context + change impact info they want in code review (see questions below).
- Ideally also ask higher up management about what they would expect/hope reviewers are doing during a review.

## Interview Question Ideas
General Code Review Styles/Patterns:
- What do you do for a code review / how do you perform a code review?
- Does your company or you have a checklist or procedure/structure for code reviews? 
  - What are the items on the checklists? 
  - Did you follow them and if so, which ones did you follow?
  - Alternatively, ask if they have a personal policy
  - This would be an important part of how people do code review that we can't get from gaze data. How to improve code review changes a lot depending on if there are no procedures, procedures that are not followed, or procedures being followed.
- Did you perform any of these reviews differently from a typical review? If so, how?
  - I like having this here as a catch for outliers given the (probably) small sample size. If the subject says “I rarely have to spend so much time doing X” that is useful to know.
- What did you look for during the reviews? *Might need to be more specific.*
  - This would see if our subject line up with the Bird and Bachelli paper, also different intents could change focus (style consistency wouldn’t look at unchanged code, defect finding might)
- How familiar were you with the code you reviewed?
  - This question would mainly be to offer possible explanations of why some people may or may not be looking at certain things, in particular unchanged code. If the subject is very familiar with the file under review, they would likely need less time spent on 
- ~~Do you feel like you have/had (generally vs during this session) enough time to do a review?~~

Code focus:
- What aspects of the code changes did you feel comfortable skipping? Why?
  - Sample aspects:
    - Functional (e.g., bugs introduced to the file, module or system).
    - Non-functional (e.g., understandability, maintainability, security, etc).
  - Potential reasons:
    - Trusted developer
    - Small change
    - Large change
    - Unimportant code
- What aspects of the code changes did you examine more closely? Why?
  - This would help with explaining code viewing behaviours. If they are mainly looking for style consistency, you might expect more linear scanning. If they say they are looking for control flow changes, there might be more jumps
- Why did you seek information outside the unix diff?
  - Lucas prefers phrasing "What leads you to seek information outside of the diff?"
  - Pretty straight forward, for this study we may not capture enough data to make any claims on external resource use, but developers should be aware, at least roughly, of what their habits around this are. I expect the majority will just be API/other documentation.
- Did you consider change impact outside of the unix diff? Why/why not?
  - Lucas comment: This could seem somewhat condescending, also a bit similar to info outside of github below

Collaboration focus:
- (If they read comments) What type of information do you hope to get from reading discussion comments?
  - This one could go a lot of different ways, but it’s something we definitely can’t pull out of the data (at the moment)
- Why did you seek information outside GitHub?
  - For this study we may not capture enough data to make any claims on external resource use, but developers should be aware, at least roughly, of what their habits around this are. I expect the majority will just be API/other documentation.
- Was there information that you felt was missing or hard to find?
  - This question would be particularly helpful for Quinn's tool development (could go under Improvements?)
- Is there anything that stood out to you during a review that you decided not to document? Why?
  - This one may not be too important, but it is part of a single developers review process, and this information is entirely in their head.

Improvements:
- Are there any non-collaborative features that could help you better review the code?
  - Code navigation?
- Are there any collaborative features that could help you better review the code?
- Is there any additional information that could help you better review the code?
  - Change impact analysis? How would you use it?
  - Static analysis results? How would you use it?
  - Test results? How would you use it?

## Analysis
Observations from in person (hard to get from data):
- Are they following variables/methods? e.g. copying variable name and searching?
- Is the content of any comments influencing their browsing habits?
- Directly notice if/when reviewers do leave the diff, what was it for?
- Were any non-chrome programs used?

Diff scale:
- More/less on additions/deletions/unchanged?
- Longer lines or shorter lines?
- Do the expandable sections get expanded?
- More or less indented?
- Earlier or later in the diff?
- Is time spent on a block proportional to the lines changed, equal time per block, etc?

Commit/all file changed scale:
- Are all the diffs looked at?
- Is time spent proportional to diff/change size? Does it go down as you get lower down the page?
- Do reviewers revisit diffs they previously looked at?

Full scale: 
- Did the reviewer go to the full files of any of the diffs? Any other full files?
- If any external websites were visited, which ones?
- Most frequent page changes (should spot any back and forth activity)/pages involved in changes