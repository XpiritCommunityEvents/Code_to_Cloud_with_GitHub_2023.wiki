## Objective

In this lab, you will get familiar with the Globoticket application via Copilot. You will practice some common actions in Copilot that will help you understand the code base and work with it, powered by AI.

### Completion 1 (Creation of Content)

1. Select `catalog/Infrastructure/Database.cs`
2. On `line 58`, press <kbd>enter</kbd>
2. Press <kbd>tab</kbd> to add extra events to the database

### Completion 2 (New Property in a different file)

1. Go to the definition of the `Artist` class
2. Add property `DateTime BirthDate`
3. Go back to `Database.cs`
4. In the initializers for the artists, set your cursor before the closing `)`
5. Press <kbd>tab</kbd> to complete the initialisation of `BirthDay` in all `Artist` objects

### Completion 3 (New Method)

1. Select `catalog/Controllers/EventController.cs`
2. Before the closing `}`, press <kbd>WinKey</kbd>/<kbd>Cmd</kbd>+<kbd>.</kbd>
3. Tell Copilot to generate a HttpPost method
4. Ignore any compile errors, you don't have to finish the rest of the code now

### Completion 4 (Consistency of Style)

1. Select `catalog/Controllers/EventController.cs`
2. Inside `GetAll()` type `_logger` and press <kbd>tab</tab> to complete
3. Change content with `---` and press <kbd>tab</kbd> to complete
4. Type `_logger` ... in `Post()` and press <kbd>tab</kbd> to complete
5. Notice that Copilot learned your preferred logging formatting

### Comments to Code 1

1. In `catalog/Controllers/EventController.cs`, type `// method for getting events by artist` and press <kbd>enter</kbd>
2. Let Copilot generate the method

### Comments to Code 2

1. In `catalog/Controllers/EventController.cs`, find the `GetById` method
2. On the empty line before the `return` statement, type `// return NotFound if evt is null` <kbd>enter</kbd> and let Copilot generate the code

### Interaction 1 (Explain the selected code)

1. Open `ordering/Controllers/OrderController.cs`
2. Right click in the editor, choose `Copilot > Explain this`
3. Alternatively, use Copilot chat and ask it to explain the code, e.g.

```
Can you explain the selected file?
```

### Interaction 2 (Generate unit tests)

1. Select the `SubmitOrder` method in `OrderController.cs`
2. Ask Copilot to generate unit tests for the selected method

```
Can you create unit tests for the selected file?
```

### Interaction 3 (Fix This)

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

### Interaction 4 (Generate Docs)

1. Select a piece of code
2. Right click, `CoPilot -> Generate Docs`
