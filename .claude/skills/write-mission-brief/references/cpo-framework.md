# Mission Brief Framework (Source of Truth)

This is the framework that all mission briefs must conform to.

## What Is a Mission Brief?

A one-pager that anchors the team on scope, goals, and success criteria for a specific project. The Mission Brief should be a one-page document. It should be human readable, but also could serve as context or part of a prompt for AI. This document should capture the important points that cannot be conveyed in a prototype.

## The 9 Required Sections

### 1. Objective
What user problem are we solving and why does it matter? Grounded in evidence: a support ticket, a metric, a user quote, a behavioral signal. Not "we think users want X" but "we observed users struggling with Y." How does this fit our strategy? How does it strengthen our moats and establish differentiation from something that could be quickly built by a competitor?

### 2. User Goal
The job-to-be-done, written from the user's perspective. What should they be able to accomplish when this ships?

### 3. What We're Building
What are we building at a high-level? Key components? What non-functional requirements are necessary that are not obvious in the prototype? What is explicitly not included?

### 4. Outcomes
Observable, measurable state changes. Not "improve performance" but "p95 response time under 200ms." Every outcome should be verifiable by a test or a metric. What does failure look like?

### 5. Edge Cases
Boundary conditions, failure modes, and scenarios that could break the implementation. What happens when the network is down? Empty states? 10,000 items instead of 10?

### 6. Verification
How do you confirm it works? Acceptance criteria, unit tests, integration tests, manual checks. This closes the loop -- the human or agent knows exactly what "done" looks like and can verify their own work.

### 7. Who
Core team, stakeholders, cross-team dependencies. (RACI if needed.)

### 8. Prototype
Link to the Conceptual Prototype; embed or link to a walk-through video of the prototype.

### 9. Supporters
The author is responsible for getting this into the hands of people who can give good feedback and support the project. Highly technical? Senior dev. Design-centric? Designer. Cross-functional? PMs from other teams. Silence is not approval.

## Key Rules

- The Mission Brief should be one page only.
- The Conceptual Prototype is a sketch not a blueprint. Speed and communication of the idea are what matter.
- One Mission Brief = one epic. The epic is the delivery container — it holds the Mission Brief, links to prototypes, connects to the RFC, and names the Supporters. Stories are decomposed from the epic after the concept is supported, not created independently and grouped under it later.
- Quality Control: Don't move onto the next step without explicit support from your core team, your stakeholders, and internal domain experts.

## Intent Engineering Connection

The Mission Brief incorporates concepts from intent engineering (IntentSpec). The brief captures important context that cannot be conveyed in a prototype alone — the "why," the constraints, the failure modes, and the success criteria. This makes it useful both as a human alignment document and as structured context for AI agents working on the project.
