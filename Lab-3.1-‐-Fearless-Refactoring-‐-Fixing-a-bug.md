## Objective

You are asked to fix a bug in the GloboTicket application. The special offer discount percentage is wrong and it needs to be fixed.

## Steps

**Guard Rail**: First, set up a feature branch for this bugfix named `feature/fix-discount`. There are several ways to do this:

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

**Testing**: Check if this code is testable. To verify this bugfix:

6. Ask CoPilot how to refactor the method so you can check that the correct discount is applied.
7. Review the answer, play around with it, asking more questions until you are happy with the result.
8. Apply the suggested changes to your code, including the unit test code it suggests (you can put the unit test in the `unittests` project).

9. Commit the changes to your feature branch and push it to GitHub.

❓ **Questions**:

- Should this be one commit?
- Which GitMoji or _conventional commit notation_ would you use in the comment?

10. Create a PR from your feature branch to `main` and review it.
11. Validate that the CI pipeline succeeds.
12. Complete the PR.
