Q1. How to solve the annoying package-lock.json which keeps changing in diff platforms or os?

A1. ref: https://dnasir.com/2018/02/12/solving-the-package-lock-json-integrity-discrepancy/

recap:
1. Ensure all team members use the same Node and NPM versions.
1. Revert any changes made to the package-lock.json file.
1. Delete the node_modules folder.
1. Run npm cache clean --force in terminal.
1. Run npm install.

Q2. How to deploy?

A2. https://az-projecta.herokuapp.com/

Buildpack v161
```
heroku git:remote -a az-projecta
git subtree push --prefix server heroku master
```

Q3. How to generate APIs documentation?

A3. from server/, run the cmd `apidoc -i routes/ -o public/apidoc/`