

This is my build notes page to help remind me of the steps I have gone through. Please do not use as a firm reference.

# Setup

Get all things up to date.

## Node

```ps1
nvm install latest

nvm use latest
```

## NPM

Update NPM to latest

`npm install -g npm@latest`

## Azure Static Web Apps CLI

Install latest Static Web App CLI

```
npm install -g @azure/static-web-apps-cli
```

## Winget

```
# Lst apps that have upgrades

winget list --upgrade-available

winget upgrade Git.Git
winget upgrade Microsoft.Azd


```



# Install latest React

```
npm install react@latest react-dom@latest
```


# Refernces

- [Quickstart: Building your first static site with the Azure Static Web Apps | Microsoft Learn](https://learn.microsoft.com/en-us/azure/static-web-apps/getting-started?tabs=vanilla-javascript)
- [Azure Static Web Apps - Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurestaticwebapps)