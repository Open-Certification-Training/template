# Template 

This repository contains practice questions for the Open Training Certification Project. 

Exam Name: Example

Exam Version: Example v2026

Project Status: In Development | Released | Archived  

## How to use 
This repository is designed to be used with web or mobile app clients, such as: 
- iOS: TODO Repo Link / App Store Link
- Android: TODO Repo Link / Play Store Link
- Web: TODO Repo Link / Live Site Link

## Contributions 
Outside contributions are welcome 

## Repository layout

- `EXAM-VERSION/` contains the question content.
- `schema.json` defines the question format.
- `.github/workflows/` contains the pull request workflows.
- [`.github/quality/`](.github/quality/README.md) contains the quality-check dependencies, scripts, tests, and spelling configuration.

## Domain and subsection scope

A domain or subsection folder can include a [scope.jsonld example](EXAM-VERSION/en/DOMAIN-ID-Domain-Name/OBJECTIVE-ID/scope.jsonld) describing what learners should be able to do. The folder path supplies the exam version, language, domain, and numbered objective. Each file follows the [scope schema](schemas/scope.schema.json) and uses [Schema.org](https://schema.org/LearningResource) vocabulary.

- Use `hasPart` for skills. Give each skill a short `name` and list observable learning objectives in `teaches`.
- Use `mentions` for acronyms. Put the expanded term in `name`, the acronym in `alternateName`, and an optional definition in `description`.

A file may contain skills, acronyms, or both. For a subsection, read its scope together with its parent domain’s scope. Define shared material once in the domain and put skills or terms specific to the subsection beside its questions.

## Quality checks

With Node.js 22 or newer, run these commands from the repository root:

```sh
npm --prefix .github/quality ci --ignore-scripts
npm --prefix .github/quality run validate:json
npm --prefix .github/quality run check:json
npm --prefix .github/quality test
```

See the [quality tooling guide](.github/quality/README.md) for formatting fixes and spelling checks.

## License 
Content is available for use under the MIT License.
