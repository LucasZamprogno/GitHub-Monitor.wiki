## Research Questions
- Our hypothesis is that reviewers skim structural (line) changes, and fail to develop a deeper understanding of impact (e.g., on control/data flow)
- We want to determine if this affects code review outcomes
#### Other thoughts from brainstorm
- Reviews don't look at: Expandable code sections (same file), other files, API docs etc.
- Reviewers skim over small lines, get hung up on long/complex lines (boolean logic, chained method calls, etc.)
- Reviewers will look more at the larger blocks, control/information flow
- If/when reviewers _do_ leave the diff, what is it for?
- Reviewers make assumptions about correctness (i.e., they trust certain aspects of the change)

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
- Does your company have a procedure or checklist for code review? Did you follow it?
- Did you perform any of these reviews differently from a typical review? If so, how?
- What did you look for during the reviews? *Might need to be more specific.*
- How familiar were you with the code you reviewed?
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
- Why did you seek information outside the unix diff?
- Did you consider change impact outside of the unix diff? Why not?

Collaboration focus:
- (If they read comments) What type of information do you hope to get from reading discussion comments?
- Why did you seek information outside GitHub?
- Was there information that you felt was missing or hard to find?
- Is there anything that stood out to you during a review that you decided not to document? Why?

Improvements:
- Are there any non-collaborative features that could help you better review the code?
  - Code navigation?
- Are there any collaborative features that could help you better review the code?
- Is there any additional information that could help you better review the code?
  - Change impact analysis?
  - Static analysis results?
  - Test results?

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