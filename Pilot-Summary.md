## What happened during the reviews

Reviewers looked at the pull request comments and the structural diff from the
files that were modified. There was lots of scrolling because linediff did a
poor job matching related lines. Ctrl-f was used to find function definitions
and usages in order to understand a refactoring and check its correctness.

## Interesting findings

### Gathering context and preparing the review

At the start of a review, the reviewer needs to get a lot of context about why the change happened. If the reviewer is familiar with the code and the project, this can happen quickly simply by reading the title of the pull request. Otherwise, the reviewer needs to figure out how the change fits into the high level strategy for the project, the feature being developed and the goal of the pull request.

### Reviewing the code

After creating a mental model of why the change was done, the reviewer scans the diff to see how the change was implemented. The linediff can make finding semantic changes difficult because it shows a lot of non-semantic
changes and obscure smaller, relevant changes. Reviewers slowly build a mental model of what the code does and how the change affected its behaviour. Based on the mental model, the reviewer navigates the code to
confirm the behaviour and change was as expected.

### What is being looked for

The reviewer focuses on high level design decisions, which include (1) checking the behaviour is in line with high level goals (ie. adheres to project strategy and scope), (2) checking that the solution is understandable and maintainable (e.g., syntax rules, best practices, naming conventions, code re-use).

### What is not looked for

The reviewer mostly ignores behaviour. They rely on unit test results to verify behaviour. If needed they may check out the project in their IDE to do exploratory testing or try alternate solutions. Static analysis results are not thought to be very useful in the code review.

### Assumptions

The reviewer changes their approach depending on who made the change. If it was a more novice developer, the reviewer looks more closely at the code in order to mentor them. The reviewer searches more deeply for  understandability/maintainability problems and other efficiency gains.

## Proposed improvements

### A better structural change summary 

A diff that summarizes the change better than linediff would be useful. The linediff can mark large sections of code and it is unclear what has actually changed, especially if the changes are small. For example, it would be nice if refactorings would be grouped together.

### Mapping the change to the business strategy that motivated the change

A tool that can relate the change to the high level strategy or storyline would help the reviewer understand why the change is taking place and allow them to make better design decisions.

### Change impact

When a change is made to critical code, change impact information would be useful to understand how other files might be affected (side effects).