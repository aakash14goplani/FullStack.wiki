A lot of problems are solved by making sure you're using the latest version of NodeJS, npm and the CLI itself.

**Updating NodeJS**: Go to `nodejs.org` and download the latest version - uninstall (all) installed versions on your machine first.   

**Updating npm**: `npm install -g npm`   

**Updating the CLI**: 
```
npm uninstall -g angular-cli @angular/cli 
npm cache clean 
npm install -g @angular/cli
```

[stack overflow thread](https://stackoverflow.com/a/39602646)