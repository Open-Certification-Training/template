# Practice question dataset template

Use this template to build an exam question bank for the Open Certification Training Project.

- **Exam Name:** Basic Mathematics
- **Exam Version:** EXAM-VERSION
- **Project Status:** In Development

You can practice with published datasets at [CertPrep](https://certprep.org/) and contribute questions through the [Workshop](https://workshop.certprep.org/).

## Start a dataset

1. Rename `EXAM-VERSION` to your exam code and update `questionDirectories` in [the quality configuration](.github/quality/package.json). List each exam version as a separate top-level folder.
2. Replace the example content. Use one folder per language and start domain and objective folder names with their outline numbers followed by a hyphen.
3. Add at least one question file per exam version. Run the quality checks below before opening a pull request.

## Repository layout

```text
EXAM-VERSION/
  en/
    exam.json
    glossary.json
    equipment.json
    1.0-Number-Sense/
      1.1-Divisibility/
        scope.json
        even-numbers.json
      1.2-Common-Factors/
        scope.json
        factors.json
```

The path determines the format. You can start with questions alone and add reference files as needed.

| File | Contents |
| --- | --- |
| [exam.json](schemas/exam.schema.json) | Exam identity, domains and objectives. Objective IDs must be unique across the outline. If you include weights, give every domain a percentage and make the total 100. |
| [glossary.json](schemas/glossary.schema.json) | Shared terms for one language. Entries marked `officialAcronym: true` need an abbreviation and source page. |
| [equipment.json](schemas/equipment.schema.json) | Suggested practice resources grouped by category, with the page where the guide lists them. |
| [scope.json](schemas/scope.schema.json) | One objective's topics and assessable outcomes. Use stable topic IDs, optional `parents` for outline headings and `terms` for glossary IDs. |
| [Other JSON files](schema.json) | Nonempty question arrays. Each question needs `questionText`, `answerOptions` and `correctAnswers`. Use zero-based answer indexes, either a single index or an array. |

## Link questions to the outline

The objective folder identifies the primary objective. In [factors.json](EXAM-VERSION/en/1.0-Number-Sense/1.2-Common-Factors/factors.json), the first question asks which common factors are even. Its `topics` list points to `common-factors` in the neighboring [scope.json](EXAM-VERSION/en/1.0-Number-Sense/1.2-Common-Factors/scope.json). Its `secondaryObjectives` list adds divisibility (`1.1`) because the question also tests even numbers.

Both fields are optional. A topic reference needs a local scope. A secondary objective must differ from the primary objective and appear in the same language's outline. If there is no `exam.json`, the validator uses the objective folders containing JSON files instead.

## Quality checks

Run these commands from the repository root with Node.js 22 or newer.

```sh
npm --prefix .github/quality ci --ignore-scripts
npm --prefix .github/quality run validate:json
npm --prefix .github/quality run check:json
npm --prefix .github/quality test
```

## License

Content is licensed under [Creative Commons Attribution 4.0 (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
