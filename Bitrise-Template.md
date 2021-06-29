## Workflows and Steps
Out of the box the Bitrise Template has the following workflows and steps:

| validate | deploy_uat | deploy_staging | deploy_appstore |
| --- | --- | --- | --- |
| Activate SSH key | Activate SSH key | Activate SSH key | Activate SSH key |
| Git Clone Repository | Git Clone Repository | Git Clone Repository | Git Clone Repository |
| Bitrise.io Cache:Pull | Bitrise.io Cache:Pull | Bitrise.io Cache:Pull | Bitrise.io Cache:Pull |
| Do anything with Script step | Do anything with Script step. | Do anything with Script step | Do anything with Script step |
| Run CocoaPods install | Fastlane Match. | Fastlane Match | Fastlane Match |
| Xcode Test for iOS | Certificate and profile installer | Certificate and profile installer | Certificate and profile installer |
| Bitrise.io Cache:Push | Run CocoaPods install | Run CocoaPods install | Run CocoaPods install |
| | Xcode Test for iOS | Xcode Test for iOS | Xcode Test for iOS |
| | Set Xcode Project Build Number | Set Xcode Project Build Number | Set Xcode Project Build Number |
| | Xcode Archive & Export for iOS | Xcode Archive & Export for iOS | Xcode Archive & Export for iOS |
| |  Firebase App Distribution | Firebase App Distribution | Deploy to iTunes Connect - Application Loader |
| | Firebase dSYM Upload | Firebase dSYM Upload | Firebase dSYM Upload |
| | Bitrise.io Cache:Push | Bitrise.io Cache:Push | Bitrise.io Cache:Push |

## Enviroment Variables and Secrets
### App Evironment Variables
* BITRISE_PROJECT_PATH (e.g., ExampleApp.xcodeproj or ExampleApp.xcworkspace incase you're using CocoaPods).
* TEAM_ID (e.g., T3T4E84AX9).
* MATCH_REPO_URL (e.g., git@github.com/nimblehq/fastlane-match.git).
* INFO_PLIST_PATH (e.g., ./ExampleApp/Info.plist).
### Workflow Evironment Variables
All four workflows have their own following variables: 
* BUNDLE_ID (e.g., com.nimblehq.exampleApp)
* BITRISE_SCHEME: Your build scheme in Xcode (e.g., ExampleApp UAT, ExampleApp Staging, or ExampleApp)

_Depend on which workflow, the value of those variables may different from other workflows._
### Secrets
* APPLE_ID
* APPLE_PASSWORD
* APPLE_APP_SPECIFIC_PASSWORD
* MATCH_PASSWORD
* FIREBASE_APP_ID 
> _You will find it in your Firebase app's Project Settings > General tab._
* FIREBASE_CI_TOKEN 
> _Please follow the instructions in this [link](https://firebase.google.com/docs/cli) to get your Firebase CI Token._
## Installation
1. Copy `bitrise.yml` in `/resouces/CICD/Bitrise` to the root folder of the new project.
2. Make sure the option where the `bitrise.yml` locate is set to `Store in app repository`.
>![](https://github.com/nimblehq/ios-templates/blob/feature/101-Bitrise-template/resources/images/CICD/bitrise-file-location.png)
3. Provide all the required variables and secrets.
> Final project folder structure:

```
ROOT
├─ ExampleApp.xcworkspace
├─ bitrise.yml
├─ ...
```
