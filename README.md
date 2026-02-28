# 🧪 Test Case Generator from JIRA Ticket using n8n

An n8n workflow that automatically generates structured functional test cases from JIRA tickets or plain-text requirements using AI (Groq LLM).

---

## 📌 Problem Statement

QA engineers spend significant time manually reading JIRA tickets and writing test cases during the STLC. This workflow automates the "Requirement → Test Case" step by using an LLM to analyze requirements and produce comprehensive, structured test cases instantly.

---

## 🔄 Workflow Overview

```
                                    ┌─ [JIRA - Get Issue] → [Format JIRA Data] ─┐
[Chat Trigger] → [Is JIRA Ticket?] ─┤                                            ├→ [AI Agent + Groq LLM] → Output
                                    └─ [Format Plain Text] ─────────────────────┘
```

| Node | Type | Purpose |
|------|------|---------|
| **When chat message received** | Chat Trigger | Accepts JIRA ticket ID or plain text requirement |
| **Is JIRA Ticket ID?** | IF Node | Checks if input matches JIRA format (e.g., PROJ-123) |
| **JIRA - Get Issue** | JIRA Node | Fetches ticket details (summary, description, acceptance criteria) |
| **Format JIRA Data** | Set Node | Structures JIRA fields into a clean prompt |
| **Format Plain Text** | Set Node | Wraps plain text input for the LLM |
| **AI Agent** | LangChain Agent | Processes requirement using RICE POT system prompt |
| **Groq Chat Model** | LLM Sub-node | Uses `llama-3.3-70b-versatile` for inference |

---

## 📋 Output Format

The workflow generates a structured table with:

| Column | Description |
|--------|-------------|
| **TC ID** | Unique test case identifier (TC_001, TC_002, ...) |
| **Test Case Title** | Descriptive title of the test |
| **Test Type** | Positive / Negative / Boundary / Edge / Security / Performance |
| **Preconditions** | Setup required before execution |
| **Test Steps** | Step-by-step actions to perform |
| **Test Data** | Specific data values to use |
| **Expected Result** | What should happen |
| **Priority** | High / Medium / Low |

Followed by a **Summary** section with test coverage breakdown and any clarifications needed.

---

## 🧠 RICE POT Framework

The system prompt follows the RICE POT methodology:

| Letter | Element | Implementation |
|--------|---------|---------------|
| **R** | Role | Senior QA Engineer with 10+ years experience |
| **I** | Instruction | Analyze requirement and generate functional test cases |
| **C** | Context | Test cases for STLC testing phase |
| **E** | Examples | Structured table format with defined columns |
| **P** | Persona | Meticulous QA engineer covering all test types |
| **O** | Output | Table format with summary |
| **T** | Tone | Professional, precise, and technical |

---

## 🛡️ Anti-Hallucination Safeguards

- Generate test cases ONLY from the provided requirement
- If information is missing or ambiguous → **"Needs clarification"**
- No assumed or invented behaviors
- Each test case must be independently executable
- Temperature set to **0.2** for consistent output

---

## 🚀 Setup Instructions

### Prerequisites

- [n8n](https://n8n.io/) installed (self-hosted or cloud)
- A free [Groq API key](https://console.groq.com/)
- *(Optional)* JIRA Cloud account with API token

### Steps

1. **Download** the `Test_Case_Generator_Workflow.json` file from this repository
2. **Import** into n8n: Go to **Workflows → Import from File** and select the JSON file
3. **Configure Groq credentials:**
   - Open the **Groq Chat Model** node
   - Click **Credentials → Create New**
   - Paste your Groq API key
4. *(Optional)* **Configure JIRA credentials:**
   - Open the **JIRA - Get Issue** node
   - Click **Credentials → Create New**
   - Enter your JIRA domain, email, and API token
   - Generate API token at: [id.atlassian.com/manage-profile/security/api-tokens](https://id.atlassian.com/manage-profile/security/api-tokens)
5. **Activate** the workflow and click **Chat** to test

---

## 💡 Example Usage

### Option 1: JIRA Ticket ID

Type a JIRA ticket ID in the chat:

```
PROJ-456
```

The workflow fetches the ticket details from JIRA and generates test cases from the summary, description, and acceptance criteria.

### Option 2: Plain Text Requirement

Paste the requirement directly:

```
As a user, I should be able to log in using email and password.
The password must be at least 8 characters with one uppercase letter and one special character.
After 5 failed attempts, the account should be locked for 30 minutes.
A "Forgot Password" link should send a reset email within 2 minutes.
```

### Sample Output

| TC ID | Test Case Title | Test Type | Priority |
|-------|----------------|-----------|----------|
| TC_001 | Successful login with valid credentials | Positive | High |
| TC_002 | Login with incorrect password | Negative | High |
| TC_003 | Password with exactly 8 characters | Boundary | Medium |
| TC_004 | Account lockout after 5 failed attempts | Negative | High |
| TC_005 | Forgot password email delivery within 2 min | Positive | High |
| ... | ... | ... | ... |

---

## 🛠️ Customization Ideas

- **Connect to Google Sheets** to export generated test cases as a spreadsheet
- **Add Slack/Email node** to send test cases to your QA team
- **Connect to Jira** to create sub-tasks for each test case
- **Swap the LLM** — replace Groq with OpenAI, Anthropic, or Ollama
- **Add TestRail integration** to push test cases directly into your test management tool

---

## 📁 Repository Structure

```
├── README.md
└── Test_Case_Generator_Workflow.json
```
