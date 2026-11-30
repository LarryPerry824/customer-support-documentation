
# Change Log

## Introduction

This change log records significant additions, revisions, corrections, and improvements to the Customer Support Task Tracker documentation repository.

Its purpose is to provide documentation users and maintainers with a concise history of meaningful changes throughout the documentation lifecycle.

Detailed revision history is maintained through GitHub's commit history.

## Change Log Conventions

Changes are organized chronologically, with the most recent entries appearing first.

The following categories are used when applicable:

| Category | Description |
| --- | --- |
| Added | New documentation, features, or resources. |
| Changed | Revisions to existing documentation or content organization. |
| Fixed | Corrections to errors, inconsistencies, or broken hyperlinks. |
| Removed | Documentation or content that is no longer applicable. |
| Deprecated | Content identified for future removal or replacement. |
| Security | Changes addressing privacy, security, or information protection. |

## [Unreleased]

The documentation repository is currently undergoing initial development and quality assurance.

### Added

- Established the Customer Support Task Tracker documentation repository in GitHub.
- Created the repository home page (`README.md`) describing the project overview, intended audience, documentation objectives, tools, and maintenance practices.
- Established a dedicated `docs` directory for technical documentation.
- Developed the Getting Started guide covering task tracker terminology, purpose, and primary components.
- Developed the Managing Tasks guide providing procedures for creating, assigning, updating, and completing customer support tasks.
- Developed the Sorting and Filtering guide covering task organization, prioritization, filtering, and overdue task identification.
- Developed the Troubleshooting guide addressing common problems, resolution procedures, and escalation requirements.
- Developed the Documentation Style Guide establishing editorial, formatting, terminology, accessibility, and maintenance standards.
- Incorporated responsible AI-assisted content development guidelines.
- Established a documentation quality assurance checklist.
- Created this change log to record significant documentation revisions.

### Changed

- Adapted instructional content originally developed for a Moodle employee onboarding course into task-focused technical documentation.
- Organized technical documentation into separate Markdown files to support navigation, readability, and maintainability.
- Updated the README Documentation Guide introduction to reflect the availability of completed documentation.
- Refined procedural instructions to improve clarity, precision, and consistency across the documentation.
- Expanded the Documentation Style Guide to establish explicit capitalization and formatting standards for interface labels and status values.
- Strengthened hyperlink validation standards and updated the Documentation Quality Assurance Checklist to reflect the revised editorial requirements.

### Fixed

- Corrected relative file paths for five documentation hyperlinks in the README.
- Corrected the filename reference for the Sorting and Filtering documentation.
- Resolved navigation errors that prevented users from accessing documentation directly from the README.
- Corrected an incorrect filename reference in the Sorting and Filtering hyperlink within the Getting Started documentation, identified during post-merge validation.
- Corrected inconsistent capitalization and formatting of interface labels and status values throughout the documentation.
- Corrected imprecise procedural wording to clarify the actions users are expected to perform.

### Quality Assurance

- Conducted an initial manual hyperlink validation across all seven documentation files.
- Initially recorded successful validation of 29 primary navigation hyperlinks and six embedded hyperlinks.
- Identified an overlooked hyperlink defect during post-merge validation of the `main` branch, invalidating the previously reported 100% pass rate.
- Created the `hyperlink-regression-fixes` branch to investigate and resolve the newly identified defect.
- Inspected all seven Markdown files for occurrences of the incorrect filename reference and identified one occurrence in the Getting Started documentation.
- Corrected the defective hyperlink and successfully validated its functionality on the maintenance branch.
- Reviewed and merged the hyperlink correction and revised quality assurance documentation through pull request #2.
- Verified all six Documentation Guide hyperlinks in the README, confirming correct destination filenames, branch references, and successful page rendering.
- Conducted an additional independent manual hyperlink review on the `main` branch, with no further broken hyperlinks identified.
- Conducted a pre-publication editorial review to evaluate terminology, capitalization, formatting, procedural clarity, and structural consistency.
- Identified and corrected inconsistencies in interface label formatting and procedural wording.
- Revised the Documentation Style Guide and Documentation Quality Assurance Checklist to address findings from the editorial review.
- Pending final review and merge of the pre-publication revisions, post-merge hyperlink validation, and validation of the published documentation.

### Planned Improvements

- Create and review a third pull request documenting pre-publication revisions.
- Merge the reviewed documentation revisions into the `main` branch.
- Conduct post-merge hyperlink validation to confirm functionality and correct destinations.
- Publish the documentation using GitHub Pages.
- Validate hyperlink functionality, content rendering, and navigation within the published documentation.
- Establish an initial versioned documentation release.

## Change Log Maintenance

When significant documentation changes are made:

1. Identify the nature and purpose of the change.
2. Select the appropriate change log category.
3. Write a concise description of the change.
4. Add the entry to the appropriate release section.
5. Review the entry for accuracy and clarity.
6. Commit the updated change log using a descriptive commit message.

Minor editorial corrections may be recorded in individual commit messages without requiring a separate change log entry.

## Related Documentation

- [Documentation Style Guide](docs/style-guide.md)
- [Return to Documentation Home](README.md)
