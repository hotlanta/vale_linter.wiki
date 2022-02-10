1. Run command `choco install vale`

   **Note Run Windows Powershell as an Admin!**

   For more details, see [Vale installation instructions](https://docs.errata.ai/vale/install).
    
    If you don't have chocolatey (choco) installed, then follow these instructions: [Instructions to install chocolatey](https://chocolatey.org/install)

2. Copy [Vale styles folder](https://github.com/hotlanta/vale_linter/tree/main/styles) to your local repo and modify as needed. The styles found here are based on the HPE style guide, plus spell checker, spelling exceptions, and some common sense styles (base folder).
    
3. Copy [.vale.ini](https://github.com/hotlanta/vale_linter/blob/main/.vale.ini) file to your local repo and modify as needed. This is the Vale configuration file.
    
    **Note**  Typical elements to modify:
    - Modify the element `StylesPath = ../vale_linter/styles`with the location of where you have saved the styles folder. Location reference can either be relative or absolute.
    - Modify this element: `[*.dita]` to `[*.md]`, `[*.rst]`, `[*.xml]`, `[*.txt]`, `[*.html]`, `[*.adoc]`, or even `[*.*]`.
    - See [Vale usage](https://github.com/hotlanta/vale_linter/wiki/Vale-usage) for other useful configuration settings

# Configuring your system

1. Editing Environment Variable -- under the "Path" variable add the paths to the necessary Vale files

- Example:

  ![env_var_1](https://github.com/hotlanta/vale_linter/blob/main/images/environment_variables.png)