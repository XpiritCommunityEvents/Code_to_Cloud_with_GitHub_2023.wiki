## Lab 4a - Fixing a Bug

### Objective

You need to fix a bug in the GloboTickets application, using GitHub CoPilot Chat as your assistant.

### Steps

**Guard Rail**: First, set up a feature branch for this bugfix named `feature/fix-discount`.

1. Navigate to the `EventRepository`.
2. Open the GitHub CoPilot Chat window.
3. Ask CoPilot which method applies a discount and review the answer.
4. Now, ask CoPilot how it would fix the discount percentage to be 25%.
5. Apply the bugfix suggested by CoPilot.

**Testing**: Check if this code is testable. To verify this bugfix:

6. Ask CoPilot how to refactor the method so you can check that the correct discount is applied.
7. Review the answer, play around with it, asking more questions until you are happy with the result.
8. Apply the suggested changes to your code, including the unit test code it suggests (you can put the unit test in the `unittests` project).

9. Commit the changes to your feature branch.

❓ **Questions**:

- Should this be one commit?
- Which GitMoji or _conventional commit notation_ would you use in the comment?

10. Create a PR from your feature branch to `main` and review it.
11. Validate that the CI pipeline succeeds.
12. Complete the PR.

## Lab 4b - Refactoring Code for a New Feature

### Objective

The GloboTicket product owner asks your team to develop a back-office application for managing the list of artists. Your architect has already scaffolded an API Controller for CRUD (Create, Read, Update, Delete) operations on the `Artist` entity: the `ArtistController`.

### Steps

**Guard Rail**: First, set up a feature branch for this bugfix named `feature/artist-management-api`.

1. Find this code in `EventRepository`.
2. Identify which interface defines these methods.

**Requirements**:

You need to add methods for getting a single `Artist` by ID and for deleting an `Artist` by ID.

❓ **Questions**:

- Does it make sense to add them to `IEventRepository`? Why (not)? Does it make sense to keep methods for managing artists for a back-office application in the same interface as those for reading events for the webshop? Think about the _Single Responsibility_ and _Interface Segregation_ principles in SOLID.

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
