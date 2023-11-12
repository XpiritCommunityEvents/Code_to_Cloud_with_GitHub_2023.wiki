## Objective

In this lab, you will get familiar with the Globoticket application via Copilot. You will practice some common actions in Copilot that will help you understand the code base and work with it, powered by AI.

> NOTE: This lab assumes you completed Lab 1.0 ‐ Redeem Copilot coupon. This provides you with Copilot in your IDE's
### Completion 0: 🔒 : Sign In to use Copilot
In the previous Lab, you installed Copilot in your Codespace. Validate you are automatically signed in with the same GitHub account as the one you used to redeem the Copilot coupon (Lab 1.0)

### Completion 1: :paintbrush: Creation of Content
In this exercise you are going to create some new content to a static database with the use of Copilot.

1. Select `catalog/Infrastructure/Database.cs`
2. On `line 58`, press <kbd>enter</kbd>
2. Press <kbd>tab</kbd> to add extra events to the database

### Completion 2: :file_folder: New Property in a different file
Now we are adding a new property to an existing class and update existing code with this property.

1. Go to the definition of the `Artist` class
2. Add property `DateTime BirthDate`
3. Go back to `Database.cs`
4. In the initializers for the artists, set your cursor before the closing `)`
5. Press <kbd>tab</kbd> to complete the initialisation of `BirthDay` in all `Artist` objects

### Completion 3: :new: New Method
Based on the existing codebase, Let's add a new method to a class to do a HttpPost

1. Select `catalog/Controllers/EventController.cs`
2. Before the closing `}`, press <kbd>WinKey</kbd>/<kbd>Cmd</kbd>+<kbd>.</kbd>
3. Tell Copilot to generate a HttpPost method
4. Ignore any compile errors, you don't have to finish the rest of the code now

### Completion 4: :barber: Consistency of Style
We can also use Copilot to be more consistent. It learns from styles in your codebase and presents suggestions.

1. Select `catalog/Controllers/EventController.cs`
2. Inside `GetAll()` type `_logger` and press <kbd>tab</tab> to complete
3. Change content with `---` and press <kbd>tab</kbd> to complete
4. Type `_logger` ... in `Post()` and press <kbd>tab</kbd> to complete
5. Notice that Copilot learned your preferred logging formatting

### Comments to Code: :memo: Writing documented code - 1
Copilot can help in writing some documentation because it understands code and context.

1. In `catalog/Controllers/EventController.cs`, type `// method for getting events by artist` and press <kbd>enter</kbd>
2. Let Copilot generate the method

### Comments to Code: :memo: Writing documented code - 2

1. In `catalog/Controllers/EventController.cs`, find the `GetById` method
2. On the empty line before the `return` statement, type `// return NotFound if evt is null` <kbd>enter</kbd> and let Copilot generate the code

### Interaction 1: :mortar_board: Explain the selected code
We can also use Copilot to understand a codebase. What is it that we see here in human language?

1. Open `ordering/Controllers/OrderController.cs`
2. Right click in the editor, choose `Copilot > Explain this`
3. Alternatively, use Copilot chat and ask it to explain the code, e.g.

```
Can you explain the selected file?
```

### Interaction 2: :test_tube: Generate unit tests
If you want to write Unit Tests, just to validate the code you have, Copilot can do that for you.

1. Select the `SubmitOrder` method in `OrderController.cs`
2. Ask Copilot to generate unit tests for the selected method

```
Can you create unit tests for the selected file?
```

### Interaction 3: :toolbox: Fix This
It can also help in fixing issues.

1. Open `catalog/Repositories/EventRepository.cs`
2. Add some wrong code:

> Note the incorrect `a.Id == name`, which is deliberately put in there

```
    public Task<Artist> GetArtistsByName(string name)
    {
        var artist = Database.Artists.FirstOrDefault(a => a.Id == name);
        return Task.FromResult(artist);
    }
```

3. Right click, `CoPilot -> Fix This`

### Interaction 4: :memo: Generate Docs
And write the documentation

1. Select a piece of code
2. Right click, `CoPilot -> Generate Docs`
