@AGENTS.md

# Dynamic Workflow Platform

A platform for creating dynamic workflows (step-based forms) that users then fill out. Built with Next.

## Core idea
A reusable catalog of step types used to assemble workflows.

### Step types
- Info capture: generic input components by default (text, checkbox, etc.)
- File capture
- Info verification: read-only, possibly a final checkbox
- Completion

### Example: vacation request
Request data (info capture) → direct manager's approval document (file capture) → data verification and approval → approved/denied result (completion).

## Roles
- Admin: creates, edits, and deletes workflows.
- Reader/User: reads and fills out workflows.
- More roles will be needed: the person who fills out a workflow is not the one who reviews it, nor necessarily the one who creates it.

## Design decisions
- Versioning is mandatory: a new workflow version must not break the previous one.
- Single validation source: a Zod schema generated from the workflow definition, used on both client and server. The server always revalidates.
- A workflow is a small state machine: draft → under review → approved/denied.
- Files: external storage, with the reference saved in the responses.
- Conditional logic (showing fields based on others, optional steps) is part of the design.

## Open decisions
- Use Next's server side as the backend, or a separate backend that connects to the DB.
