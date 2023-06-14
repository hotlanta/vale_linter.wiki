**Consider extending styles when:**

* A necessary rule is missing.

* The current rule generates false positives with severity error or warning. The severity suggestion intentionally appear when the context is unsure: don’t consider these occurrences as false positives.

* The rule message is inaccurate or misleading.

**Consider the best approach:**

* Extending styles in the common repository

* Extending style specific to the project

**Procedure**

Edit the `vale_linter/styles/<style>/<StyleName>.yml` file and add the missing word. Remember the [Git forking workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow).

**Verification**

Run the vale command on a content file containing the word triggering the edited rule.

```
   cd <project_directory>
   vale <filename>
```

**Additional resources**

* [Vale documentation - Styles](https://vale.sh/docs/topics/styles)
* [Regex](https://regex101.com/)
* [Online tool for building Vale rules](https://github.com/hotlanta/vale_linter/wiki/Online-tool-for-building-Vale-rules) -- Use if you need to create or update \*.yml files to check for additional conditions.