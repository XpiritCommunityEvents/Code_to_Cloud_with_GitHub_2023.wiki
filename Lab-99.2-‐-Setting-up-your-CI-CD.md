# Lab 99.2 Setting up CI/CD

# Objective
In this Hands-On Lab, you will create a GitHub Actions workflow for building and releasing web applications. You will navigate to your own GitHub repo, access the Actions tab, and build the workflow step by step using the GitHub Marketplace actions.

## Steps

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

## Generating a Personal Access Token

Generating a Personal Access Token (PAT) with the right permissions in GitHub is a common task to enable actions like accessing repositories, creating releases, or performing other tasks programmatically. Here are the steps to generate a PAT with the necessary permissions:

- Log in to your GitHub account if you haven't already.

### Step 2: Access Personal Access Tokens

- Click on your profile picture in the top right corner of the GitHub page.
- From the dropdown menu, select "Settings."

### Step 3: Access Developer Settings

- In the left sidebar, under the "Settings" tab, scroll down and find "Developer settings." Click on it.

### Step 4: Access Personal Access Tokens

- In the "Developer settings" page, find and click on "Personal access tokens" in the left sidebar. Click the "Fine-grained tokens"

### Step 5: Generate a New Token

- On the "Personal access tokens" page, click the "Generate new token" button. Log in if asked.

**Step 6: Configure the Token**

- Fill in the following information:
   - **Repository Access**: Selected repository  
   - **Token name**: Enter a name for your token to help you identify its purpose.
   - **Expiration**: You can set an expiration date for added security, or you can leave it empty for no expiration (use this option carefully).
   - **Select scopes**: Here's where you grant permissions to the token. You can select the specific permissions that match your needs. Select "actions", "contents" and "packages". All "Read and write"

**Step 7: Generate the Token**

- After configuring the token, scroll down to the bottom of the page and click the "Generate token" or "Create token" button.

**Step 8: Store the Token Securely**

- Once the token is generated, you will see a long string of characters. This is your PAT, and it's crucial to keep it secure.
- Copy the token to your clipboard. You won't be able to see it again.
- Store the token in a secure location. Do not share it openly or commit it to version control systems.

**Step 9: Use the Token in Your Application or Workflow**

- You can now use the PAT in your application or GitHub Actions workflow by including it as a secret or environment variable, depending on your use case.
- Remember to follow best practices for securely managing secrets in your projects.

## Setting up the secrets

Now that we have setup the workflow, we need to add a GitHub Secret to be able to access the GitHub API's. In the next steps we are creating a a Personal Access Token and a GitHub Secret that is used by the workflow. 

### Step 1: Access Repository Settings
   - In your repository, find the "Settings" tab, typically located on the right-hand side, below the repository's name.

### Step 2: Access Secrets

- Within the "Settings" tab, you'll see a sidebar on the left. Scroll down and find the "Secrets" or "Secrets & Encryptions" option. Click on it to access the repository's secrets management.

### Step 3: Add a New Secret

- On the "Secrets" page, you'll see a list of existing secrets if any. To add a new secret, click on the "New repository secret" or similar button.

### Step 4: Define the Secret Name and Value
- A dialog or form will appear for you to define the secret:
  - **Name**: Enter the name of your secret. In this case, it should be `EXTENDED_ACCESSTOKEN` (or any name you want to use).
  - **Value**: Enter the Personal Access Token you generated in the previous steps and add the value.

### Step 5: Save the Secret

- After entering the secret name and value, click the "Add secret" or "Save secret" button to save the secret to your repository.

