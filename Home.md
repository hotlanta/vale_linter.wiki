Welcome to the Vale linter wiki!

1. [Vale linter installation (CLI) and system configuration](https://github.com/hotlanta/vale_linter/wiki/Vale-linter-installation-and-system-configuration)

2. [Vale integration with other interfaces](https://github.com/hotlanta/vale_linter/wiki/Vale-integration-with-other-interfaces)

3. Running Vale on an individual file or folder: [Vale usage](https://github.com/hotlanta/vale_linter/wiki/Vale-usage)

4. [Online tool for building Vale rules](https://github.com/hotlanta/vale_linter/wiki/Online-tool-for-building-Vale-rules) -- Use if you need to create or update \*.yml files to check for additional conditions.

5. Review / Vale linter automation

   a. [Automating Vale linter checks with lefthook](https://github.com/hotlanta/vale_linter/wiki/Automating-Vale-linter-checks-with-lefthook)

   b. [Vale usage with a continuous integration (CI) service](https://docs.errata.ai/vale/install#using-vale-with-a-continuous-integration-ci-service)

   c. [Vale GitHub action](https://github.com/errata-ai/vale-action).

6. [Understanding the Vale command line tool output](https://github.com/hotlanta/vale_linter/wiki/Understanding-the-Vale-command-line-tool-output)

7. If Vale was installed on your machine using the choco command, then to update Vale to a new release run the command `choco upgrade vale`.

8. Vale rules in this repo were built to follow the [HPE Style Guide](https://brandcentral.hpe.com/brand-central/content/writing-style)

   Rules used to convert the HPE Style Guide were based on YAML styles that can be found in these locations:

   - <https://github.com/topics/vale-linter-style>
   - <https://github.com/errata-ai/styles>

   **Note** Some styles have been modified from their original version.

9. Extension points

| **Check**                                                       | **Implementations** |
|-----------------------------------------------------------------|---------------------|
| [existence](https://errata-ai.github.io/vale/styles/#existence) | HPE: AM_PM.yml, Ampersands, Begin_sentence.yml, But.yml, Capitalize_file_extensions.yml, Dates_ordinal.yml, Dates.yml, Directional_language.yml, Disabilities.yml, EmDash.yml, EnDash.yml, Ensure.yml, Exclamation.yml, Heading_capitalization.yml, headingPunctuation.yml, HPE_a_an.yml, HPE_Ellipses.yml, HPE_hyphen.yml, Indefinite_modifiers.yml, Jargon.yml, MeaningfulLinkWords.yml, MeaningfulWords_colors_shapes.yml, Negative_numbers.yml, Numbers_ranges.yml, Numeric_dates, Passive.yml, Person.yml, Prepositions_end_sentence.yml, Prepositions.yml, Quote_punctuation.yml, Semicolons.yml, Slash.yml, Spaces.yml, Tense.yml, Time_ranges.yml, Units_space, Wordiness,yml <br/><br/> Base: Capitalize_list_start.yml, Customer_names.yml, Empty_reference.yml, So.yml, Validate_wordiness.yml |
| [substitution](https://errata-ai.github.io/vale/styles/#substitution) | HPE: 24_7.yml, above_below.yml, Advice_advise.yml, Appendixes, HPE_Avoid.yml, Backup.yml, British.yml, Contractions.yml, End_user.yml, Gender.yml, HPE_name.yml, HPE_possessive.yml, InclusionCultural.yml, InclusionOther.yml, Latin.yml, Logon_login.yml, Noon_midnight.yml, Numbers.yml, Please.yml, Positive.yml, Pull_down.yml, Redundant.yml, Setup.yml, Should.yml, Terms_ignorecase_false.yml, Terms_ignorecase_true.yml, Very.yml, Word_choice.yml, Zero.yml <br/><br/> Base: Backend.yml, Term_Consistency_yml, Typography.yml  | 
| [occurrence](https://errata-ai.github.io/vale/styles/#occurrence) | Commas_morethanthree.yml, Sentence_length.yml |
| [repetition](https://errata-ai.github.io/vale/styles/#repetition) | Repetition.yml |
| [consistency](https://errata-ai.github.io/vale/styles/#consistency) | Consistency.yml |
| [capitalization](https://errata-ai.github.io/vale/styles/#capitalization) | Capitalization.yml |
| [readability](https://errata-ai.github.io/vale/styles/#readability) | N/A |
| [conditional](https://errata-ai.github.io/vale/styles/#conditional) | HPE: Acronyms_abbreviations.yml  <br/><br/> Base: UnexpandedAcronyms.yml |
| [spelling](https://errata-ai.github.io/vale/styles/#spelling) | Spelling.yml |

10. [How to contribute](https://github.com/hotlanta/vale_linter/wiki/How-to-contribute)