# Lab 1.2

# Objective

In this Hands-On Lab, you will create a GitHub Action workflow that is used for future branches to be validated, before they are allowed to be merged to the main branch. You will set up the branch protection, to ensure only reviewed code is admitted to the main branch. The GitHub Actions workflow you create will build and test your application to give you fast feedback in your developer workflow. You will do all this work on a repo that is created for you based on your work in the previous lab. You should be able to work on a repo https://github.com/XpiritCommunityEvents/<yourhandle>. If this is not the case, please ask your instructor to help you to check where your repo is.

## Steps

### Step 1: Navigate to Your GitHub Repo
   - Open your web browser and go to [GitHub](https://github.com/yourhandle)
   - Log in to your GitHub account if not already logged in.
   - On the GitHub dashboard, locate and click on your repository's name to navigate to your repository.

### Step 2: Navigate to the Actions Tab
   - In your repository, look for the "Actions" tab near the top menu.
   - Click on the "Actions" tab to access the GitHub Actions page for your repository.

### Step 3: Build the YAML Configuration
   - Inside the GitHub Actions page, you will build the workflow step by step using GitHub Marketplace actions.
   - Create a new workflow by pressing the button "New Workflow"
   - Choose the link "set up a workflow yourself"
   - Create a workflow name and give permissions to the workflow to access the API

```yaml
name: "compile-and-test"
permissions:
  actions: write
  contents: read
```

- Then add the following code to the YAML configuration to define the trigger for the workflow. This part includes the trigger for the `push` event on the `main` branch and the `workflow_dispatch` event. This means that every push will trigger this workflow, and you can trigger the workflow manually. Also notice the branch filter. This states that only branches that are created under the `feature/` folder will be triggered

```yaml

on:
  workflow_dispatch:
  push:
    branches: [ "feature/*" ]
    paths:
    - 'frontend/**'
    - 'catalog/**'
    - 'ordering/**'

```
    
- Next, add the following code to the YAML configuration to define the jobs for the workflow. This part includes the `fastfeedback` job, which will run on the `ubuntu-latest` runner. The job runs tasks to clone the repo on the build agent, restores dependencies and builds the software. It also add a markdown logger that shows the test results as part of the build output.  
- Try to find the actions in the marketplace and add it to the workflow manually as well

```yaml
jobs:
  fastfeedback:

    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3
    - name: Setup .NET
      uses: actions/setup-dotnet@v3
      with:
        dotnet-version: 6.0.x
      
    - name: Restore dependencies
      run: dotnet restore
    - name: Build
      run: dotnet build --no-restore

    - name: add markdown report logger for frontend project
      run: dotnet add unittests/unittests.csproj  package LiquidTestReports.Markdown
```

### Step 4: Run tests
- Run tests to validate your Pull Request. Add the following step to the YAML configuration to run the tests and publish it to the build output. This is done by the `$GITHUB_STEP_SUMMARY` variable.

```yaml
- name: Test
  run: dotnet test --logger "liquid.md;logfilename=testResults.md" --no-build
- name: Output the results to the actions jobsummary
  if: always()
  run: cat $(find . -name testResults.md) >> $GITHUB_STEP_SUMMARY
```

Now we need to test the build.

### Step 5: Create a New Branch
   - In your repository on GitHub, click on the "Branch" dropdown and type `feature/yourhandle` in the "Find or create a branch" field.
   - Click "Create branch: feature/yourhandle" to create a new branch.

### Step 6: Make a Change in the Code
   - Navigate to the file you want to edit, e.g., `readme.md`. To do this, click the "Edit" button (pencil icon) on the top-right of the file.

### Step 7: Commit the Changes
   - In the edit mode, make your desired changes to the file, provide a descriptive comment in the "Commit changes" text box, and click the "Commit changes" button to save your changes to the branch.

### Step 8: Build triggers
   - After committing, you'll see a message indicating that your branch has been updated. If everything went well, your build is already running.
   - Check this in the actions tab.

### Step 9: Go to Repository Settings
   - Navigate to your GitHub repository.
   - Click on the "Settings" tab, located on the right-hand side of your repository's menu.

### Step 10: Add Branch Protection Rule
   - In the left sidebar, click on "Branches".
   - Under the "Branch protection rules" section, click the "Add branch protection rule" button.

### Step 11: Configure Branch Protection Rule for `main`
   - In the "Branch name pattern" field, type `main`.
   - Uncheck "Require a pull request before merging".
   - Uncheck "Require approvals".

### Step 12: Require Status Checks
   - Check "Require status checks to pass before merging".
   - In the search box, type `fastfeedback` (assuming this is the name of the job you want to use as a status check).
   - Select the `fastfeedback` job from the search results.

### Step 13: Save the Configuration
   - Scroll down and click the "Create" or "Save changes" button to save the branch protection rule.

Now, the `main` branch in your repository has branch protection rules configured. Pull requests to this branch will require the `fastfeedback` job to be successful before they can be completed.

### Step 14: Test Branch protection
   - Make a new change in a new branch under the `feature/` folder.
   - Create a "Pull request" from this change
   - Review the changes in the pull request, and chech that the build has run

### Step 15: Merge the Pull Request
   - If the build and tests succeed, click the "Merge pull request" button.
   - Provide a comment if necessary.
   - Confirm the merge.

