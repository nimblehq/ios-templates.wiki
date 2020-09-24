# Goal
The goal is to standardize the file organization in a project. In order to keep all projects in alignment, please arrange the folder structure similar to the following organization.

# Standard file organization

```
ROOT
├─ README.md
├─ Design 
├─ Sources
   ├─ Application
     ├─ AppDelegate
     ├─ Constants
     ├─ Entitlements
     ├─ Localizations
     ├─ Resources
   ├─ Extensions
   ├─ Models
   ├─ Modules
   ├─ Protocols
   ├─ Services
      ├─ Network
      ├─ ...
   ├─ Utilities
      ├─ Logger
      ├─ ...
   ├─ Views
├─ Tests
   ├─ Unit Tests
      ├─ 
      ├─ Modules
   ├─ UI Tests
```

### README.md

It is good to provide developers an overview of the whole project. For example:

- What we do
- What is the main feature of the project
- How to set up the project

This `README.md` file is optional.

### Design

// stuffs related to views that's shared among projects, move it to NimbleExtension?

### Sources

   ├─ Application
     ├─ AppDelegate
     ├─ Constants
     ├─ Entitlements
     ├─ Localizations
     ├─ Resources
   ├─ Extensions
   ├─ Models
   ├─ Modules
   ├─ Protocols
   ├─ Services
      ├─ Network
   ├─ Utilities
      ├─ Logger // For example
   ├─ Views // custom or common views that belongs to the project

### Tests

   ├─ Unit Tests // could perhaps create subdirectory for Modules, Services...
   ├─ UI Tests
