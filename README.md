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
