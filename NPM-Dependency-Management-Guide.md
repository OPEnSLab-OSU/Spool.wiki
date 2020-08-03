# NPM Vulnerabilities
Occasionally there are security vulnerabilities in the npm packages that you install. You can find them by running _npm audit_ from the command line:
![](images/NPM/npm-audit.jpg)
![](images/Getting-Started/Click-Dashboard.png)


Npm audit is also run in the background with _npm install_, so you will see something like this when you first install the modules (though hopefully not as many vulnerabilities) and/or when you run _npm audit_.


You can fix many vulnerabilities by running _npm audit fix_ from the command line. This command by default only fixes semver-compatible changes, so it might not fix everything but it is also unlikely to create changes that will break your project. To learn more you can check out: https://docs.npmjs.com/auditing-package-dependencies-for-security-vulnerabilities. 
After running _npm audit fix_, you will see a summary report like this:
![](/images/NPM/npm-audit-fix.png)
![](images/Getting-Started/Click-Dashboard.png)

# NPM Updates

When npm packages are updated on the open source repository, they are not automatically updated on your personal repository. To get to the latest version of the dependencies, you can run _npm update_. This command will update all packages in the node_modules directory to the latest available stable version. (On the other hand, _npm install_ - which is very similar - will install every module which is listed in package.json).

However, _npm update_ doesn’t automatically update the package.json file to reflect that the versions of the updated modules have changed, which is a problem because these changes won’t persist in your GitHub repository or in case your node_modules is accidentally deleted.

Helpful npm packages to use (install these using npm install -g <package-name>):
### npm-check-updates
* Running _npm-check-updates_ on the command line will identify and display each module with an available update with its current version and the latest version. The latest version is color-coded - green = patch upgrade, cyan = minor upgrade, and red = major upgrade.
* Running ncu -u will actually update the package.json file with the latest versions of each listed module. Then you’ll need to run npm install to update your node_modules to match the package.json.
* For more information about this package, check out the documentation: https://www.npmjs.com/package/npm-check-updates

### npm-check
* Running _npm-check_ determines and displays dependencies which are outdated (similar to npm-check-updates), incorrect, and/or unused. It also provides a helpful link to the documentation for each listed module.
* This can be useful when inheriting the project or making major changes to any components to see if it is possible to eliminate unused dependencies and make the project as small and efficient as possible.
* For more information about this package, check out the documentation: https://www.npmjs.com/package/npm-check
