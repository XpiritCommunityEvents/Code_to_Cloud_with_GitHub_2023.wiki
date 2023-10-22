### Objective

In this lab, you are going to fix a bug and implement a feature in the GloboTickets application. You will be setting up guard rails and use GitHub CoPilot Chat as your assistant in so you can make these changes with confidence.

## Lab 4a - Guard rail: branch protection

1. On your repository's home page, click `Settings`, and go to the `Branches` section under `Code and Automation`. You will see that you have no branch protection rules setup yet.

<img width="1115" alt="image" src="https://github.com/XpiritCommunityEvents/Code_to_Cloud_with_GitHub_2023/assets/641868/dba70d3d-da76-41c8-a96e-f3f5a6df82ff">

2. Click the `Add branch protection rule` button
3. Review the fine grained options you have on the `Branch protection rule` screen

For this lab, we will protect the `main` branch by requiring pull requests for making changes, and requiring that status checks are successful before we can merge a PR

<img width="1115" alt="image" src="https://github.com/XpiritCommunityEvents/Code_to_Cloud_with_GitHub_2023/assets/641868/c3fabf1a-ba93-4d8e-8691-c50ce0e26581">

4. Enter `main` under `Branch name pattern`
5. Check the `Require a pull request before merging` setting
6. Under `Require a pull request before merging`, check the `Require approvals` setting
7. Check the `Require status checks to pass before merging` setting
8. Under `Require status checks to pass before merging`, check the `Require branches to be up to date before merging` setting
9. Enter `build` in the search bar, and select the match that pops up; This will add a required build step to the branch protection rule
10. Scroll down to the bottom of the screen and press the green `Create` button

Now we can safely work with our code without being afraid of pushing unwanted changes to the `main` branch.

## Lab 4b - Fixing a Bug

You are asked to fix a bug in the GloboTickets application. The special offer discount percentage is wrong and it needs to be fixed.

### Steps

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

## Lab 4c - Refactoring Code for a New Feature

### Objective

The GloboTicket product owner asks your team to develop a back-office application for managing the list of artists. Your architect has already scaffolded an API Controller for CRUD (Create, Read, Update, Delete) operations on the `Artist` entity: the `ArtistController`.

### Steps

**Guard Rail**: First, set up a feature branch for this bugfix named `feature/artist-management-api` (see steps above).

1. Find this code in `EventRepository`.
2. Identify which interface defines these methods.

**Requirements**:

You need to add methods for getting a single `Artist` by ID and for deleting an `Artist` by ID.

❓ **Questions**:

- Does it make sense to add them to `IEventRepository`?
- Why (not)?

> Does it make sense to keep methods for managing artists for a back-office application in the same interface as those for reading events for the webshop? Think about the _Single Responsibility_ and _Interface Segregation_ principles in SOLID.

3. Introduce a new interface `IManageArtists`.
4. Redesign the `IManageArtists` and `IEventRepository` interfaces so that you can implement the use case for managing artist data whilst tidying up the existing code.

❓ **Questions**:

- Can the implementation still be in `EventRepository`? Why? Why not?

6. According to your design senses, implement the new methods in a suitable class (you can suffice with a default `throw new NotImplementedException()` implementation.
7. Wire up the new interface and its implementing class in the `Program.cs` of the `catalog` service.
8. Consume the interface from the `ArtistController`.

❓ **Questions**:

- How has the code improved with your refactoring as part of introducing this new feature?
- Should this be one commit?
- How would you split up the work into separate commits?
- Which [GitMoji](https://gitmoji.dev/) or [_conventional commit notation_](https://www.conventionalcommits.org/en/v1.0.0/) would you use in the comment?

9. Create a PR from your feature branch to `main` and review it.
10. Validate that the CI pipeline succeeds.
11. Complete the PR.
