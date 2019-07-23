1. Creation of a new project takes forever (longer than 3 minutes)
   * That happens on Windows from time to time => Try running the command line as administrator
   * Or follow these [steps](https://stackoverflow.com/a/40253805)

2. You get an EADDR error (Address already in use)
   * You might already have another `ng` serve process running - make sure to quit that or use `ng serve --port ANOTHERPORT` to serve your project on a new port

3. My changes are not reflected in the browser (App is not compiling)
   * Check if the window running `ng serve` displays an error. If that's not the case, make sure you're using the latest CLI version and try restarting your CLI

4. `npm WARN npm npm does not support Node.js v9.1.0`
   * It turns out that the current installed npm is not compatible with the new node and has a hard time updating. The solution is to uninstall npm: `npm uninstall -g npm`

5. `Template parse errors: Can't bind to 'colspan' since it isn't a known native property`
   * As the message says, the `<td>` element does not have a `colspan` property. This is true because `colspan` is an attribute and `colSpan`, with a capital S, is the corresponding property. **Interpolation and property binding can set only properties, not attributes**.

6. `Error: ExpressionChangedAfterItHasBeenCheckedError`
   * <>
```js
/* Error */
  getServerStatus() {
    return this.serverStatus; // one time initialization in constructor to avoid error below
    return Math.random() > 0.5 ? 'Online' : 'Offline'; // Error: ExpressionChangedAfterItHasBeenCheckedError
  }

/* Correct */
  constructor() {
    this.serverStatus = Math.random() > 0.5 ? 'Online' : 'Offline';
  }
  getServerStatus() {
    return this.serverStatus; // one time initialization in constructor to avoid error below
  }
```

7. Adding `.json` files in `.gitignore`
   * Don't forget to add `package.json`, `package-lock.json` and `angular.json` to `.gitignore` file. These are package and system dependent files. Every system may have different versions installed, so making a pull/push request will result into merge conflict.
   * If you have shared these files and want to remove them from git, follow these [steps](https://stackoverflow.com/a/21477287). Run them in Git bash with admin rights.   