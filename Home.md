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

## Interview Questions
- TODO
