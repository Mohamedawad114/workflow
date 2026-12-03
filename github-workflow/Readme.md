# GitHub PR Reviewer & Issue Triage Agent (n8n + Groq)

An automated **n8n** AI agent workflow that integrates with **GitHub** to perform automated code reviews on **Pull Requests** and structured triage, priority assignment, and missing-information detection on **Issues**.

---

## Architecture & Flow

```mermaid
flowchart TD
    subgraph PR_FLOW["Pull Request Review Flow"]
        A["GitHub Trigger (Pull Request)"] --> B["Get a Pull Request Diff"]
        B --> C["AI Agent (Groq + Think + Structured Output Parser)"]
        C --> D["Code in JavaScript (Markdown Formatter & Diff Guard)"]
        D --> E["Comment on a Pull Request"]
    end

    subgraph ISSUE_FLOW["Issue Triage Flow"]
        F["GitHub Trigger1 (Issue)"] --> G{"If Filter"}
        G -- "True" --> H["AI Agent1 (Groq + Think1 + Structured Output Parser1)"]
        G -- "False" --> I["End"]
        H --> J["Code in JavaScript1 (Markdown Triage Formatter)"]
        J --> K["Comment an Issue"]
    end
```

---

## How the Agent Flow Works

### 1. Pull Request Review Pipeline

1. **GitHub Trigger:** Listens for incoming Pull Request events on the target repository.
2. **Get a Pull Request Diff:** Fetches the full `git diff` of the pull request.
3. **AI Agent:**
   - Uses **Groq Chat Model** for fast inference alongside a **Think** tool for structured reasoning and a **Structured Output Parser** to enforce a strict JSON schema.
   - Evaluates every modified/added/deleted file in the diff, flags security and authentication issues (such as auth bypasses or premature token exposure), detects breaking changes and API contract shifts, and assigns a `review_status` (`APPROVED`, `WARNING`, or `CRITICAL`).
4. **Code in JavaScript:**
   - Parses the structured JSON output safely.
   - Cross-checks file paths in `files_summary` against the raw `git diff` to highlight any file missed by the model.
   - Converts the JSON payload into a clean, readable GitHub Markdown comment.
5. **Comment on a Pull Request:** Posts the formatted review directly to the PR thread.

### 2. Issue Triage Pipeline

1. **GitHub Trigger1:** Listens for Issue events on the repository.
2. **If Node:** Filters events before invoking the LLM so irrelevant states or payloads do not waste tokens.
3. **AI Agent1:**
   - Uses **Groq Chat Model1**, **Think1**, and **Structured Output Parser1**.
   - Classifies the issue (`type`, `priority`, `component`), analyzes expected vs. actual behavior and contradictions, identifies missing reproduction details or logs, suggests labels, and drafts a triage note.
4. **Code in JavaScript1:**
   - Transforms the structured triage JSON into a scannable Markdown comment with priority indicators, analysis breakdown, clarifying questions, and recommended labels.
5. **Comment an Issue:** Posts the triage summary on the issue.

---

## Output Structure

### Pull Request Review Schema

- `overview`: High-level summary of all changes in the PR.
- `files_summary`: Per-file breakdown (`file_name`, `change_type`, `description`).
- `breaking_changes`: Changes that break existing consumers (`title`, `description`, `affected_area`, `severity`).
- `potential_risks`: Security, reliability, or logic risks (`title`, `description`, `severity`).
- `api_contract_changes`: Endpoint, payload, or response contract shifts (`endpoint`, `change`, `before`, `after`, `breaking`).
- `review_status` & `review_notes`: Overall review verdict and actionable next steps.

### Issue Triage Schema

- `summary` & `classification`: Concise summary plus `type`, `priority`, and `component`.
- `analysis`: `problem`, `expected_behavior`, `actual_behavior`, and `possible_impact`.
- `information_check`: `is_sufficient`, `missing_information`, and follow-up `questions`.
- `recommended_labels` & `developer_comment`: Suggested GitHub labels and a clear response for the reporter.

---

## Setup & Configuration in n8n

1. Import the workflow JSON into your **n8n** instance.
2. Connect your **GitHub** credentials on the trigger and comment nodes (`Comment on a Pull Request` and `Comment an Issue`).
3. Connect your **Groq** API credentials to the chat model nodes.
4. Set the comment body fields to `{{ $json.body }}` for Pull Requests and `{{ $json.markdownComment }}` for Issues.
5. Activate the workflow and test with a sample Pull Request and Issue.
