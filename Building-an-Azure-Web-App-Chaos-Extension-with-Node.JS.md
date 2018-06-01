## Defining Chaos Extensions ##

Chaos extensions are meant to be small, modular components built to either start or stop a chaotic event. They're meant to be the pieces of logic that directly interact with targeted cloud resources. 

## Getting Started: Building the WebApp Chaos Extension ##

This is a simple chaos extension meant to target an Azure web app. There are two JavaScript files here: one that starts a chaotic event (shuts down a web app) and one that stops a chaotic event (restarts the web app). 

To start, create two folders - one labeled 'start' and the other labeled 'stop'.

### Package Dependencies ###

We recommend installing the `azure-chaos-fn` package. It offers helpers that allow extension authors to more quickly and easily build their own extensions without concerning themselves with the communication details with the orchestrator. The npm package page can be found [here](https://www.npmjs.com/package/azure-chaos-fn).

```
npm i --save azure-chaos-fn
```

Additionally, we'll need a means of interacting with the Azure Web App Service. This functionality has been wrapped up in a npm package as well:

```
npm i azure-arm-website
```

### Starting Chaotic Events ###

In your 'start' folder, create a new `index.js` file. This is where we'll build the part of the extension that induces chaos upon an Azure Web App. In the file, we'll need to reference the 2 dependencies we installed: the `azure-chaos-fn` package to manage the token and the Azure resource and the `azure-arm-website` package to interact with the specified web app.

```javascript
const chaosFnUtility = require('azure-chaos-fn');
const webSiteManagementClient = require('azure-arm-website');
```

Next, we'll need a function that explicitly stops a web app in a given Azure subscription and resource group using the `webSiteManagementClient`. 

```javascript 
function stopWebSite(credential, subscriptionId, resourceGroupName, resourceName, logger) {
    const client = new webSiteManagementClient(credential, subscriptionId);
    logger(`Stopping web app ${resourceName} in resource group ${resourceGroupName}`);
    return client.webApps.stop(
        resourceGroupName,
        resourceName
    );
}
```
 
The parameters this function requires can be satisfied by using the `chaosFnUtility` we declared earlier. Here, the `accessTokenToCredentials` and `resourcesToObjects` functions act as helpers to give the us objects with the proper resource and credential information. Since `resourcesToObjects` returns a collection of objects, we map those to each of their relevant parameter in the `stopWebSite` function we created. 

```javascript
module.exports = function (context, req) {
    context.log('Beginning start of chaos event');

    context.log('Stopping websites');
    const credential = chaosFnUtility.parsers.accessTokenToCredentials(req);
    const resources = chaosFnUtility.parsers.resourcesToObjects(req);
    Promise.all(resources.map(resource => stopWebSite(
            credential,
            resource.subscriptionId,
            resource.resourceGroupName,
            resource.resourceName,
            context.log
    )))
        .then(() => {
            context.log('Completed stopping websites');
            context.done();
        })
        .catch(err => {
            context.log('Error stopping websites');
            context.log(err);
            context.done();
        });
};
```

And we've done it! We've just written a chaos extension! Find the full source file without comments [here](https://github.com/trstringer/azure-chaos-fn-webapp-startstop/blob/master/start/index.js).

### Stopping Chaotic Events ###

The process to build an extension to stop a chaotic event is virtually the same, but with one key change. In this case, we would create an `index.js` file in the 'stop' folder and instead would call the `webApps.start` function. 

### Extensions As Azure functions ###

As they exist now, chaotic extensions may live as Azure Functions that may be run via any of their offered [triggers](https://docs.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings) (http, timers, ad hoc, and various Azure-supported sources). This would allow the developer to run these functions on-demand under a series of different conditions. In order to create one of these, please visit the [Azure Function Quickstart](https://docs.microsoft.com/en-us/azure/azure-functions/functions-create-first-azure-function) section of the Microsoft documentation. 

