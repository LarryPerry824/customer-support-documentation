
# Documentation Style Guide

## Introduction

This style guide establishes the writing, formatting, terminology, and maintenance standards for the Customer Support Task Tracker documentation repository.

These standards are intended to promote accuracy, clarity, consistency, accessibility, and usability throughout the documentation.

## Intended Audience

This guide is intended for individuals responsible for creating, reviewing, editing, publishing, and maintaining documentation within this repository.

## Writing Principles

All documentation should adhere to the following principles:

- Use clear, concise, and direct language.
- Write for the intended audience and its level of technical proficiency.
- Use active voice whenever practical.
- Use imperative verbs when presenting procedural instructions.
- Avoid unnecessary technical jargon and redundant information.
- Define unfamiliar terminology when it is first introduced.
- Maintain a professional, neutral, and instructional tone.
- Present information in a logical sequence.
- Verify technical information before publication.

## Terminology Standards

Use consistent terminology throughout the documentation. Avoid substituting synonyms for established technical terms when doing so could introduce ambiguity.

| Preferred Term | Definition |
| --- | --- |
| Task | An individual customer support assignment requiring action. |
| Task Tracker | A tool used to organize, monitor, update, and prioritize tasks. |
| Status | The current stage of a task's progress. |
| Priority | The relative importance or urgency of a task. |
| Assigned To | The field identifying the individual responsible for a task. |
| Due Date | The established deadline for completing a task. |
| Overdue Task | An incomplete task whose due date has passed. |
| Filter | A function that displays records meeting specified criteria. |
| Sort | A function that arranges records according to selected criteria. |

When referring to interface elements, use the terminology displayed within the applicable interface or established within the project specification.

Capitalize and bold field names and status values when referring to designated interface elements or selectable values, such as **Assigned To**, **Due Date**, and **In Progress**. Use lowercase when referring to these concepts generically rather than as specific interface labels or values.

## Document Structure

Procedural documentation should incorporate the following elements when appropriate:

- Document title
- Introduction or purpose
- Prerequisites
- Task-oriented headings
- Numbered procedural instructions
- Expected results
- Practical examples
- Best practices
- Links to related documentation

Troubleshooting documentation should identify the following elements when appropriate:

- Problem description
- Possible causes
- Resolution procedures
- Expected results
- Escalation requirements

Document structure may be adjusted according to the purpose, complexity, and intended audience of the material.

## Markdown Formatting Standards

Use Markdown to establish a consistent document structure and presentation.

| Element | Markdown Syntax |
| --- | --- |
| Document title | `# Document Title` |
| Major section | `## Section Heading` |
| Subsection | `### Subsection Heading` |
| Bold text | `**Text**` |
| Italic text | `*Text*` |
| Unordered list | `- List item` |
| Ordered list | `1. Procedural step` |
| Hyperlink | `[Link Text](destination.md)` |
| Inline code | `` `filename.md` `` |
| Image with alternative text | `![Description](image.png)` |

### Heading Standards

- Use one first-level heading for the document title.
- Organize major sections using second-level headings.
- Use third-level headings for subsections.
- Maintain a logical heading hierarchy.
- Avoid skipping heading levels.
- Use descriptive headings that communicate the purpose of each section.

### List Standards

- Use numbered lists for sequential procedures.
- Use bulleted lists for requirements, features, recommendations, and nonsequential information.
- Maintain parallel grammatical structure within lists.
- Present one primary action per procedural step whenever practical.

### Emphasis Standards

- Use bold text to identify interface elements, important terms, and significant information.
- Use italic text sparingly.
- Use inline code formatting for filenames, file paths, commands, and code references.
- Avoid excessive formatting that reduces readability.

## Procedural Writing Standards

Procedural instructions should be clear, actionable, and organized in the order in which users are expected to perform them.

Begin procedural steps with action verbs such as:

- Select
- Enter
- Open
- Locate
- Review
- Update
- Verify
- Save

### Example

**Less Effective:**

The Status column can be used by the employee to make changes to the current progress of a task.

**Preferred:**

1. Locate the task record.
2. Select the **Status** field.
3. Choose the appropriate status.
4. Save the changes.
5. Verify that the updated status appears in the task record.

### Expected Results

Include an expected result after a procedure when it helps users confirm that the procedure was completed successfully.

**Example:**

The task record displays the updated status, accurately reflecting the current progress of the assignment.

## Hyperlink and Navigation Standards

- Use descriptive hyperlink text.
- Use relative file paths for internal documentation links.
- Ensure that filenames and directory paths match their intended destinations.
- Provide links to related documentation when appropriate.
- Verify hyperlinks before publication and after merging documentation changes. Confirm that each hyperlink opens its intended destination.
- Correct broken or outdated links during documentation maintenance.

### Relative Path Examples

Linking from the repository home page to a document within the documentation folder:

`[Getting Started](docs/getting-started.md)`

Linking between documents within the same folder:

`[Managing Tasks](managing-tasks.md)`

Linking from the documentation folder to the repository home page:

`[Return to Documentation Home](../README.md)`

## Accessibility and Usability Standards

Documentation should accommodate users with varying levels of technical proficiency and accessibility needs.

- Use clear and descriptive headings.
- Provide meaningful alternative text for instructional images.
- Avoid relying exclusively on color to communicate information.
- Use descriptive hyperlink text rather than phrases such as "click here."
- Provide sufficient context for instructions and examples.
- Maintain readable paragraph lengths.
- Organize information into manageable sections.
- Ensure that tables have descriptive column headings.

## Accuracy, Privacy, and Security

- Verify technical claims against available authoritative sources or approved project specifications.
- Distinguish simulated examples from actual production software behavior.
- Do not include confidential customer or employee information.
- Do not publish passwords, credentials, or sensitive system information.
- Respect established access permissions and authorization requirements.
- Escalate unresolved technical questions to appropriate personnel when applicable.

## AI-Assisted Content Development

Artificial intelligence tools may support research, drafting, editing, formatting, and documentation quality assurance.

When using AI-assisted tools:

- Review generated content for accuracy and relevance.
- Verify technical claims independently when authoritative sources are available.
- Correct inaccurate, misleading, or inconsistent information.
- Protect confidential and sensitive information.
- Follow applicable organizational policies governing AI use.
- Maintain human editorial oversight and accountability for published content.

## Version Control and Documentation Maintenance

Use GitHub's version control capabilities to maintain an identifiable history of documentation changes.

Recommended maintenance practices include:

- Use descriptive commit messages.
- Provide extended commit descriptions when additional context is necessary.
- Use branches for proposed revisions when appropriate.
- Use pull requests to support documentation review.
- Review proposed changes before merging.
- Record significant revisions in the project change log.
- Review existing documentation for outdated or duplicated information.
- Maintain consistent terminology and formatting across documents.

## Documentation Quality Assurance Checklist

Before publishing new or revised documentation, verify the following:

- [ ] The document has a clearly defined purpose.
- [ ] The content addresses the intended audience.
- [ ] Technical information is accurate within the project scope.
- [ ] Terminology, capitalization, and interface label formatting are consistent.
- [ ] Procedural steps are logically sequenced.
- [ ] Prerequisites and expected results are provided when appropriate.
- [ ] Markdown formatting renders correctly.
- [ ] Internal and external hyperlinks function correctly and open their intended destinations.
- [ ] Accessibility and usability requirements have been considered.
- [ ] Spelling, grammar, and punctuation have been reviewed.
- [ ] Confidential or sensitive information has been excluded.
- [ ] Significant revisions are documented when appropriate.

## Related Documentation

- [Getting Started](getting-started.md)
- [Managing Tasks](managing-tasks.md)
- [Sorting and Filtering](sorting-filtering.md)
- [Troubleshooting](troubleshooting.md)
- [Return to Documentation Home](../README.md)
