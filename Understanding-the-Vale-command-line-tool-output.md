1. Command line columns in VS Code

   ![probview_var_3](https://github.hpe.com/eric-szegedi/vale_linter/blob/main/images/vscode_open_problemsview_v2.png)

   **First column**
   The alert level icon, such as error, suggestion, or warning.

   **Second column** **Code**
   The name of the style and of the rule, such as: `HPE.Commas_morethanthree`.

   **Third column** **Message**
   The rule message, such as: _More than 3 commas!_

   **Third column** **File**
   The line and column number of the issue, such as: `[Ln3, Col 114]`

   **Fourth column** **Source**
   
2. Vale alert levels

   **error**
   Fix the language error. This alert level includes spelling errors, which frequently happen on products and tools names. In that case, consider creating a project specific vocabulary by modifying the accept.txt and/or reject.txt files under the folder `Vocab\spelling_exceptions`.

   **warning**
   Consider fixing the reported message.

   **suggestion**
   Verify the usage depending on the context. Content containing suggestions is fine.