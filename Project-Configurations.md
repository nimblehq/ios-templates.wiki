# Goal 🏆

To define a set of configurations that can be adopted for all projects.

Included in this document:

- Terminologies and topics related to project configurations
- Define basic targets, schemes, build settings options, etc for a project

# Content 🧰

## Targets

A target specifies a product to build, such as an iOS, watchOS, or macOS app. 

When you create a project from a template, targets are added automatically. 

If you choose Unit and UI tests when creating a project, the project includes targets for the main app and the test apps.

The recommended targets that we should have in a project:

- ProjectName
- ProjectNameUnitTests
- ProjectNameUITests

## Schemes

A scheme is a collection of settings that specify the **targets** to build for a project, the **build configuration** to use, and the executable **environment** to use when the product is launched. 

The recommended schemes that we should have in a project:

- ProjectName
- ProjectName Staging
- ProjectName SIT (optional)
- ProjectName UAT

Note: In the following parts, we will skip SIT scheme.

### About SIT and UAT

SIT and UAT are two different testing levels of application testing.

- SIT (System Integration Testing) is responsible for testing the interfaces between the components and interactions to various parts of the systems like hardware, software (operating system and file system), and interfaces among systems.
- UAT (User Acceptance Testing) is a validation testing performed from the end-user where user requirements and business-related processes are checked to find whether the system can be accepted or not.

The differences between SIT and UAT will be described in the following comparison chart:
|  | SIT | UAT |
|-|-|-|
| Focus on | Interface between the modules | Requirement with the user’s point of view |
| Performed by | Developers and testers | Customers and end-users |
| General issue | Data flow, control flow, etc. | Functionality issues or non-working features according to the requirements |

### Should we add SIT or UAT or both?

- The UAT seems to be enough for testing a project.

## About Configurations and Build Configurations in Schemes

We can build a scheme with different Build Configuration.

Initially, there are 2 basic configurations for a project generated automatically by Xcode, which are:

- Debug
- Release

But these configurations are not enough for our development.

![img](https://github.com/nimblehq/ios-templates/blob/develop/resources/images/project-config/default-build-configurations.png?raw=true)

To add/remove these Build Configuration, configure Project’s Configuration

![img](https://github.com/nimblehq/ios-templates/blob/develop/resources/images/project-config/default-configurations.png?raw=true)

### What should we add for Configurations?

Notes:

- We should change `Debug` Configuration to `Dev` Configuration to avoid misunderstandings.
- We should change `Release` Configuration to `Production` Configuration to avoid misunderstandings.

- The recommended Configurations we should have is:
  - Dev Staging
  - Staging
  - Dev UAT
  - UAT
  - Dev Production
  - Production

## About Custom Flags

It is nice to have different flags to distinguish each configuration from the others.

Xcode provides a build setting named `Active Compilation Conditions` for passing conditional compilation flags to the Swift compiler.

![img](https://github.com/nimblehq/ios-templates/blob/develop/resources/images/project-config/default-custom-flags.png?raw=true)

### Which flag should we add?

- The recommended Custom Flags we should have is:
  - DEBUG
  - UAT
  - Staging
  - Production

- We should add Custom Flags for Configuration like the following table:

| Configurations / Custom flags | DEBUG | UAT | Staging | Production |
|---|---|---|---|---|
| Dev UAT | x | x |  |  |
| UAT |  | x |  |  |
| Dev Staging | x |  | x |  |
| Staging |  |  | x |  |
| Dev Production | x |  |  | x |
| Production |  |  |  | x |

### How we use the custom flags in our code:

Example: Specific a value based on the environment:

```swift
enum Environment {
    static func based<T>(staging: T, uat: T, production: T) -> T {
        #if PRODUCTION
        return production
        #elseif UAT
        return uat
        #else
        return staging
        #endif
    }
    ...
}
```

Example: By using these flag, we can add some utilities which help us debugging our application, such as Settings Bundle for Dev Configurations only.

```swift
#if DEBUG
    setUpSettingsBundle()
#endif
```

## About *.xcconfig files

A Configuration Settings File also known as a build configuration file or xcconfig file, is a plain text file that defines and overrides the build settings for a particular build configuration of a project or target. 

This type of file can be edited outside of Xcode and integrates well with source control systems. Build configuration files adhere to specific formatting rules, and produce build warnings if they do not.

Because we have different settings for each environment (such as keys, tokens, endpoints, Info.plist file paths, etc.) we can define them in different *.xcconfig files.

## About Settings Bundle

- Should enable this function for DEV and Beta (optional)
- Some use cases for using Setting Bundle:
  - Change endpoints without changing the source code
  - Add a list of custom credentials
  - Change value for A/B testing
  - …

## dSYM file in Debug Information Format 

Basically, the dSYM file (Debug Symbol file) is used to de-obfuscate stack traces from crashes happening on the production app. 
The dSYM files store the debug symbols for your app. Then services (like Crashlytics) use the dSYM files to replace the symbols in the crash reports with the originating locations in your source code. So the crash reports will be readable and make sense. 
Go to Build Setting → Debug Information Format, you can see that by default the release builds store the debug symbols with a dSYM file. 
A benefit of using the dSYM is reducing the binary size. You can read more about it in the technical note [TN2151](https://developer.apple.com/library/archive/technotes/tn2151/_index.html).

![img](https://github.com/nimblehq/ios-templates/blob/develop/resources/images/project-config/default-dsym.png?raw=true)

We should include the dSYM file for Beta and Production only.

| | Included dSYM |
|---|---|
| Dev UAT |  |
| UAT | x |
| Dev Staging |  |
| Staging | x |
| Dev Production |  |
| Production | x |

## Enable Bitcode

We should enable build with bitcode for Production only.

| | Enable Bitcode |
|---|---|
| Dev UAT |  |
| UAT |  |
| Dev Staging |  |
| Staging |  |
| Dev Production |  |
| Production | x |

# Where to go from here 🚥

Some topics should be concerned to make a better project configuration:

- App Transport Security (ATS)
- Warning build time