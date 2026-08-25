# ClearPath — Product Specification

## 1. Problem Statement

Citizens using online government-service application workflows can encounter statuses such as **Rejected** or **Action Required** without receiving a sufficiently clear explanation of what went wrong, which information is affected, whether the problem can be corrected, or what they should do next.

ClearPath explores this problem as an independent prototype. It provides guidance before submission and recovery guidance after an application encounters an issue.

The prototype is designed to demonstrate a clearer citizen experience, not to reproduce or integrate with any live government service.

## 2. Discovery Basis

ClearPath is inspired by publicly observable citizen application workflows on **ServicePlus**, a Government of India service delivery platform.

The prototype focuses specifically on the gap between an application status and the actionable explanation a citizen needs. It does not claim access to, integration with, or internal knowledge of ServicePlus or any government department's decision-making systems.

All application records, documents, identifiers, outcomes, and validation results shown in the prototype are synthetic/mock data created for demonstration.

## 3. Target User

### Primary user

A citizen using an online application workflow who:

- Is preparing an application before submission and wants to catch avoidable issues.
- Has submitted an application and received an issue-related status.
- Needs a plain-language explanation of the problem.
- Wants to know whether the issue can be corrected.
- Needs clear instructions for correcting recoverable issues.
- Wants confirmation that a correction is valid before resubmitting.

### Usability assumptions

The prototype should be understandable to users with limited digital experience. It should:

- Use plain, direct language.
- Avoid unnecessary technical or bureaucratic terminology.
- Make the current application status prominent.
- Clearly distinguish problems that can be fixed from final outcomes.
- Provide one obvious next action at each recovery step.
- Work well on mobile-sized screens as well as desktop screens.

## 4. Solution

ClearPath is an **application guidance and recovery prototype** with two connected experiences.

### 4.1 Before submission — Pre-Flight Check

A citizen selects a synthetic demo application and runs a pre-flight validation.

The system checks for:

- Name mismatch.
- Missing document.
- Expired document.
- Eligibility condition.

The result should clearly identify:

- Whether an issue exists.
- The issue category.
- The affected application information.
- Why the issue matters.
- Whether the issue is recoverable.
- What action should be taken.

A clean application should be presented as ready to submit.

### 4.2 After review — Explain and Recover

When a synthetic application requires action, ClearPath explains:

1. What went wrong.
2. Which information or document is affected.
3. Why the issue occurred.
4. Whether the issue is recoverable.
5. What the citizen can do next.

For recoverable issues, the user is guided through correction, validation, and resubmission.

For a non-recoverable eligibility outcome, the system explains that the outcome is final within the prototype and does not offer a misleading correction path.

## 5. Scope

### In scope

- Synthetic demo applications.
- A selectable set of four demo scenarios.
- Application detail view.
- Pre-Flight Check.
- Issue detection and classification.
- Plain-language issue explanations.
- Affected-field/document identification.
- Recoverability determination.
- Guided correction for recoverable issues.
- Correction validation.
- Submit/resubmit action.
- Updated application status.
- Clear distinction between recoverable and final outcomes.
- Responsive browser-based prototype behavior.
- Transparent mock-data and prototype disclosures.

### Out of scope

- Live government-service integration.
- ServicePlus API integration.
- Real government application submission.
- Real Aadhaar, PAN, OTP, payment, or identity verification.
- Real citizen personal information.
- Real document verification.
- Real eligibility adjudication.
- Government department authentication.
- Government databases.
- Production-grade case management.
- Legal or official eligibility advice.

## 6. Non-Goals

ClearPath is **not** intended to:

- Replace ServicePlus or another government service portal.
- Act as an official Government of India application.
- Make real government decisions.
- Guarantee application approval.
- Determine legal eligibility.
- Verify authentic government documents.
- Provide access to government records.
- Send real applications to government departments.
- Represent prototype outcomes as official decisions.
- Store or process real sensitive citizen information.

## 7. Four Demo Scenarios

All four scenarios use synthetic data and should be deterministic so the same demo produces the same result.

### Scenario 1 — Name Mismatch

**Example synthetic condition**

The application contains a name that differs from the name on the selected supporting document.

**Example**

- Application name: `Ravi Kumar`
- Supporting document name: `Ravi Kumer`

**Detection**

The pre-flight check identifies a name mismatch.

**Explanation**

The name entered in the application does not match the name shown on the supporting document.

**Affected information**

Applicant name / supporting document name.

**Recoverability**

Recoverable.

**Recovery**

Allow the user to correct the application name to the expected synthetic value.

**Validation**

Re-run the name comparison after correction.

**Expected outcome**

If the corrected value matches the synthetic reference value, validation passes and the application can proceed to submission/resubmission.

---

### Scenario 2 — Missing Document

**Example synthetic condition**

A required supporting document has not been provided.

**Detection**

The pre-flight check identifies the required document as missing.

**Explanation**

A required document is not attached to the application.

**Affected information**

Required document attachment.

**Recoverability**

Recoverable.

**Recovery**

Provide a simulated document-selection/upload step using a predefined synthetic document. No real file or identity document is required.

**Validation**

Confirm that the required synthetic document is present and marked valid for the scenario.

**Expected outcome**

The missing-document issue clears and the application can proceed to submission/resubmission.

---

### Scenario 3 — Expired Document

**Example synthetic condition**

A required supporting document exists but its synthetic expiry date has passed.

**Detection**

The pre-flight check compares the synthetic document expiry date with the synthetic application/reference date.

**Explanation**

The document is present but is no longer valid according to the scenario's synthetic date rules.

**Affected information**

Document validity / expiry date.

**Recoverability**

Recoverable.

**Recovery**

Allow the user to replace the expired synthetic document with a predefined valid synthetic document.

**Validation**

Confirm that the replacement document is present and has a valid synthetic expiry date.

**Expected outcome**

The expired-document issue clears and the application can proceed to submission/resubmission.

---

### Scenario 4 — Eligibility Condition Not Met

**Example synthetic condition**

The synthetic application does not meet a defined eligibility condition for the selected demo service.

**Detection**

The pre-flight check evaluates the scenario's fixed synthetic eligibility rule.

**Explanation**

The application does not satisfy the eligibility condition used by the demo.

**Affected information**

Eligibility condition.

**Recoverability**

Not recoverable within the prototype.

**Recovery**

No correction workflow should be offered that implies the user can change the official outcome.

**Validation**

The eligibility result remains unchanged.

**Expected outcome**

The application remains in a final/non-recoverable outcome state. The UI should explain that no recovery action is available within this prototype.

## 8. Complete User Journey

The primary journey is:

**Select a demo application → View application → Run Pre-Flight Check → Identify issue → Understand issue → Fix it if recoverable → Revalidate → Submit/resubmit → View updated status**

### Step 1 — Select a demo application

The user sees four clearly labeled synthetic scenarios.

Each scenario should indicate the expected issue type without exposing unnecessary implementation details.

### Step 2 — View application

Show a concise application summary containing synthetic information such as:

- Application reference.
- Applicant name.
- Service/application type.
- Current status.
- Relevant supporting-document information.
- Eligibility information where relevant.

A clear mock-data notice should be visible.

### Step 3 — Run Pre-Flight Check

The user starts the check.

The system evaluates the scenario's predefined validation rules.

The result should clearly indicate:

- Pass, warning/action required, or final outcome.
- Issue category.
- Affected information.
- Recommended next action.

### Step 4 — Identify the issue

If an issue is detected, show one primary issue card.

The card should distinguish:

- **What happened**
- **Why it matters**
- **What is affected**
- **Can I fix it?**

### Step 5 — Understand the issue

Provide a plain-language explanation.

Avoid presenting internal rule identifiers as the primary explanation.

Technical details may be shown secondarily if useful for the prototype demonstration.

### Step 6 — Fix recoverable issues

For recoverable scenarios, provide a guided correction.

The correction screen should:

- Identify the incorrect/missing/expired information.
- Show the current synthetic value.
- Provide the allowed correction.
- Explain what will be validated.
- Require the user to confirm the correction before validation.

### Step 7 — Revalidate

Run the relevant validation rule again.

On success:

- Mark the issue as resolved.
- Show what changed.
- Indicate that the application is ready for submission/resubmission.

On failure:

- Keep the issue active.
- Explain what still needs correction.
- Prevent a misleading success state.

### Step 8 — Submit or resubmit

For a valid recoverable scenario, allow a simulated submission/resubmission.

This is only an in-prototype state change. It must not make a network request to a government system.

### Step 9 — View updated status

Show the resulting synthetic application status.

Examples:

- `Ready to Submit`
- `Submitted`
- `Action Required`
- `Issue Resolved`
- `Final — Eligibility Not Met`

The status should make clear that it is a prototype state, not an official government status.

## 9. Application States and State Transitions

### Core states

1. **Draft**
   - Application exists as a synthetic demo record.
   - User can inspect it and run a pre-flight check.

2. **Pre-Flight Passed**
   - All applicable recoverable validation rules pass.
   - Application is ready to submit.

3. **Action Required**
   - One or more issues require user attention.
   - The issue may be recoverable or may lead to a final outcome.

4. **Correction In Progress**
   - The user has entered or selected a correction.
   - The correction has not yet been validated.

5. **Issue Resolved**
   - The applicable correction has passed validation.
   - Application is eligible for simulated submission/resubmission.

6. **Submitted**
   - The user completed the simulated submission/resubmission step.

7. **Final — Eligibility Not Met**
   - The eligibility condition failed.
   - No correction path is offered.

### State transition model

```text
Draft
  |
  v
Run Pre-Flight Check
  |
  +--> Pre-Flight Passed --> Simulated Submit --> Submitted
  |
  +--> Action Required
          |
          +--> Recoverable --> Correction In Progress
          |                         |
          |                         v
          |                    Revalidate
          |                         |
          |                         +--> Fail --> Action Required
          |                         |
          |                         +--> Pass --> Issue Resolved
          |                                          |
          |                                          v
          |                                  Simulated Resubmit
          |                                          |
          |                                          v
          |                                      Submitted
          |
          +--> Eligibility Not Met --> Final — Eligibility Not Met
```

### Transition rules

- A user cannot submit while a blocking issue remains unresolved.
- A recoverable issue must pass validation before submission/resubmission.
- A failed revalidation returns the application to `Action Required`.
- An eligibility failure cannot transition into a correction workflow.
- Simulated submission/resubmission must update only the prototype's local/mock state.

## 10. Validation Rules

Validation should be deterministic and scenario-specific.

### Rule V1 — Name Match

**Input**

- Application name.
- Supporting-document name.

**Pass condition**

The values match according to the scenario's defined comparison rule.

**Fail condition**

The values differ.

**Failure category**

`NAME_MISMATCH`

**Recoverable**

Yes.

### Rule V2 — Required Document Present

**Input**

- Required-document requirement.
- Attached synthetic documents.

**Pass condition**

The required synthetic document exists.

**Fail condition**

The required document is absent.

**Failure category**

`MISSING_DOCUMENT`

**Recoverable**

Yes.

### Rule V3 — Document Not Expired

**Input**

- Synthetic document expiry date.
- Synthetic reference/application date.

**Pass condition**

Expiry date is on or after the reference date.

**Fail condition**

Expiry date is before the reference date.

**Failure category**

`EXPIRED_DOCUMENT`

**Recoverable**

Yes.

### Rule V4 — Eligibility Condition

**Input**

- Synthetic eligibility attributes.
- Fixed eligibility rule for the scenario.

**Pass condition**

All required synthetic conditions are satisfied.

**Fail condition**

At least one required condition is not satisfied.

**Failure category**

`ELIGIBILITY_NOT_MET`

**Recoverable**

No.

### Validation principles

- Do not validate real identity information.
- Do not call external verification services.
- Do not infer real eligibility from real-world personal information.
- Show users why a validation failed.
- Keep validation results deterministic for demo reliability.
- Separate validation logic from presentation so rules can be changed without redesigning the interface.

## 11. Recovery Rules

### General recovery policy

Only issues explicitly marked recoverable may enter the correction workflow.

Every recovery action must identify:

1. The issue.
2. The affected field/document.
3. The current synthetic value/state.
4. The permitted correction.
5. The validation that will be performed afterward.

### Recovery matrix

| Issue | Recoverable | Correction | Revalidation | Next state |
|---|---|---|---|---|
| Name mismatch | Yes | Correct synthetic application name | Re-run name match | Issue Resolved |
| Missing document | Yes | Add predefined synthetic document | Check required document presence | Issue Resolved |
| Expired document | Yes | Replace with predefined valid synthetic document | Check document validity | Issue Resolved |
| Eligibility not met | No | None | Eligibility remains failed | Final — Eligibility Not Met |

### Recovery safeguards

- Do not imply that users can alter official eligibility decisions.
- Do not allow arbitrary synthetic edits to bypass validation.
- Do not mark an issue resolved merely because the user clicked a correction button.
- Always revalidate after correction.
- Keep an audit-friendly explanation of what changed within the demo state.

## 12. Success Criteria

The prototype is successful if a demo user can:

### Core functional criteria

- Select any of the four scenarios.
- Understand that the application uses mock data.
- View the selected synthetic application.
- Run the Pre-Flight Check.
- See the correct issue for the selected scenario.
- Understand the issue without needing technical knowledge.
- Identify the affected field or document.
- Determine whether the issue is recoverable.
- Correct each recoverable scenario through a guided flow.
- Revalidate the correction.
- See validation failure if an invalid correction is attempted.
- See successful validation after the correct correction.
- Simulate submission/resubmission.
- See the updated synthetic status.
- Understand that the eligibility scenario is final and non-recoverable.

### UX criteria

- The next action is obvious at every step.
- Error messages explain what happened and what to do.
- Recoverable and non-recoverable outcomes are visually distinct.
- The journey works without requiring knowledge of government terminology.
- The interface remains understandable on a mobile-sized viewport.
- The demo can be completed from start to finish without external accounts or services.

### Hackathon demonstration criteria

A presenter should be able to demonstrate all four scenarios quickly and consistently, showing the contrast between:

- Preventing an issue before submission.
- Explaining an issue after review.
- Recovering from correctable issues.
- Clearly communicating a final non-recoverable outcome.

## 13. Prototype Limitations

ClearPath is intentionally a prototype.

Limitations include:

- All data is synthetic.
- No real government application is created or modified.
- No ServicePlus integration exists.
- No government API or database is accessed.
- Document verification is simulated.
- Identity verification is simulated or omitted.
- Eligibility evaluation is limited to fixed demo rules.
- Status changes are local/prototype state changes.
- The prototype does not provide legal, regulatory, or official eligibility advice.
- Real government workflows may differ significantly by service, department, state, or policy.
- The prototype does not guarantee that a real application would be accepted or recoverable in the same way.

## 14. Safety and Mock-Data Disclosure

ClearPath must display a clear disclosure in the product, especially near demo/application data:

> **ClearPath is an independent prototype using synthetic/mock data. It is not an official Government of India or ServicePlus product and does not connect to government systems. Do not enter real Aadhaar, PAN, OTP, payment, or other sensitive personal information.**

### Data rules

The prototype must use only:

- Synthetic names.
- Synthetic application references.
- Synthetic dates.
- Synthetic document metadata.
- Synthetic eligibility attributes.
- Predefined demo outcomes.

The prototype must never request or store:

- Real Aadhaar numbers.
- Real PAN numbers.
- Real OTPs.
- Real payment details.
- Real identity documents.
- Real citizen personal information.

If a document upload interaction is demonstrated, it should use a predefined synthetic document or a clearly fictional demo file rather than a real identity document.

## 15. Proposed Technical Architecture

The architecture should remain lightweight and suitable for a hackathon prototype.

### 15.1 Browser client

A responsive browser-based frontend should provide:

- Demo scenario selection.
- Application summary.
- Pre-Flight Check interface.
- Issue explanation.
- Recovery workflow.
- Revalidation feedback.
- Simulated submission/resubmission.
- Status display.
- Mock-data disclosure.

The UI should be componentized around the major user journey rather than around individual pages alone.

### 15.2 Application state

Use a small deterministic client-side state model for the prototype.

The state should contain, at minimum:

- Selected demo application.
- Application status.
- Synthetic application fields.
- Synthetic document state.
- Validation results.
- Current issue.
- Recovery progress.
- Resubmission state.

State transitions should follow the state machine defined in this specification.

### 15.3 Validation layer

Keep validation rules separate from UI rendering.

Conceptually:

```text
Application State
       |
       v
Validation Rules
       |
       v
Validation Result
       |
       +--> Pass
       |
       +--> Recoverable Issue
       |
       +--> Final Outcome
```

Each rule should return structured information sufficient for the UI to explain:

- Issue code/category.
- Human-readable explanation.
- Affected field/document.
- Recoverability.
- Required correction type.
- Revalidation requirement.

### 15.4 Demo data layer

Store four predefined synthetic applications/scenarios.

Each scenario should define:

- Application metadata.
- Initial state.
- Synthetic values.
- Relevant validation rule.
- Expected failure.
- Recovery action, if applicable.
- Expected successful state.
- Expected final status.

This makes the demo deterministic and easy to test.

### 15.5 Persistence

For the initial hackathon prototype, persistent backend storage is not required.

If persistence is useful for the demo, browser-local storage may be used only for synthetic prototype state.

No real personal data should be persisted.

### 15.6 Backend

A backend is optional for the first prototype.

If introduced later, its responsibilities should be limited to prototype/demo concerns such as:

- Serving synthetic demo data.
- Running deterministic validation rules.
- Managing demo application state.
- Returning simulated submission/resubmission results.

It must not connect to government systems.

### 15.7 External integrations

There should be **no external government-system integrations**.

No ServicePlus integration, Aadhaar integration, PAN integration, OTP service, payment service, or live document-verification service is required or permitted for this prototype.

### 15.8 Architecture summary

```text
                 ClearPath Browser UI
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
     Demo Data       Application     Guidance/
      Layer            State        Recovery UI
                         |
                         v
                  Validation Layer
                         |
             +-----------+-----------+
             |                       |
             v                       v
       Recoverable Issue       Final Outcome
             |
             v
       Correction Flow
             |
             v
         Revalidate
             |
             v
      Simulated Submit/
          Resubmit
             |
             v
      Updated Mock Status
```

### 15.9 Implementation priorities

When implementation begins, prioritize in this order:

1. Deterministic demo data for all four scenarios.
2. Application state model and transitions.
3. Validation rules.
4. Pre-Flight Check.
5. Issue explanation.
6. Recovery workflows.
7. Revalidation.
8. Simulated submission/resubmission.
9. Updated status display.
10. Responsive and accessible UI polish.
11. Demo disclosure and visible prototype boundaries.

## Definition of Done for the Prototype

The PRODUCT_SPEC.md is considered implementation-ready when the team can build the prototype without needing to decide:

- What problem is being solved.
- Who the user is.
- Which four scenarios must exist.
- What each scenario should detect.
- Which issues are recoverable.
- How corrections are validated.
- Which application states exist.
- Which state transitions are allowed.
- What the user should see and do at each major step.
- What data may and may not be used.
- What the prototype must explicitly not claim to do.

No application code, dependency installation, live integration, or real citizen data is part of this specification phase.
