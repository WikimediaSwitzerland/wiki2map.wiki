Welcome to Wiki2Map wiki!

This wiki holds documentation for developers. 

For generic info, see [Project description](Project-description)

## Development guidelines

### think before you code

for each feature you intend to implement, before coding first create an issue and describe the problem. Often this process helps finding further problems. Remember to tag the issue, main tags we use are 

    - `enhancement`: new functionality
    - `bug`: fixes a problem
    - `maintenance`: improvements that don't affect functionality, like testing, documentation, performance

- when you do commit, reference the issue you're dealing with a hash followed by the issue , like `improved parser for #1`
- if possible, create a branch for each issue you're dealing with. After the issue is implemented, merge the branch into master with a commit like `Closes #1`. Once pushed, it will automatically close the issue.

Format the branch name like `en12-implement-tooltips`, that is, prepend each branch name with a label for its category, followed by the issue number you're dealing with. Separate words with hyphens.
    Possible labels:
    - `en` if it is an enhancement
    - `ma` if it is maintenance
    - `bug` if it fixes a bug

### document code

- if you adopt some development practice (i.e. you write scripts for building the project), please write in this wiki how to use it
- when some feature is yet to be implemented in the code, please raise an explicit error with `TODO` written inside and that references the issue, like 

```javascript
throw "TODO IMPLEMENT ME (ISSUE #3)";
```
which has the merit to stop the execution, and is easily searchable in the code thanks to the TODO

DO _NOT_ write stuff like 

```javascript
console.out("I should do something")
```
It is hard to debug and difficult to find with search in the code.

## Technology to use 

TODO decide