1. Installation of Vale on VS Code

- install vale-vscode via [Marketplace](https://marketplace.visualstudio.com/items?itemName=errata-ai.vale-server)
- set [vale.core.useCLI](https://github.com/errata-ai/vale-vscode#settings) to true in the extension settings (Preferences > Extensions > Vale > Use CLI)
- restart VS Code (recommended).
- go to Extensions -> Vale -> Settings and complete the settings for using CLI and indicating where your .vale.ini and vale.exe files are located.

  Example:

  ![vscode_config_1](https://github.com/hotlanta/vale_linter/blob/main/images/vscode_config_1.png)
  ![vscode_config_2](https://github.com/hotlanta/vale_linter/blob/main/images/vscode_config_2.png)

2. [Integration with Atom text editor](https://atom.io/packages/atomic-vale)
   
   **Note** This package may also be needed: [Base Linter](https://atom.io/packages/linter)

3. Integration with Oxygen Author XML terminology checker add-on [(Installation instructions)](https://www.oxygenxml.com/doc/versions/24.0/ug-editor/topics/terminology-checker-addon.html)

- Add the terminology checker file to the folder containing your Vale linter \*.yml files

  ![term_checker_1](https://github.com/hotlanta/vale_linter/blob/main/images/terminology_checker_file.png)
- Select the correct Terminology folder: Preferences->Plugins->Terminology Checker

   - Example:

  ![term_checker_2](https://github.com/hotlanta/vale_linter/blob/main/images/terminology_checker.png)
- **Note** Oxygen Author XML will have some error messages from using the Vale _.yml files. These error messages are because only certain _.yml files are supported. These error messages can be ignored. In the next version of Oxygen Author XML these _.yml files should be supported. The following type of Vale \*yml files are curently supported:

  - Supported Vale scopes: heading, table.header, table.cell, list, paragraph, code, strong, emphasis.
  - Supported Vale extension points: Existence, Substitution, Occurrence, Repetition, Conditional.
  - For further updates on Vale support, check [Using Vale Rules with the Terminology Checker](https://www.oxygenxml.com/doc/versions/24.0/ug-editor/topics/terminology-checker-addon.html#terminology-checker-addon__section_ov1_kjc_mnb)