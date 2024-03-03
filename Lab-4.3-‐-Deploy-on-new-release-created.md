## Objective
Deploy the Globoticket Frontend to a staging environment in Azure, validate the deployment, and perform a VIP swap for seamless production deployment.

## Steps
### Step 1: :toolbox: Create a new Action Workflow file
  - Open your web browser and go to [GitHub](https://github.com/yourhandle)
  - On the GitHub dashboard, locate and click on your repository's name to navigate to your repository.
  - In your repository, look for the "Actions" tab near the top menu.
  - Click on the "Actions" tab to access the GitHub Actions page for your repository.
  - Click on `New workflow` and select the option `Skip this and set up a workflow yourself`, this creates a new empty yaml file. 
  - Start the workflow by giving it a name: "Deploy Frontend"
  - Create a environment variable block where we can define the following environemnt variables: 
     - The location where the test can find the homepage, call this variable `HomePage`. 
     - The application name and name that variable `appname`.
     - The Resource group name in Azure. Name that variable `resourcegroup`
     - The deployment slot name where wew deploy the application. Name that variable `slotname` 

   - Let the workflow be triggered by the fact a new release is created.
   - Create a first job with the name deploy and let it run on `ubuntu-latest` runner.
   - define the first job, has an output variable that results the homepage of the deployment.
   - Tie the job to the environment with the name `staging` and give the environment the url definition that comes from the output of the deployment step in the workfow.  

The code for this should look like the following:
```yaml
name: Deploy Frontend
env:
  HomePage: ''
  appname: <yourWebAppNameHere> #Get the details from Azure in step 3 - app-<yourgithubhandle>-appname(frontend, catalog, ordering)
  resourcegroup: <yourResourceNameHere> #Get the details from Azure in step 3 -rg-<yourgithubhandle>
  slotname: staging
on:
  release: 
     types: [published] 
     
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: 'staging'
      url: ${{ steps.deploy-to-webapp.outputs.webapp-url }}
    outputs:
      homepage: ${{ steps.deploy-to-webapp.outputs.webapp-url }}
```

### Step 2: :package: Fetch Release Artifacts
Retrieve the necessary artifacts for deployment from the latest GitHub release. This step fetches the required files to deploy the globoticket Frontend. It can retrieve the files from a release by referring to the release version. For this version you can use the event data you get from the trigger. This is the `release.id`. the code for this step should look as follows: 

  ```yaml
  - name: get release artifacts for deployment, picks data from latest release
    uses: dsaltares/fetch-gh-release-asset@master
    with:
      version: ${{ github.event.release.id }}
      regex: true
      file: ".*"
      target: './'
  ```

###  Step 3: :cop: Azure Login
Now that we have the zipfile that we want to deploy, we can get started with the resources in Azure. for any interaction with Azure, we first need to authenticate ourselves. For this we need credentials that we put in GitHUb Secrets. 

### :credit_card: Create Azure Credentials
Before we can continue, you need to create a so called service principal, that we can use to login to Azure and deploy our web application.

When we provisioned the Hands On Lab, we also provisoned Azure Resource for you that you can use to deploy your application to the Azure cloud.

You can find these resources, when you browse to https://portal.azure.com and when asked for your credentials you can type in for user name:
`[Your-Github-Handle]@xebiacommunityeventsoutlook.onmicrosoft.com`
and the password is:
`HelloVSLive-2023!`
 
When you see the action required Dialog, select ask later, so you don't configure 2 factor authentication.

![Action Required Dialog](images/action-required.png)

You can do it, but we will delete all these accounts after the workshop

Next you see the following portal:
![Alt text](images/azure-portal.png)

In the portal select the App Services icon. You will see there are three App Services created for you. 
![Alt text](images/appservices.png)
When you click on one app service, e.g. the frontend app service, you can see the details of the App Service where you can deploy the web application.

We are going to deploy the Frontend, the catalog and the ordering service, to these appservices. 

Normally you need to either get credentials for your Action Workflow from an administrator or generate it yourself. You need this to authenticate and then deploy. For you can use the terminal window in our CodeSpace. In the terminal window, you can use the Azure Command Line Interface (CLI).
We first need to authenticate, for this you type the command: `az login`
This will open the browser, wehre you can login again, with the same credentials used before.
Next you can type the command: 
 `az ad sp create-for-rbac --name "myApp" --role contributor --sdk-auth --scopes subscriptions/{subscription-id}/resourceGroups/{resource-group}` For the `myApp` give it your own name you like. Then for the `{subscription-id}` and  the `{resource-group}`, find these details in the portal. You can find them in the App Service details. The following screenshot shows where to find them:

![App Service Details](images/app-services-details.png)

After running the command, you will find the following output:
``` Console
 {
   "clientId": "<GUID>",
   "clientSecret": "<STRING>",
   "subscriptionId": "<GUID>",
   "tenantId": "<GUID>",
   "resourceManagerEndpointUrl": "<URL>"
   (...)
 }
```
Copy the output and put this in a GitHub Secret for your repo and give it the name `AZURE_DEPLOY`
> if you see other output, that states items like password, tenant and appid, then you forgot the --sdk-auth, which is required to get the output to authenticate with the SDK.


> _**NOTE: Unfortunately, we can not let you run this command since it requires owner rights in the subscription and is highly privileged. Hence we created an organizational secret with the name `AZURE_DEPLOY` that you can use in your workflow. This contains the details of the previous steps, executed by an administrator.**_

Now that we have the secrets in the GitHub secrets store, we can log into the Azure account using these credentials. For this we use the action `azure/login@v1` and specify the credentials as `${{ secret.AZURE_DEPLOY}}` which we put in in the previous lab

The code for this looks as follows:
 
```yaml
  - name: Azure Login
    uses: azure/login@v1
    with:
      creds: ${{ secrets.AZURE_DEPLOY}}
```

### :spider_web: Step 4: Create Deployment Slot
Now that we are authenticated, we can start creating changes in the Azure Environment. 

We are going to deploy a new version of our web application and for this we are going to use a red/green deployment strategy. We use Azure Web Apps for this and we created a App Service plan that supports the creation of so called Deployment slots. A deployment slot is a separate url, where you can deploy the application. After deployment you can then test and validate if it works correctly and then slowly drive trafic to the new application. After validating this all works conform expectations we can then finally swap the instance to be the new deployed application and remove the deployment slot.

We will start with the creation of the deployment slot first. For this we are going to use the Azure Command Line interface and the command: `az webapp deployment slot create` We provide it the name, resource group and deployment slot name that we defined in the environment variable block at the begin of the workflow. the code for this looks as follows:

```yaml
  - name: Create Deployment Slot Staging
    uses: Azure/cli@v1.0.7
    with:
      inlineScript: |
        az webapp deployment slot create --name ${{env.appname}} --resource-group ${{env.resourcegroup}} --slot ${{env.slotname}}
```
The frontend application uses variables that are specified in the `appsettings.json` file to find the URI for the catalog and ordering services. We need to specify an override for these variables. You can find in the `program.cs` file in line 17 and 21, that these variables are used to configure the `HttpClient`.

You can set the variable by either altering the `appsettings.json` file or by setting environment variables that will override the appsettings file.

To set the environment variables on an app service we can use the `az` commandline. We use the `Azure` cli action again for this.

Add to the workflow file the following actions:

``` yaml
- name: Set environment Variables catalog uri
        uses: Azure/cli@v1.0.7
        with:
          inlineScript: |
            az webapp config appsettings set --name ${{env.appname}} --resource-group ${{env.resourcegroup}} --slot ${{env.slotname}} --settings ApiConfigs__EventsCatalog__Uri="https://APPNAME-catalog.azurewebsites.net"
- name: Set environment Variables ordering uri
        uses: Azure/cli@v1.0.7
        with:
          inlineScript: |
            az webapp config appsettings set --name ${{env.appname}} --resource-group ${{env.resourcegroup}} --slot ${{env.slotname}} --settings ApiConfigs__Ordering__Uri="https://APPNAME-ordering.azurewebsites.net"
       
```
Replace the APPNAME in the script with the name of the app for respectively catalog and ordering.

### :rocket: Step 5: Deploy to Azure Web App
Now that we have the deployment slot available, we can deploy the new version of the application to this slot. Deploy the globoticket Frontend to for this we use the action `azure/webapps-deploy@v2` and we provide it the application name, the deployment slot name and the zipfile that we got from the release in step 1. The code for this looks as follows:

  ```yaml
  - name: Deploy to Azure Web App
    id: deploy-to-webapp
    uses: azure/webapps-deploy@v2
    with:
      app-name: '${{env.appname}}'
      slot-name: '${{env.slotname}}'
      package: ./frontend.zip
  ```

### :stethoscope: Step 6: Validate Deployment
Before we run the tests against the application we validate if the application is deployed and ready. For this we can query the health-endpoint. You can write a simple bash command that will query this status and continue only when the result contains the status "Healthy". The following code hows how this is done:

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
```

### :test_tube: Step 7: Run the Playwright Tests
Now that we know the application is healthy we go and start the playwright tests. This is simply calling the command line `dotnet tests` and provide it the test project we want to run. The following code will run the tests:

```yaml
  - name: Run tests
    run: dotnet test Tests.Playwright/Tests.Playwright.csproj
    env: 
      homepage: ${{ needs.deploy.outputs.homepage }}
```

### :motor_scooter: Step 8: Move first 10% traffic
Now that we know the application is doing what we expect, we can slowly move traffic to the new deployment. This is done by using traffic routing that is part of Azure Webapps. We can use the Azure command line to instruct to move 10% of traffic to the new deployment. for this we use the command: `az webapp traffic-routing set --distribution ${{env.slotname}}=10  --name ${{env.appname}} --resource-group ${{env.resourcegroup}}` 

The next job looks like the following:

```yaml
  staging10:
    runs-on: ubuntu-latest
    needs: validate
    environment:
      name: 'staging10'
    steps:
    - name: Azure Login
      uses: azure/login@v1
      with:
        creds: ${{ secrets.AZURE_DEPLOY}}
    - name: TenPercent
      uses: Azure/cli@v1.0.7
      with:
        inlineScript: |
          az webapp traffic-routing set --distribution ${{env.slotname}}=10  --name ${{env.appname}} --resource-group ${{env.resourcegroup}}
```

### :racing_car: Step 9: Move to 30% traffic
Here we start increasing the traffic. This is done by again using the exact same job definition as before, but now we are going to use the environment `staging30`. 

We want this to take some time before we take the next step. For this we can use the time delay of an environment. You create the job in an environment, e.g. `staging30` and set the time to 5 minutes. This way the step will take 5 minutes before it will start. This does imply we need to run this step as part of a new job. So you add a new job, give the job the name `staging30` and add the environment `staging30` that we configure in the gitHub Portal.

The configuration looks as follows:

![Configure Environment](images/image-environment30.png)

Ensure you define the dependency on `staging10` otherwise the job will be run in parallel. You create the sequence by defining dependencies between the jobs.

the code for this looks as follows:
  ```yaml
  staging30:
    runs-on: ubuntu-latest
    needs: staging10
    environment:
      name: 'staging30'
    steps:
    - name: Azure Login
      uses: azure/login@v1
      with:
        creds: ${{ secrets.AZURE_DEPLOY}}
    - name: TenPercent
      uses: Azure/cli@v1.0.7
      with:
        inlineScript: |
          az webapp traffic-routing set --distribution ${{env.slotname}}=30  --name ${{env.appname}} --resource-group ${{env.resourcegroup}}
```

### :arrows_clockwise: Step 10: Final step, VIP swap and clean up
Now that we know the application is doing ok we can move to the final step in the deployment. This is moving staging to production and removing the staging slot. For this we use again the Azure CLI and we use the command `az webapp deployment slot swap` and we provide it the inputs of the resource group, the application name and the slot name.
After we have run the VIP swap, all traffic is now going to the new web application and we can start to clean up. This entails the following steps:
 - Clear the Routing rules that are there. This is done with the Azure CLI command: `az webapp traffic-routing clear`
 - Delete the staging deployment slot. This is done with the Azure CLI command: `az webapp deployment slot delete`

The following code shows how the final steps look:

```yaml
VipSwap:
    runs-on: ubuntu-latest
    needs: staging30
    steps:
      - name: Azure Login
        uses: azure/login@v1
        with:
          creds: ${{ secrets.AZURE_DEPLOY}}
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
The overall workflow now looks as follows for your deployment:
![Deployment overview](images/deployment-overview.png)

### :floppy_disk: Step 11 Save and Commit
- After completing the workflow setup in your YAML configuration file, ensure that you save the changes and commit the file to your repository.
Since this workflow does not have an manual trigger and gets triggered by the creation of a release, you first need to create a new release that triggers this workflow. 

Go to the actions tab in the GitHub portal and go to the action that shows up in the left pane with the name: `create-and-release-web-apps`
and Manually trigger the workflow and see the CD workflow you just created now gets triggered the moment a release is created.

> Note, in the folder LabFiles you can find the completed workflow that contains all these steps. You can use this if you get stuck or want to clarify things that you can't find in the lab description.

# :alarm_clock: If Time Permits: Create reusable workflows
You have seen that the step for moving to 10% traffic and then to 30% traffic is more or less the same, only the variables and the name of the environment changed. In this Lab you are going to optimize the workflow so it uses a re-usable workflow and you improve the maintainability of the repository.
