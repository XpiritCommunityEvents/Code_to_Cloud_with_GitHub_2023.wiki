## Objective
In this Hands-On Lab, you will create a GitHub Actions workflow for building and releasing our applications. You will navigate to your own GitHub repo, access the Actions tab, and build the workflow step by step using the GitHub Marketplace actions.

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

- We want the workflow to trigger on a `Push` on the `main` branch and we also like to be able to trigger the workflow manually. To enable manual triggering you can use the `workflow_dispatch` event. Also add the `push` trigger only on the main branch to trigger the workflow. For manual we allow every branch. The YAML to make this happen is as follows:

```yaml
on:
  push:
    branches: ["main"]
  workflow_dispatch:
```
    
- Next, add the following code to the YAML configuration to define the jobs for the workflow. This part includes the `build` job, which will run on the `ubuntu-latest` runner. We start the job by cloning the repo on the build agent. Next, we install the GitVersion tool to determine the correct version number for the software release. This is done with the action: `uses: gittools/actions/gitversion/setup`. Go to the action source location and determine the latest version you want to use. As of this writing, it is version `v0.10.2`. You define we want to use the versionSpec `5.x` and you call the action to execute the `semVersion` tool. You can also find the action in the marketplace and add it to the workflow manually as well. The following code snippet shows the executed steps to be added to the workflow:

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

💡 Tip: you can ask Copilot chat if it can rewrite the different steps into a more compact set of statements that yields the same results. This can help you improve the maintainability of the YAML file in the long run.

### Step 4: :package: Create a deployment zip file
Now that the codebase has been built, we can create a zip file of the files that can be published to Azure.
We use the `publish` output and zip that into a zip file. You can use the `zip` command that is default available on the runner.
Do this for `Ordering`, `Frontend`, and `Catalog`.
The YAML to make this happen is as follows:

```yaml


   - name: Zip artifact for deployment
     run: |
       zip ordering.zip ordering/bin/Release/net6.0/publish/* -r
       zip catalog.zip catalog/bin/Release/net6.0/publish/* -r
       zip frontend.zip frontend/bin/Release/net6.0/publish/* -r
```

### Step 5: :rotating_light: Create a GitHub Release
Now that we are ready to ship the new version of the software, we are going to create a release. When the release is created we want to trigger any workflows that can pick up the release and start a deployment. (next Lab). In order for a workflow to trigger other workflows, you need to use a different token then the default `GITHUBTOKEN`, since that token is restricted in triggering other workflows. For this we are going to use the created secret that we put into the GitHub secrets. 

We are going to use the semantic version that we generated as the version number and we will add the zipfiles to the release. This way the release contains all artifacts we use to deploy to production. You can create a release by using the action `softprops/action-gh-release@v1`

The code snippet that describes the next step is as follows: 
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
Go to the actions tab in the GitHub portal and go to the action that shows up in the left pane with the name: `create-and-release-web-apps`
and manually trigger the workflow and see the results.

Go to the releases in your repository and look at the release that was created. It contains the zip files, the description of all changes, and a version number that conforms to the semantic versioning numbering scheme.
