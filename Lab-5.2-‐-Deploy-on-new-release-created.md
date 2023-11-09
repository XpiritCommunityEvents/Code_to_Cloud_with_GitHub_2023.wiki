Certainly! I'll provide more detailed descriptions for each step.

## Objective
Deploy the globoticket Frontend to a staging environment in Azure, validate the deployment, and perform a VIP swap for seamless production deployment.

## Steps

### Step 1: Fetch Release Artifacts
- **Description:** Retrieve the necessary artifacts for deployment from the latest GitHub release. This step fetches the required files to deploy the globoticket Frontend.

  ```yaml
  - name: get release artifacts for deployment, picks data from latest release
    uses: dsaltares/fetch-gh-release-asset@master
    with:
      version: ${{ github.event.release.id }}
      regex: true
      file: ".*"
      target: './'
  ```

### Step 2: Azure Login
- **Description:** Log in to Azure using Azure CLI. This step ensures that the subsequent deployment and configuration steps have the necessary permissions to interact with Azure resources.

  ```yaml
  - name: Azure Login
    uses: azure/login@v1
    with:
      creds: ${{ secrets.AZURE_CREDENTIALS }}
  ```

### Step 3: Create Deployment Slot
- **Description:** Create a deployment slot named 'staging' for the globoticket Frontend in the Azure Web App. Deployment slots allow testing changes in a separate environment before swapping to production.

  ```yaml
  - name: Create Deployment Slot Staging
    uses: Azure/cli@v1.0.7
    with:
      inlineScript: |
        az webapp deployment slot create --name ${{env.appname}} --resource-group ${{env.resourcegroup}} --slot ${{env.slotname}}
  ```

### Step 4: Deploy to Azure Web App
- **Description:** Deploy the globoticket Frontend to the Azure Web App's staging slot. This step uploads the application code and files to the specified Azure Web App slot.

  ```yaml
  - name: Deploy to Azure Web App
    id: deploy-to-webapp
    uses: azure/webapps-deploy@v2
    with:
      app-name: '${{env.appname}}'
      slot-name: '${{env.slotname}}'
      package: ./frontend.zip
  ```

### Step 5: Set Homepage Location
- **Description:** Set the homepage location for the next job. This step captures the URL of the deployed application for later use.

  ```yaml
  - name: Set homepage location for next job
    run: |
      echo "homepage=${{ steps.deploy-to-webapp.outputs.webapp-url }}" >> $GITHUB_OUTPUT
  ```

### Step 6: Validate Deployment
- **Description:** Ensure the deployed application is healthy before proceeding with further testing. This step waits for the health endpoint to confirm the successful deployment.

  ```yaml
  - name: ensure deployment is healthy before we test
    run: |
      HEALTH_ENDPOINT="https://globoticket-staging.azurewebsites.net/health/ready"
      while true; do
        response=$(curl -s "$HEALTH_ENDPOINT")
        status=$(echo "$response" | jq -r '.status')

        if [[ "$status" == "Healthy" ]]; then
          echo "Health endpoint current status :" $status
          break
        fi
        echo "Waiting for health endpoint..."
        sleep 1
      done
    env: 
      homepage: ${{ needs.deploy.outputs.homepage }}
  - name: Run tests
    run: dotnet test Tests.Playwright/Tests.Playwright.csproj
    env: 
      homepage: ${{ needs.deploy.outputs.homepage }}
  ```

### Step 7: VIP Swap
- **Description:** Perform a VIP (Virtual IP) swap to seamlessly promote the staging environment to production. This step ensures a smooth transition of the globoticket Frontend to the production environment.

  ```yaml
  - name: Azure Login
    uses: azure/login@v1
    with:
      creds: ${{ secrets.AZURE_CREDENTIALS }}
  - name: vip swap
    uses: Azure/cli@v1.0.7
    with:
      inlineScript: |
        az webapp deployment slot swap --slot ${{env.slotname}}  --name ${{env.appname}} --resource-group ${{env.resourcegroup}}
  - name: clear Routing rules (100% to production)
    uses: Azure/cli@v1.0.7
    with:
      inlineScript: |
        az webapp traffic-routing clear --name ${{env.appname}} --resource-group ${{env.resourcegroup}}
  - name: clear staging slot
    uses: Azure/cli@v1.0.7
    with:
      inlineScript: |
        az webapp deployment slot delete --name ${{env.appname}} --resource-group ${{env.resourcegroup}} --slot ${{env.slotname}}
  ```

This guide provides comprehensive step-by-step instructions and code snippets for deploying, validating, and promoting the globoticket Frontend in Azure.