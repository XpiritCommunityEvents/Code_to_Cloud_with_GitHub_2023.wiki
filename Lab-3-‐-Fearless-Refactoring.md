## Lab 3a - Fixing a bug

You need to fix a bug in the GloboTickets application, using GitHub CoPilot Chat as your assistant.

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

## Lab 3b - Refactoring code for a new feature

