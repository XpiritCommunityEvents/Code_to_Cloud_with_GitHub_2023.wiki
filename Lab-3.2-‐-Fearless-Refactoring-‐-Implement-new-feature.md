## Objective
In this lab you are going to use the theory of Fearless refactoring in combination with the power of GitHub Copilot to create new code 


## Steps

### Step 1: :new: Adding new methods to existing code
The GloboTicket product owner asks your team to develop a back-office application for managing the list of artists. Your architect has already scaffolded an API Controller for CRUD (Create, Read, Update, Delete) operations on the `Artist` entity: the `ArtistController`.

#### :safety_vest: Guard Rail
First, set up a feature branch for this bugfix named `feature/artist-management-api` (see steps above).

1. Find this code in `EventRepository`.
2. Identify which interface defines these methods.

#### :ear: Requirements

You need to add methods for getting a single `Artist` by ID and for deleting an `Artist` by ID.

#### :question: Questions

- Does it make sense to add them to `IEventRepository`?
- Why (not)?

> Does it make sense to keep methods for managing artists for a back-office application in the same interface as those for reading events for the webshop? Think about the _Single Responsibility_ and _Interface Segregation_ principles in SOLID.

#### :toolbox: Fix code
3. Introduce a new interface `IManageArtists`.
4. Redesign the `IManageArtists` and `IEventRepository` interfaces so that you can implement the use case for managing artist data whilst tidying up the existing code.

#### :question: Questions

- Can the implementation still be in `EventRepository`? Why? Why not?

#### :toolbox: Fix code
6. According to your design senses, implement the new methods in a suitable class (you can suffice with a default `throw new NotImplementedException()` implementation.
7. Wire up the new interface and its implementing class in the `Program.cs` of the `catalog` service.
8. Consume the interface from the `ArtistController`.

#### :question: Questions

- How has the code improved with your refactoring as part of introducing this new feature?
- Should this be one commit?
- How would you split up the work into separate commits?
- Which [GitMoji](https://gitmoji.dev/) or [_conventional commit notation_](https://www.conventionalcommits.org/en/v1.0.0/) would you use in the comment?

#### :toolbox: Fix code
9. Create a PR from your feature branch to `main` and review it.
10. Validate that the CI pipeline succeeds.
11. Complete the PR.
