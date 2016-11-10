Learn how to use yarn in few simple steps.

## Installation
```
npm install yarn -g
```

## Usage
Run the following command to install package.json dependencies (replaces npm install):
```
yarn
```
You can also update a package in the same syntax, just use `update` instead of `add`.
Same goes for `remove`.

Add a package as dependency (replaces npm install <pkg_name> --save):
```
yarn add <pkg_name>
```

Upgrade all dependencies:
```
yarn upgrade
```

Useful flags:
```
--dev --peer --optional
```

## Behind the scenes
Yarn will add a file called yarn.lock.  
This file helps the `yarn` command to install the packages by their *exact* versions, as opposed from the normal behavior of `npm` which is to try to update packages according to unbreaking changes, which sometimes causes problems because of developers mistakes.  
Also, yarn is much faster than `npm`.