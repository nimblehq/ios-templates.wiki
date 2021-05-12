Use GitHub Actions template to start a new project with GitHub Actions as the CICD tool. 

Out of the box, the template contains the following workflows:

### deploy_firebase

- Static code linter,
- Match,
- Unit tests,
- UI tests,
- Deploy to Firebase Distribution

### deploy_AppStore

- Static code linter,
- Match,
- Unit tests,
- UI tests,
- Deploy to iTunes Connect

## Install

1. Copy `fastlane` folder in `/resouces/CICD` to the new project 

```
mkdir fastlane
cp -r /resources/CICD/fastlane {new project}/fastlane
```

2. Clone https://github.com/nimblehq/ios-fastlane/tree/master/fastlane to inside `fastlane` folder in the new project.

3. Create folder `.github/workflows` at the root of the project

```
mkdir {new project}/.github/workflows
```

4. Copy `deploy_AppStore.yml` inside `/resources/CICD/GithubActions` to `.github/workflows`.

```
cp -r /resources/CICD/GithubActions {new project}/.github/workflows
```

5. Modify the files with project's values:
- fastlane/Matchfile
- fastlane/Constants/Constants.rb

Final project folder structure:
```
ROOT
├─ TheBestApp.xcworkspace
├─ fastlane
   ├─ Appfile
   ├─ Fastfile
   ├─ Matchfile
   ├─ Pluginfile
   ├─ Constants
      ├─ Constants.rb
   ├─ Managers
      ├─ BuildManager.rb
      ├─ ...
├─ .github
   ├─ workflows
      ├─ deploy_appStore.yml
├─ ...
```
6. Provide SECRETS noted in `yml` file in [Github Project's Setting](https://docs.github.com/en/actions/reference/encrypted-secrets)

[App Store API Key](https://docs.fastlane.tools/app-store-connect-api/)