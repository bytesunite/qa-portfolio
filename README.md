# Manual QA & User Acceptance Testing (UAT) Portfolio

A curated log of software defects, documentation errors, and usability issues identified from an end-user perspective across open-source projects, developer tools, public career portals, and technical training platforms.

> *Privacy & Intellectual Property Note: To respect proprietary course materials and website privacy, screenshots are omitted. Public open-source reports link directly to verified GitHub issues and Pull Requests, while private/proprietary findings are documented using standardized written reproduction steps and anonymized "Expected vs. Actual" comparisons.*

## 🔍 CORE MANUAL QA COMPETENCIES
* **End-User & Exploratory Testing:** Identifying navigation dead-ends, edge-case tool failures, and UI layout issues during real-world user workflows.
* **Minimal Reproduction & Environment Isolation:** Narrowing complex tool failures down to clean, repeatable steps with exact system/version specs.
* **High-Volume Defect Triage:** Categorizing and logging 100+ issues by root cause (Safety/Content Mismatches, Assessment Logic, Layout/Rendering, Copy).
* **Cross-Functional Communication:** Writing actionable reports for compiler engineers, webmasters, and instructional designers, as well as submitting direct Pull Requests.

## 1. OPEN-SOURCE BUG REPORTS & PULL REQUESTS
*Verified defects and documentation fixes submitted to public repositories.*

### [OSS-001] Swift Compiler Diagnostics Failure on Mixed-Type Array Passed to `Set()`
* **Project:** Apple Swift (`swiftlang/swift`)
* **Date Reported:** August 15, 2026
* **Category:** Developer Experience / Compiler Diagnostics
* **Environment:** Xcode 26.6 | Swift 6.3.3 (`swift-driver 1.148.6`) | macOS 26.0 (`arm64`)
* **Summary:** Discovered that passing an untyped, mixed-type array literal directly into `Set()` caused Swift Playgrounds and projects to fail with a generic internal diagnostic error instead of providing the standard `[Any]` type-annotation fix-it.
* **Minimal Reproduction:** `var stuff = Set(["red", 2])`
* **Outcome:** Triaged by Swift compiler engineers (`type checker` / `diagnostics quality`), reproduced across snapshots, and used to add an official regression test case (`#94162`).
* **Reference:** [View GitHub Issue #91518](https://github.com/swiftlang/swift/issues/91518)

### [OSS-002] Typographical Error in Public Schema Documentation
* **Project:** Schema.org (`schemaorg/schemaorg`)
* **Date Merged:** August 1, 2025
* **Category:** Documentation / Copy Accuracy
* **Summary:** Identified a spelling mistake (`"Bckground"` instead of `"Background"`) under the *Extensions Autos* section on the official Schema.org documentation page (`schema.org/docs/documents.html`).
* **Action Taken:** Forked the repository, corrected the typo in `Documentation-Extensions-Auto`, and submitted a Pull Request.
* **Outcome:** Approved by maintainers and **merged into production** (`commit 5145ed4`).
* **Reference:** [View Pull Request #4473](https://github.com/schemaorg/schemaorg/pull/4473)

## 2. LIVE WEBSITE USABILITY & NAVIGATION REPORTS
*Defects discovered during organic end-user browsing and reported directly to site administrators.*

### [WEB-001] Missing Navigation Link Referenced in Career Portal FAQ
* **Target:** Healthcare Organization Career Portal (Children's Hospital FAQ Page)
* **Category:** Navigation / Documentation Mismatch
* **User Impact:** Job applicants following the official FAQ instructions could not locate their application history, creating confusion and friction during the application process.
* **Steps to Reproduce:**
  1. Navigate to the Careers section and open the Applicant FAQ page.
  2. Locate the instructions for viewing past or current job applications.
  3. Follow the prompt instructing users to click the **"Dashboard"** link.
* **Expected Result:** A visible "Dashboard" link exists on the page or navigation menu that directs applicants to their application history.
* **Actual Result:** No "Dashboard" link exists anywhere on the page or header navigation, leaving users at a dead end.
* **Action Taken:** Documented the discrepancy and reported it directly to the organization's web services team via email.

## 3. CASE STUDY: TECHNICAL TRAINING PLATFORM QA AUDIT (100+ DEFECTS)
*Comprehensive end-user quality review conducted across an online Aerospace Manufacturing Assembly Mechanic training curriculum.*

* **Audit Scope:** Reviewed course modules, safety diagrams, interactive knowledge checks, and graded quizzes from a student/end-user perspective.
* **Impact:** Logged and reported **100+ defects** to the training provider to improve instructional accuracy, workplace safety compliance, and readability.

### Defect Categories & Representative Examples

#### A. Critical Safety & Media Mismatches
* **[EDU-001] Ergonomic Drill Instruction Contradicts Accompanying Photo**
  * **Context:** Aerospace Assembly Module — Power Tool Ergonomics
  * **User Impact:** Conflicting visual and written instructions create a physical safety and ergonomic hazard for trainees learning proper tool handling.
  * **Expected Result:** The accompanying training photo demonstrates the exact finger placement described in the safety text (middle finger on the trigger).
  * **Actual Result:** The written instructions state to pull the drill trigger using the **middle finger** for proper ergonomics, while the photo clearly shows an operator pulling the trigger with their **index finger**.

#### B. Assessment & Quiz Logic Defects
* **[EDU-002] Duplicate & Incorrect Answer Keys in Graded Quizzes**
  * **Context:** Module Knowledge Checks & Assessments
  * **User Impact:** Trainees selecting factually accurate answers were penalized, undermining assessment validity.
  * **Expected Result:** Multiple-choice questions present distinct options with a single accurate answer key aligned with the lesson material.
  * **Actual Result:** Several quizzes contained duplicate answer choices or marked factually incorrect options as the right answer.

#### C. UI Layout & Text Formatting Defects
* **[EDU-003] Broken List Formatting Merging Into Body Paragraphs**
  * **Context:** Course Lesson Pages
  * **User Impact:** Reduced readability and made step-by-step assembly sequences difficult to follow.
  * **Expected Result:** Bulleted and numbered lists render with proper line breaks and spacing separate from subsequent body text.
  * **Actual Result:** List items failed to close properly, causing following paragraphs to merge directly onto the same line as the final list item.

#### D. Copy & Spelling Errors
* **[EDU-004] Widespread Typographical & Spelling Errors**
  * **Summary:** Logged dozens of spelling and grammatical mistakes across lesson text and labels, providing exact module locations and corrected text in structured batch reports.

## 4. TECHNICAL COURSE & DEVELOPER TUTORIAL AUDITS (LINKEDIN LEARNING)
*Ongoing end-user quality assurance across technical video courses, exercise files, and companion GitHub repositories.*

* **Testing Approach:** Follow along with hands-on coding exercises in current software environments to catch deprecated syntax, broken exercise files, and unclear instructional steps.
* **Reporting Workflow:** Locate course instructors on GitHub and submit structured feedback, issue reports, or direct recommendations to improve the learner experience.

### [EDU-005] Missing Target Test Data in Command-Line Exercise Log File
* **Platform / Context:** LinkedIn Learning — Command-Line Interface (CLI) Course Challenge
* **Category:** Test Data Integrity / Exercise File Mismatch
* **Status:** Isolated, Verified & Documented for Instructor Outreach
* **User Impact:** Learners attempting the challenge cannot complete the exercise or verify their command pipeline because the provided log file lacks the target strings required by the prompt.
* **Steps to Reproduce:**
  1. Download and extract the course exercise files for the log-parsing challenge.
  2. Follow the prompt instructing learners to parse the demo server log for **"Disconnected from invalid user"** entries using a command pipeline (`grep` -> `awk` -> `sort` -> file redirection).
  3. Run `grep` against the provided demo log file.
* **Expected Result:** The demo server log contains sample `"Disconnected from invalid user"` entries that learners can filter, extract, deduplicate, and redirect into an output file matching the solution video.
* **Actual Result:** The target search string does not exist anywhere in the downloadable log file, returning empty output despite valid command syntax.
* **Troubleshooting & Verification:** Inspected the expected file structure from the solution walkthrough, manually added representative `"Disconnected from invalid user"` test entries into the local log file, and confirmed the full pipeline (`grep` | `awk` | `sort --unique` > `output.txt`) produced the exact expected output.
