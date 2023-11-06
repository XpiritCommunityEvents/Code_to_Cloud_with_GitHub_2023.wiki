## Objective

In this lab you are going to use the theory of Fearless refactoring in combination with the power of GitHub Copilot to fix some bugs and apply some refactoring to the existing codebase.

## Steps

### Step 1: :beetle: Apply a Bugfix
You are asked to fix a bug in the GloboTicket application. The special offer discount percentage is wrong and it needs to be fixed.

#### :safety_vest: Guard Rail
First, set up a feature branch for this bugfix named `feature/fix-discount`. There are several ways to do this:

- In your IDE: under the `Source Control` tab, open the `Branches` section and create a new branch using the `+` button 
- or in a terminal in your repository's directory:

```pwsh
git checkout -b feature/fix-discount
``` 

1. In your IDE, navigate to the `EventRepository`.
2. Open the GitHub CoPilot Chat window.
3. Ask CoPilot which method applies a discount and review the answer.
4. Now, ask CoPilot how it would fix the discount percentage to be 25%.
5. Apply the bugfix suggested by CoPilot.

### Step 2: :test_tube: Check if this code is testable
After you apply a bugfix, you need to verify this.

1. Ask CoPilot how to refactor the method so you can check that the correct discount is applied.
2. Review the answer, play around with it, asking more questions until you are happy with the result.
3. Apply the suggested changes to your code, including the unit test code it suggests (you can put the unit test in the `unittests` project).
4. Commit the changes to your feature branch and push it to GitHub.

### Step 3: :question: Additional refactoring questions

- Should this be one commit?
- Which GitMoji or _conventional commit notation_ would you use in the comment?

1. Create a PR from your feature branch to `main` and review it.
2. Validate that the CI pipeline succeeds.
3. Complete the PR.
