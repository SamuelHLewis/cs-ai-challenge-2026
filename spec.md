# Product Specification: DWP AI Assistant Demo (Compliance Officer Portal)

## 1. User Story and Stakeholders

**User Story**
> As a DWP Compliance Officer, I need an intelligent case management dashboard that automatically categorizes benefit allegations, tracks evidence, and generates tailored interview questions and final summaries, so that I can process cases accurately, consistently, and efficiently in preparation for the Decision Maker.

**Stakeholders**
* **DWP Compliance Officers:** Primary users interacting with the tool to process allegations.
* **Decision Makers:** Downstream users who receive the final summary (simulated in this demo).
* **Development Team / Replit Agent:** Responsible for implementing this demo exactly as specified.

---

## 2. Measurable Success Criteria

* **Journey Completion:** A user can seamlessly complete the predefined 15-step "happy path" without encountering errors or UI blockers.
* **Design Compliance:** The application strictly adheres to the GOV.UK Design System (GDS), utilizing appropriate typography (Transport font if available, or sans-serif fallback), colors, spacing, and standard GOV.UK components (buttons, panels, tags).
* **Mock AI Accuracy:** The hardcoded "Mock LLM" accurately categorizes 100% of inputs based on predefined keyword triggers rather than failing or requiring an API call.
* **State Management:** The application accurately transitions UI states (e.g., from an empty interview question box to a populated one) instantly.

---

## 3. Functional Requirements

### 3.1 Global UI & Navigation
* **Styling:** Must use GOV.UK frontend styling classes (e.g., `govuk-header`, `govuk-button`, `govuk-heading-xl`, `govuk-select`).
* **Header:** Display a standard GOV.UK header with the title "DWP Compliance Assistant".
* **Benefit Selector:** A dropdown (`govuk-select`) at the top of the homepage with options: "Carer’s Allowance" (Default) and "Universal Credit".

### 3.2 Homepage Dashboard
* **Active Allegations Grid:** Displays active cases as cards/tiles.
* **Pre-existing Tile:** One tile must be hardcoded on load:
    * *Description:* "Claimant has been reported as a full-time student"
    * *Classification:* "Study Hours Violation"
    * *Status:* "Ready for final check" (Display as a `govuk-tag`).
* **New Allegation Action:** A primary button (`govuk-button`) in the bottom right labeled "New Allegation".

### 3.3 New Allegation Flow
* **Input Modal:** Clicking "New Allegation" opens a modal/popout containing a `<textarea>` for freeform text input and a "Submit" button.
* **Mock LLM Classification:** Upon submission, pass the text to a Mock LLM object.
    * *Rule 1:* If text contains words like "work", "job", "pay", "cash", "employed", or "earnings", classify as **"Earnings Violation"**.
    * *Rule 2:* If text contains words like "school", "university", "study", "classes", or "student", classify as **"Study Hours Violation"**.
    * *Default:* Fallback to one of the two based on length or default to "Earnings Violation".
* **Tile Creation:** Generate a new tile on the homepage showing the input text, the LLM-inferred classification, and a status of "In Progress".

### 3.4 Case Processing View (Newly Created Tile)
* **Expansion:** Clicking the new tile replaces the dashboard view with a full-screen case view.
* **Display Elements:**
    * Input text (Allegation description).
    * LLM-inferred classification.
    * **Document Checklist:** A hardcoded list of required documents (e.g., "Bank Statements", "Employment Contract"). Assign random or hardcoded statuses: some "Received" (Green tag), some "Missing" (Red tag).
    * **Action Button:** "Generate Interview Questions".
    * **Output Box:** A bordered panel labeled "Interview Questions" (initially blank).

### 3.5 Question Generation & Copying
* **Question Logic:** Clicking "Generate Interview Questions" populates the output box.
    * *First 3 questions* are based on the classification. (e.g., Earnings Violation: "1. Could you confirm whether you are currently in employment? 2. When did your last period of employment end? 3. Have you received any undeclared cash-in-hand payments?").
    * *Subsequent questions* map to "Missing" documents. (e.g., "4. Can you provide more details about why your Bank Statements are missing?").
* **Copy Feature:** A "Copy to clipboard" button in the top right of the question box.

### 3.6 Final Check Flow (Pre-existing Tile)
* **Modal View:** Clicking the "Ready for final check" tile opens a popout box containing:
    * Allegation description.
    * LLM-inferred classification.
    * Document list (all marked "Received").
    * "Generate Interview Questions" button (disabled or inactive).
    * "Interview Questions" box displaying only the text "Interview complete".
    * "Generate Final Summary" button.

### 3.7 Final Summary Generation
* **Summary Panel:** Clicking "Generate Final Summary" opens a panel containing:
    * An editable `<textarea>` prepopulated with a summary of the allegation and evidence.
    * Visual icons representing attached evidence documents.
    * An "Email to Decision Maker" button.

---

## 4. Non-Functional Requirements

* **Performance:** UI transitions (modals, expanding tiles, mock generation) must be instantaneous (under 100ms).
* **Accessibility:** Use semantic HTML and standard GOV.UK contrast ratios and focus states to simulate compliance with WCAG 2.1 AA.
* **Responsiveness:** The layout should function on desktop resolutions (this is a demo for an internal desktop tool; mobile is secondary but shouldn't break).

---

## 5. Explicit Constraints (What NOT to build)

* **NO Real AI/LLM Integration:** Do not integrate OpenAI, Google Gemini, Anthropic, or any real API. Rely entirely on the hardcoded Javascript/TypeScript mock object.
* **NO Backend or Database:** Do not spin up a database (PostgreSQL, MongoDB, etc.) or a separate backend server. All state (new tiles, mock data) should live in the frontend application's memory (e.g., React state or standard JS variables).
* **NO Authentication:** Do not build login, signup, or user session handling.
* **NO Actual Emailing:** The "Email to Decision Maker" button must strictly be a UI placeholder. It should trigger an alert or a toast notification saying "Email Sent", but execute no network request.

---

## 6. Technical Context and Integration Points

* **Recommended Stack for Replit:** React (Next.js or Vite) or standard HTML/Vanilla JS.
* **Styling Library:** Use the official `govuk-frontend` CSS or mimic it closely using custom CSS/Tailwind (white backgrounds, black text, blue links, standard Gov.uk green for success buttons, 1px solid black borders for panels).
* **Mock Object Pattern:** Implement a simple service class or function `mockLlmService.classify(text)` and `mockLlmService.generateQuestions(classification, missingDocs)`.

---

## 7. Acceptance Tests

**Test 1: Homepage Initialization**
* *Given* the user navigates to the app
* *Then* they should see the GOV.UK header, the Benefit dropdown defaulting to "Carer's Allowance", and exactly one pre-existing case tile with status "Ready for final check".

**Test 2: Creating and Classifying an Allegation**
* *Given* the user clicks "New Allegation" and enters "Claimant is working a pub job for cash"
* *When* they submit the form
* *Then* a new tile appears on the homepage, and the text is automatically classified as "Earnings Violation" by the mock LLM.

**Test 3: Generating Questions**
* *Given* the user opens the newly created "Earnings Violation" tile
* *When* they click "Generate Interview Questions"
* *Then* the system immediately populates the text box with 3 standard employment questions, plus 1 specific question for each document marked as "Missing" on the UI.

**Test 4: Final Summary Workflow**
* *Given* the user clicks the "Ready for final check" tile
* *When* they click "Generate Final Summary"
* *Then* an editable text area appears with a pre-written summary, alongside document attachment icons, and an inactive "Email to Decision Maker" button.