

This is my build notes page to help remind me of the steps I have gone through. Please do not use as a firm reference.

# Setup

Get all things up to date.

## Node

```ps1
nvm install latest

nvm use latest
```

## NPM

`npm install -g npm@latest`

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