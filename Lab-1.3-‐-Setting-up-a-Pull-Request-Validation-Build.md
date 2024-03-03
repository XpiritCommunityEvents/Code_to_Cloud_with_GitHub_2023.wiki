# Objective

In this Hands-On Lab, you will create a GitHub Action workflow that is used for future branches to be validated, before they are allowed to be merged to the main branch. You will set up the branch protection, to ensure only reviewed code is admitted to the main branch. The GitHub Actions workflow you create will build and test your application to give you fast feedback in your developer workflow. You will do all this work on a repo that is created for you based on your work in the previous lab. You should be able to work on your own repository in our organization (https://github.com/XpiritCommunityEvents/attendeec2c-[yourhandle]). If this is not the case, please ask your instructor to help you to check where your repo is.

> 🚨 If you don't see the button to create a workflow or you are seeing a message you need to create a fork of the repo, because you don't have permissions, please ensure you completed step 3 in 1.1

## Steps

### Step 1: :compass: Navigate to Your GitHub Repo & Setup workflow
We are going to setup a new GitHub Actions Workflow from scratch. For that we need to go to your repository and create a new action workflow :rocket:. 

   - Open your web browser and go to your repo in the Xpirit Communities organization https://github.com/XpiritCommunityEvents/attendeec2c-[yourhandle]
   - Log in to your GitHub account if not already logged in.
   - On the GitHub dashboard, locate and click on your repository's name to navigate to your repository.
   - In your repository, look for the "Actions" tab near the top menu.
   - Click on the "Actions" tab to access the GitHub Actions page for your repository.
   - Inside the GitHub Actions page, you will build the workflow step by step using GitHub Marketplace actions.
   - Create a new workflow by pressing the button "New Workflow"
   - Choose the link "set up a workflow yourself"

### Step 2: :hammer_and_pick: Setting up the permissions and the build
Now we need to setup the workflow. This workflow consists of setting up some meta information, permissions, triggers and the steps that need to be executed

- We start with creating a workflow name and giving permissions to the workflow to access the API

```yaml
name: "compile-and-test"
permissions:
  actions: write
  contents: read
```

- Then you will add the following code to the YAML configuration to define the trigger for the workflow. This part includes the trigger for the `push` event to a feature branch and the `workflow_dispatch` event. This means that every push will trigger this workflow only when created with a matching name. You can also trigger the workflow manually. 

Also notice the `paths` filter. This states that only files that are created under one of the defined folders will cause the triggering of this workflow. We do this to limit the workflow to be triggered only on relevant changes in the repository. e.g. a trigger would not be relevant if we update the `readme.md` in the root of the repo.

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
    
- Next, add the following code to the YAML configuration to define the jobs for the workflow. This part includes the `fastfeedback` job, which will run on the `ubuntu-latest` runner. The job runs tasks to clone the repo on the build agent, restores dependencies and builds the software. It also adds a markdown logger that shows the test results as part of the build output.  
- When you have your action workflow open in Edit mode, you will see that on the right side, an panel with the marketplace appears. Try to find the actions you see in the codesnippet below in the marketplace and add it to the workflow. You can also copy paste the code snippet of course. 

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

### Step 3: :test_tube: Run tests
When you set up a workflow to validate your build, it is usually not enough to just build your code. You might also want to run a number of tests as part of your build to test if everything still works and if no bugs :beetle: are introduced. To add tests and see the results of these tests in your build output, you can add the following actions to your workflow.

- Add the following step to the YAML configuration to run the tests and publish it to the build output. This is done by the `$GITHUB_STEP_SUMMARY` variable.

```yaml
- name: Test
  run: dotnet test --no-build --logger "liquid.md;logfilename=testResults.md" unittests/unittests.csproj
- name: Output the results to the actions jobsummary
  if: always()
  run: cat $(find . -name testResults.md) >> $GITHUB_STEP_SUMMARY
```
> Note: the Test step produces a file, `testResults.md` that contains the output of the test results in Markdown. To get the results as part of the workflow run output, we output the contents of the file to the `$GITHUB_STEP_SUMMARY` environment variable. This is a special variable that is picked up by GitHub actions and will be shown as the result of a step in the action workflow results view.

### Step 4: :construction_worker: Prepare the Action Workflow for PR's
Now that we have created a build that can be used to validate the changes we have made to our code base, we want to make sure this is run before developers merge changes to the `main` branch. The way to do this within GitHub is to start working with Pull Requests and protect the main branch with a branch protection rule that prevents direct commits to main. As part of a Pull Request (PR), you can run the workflow we created. 
A PR is a collaboration tool to work on changes with a team of collaborators and uses always multiple branches. The PR contains information about the change we created and you can see the delta with the branch you want to push it to. In order to validate the changes in the PR, we set re-use the previously created workflow to also trigger on every pull request. this way we get guarantees that when we merge to main, it will not break the `main` branch code.

In the workflow add the following trigger, so the workflow is also used when a pull request is created. You can optionaly also put the `paths` filter on there, so you only trigger a workflow when code files have changed.
```yaml
on:
  workflow_dispatch:
  pull_request:
    paths:
    - 'frontend/**'
    - 'catalog/**'
    - 'ordering/**'
  push:
    branches: [ "feature/*" ]
    paths:
    - 'frontend/**'
    - 'catalog/**'
    - 'ordering/**'

```

 
### Step 5: :woman_technologist: Create a branch and make changes to the code
Now we have everything set up to first validate the work we do for ourselves and when we start the collaboration with a PR. We also guard the main branch from any breaking changes.

Now let's go through the way of work and see if all works as expected.
- In your repository on GitHub, click on the "Branch" dropdown and type `feature/yourhandle` in the "Find or create a branch" field.
   - Click "Create branch: feature/yourhandle" to create a new branch.
   
Now that we have created a branch, we need to make a change to make sure the build will be triggered.

   - Navigate to the file you want to edit, e.g., `readme.md`. To do this, click the "Edit" button (:pencil2: icon) on the top-right of the file.
   - In the edit mode, make your desired changes to the file, provide a descriptive comment in the "Commit changes" text box, and click the "Commit changes" button to save your changes to the branch.
   - After committing, you'll see a message indicating that your branch has been updated. 
   - If everything went well, nothing should be running, since the readme.md file is excluded with the path filter on the branch.
   - Now, make a second change in the same feature branch, e.g. to the program.cs file and commit this.
   - This time after committing, your build is already running.
   - Check this in the Actions tab.

### Step 6: :gear: Go to Repository Settings
Your build is now running on every push on a branch located in the `feature` folder. This is all great, but we can still make changes directly to the <kbd>main</kbd> branch. It would be better if we can enforce that all developers create a branch first and merge all changes to the <kbd>main</kbd> branch from that branch. We can do that by creating branch protection rules.

   - Navigate to your GitHub repository.
   - In your GitHub repository, click on the "Settings" tab, located on the right-hand side of your repository's menu.
   - In the left sidebar, click on "Branches".
   - Under the "Branch protection rules" section, click the "Add branch protection rule" button.
   - In the "Branch name pattern" field, type <kbd>main</kbd>.
   - Uncheck "Require a pull request before merging".
   - Uncheck "Require approvals".
   - Check "Require status checks to pass before merging".
   - In the search box, type `fastfeedback` (assuming this is the name of the job you want to use as a status check).
   - Select the `fastfeedback` job from the search results.
   - Scroll down and click the "Create" or "Save changes" button to save the branch protection rule.

Now, the `main` branch in your repository has branch protection rules configured. Pull requests to this branch will require the `fastfeedback` job to be successful before they can be completed.

### Step 7: :white_check_mark: Test Branch protection
Now, let's validate :white_check_mark: if everything works as configured.
   - First try to change a file directly in the main branch. When you try to save that, what happens?
   - Make a new change in a new branch under the `feature/` folder.
   - Create a "Pull request" from this change
   - Check if a workflow got triggered on the creation of the pull request.
   - Review the changes in the pull request, and check that the build has run
   - If the build and tests succeed, click the "Merge pull request" button.
   - Provide a comment if necessary.
   - Confirm the merge.


