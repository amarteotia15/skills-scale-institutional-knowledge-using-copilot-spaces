# OctoAcme Project Management Docs

## Project Management Processes

OctoAcme manages projects through a consistent lifecycle: initiation, planning, execution, release, and retrospective closeout. Initiation validates the business need and measurable success criteria with a Project One-pager, stakeholder alignment, an initial risk list, and a go/no-go decision. Planning turns approved work into a prioritized backlog with estimates, acceptance criteria, a Definition of Done, milestones, dependencies, and a risk register.

Execution uses a project board with Backlog, Ready, In Progress, In Review, QA, and Done states. Work proceeds in small, testable increments, with daily standups, weekly delivery and PM-PdM syncs, demos, and stakeholder updates providing regular visibility. Pull requests should link to their issues and acceptance criteria, stay small where practical, pass CI and security checks, and receive at least one approval before merging.

The Project Manager coordinates plans, schedules, risks, meetings, and communications; the Product Manager defines outcomes and prioritizes the backlog; Developers implement and review features and tests; and QA validates acceptance criteria. Stakeholders provide input and approvals. Progress, risks, dependencies, decisions, and changes are maintained in shared artifacts, while blockers escalate from team-level triage to the PM, Product Lead, or Sponsor based on impact.

Quality assurance includes unit and integration tests, end-to-end smoke tests for critical flows, manual acceptance testing, linting, automated CI, and security scanning. Releases require passing checks, complete acceptance criteria, release notes, rollback plans, smoke tests, and post-deployment verification. After sprints, releases, incidents, or major milestones, retrospectives capture successes and improvements and convert prioritized actions into owned, dated follow-up items.

## Process Documents

- [Project Management Overview](octoacme-project-management-overview.md)
- [Project Initiation](octoacme-project-initiation.md)
- [Project Planning](octoacme-project-planning.md)
- [Execution and Tracking](octoacme-execution-and-tracking.md)
- [Risk Management and Communication](octoacme-risks-and-communication.md)
- [Release and Deployment](octoacme-release-and-deployment.md)
- [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)
- [Roles and Personas](octoacme-roles-and-personas.md)
