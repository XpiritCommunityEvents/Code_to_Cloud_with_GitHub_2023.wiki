## Lab 4a - Fixing a bug

You need to fix a bug in the GloboTickets application, using GitHub CoPilot Chat as your assistant.

First we'll set up our guard rail: create a feature branch for this bugfix named `feature/fix-discount`

In the `EventRepository` class, there is a method that randomly applies a discount to an event, putting one event on special offer. It is applying the wrong discount: we need it to apply a 25% discount instead of 20%.

- Navigate to the `EventRepository`.
- Open the GitHub CoPilot Chat window
- Ask CoPilot which method applies a discount and review the answer
- Now ask CoPilot how it would fix the discount percentage to be 25%
- Apply the bugfix suggested by CoPilot

💡 Is this code testable? How would you verify this bugfix?

- Ask CoPilot how to refactor the method so you can check that the correct discount is applied
- Review the answer, play around with it, asking more questions until you are happy with the result
- Apply the suggested changes to your code, including the unit test code it suggests (you can put the unit test in the `unittests` project)

- Commit the changes to your feature branch

💡 Should this be one commit?
💡 Which GitMoji or _conventional commit notation_ would you use in the comment?

- Create a PR from your feature branch to `main` and review it
- Validate that the CI pipeline succeeds
- Complete the PR

## Lab 4b - Refactoring code for a new feature

The GloboTicket product owner asks your team to develop a back-office application for managing the list of artists. Your architect has already scaffolded an API Controller for CRUD (Create, Read, Update, Delete) operations on the `Artist` entity: the `ArtistController`.

You now need to wire up the controller to some actual logic that works against our database. There is already some legacy code in the codebase for adding an artist to the database and fetching a list of artists which you'll have to decide what to do with.

First we'll set up our guard rail: create a feature branch for this bugfix named `feature/artist-management-api`

- Find this code in `EventRepository`
- Which interface defines these methods?

You need to add methods for getting a single `Artist` by ID, and for deleting an `Artist` by ID.

💡 Does it make sense to add them to `IEventRepository`? Why (not)? Does it make sense to keep methods for managing artists for a back-office application in the same interface as those for reading events for the webshop?

> Think about the _Single Responsibility_ and _Interface Segregation_ principles in SOLID.

- Introduce a new interface `IManageArtists`
- Redesign the `IManageArtists` interface so that it covers the use case for managing artist data

💡 Can the implementation still be in `EventRepository`? Why? Why not?

- According to your design senses, implement the new methods in a suitable class (you can suffice with a default `throw new NotImplementedException()` implementation
- Wire up the new interface and its implementing class in the `Program.cs` of the `catalog` service
- Consume the interface from the `ArtistController`

💡 How has the code improved with your refactoring as part of introducing this new feature?

- Commit the changes to your feature branch

💡 Should this be one commit?
💡 How would you split up the work in separate commits?
💡 Which GitMoji or _conventional commit notation_ would you use in the comment?

- Create a PR from your feature branch to `main` and review it
- Validate that the CI pipeline succeeds
- Complete the PR
