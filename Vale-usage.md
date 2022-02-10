# Vale linting
To lint using Vale, open Command Prompt or a Terminal session in VS Code and go to the repo where you have the files that you want to lint: 
1. checking an **individual file**: `vale file_1.dita`
2. checking all files in a **folder**: `vale <folder name (include path if necessary)>`
3. see [Automating Vale linter checks with lefthook](https://github.com/hotlanta/vale_linter/wiki/Automating-Vale-linter-checks-with-lefthook)

# Configuration settings
1. Change a rule's severity level: 

    In the .vale.ini file underneath the style you can set the severity level of the rule. Each rule has to be set individually. Also the severity level can be set for each style. The accepted values are `suggestion`, `warning`, and `error`.
    
    For example: `HPE.Numbers = warning`

2. Individual rules can be disabled:

    Each rule has to be set individually and for each style. The accepted values are `NO` and `YES`.

    For example: `HPE.Numbers = NO`

3. More configuration settings can be found on [Vale's website](https://docs.errata.ai/vale/config).