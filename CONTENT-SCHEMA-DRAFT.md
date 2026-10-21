# Content Schema Specification

**Project:** Open Certification Training Project  
**Status:** Draft  
**Version:** 0.1.0

## 1. Purpose

This specification defines how certification training content is organized and represented in the Open Certification Training Project.

The goal is to establish a consistent, machine-readable content model that supports:

- Search engine discoverability.
- Large language model (LLM) agents and other AI-powered tools.
- Third-party applications and integrations.
- Reuse of certification training content across platforms.
- Consistent organization and validation of question content.

The project will use existing Schema.org vocabulary wherever appropriate and define project-specific conventions when the existing vocabulary does not fully represent the requirements.

## 2. Standards

The project distinguishes between three related standards and formats.

| Standard | Purpose |
|---|---|
| Schema.org | Provides shared vocabulary for describing educational resources, questions, answers, and relationships. |
| JSON-LD | Represents structured data using JSON and Schema.org vocabulary. |
| JSON Schema | Defines validation rules for the structure and contents of the project's JSON files. |

Schema.org defines the meaning of content, JSON-LD expresses that meaning in a machine-readable format, and JSON Schema validates the structure of the canonical content files.

These technologies serve different purposes and should be used together where appropriate.

## 3. Content Hierarchy

The project's content model represents the following hierarchy:

1. Certification
2. Exam version
3. Domain
4. Exam objective
5. Topic
6. Question
7. Answer options and explanations

Example:

```text
Certification
└── CompTIA Network+
    └── Exam Version: N10-009
        └── Domain 1.0
            └── Objective 1.2
                └── Topic
                    └── Question
                        ├── Answer Options
                        ├── Correct Answer(s)
                        └── Explanation
```

Each question should be associated with the appropriate certification, exam version, and exam objective. These relationships should be represented through stable identifiers and explicit references rather than relying exclusively on directory names or file paths.

The hierarchy describes the project's logical organization. The Schema.org representation may use linked resources and properties to express these relationships.

## 4. Schema.org Vocabulary

The following types and properties are proposed for representing certification training content.

Official definitions are available at [Schema.org](https://schema.org/).

### 4.1 `LearningResource`

**Definition:** A resource designed to support learning.

**Project usage:** Represents educational materials, such as certification study resources or collections of practice questions, where the resource meets the Schema.org definition.

**Relevant properties:**

- `name` — Name of the learning resource.
- `description` — Description of the resource.
- `educationalLevel` — Intended educational level, when applicable.
- `learningResourceType` — Type of learning resource, when applicable.
- `hasPart` — Identifies constituent resources.

Reference: https://schema.org/LearningResource

### 4.2 `Quiz`

**Definition:** A quiz or assessment resource.

**Project usage:** Represents a practice quiz or assessment composed of questions when the resource fits the Schema.org definition.

**Relevant properties:**

- `name` — Name of the quiz.
- `description` — Description of the quiz.
- `hasPart` — Identifies questions or other constituent resources.

Reference: https://schema.org/Quiz

### 4.3 `Question`

**Definition:** A question, such as a question in a quiz, survey, or educational assessment.

**Project usage:** Represents an individual certification practice question.

**Relevant properties:**

- `@id` — Stable identifier for the resource in JSON-LD.
- `name` — Short title for the question, if needed.
- `text` — Question text.
- `suggestedAnswer` — Suggested or available answers.
- `acceptedAnswer` — Accepted answer or answers.
- `educationalAlignment` — Alignment with an educational framework or objective.
- `comment` — A comment associated with the question, where appropriate.

Reference: https://schema.org/Question

### 4.4 `Answer`

**Definition:** An answer to a question.

**Project usage:** Represents an answer option or response associated with a question.

**Relevant properties:**

- `text` — Text of the answer.

Reference: https://schema.org/Answer

### 4.5 `suggestedAnswer`

**Definition:** A suggested answer to a question.

**Project usage:** Connects a question to its available answer options.

Each option should be represented as an `Answer` with its own text. Project-specific option identifiers may be retained in the canonical JSON format.

Reference: https://schema.org/suggestedAnswer

### 4.6 `acceptedAnswer`

**Definition:** The accepted answer to a question.

**Project usage:** Represents the correct answer or answers for a practice question.

The canonical JSON format must support both single-select and multiple-select questions. The JSON-LD mapping must preserve all correct answers and follow the expected Schema.org value types.

Reference: https://schema.org/acceptedAnswer

### 4.7 `eduQuestionType`

**Definition:** Describes the type of educational question.

**Project usage:** Describes the question format, such as multiple choice or another supported question type.

The project must define consistent internal values and document how they map to the values expected by Schema.org.

Reference: https://schema.org/eduQuestionType

### 4.8 `educationalAlignment` and `AlignmentObject`

**Definition:** Describes how an educational resource aligns with an established educational framework or target.

**Project usage:** Connects a question or learning resource to the relevant certification exam objective.

An `AlignmentObject` may use the following properties:

- `alignmentType` — Type of alignment, such as `assesses`.
- `educationalFramework` — Name of the framework or standard.
- `targetName` — Name of the target objective.
- `targetUrl` — URL of the objective, when a stable public URL exists.

Reference: https://schema.org/educationalAlignment  
Reference: https://schema.org/AlignmentObject

### 4.9 `hasPart` and `isPartOf`

**Definition:** Properties that express part-to-whole relationships between resources.

**Project usage:** Connects collections, quizzes, and questions where those relationships accurately describe the content.

For example, a quiz may use `hasPart` to identify its constituent questions. A question may use `isPartOf` to refer to a containing resource.

These properties should be used only when the represented relationship is accurate.

References:

- https://schema.org/hasPart
- https://schema.org/isPartOf

## 5. Project-Specific Metadata

Schema.org does not need to represent every field used internally by the project. The canonical JSON format may retain additional fields for identification, organization, validation, and editorial management.

The following fields are proposed for the content model and must be reconciled with the existing repository format before adoption.

| Field | Purpose | Proposed requirement |
|---|---|---|
| `questionId` | Uniquely identifies a question within the project. | Required |
| `examId` | Identifies the certification exam and version. | Required |
| `domainId` | Identifies the exam domain. | Required |
| `objectiveId` | Identifies the exam objective. | Required |
| `topic` | Identifies the subject or topic. | Required |
| `questionType` | Identifies the question format. | Required |
| `questionText` | Stores the question wording. | Required |
| `answerOptions` | Stores the available answer options. | Required for questions with answer choices |
| `correctAnswers` | Identifies the correct answer option IDs. | Required for questions with defined correct answers |
| `explanation` | Explains why an answer is correct. | Optional |
| `difficulty` | Indicates the intended difficulty level. | Optional |
| `tags` | Provides additional categorization. | Optional |
| `status` | Records the editorial review state, if used. | Optional |
| `createdAt` | Records the creation date. | Optional |
| `updatedAt` | Records the last modification date. | Optional |
| `license` | Identifies applicable content licensing terms. | To be defined |

Required fields, data types, permitted values, and naming conventions must be finalized in the project's JSON Schema.

These field names are proposed canonical names, not a declaration that existing repository files already use them.

## 6. Field Mapping

The following table defines the intended relationship between the proposed canonical JSON format and Schema.org.

| Canonical JSON field | Schema.org representation | Notes |
|---|---|---|
| `questionId` | `@id` in JSON-LD | Use a stable identifier; use a public URL when one exists. |
| `questionText` | `Question.text` | Stores the actual question wording. |
| `answerOptions` | `Question.suggestedAnswer` | Each option maps to an `Answer`. |
| `correctAnswers` | `Question.acceptedAnswer` | Must preserve all correct answers. |
| `examId` | Exam resource and alignment metadata | Use a stable project identifier; map to standard properties only where appropriate. |
| `objectiveId` | `Question.educationalAlignment` | Use an `AlignmentObject` to describe the objective. |
| `topic` | Relevant descriptive properties, where appropriate | May remain canonical metadata if no accurate standard mapping exists. |
| `explanation` | `comment` or a documented project-specific representation | The final mapping must preserve the intended meaning. |
| `difficulty` | Project-specific metadata unless a suitable standard mapping is established | Define consistent allowed values. |
| `status` | Internal editorial metadata | Do not publish by default unless there is a defined reason. |

A mapping must not assign a Schema.org property solely because its name appears similar to a project field. The property's official definition and expected value type must be respected.

## 7. Canonical JSON Example

The following is an illustrative example of the proposed canonical format. It is not a replacement for existing question files until the project approves the format.

```json
{
  "questionId": "netplus-1-2-001",
  "examId": "N10-009",
  "domainId": "1.0",
  "objectiveId": "1.2",
  "topic": "Network devices",
  "questionText": "Which of the following are network devices?",
  "answerOptions": [
    {
      "id": "a",
      "text": "Router"
    },
    {
      "id": "b",
      "text": "Switch"
    },
    {
      "id": "c",
      "text": "Spreadsheet"
    }
  ],
  "correctAnswers": [
    "a",
    "b"
  ],
  "explanation": "Routers and switches are network devices."
}
```

This example demonstrates how answer correctness can be stored separately from the answer text. This approach supports multiple-select questions without duplicating the answer option data.

## 8. JSON-LD Example

The following illustrates how an individual question could be represented using Schema.org JSON-LD.

The example URL is a placeholder and must be replaced with a real, stable public identifier before publication.

```json
{
  "@context": "https://schema.org",
  "@type": "Question",
  "@id": "https://example.org/questions/netplus-1-2-001",
  "text": "Which of the following are network devices?",
  "suggestedAnswer": [
    {
      "@type": "Answer",
      "text": "Router"
    },
    {
      "@type": "Answer",
      "text": "Switch"
    },
    {
      "@type": "Answer",
      "text": "Spreadsheet"
    }
  ],
  "acceptedAnswer": {
    "@type": "ItemList",
    "itemListElement": [
      {
        "@type": "Answer",
        "text": "Router"
      },
      {
        "@type": "Answer",
        "text": "Switch"
      }
    ]
  },
  "educationalAlignment": {
    "@type": "AlignmentObject",
    "alignmentType": "assesses",
    "educationalFramework": "CompTIA Network+ N10-009",
    "targetName": "Exam objective 1.2"
  }
}
```

This example illustrates the intended representation. The final implementation must validate property value types, question-type values, and multiple-answer handling against the official Schema.org definitions.

The JSON-LD representation may be generated from the canonical JSON rather than stored as a duplicate source of truth.

## 9. Validation and Compatibility

A separate JSON Schema definition should validate the canonical question files.

Validation rules should cover:

- Required fields and their data types.
- Unique question identifiers.
- Valid question types.
- Valid answer option identifiers.
- Correct-answer references that match existing answer options.
- Support for single-select and multiple-select questions.
- Valid certification, exam version, domain, and objective references.
- Consistency between the canonical JSON and its generated Schema.org representation.

Existing question files must be reviewed before finalizing required fields or introducing migrations. Changes should preserve backward compatibility where practical, and any necessary migration should be documented.

## 10. Discoverability and Interoperability

The project intends to make its educational content easier for search engines, LLM agents, and third-party applications to interpret.

Schema.org structured data can help communicate the meaning and relationships of content. However, including Schema.org vocabulary in repository files does not guarantee search engine indexing or enhanced search results.

Where public web pages are available, the project should publish appropriate JSON-LD that accurately describes the content available on those pages. Machine-readable repository data and public structured data should remain consistent.

The canonical content format should remain independent of any particular website or application.

## 11. Versioning and Maintenance

This specification will use semantic versioning.

- **Major version:** Introduces breaking changes to the content model.
- **Minor version:** Introduces backward-compatible additions.
- **Patch version:** Clarifies or corrects the specification without changing its intended structure.

Changes to the schema must be documented so that contributors and third-party consumers can identify the applicable version and maintain compatibility.

## 12. References

- Schema.org — https://schema.org/
- Schema.org Question — https://schema.org/Question
- Schema.org Answer — https://schema.org/Answer
- Schema.org LearningResource — https://schema.org/LearningResource
- Schema.org Quiz — https://schema.org/Quiz
- Schema.org educationalAlignment — https://schema.org/educationalAlignment
- Schema.org AlignmentObject — https://schema.org/AlignmentObject
- JSON-LD 1.1 — https://www.w3.org/TR/json-ld11/
- JSON Schema — https://json-schema.org/
