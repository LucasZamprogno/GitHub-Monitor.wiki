## Research Questions
- Our hypothesis is that reviewers skim structural (line) changes, and fail to develop a deeper understanding of impact (e.g., on control/data flow)
- We want to determine if this affects code review outcomes
#### Other thoughts from brainstorm
- Reviews don't look at: Expandable code sections (same file), other files, API docs etc.
- Reviewers skim over small lines, get hung up on long/complex lines (boolean logic, chained method calls, etc.)
- Reviewers will look more at the larger blocks, control/information flow
- If/when reviewers _do_ leave the diff, what is it for?

## Procedure
- At the start of the session, reiterate that they don't need to go faster or slower or anything, just be honest
- During pilot study, we will observe what reviewers look at:
    - Parts of the file unaffected by structural changes?
    - Other files that are unaffected by structural changes?
    - External sources of info (e.g., API docs, stack overflow)?
- Followup interview to ask reviewers about what what implicit assumptions they made during review, and what context + change impact info they want in code review.
- Ideally also ask higher up management about what they would expect/hope reviewers are doing during a review.

## Interview Question Ideas
General:
- What are the main things you were looking for when doing a review?
- Were any of these reviews different from a typical review for you? If so, how?
- (If not obvious) Is there a standard approach you take to reviews? How closely did you follow it?
- Do you feel like you have/had (generally vs during this session) enough time to do a review?
- How familiar where you with the code you were reviewing?

Code focus:
- When looking at code that changed, are there certain changes that (catch your attention/you look for/you feel comfortable skipping)?
- What leads you to look at code that didn't change?

Information:
- (If they read comments) What type of information do you hope to get from reading comments?
- How often do you use resources outside of GitHub, what typically causes you to seek out those resources?
- What (type of) information do you feel is missing, hard to find, or hard to understand?
- Is there anything that stood out to you during a review that you decided not to document? If so, what was it and why did you choose not to mention it?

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