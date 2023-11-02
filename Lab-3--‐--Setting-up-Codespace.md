# HOL 3 - Setting up a Codespace

## Objective

The objective of this Hands-On Lab is to set up a Codespace for your repository with specific extensions and configurations.

## Steps

### Step 1: Navigate to the repository
In your repository, locate the "Code" tab near the top menu.

### Step 2: Access the Codespaces Options
- Next to Codespaces, click the "..." and choose "New with options".
   ![Step 2](./images/newwithoptions.png)

### Step 3: Customize Machine Type
- Keep the defaults, but change the machine type to "4-core" and click "Create Codespace".

Your Codespace is being created. After a few minutes, you will be able to see your Codespace in the browser.

### Step 4: Install GitHub Copilot

Now it's time to start configuring your Codespace to your needs. First, install some extensions:

- Go to the extensions tab on the left side and search the marketplace for GitHub Copilot. Install this extension.

### Step 5: Add GitHub Copilot to devcontainer.json
After installation, stay on the extensions page, and click the "cog" icon. Choose "Add to devcontainer.json".
   ![Step 5](./images/addtodevcontainer.png)

### Step 6: Install Additional Extensions
Repeat the same steps for the following extensions:

- GitHub Copilot Chat
- GitHub Actions

### Step 7: Verify Extension Installation

In the files section of your Codespace, navigate to the `.devcontainer` folder and open the `devcontainer.json` file. Check under the "extensions" section to ensure that the extensions are added.

```markdown
	// Add the IDs of extensions you want installed when the container is created.
	"extensions": [
		"ms-dotnettools.csharp",
		"ms-vscode.powershell",
		"humao.rest-client",
		"GitHub.copilot",
		"GitHub.copilot-chat",
		"github.vscode-github-actions"
	]
```

### Step 8: Install Azure CLI
To install additional features in the container itself, follow these steps:

1. Open the command bar by pressing `CTRL-P`. (You can also click the name of the Codespace in the left bottom corner to get the command bar)
2. Type `>` in the command bar and choose `Codespaces: Add dev container configuration files...`.
3. Select `Modify your existing configuration`.
4. Choose `Azure CLI`.

### Step 9: Save and Rebuild
After making the necessary changes to your dev container configuration, follow these final steps:

1. Save the `devcontainer.json` file.
2. Commit the changes to your repository.
3. Rebuild the container by opening the command bar and selecting `Codespaces: Rebuild container`.

By completing these steps, you have successfully set up your Codespace with the desired configuration, including the installation of the Azure CLI. Your Codespace is now ready for use, and the configuration will be applied to new Codespaces in the future.