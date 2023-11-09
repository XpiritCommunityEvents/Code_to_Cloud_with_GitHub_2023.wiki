## Objective
In this Hands-On Lab, you will create a GitHub Actions workflow for building and releasing our applications. You will navigate to your own GitHub repo, access the Actions tab, and build the workflow step by step using the GitHub Marketplace actions.

## VALIDATE WE DO THE FOLLOWING STEPS
* Build the sources
* Run the unit tests
* Add the sem version tasks
* Create packages that can be installed using zip files (used by azure deploy)
* Add the create release task
* Add the zip files to the release

### Step 1: :compass: Navigate to the actions page

   - Open your web browser and go to [GitHub](https://github.com/yourhandle)
   - Log in to your GitHub account if not already logged in.
   - On the GitHub dashboard, locate and click on your repository's name to navigate to your repository.
   - In your repository, look for the "Actions" tab near the top menu.
   - Click on the "Actions" tab to access the GitHub Actions page for your repository.

### Step 2: :toolbox: Build the YAML Configuration
We are going to set up a new Actions workflow to build and deploy code.

   - Inside the GitHub Actions page, you will build the workflow step by step using GitHub Marketplace actions.
   - Create a new workflow by pressing the button "New Workflow"
   - Choose the link "set up a workflow yourself"
   - Create a workflow name and give permissions to the workflow to access the API

```yaml
name: "create-and-release-web-apps"
permissions:
   actions: write
   packages: write
   contents: write
```

- Then add the following code to the YAML configuration to define the trigger for the workflow. This part includes the trigger for the `push` event on the `main` branch and the `workflow_dispatch` event. This means that every push will trigger this workflow, and you can trigger the workflow manually.

```yaml
on:
  push:
    branches: ["main"]
  workflow_dispatch:
```
    
- Next, add the following code to the YAML configuration to define the jobs for the workflow. This part includes the `build` job, which will run on the `ubuntu-latest` runner. The job runs tasks to clone the repo on the build agent, install some helper tools and  determine the version. 
- Try to find the action in the marketplace and add it to the workflow manually as well

```yaml
jobs:
    build:
      runs-on: ubuntu-latest
      steps:
        - name: Checkout repository
          uses: actions/checkout@v3
          with:
            fetch-depth: 0

        - name: Install GitVersion
          uses: gittools/actions/gitversion/setup@v0.10.2
          with:
            versionSpec: '5.x'

        - name: Determine Version
          id: gitversion
          uses: gittools/actions/gitversion/execute@v0.10.2

        - name: Set up .NET Core
          uses: actions/setup-dotnet@v3
          with:
            dotnet-version: 6.0.x
```

### Step 3: :building_construction: Define Build Steps 
Now we need to build the dotnet codebase and publish them.

- Continue adding the following steps to the YAML configuration to define the build process for your web applications. This part includes steps for building the `frontend`, `catalog`, and `ordering` projects.

```yaml
   - name: Build with dotnet (Frontend)
     run: dotnet build frontend/frontend.csproj --configuration Release

   - name: Publish with dotnet (Frontend)
     run: dotnet publish frontend/frontend.csproj -c Release

   - name: Build with dotnet (Catalog)
     run: dotnet build catalog/catalog.csproj --configuration Release

   - name: Publish with dotnet (Catalog)
     run: dotnet publish catalog/catalog.csproj -c Release

   - name: Build with dotnet (Ordering)
     run: dotnet build ordering/ordering.csproj --configuration Release

   - name: Publish with dotnet (Ordering)
     run: dotnet publish ordering/ordering.csproj -c Release
```


### Step 4: :package: Create deployment zip file
Now that the codebase has been built, we can create a zip file of the files that can be published to Azure.

- Continue adding the following steps to the YAML configuration to define the build process for the `ordering` project and create zip artifacts. These artifacts will be used for deployment and can also be assigned to a GitHub release.

```yaml


   - name: Zip artifact for deployment
     run: |
       zip ordering.zip ordering/bin/Release/net6.0/publish/* -r
       zip catalog.zip catalog/bin/Release/net6.0/publish/* -r
       zip frontend.zip frontend/bin/Release/net6.0/publish/* -r
```

### Step 5: :rotating_light: Create a GitHub Release
To maintain the version and keep this as an administration we can create a GitHub Release. A GitHub release is used to package and distribute a specific version of a software project or codebase.

We can do that manually but we can also use the GitHub API to do that for us. 

- Add the following step to the YAML configuration to create a GitHub release with the version provided by the package push:

```yaml
   - name: Create a release with version provided by package push
     uses: softprops/action-gh-release@v1
     with:
       token: "${{ secrets.EXTENDED_ACCESSTOKEN }}"
       tag_name: "v${{ env.GitVersion_SemVer }}"
       generate_release_notes: true
       files: |
         ordering.zip
         catalog.zip
         frontend.zip
```

### Step 6: :floppy_disk: Save and Commit

- After completing the workflow setup in your YAML configuration file, ensure that you save the changes and commit the file to your repository.


