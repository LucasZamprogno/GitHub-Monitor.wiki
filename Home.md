## Research Questions
- Our hypothesis is that reviewers skim structural (line) changes, and fail to develop a deeper understanding of impact (e.g., on control/data flow)
- We want to determine if this affects code review outcomes
#### Other thoughts from brainstorm
- Reviews don't look at: Expandable code sections (same file), other files, API docs etc.
- Reviewers skim over small lines, get hung up on long/complex lines (boolean logic, chained method calls, etc.)
- Reviewers will look more at the larger blocks, control/information flow
- If/when reviewers _do_ leave the diff, what is it for?

## Procedure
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

Code focus:
- When looking at code that changed, are there certain changes that (catch your attention/you look for/you feel comfortable skipping)?
- What leads you to look at code that didn't change?

Information:
- (If they read comments) What kind of information do you hope to get from reading comments?
- How often do you use resources outside of GitHub, what typically causes you to seek out those resources?

